# Does Session-Aware KV-Cache Management Improve Agentic Inference?

*A single-Mac evaluation of prefix-aware routing and lifecycle-driven slot save/restore.*

## Executive summary

Agentic coding workloads repeatedly send growing conversation histories to an inference server. Reusing KV state for a matching prompt prefix can reduce prefill work, but the benefit depends on which worker receives the request and whether that worker still holds reusable state.

This experiment compares three serving configurations on one Apple M1 MacBook Pro:

- **S1 — Round-robin:** requests are distributed across two llama.cpp servers without considering prefix locality.
- **S2 — Prefix-aware routing:** a third-party router selects a server using prompt-prefix overlap, with load-based fallback.
- **S3 — Prefix-aware plus session-aware slot management:** the same router as S2, with a Rust gateway that tracks agent lifecycle events and saves/restores llama.cpp slot state.

The main findings are:

1. **Prefix-aware routing improved controlled replay results.** Across 100 paired session traces, S2 reduced mean replay-session duration by 15.9% and mean TTFT by 32.7% versus S1. The eligible-request cache-hit rate increased from 80.4% to 98.6%.
2. **The session-aware layer did not improve aggregate performance in this configuration.** S3 was 3.6% slower than S2 in controlled replay. It improved cache retention across tool waits from 99.1% to 100%, but snapshot and queueing costs outweighed that marginal gain.
3. **The S3 regression was concentrated in the bursty workload.** With eight concurrent agents competing for four slots, S3 recomputed 33% more prompt tokens than S2.
4. **The result is specific to a constrained test environment.** Two server processes shared one Mac GPU, the model was a quantized 4B model, and the reported runs covered 100 of the 1,000 episodes in the manifest. This is not a production-cluster performance result.

The experiment supports prefix-aware placement for this workload. It does not show that lifecycle-aware retention is generally ineffective; it shows that this implementation did not pay for itself under the measured conditions.

Code, configuration, the immutable benchmark manifest, generated reports, and run artifacts are in the [project repository](https://github.com/sanat77/agent-aware-routing/tree/session-cache).

---

## 1. Problem and scope

A coding-agent harness owns the conversation and tool workflow. It sends a model request, executes a tool, appends the tool result to the conversation, and sends another model request. In this implementation, each request contains the accumulated conversation history.

For a transformer inference runtime, processing the prompt is the **prefill** phase. During prefill, the runtime computes attention keys and values and stores them in the **KV cache**. On a later request, the runtime can reuse cached state for a matching prefix and prefill only the uncached portion.

The KV cache is not the agent's durable conversation store. The harness still owns the messages and sends them with each request. The cache is reusable inference state that avoids repeating some of the computation for those messages.

Two separate scheduling decisions affect reuse:

1. **Worker selection:** which inference server should receive the request? A cache-blind policy can send a session to a server that does not hold its prefix. Prefix-aware routing tries to select a worker with a useful matching prefix while accounting for load.
2. **Slot and cache retention:** once a request reaches a worker, which local slot should serve it, and what should happen to the cache when the agent pauses or finishes? A worker may evict an idle session's cache to serve another request. It may also retain cache state for a session that has already finished.

This experiment isolates those decisions in stages. S1 and S2 compare worker-selection policies. S2 and S3 use the same worker router and compare the default llama.cpp slot behavior with a session-aware manager in the gateway.

The question is:

**When prefix-aware routing is already in place, does giving the serving layer agent-session lifecycle information improve cache retention enough to reduce end-to-end latency?**

### Relationship to existing work

The design is motivated by NVIDIA's work on agentic inference, which describes the roles of the harness, orchestrator, router, and inference runtime, including agent hints, KV-aware routing, cache retention, and prefetch [1]. NVIDIA's Dynamo documentation describes KV-aware worker selection based on cache overlap and projected load [2].

S2 does **not** use NVIDIA Dynamo. It uses the open-source [llm-router](https://github.com/zxuhan/llm-router), pinned to commit [c1345f71](https://github.com/zxuhan/llm-router/commit/c1345f71ad83d018faefdb4bf3e9c99182d9936a), with its prefix-aware strategy. The comparison is therefore an evaluation of a similar routing principle, not a Dynamo-versus-custom-router benchmark.

The session-keyed save/restore pattern also has direct prior art. [llama.cpp issue #29678](https://github.com/ggml-org/llama.cpp/issues/29678), opened on September 29, 2026 and still open when checked for this revision, requests automatic slot save/restore keyed by a client session ID. It describes the same underlying use case: one agent's slot state is saved when another agent takes the slot, then restored when the first agent returns. This project implements the client/gateway-orchestrated form using llama.cpp's existing slot endpoints. It should be read as an implementation and workload evaluation, not as a claim to have originated session-aware cache retention.

---

## 2. Experimental system

### Request path

The agent application sends requests through llm-router. The router selects a server; that server's Rust gateway forwards the request to llama.cpp.

The responsibilities are deliberately separated:

- **LangGraph agent:** owns the task, conversation history, tool calls, and session lifecycle.
- **llm-router:** selects one of the two inference-server processes.
- **Rust gateway:** records request metrics in every setup. In S3, it also maps session IDs to local slots and manages slot save, restore, and erase operations.
- **llama.cpp:** owns model execution and KV tensors. The gateway does not manipulate KV tensors directly; it invokes the runtime's slot endpoints.

The two llama.cpp servers and both gateways run on the same Mac. The router and agent also run locally. There is no inter-machine network path in the reported experiment.

### Hardware and runtime configuration

| Component | Configuration |
|---|---|
| Host | Apple M1 MacBook Pro, 16 GB unified memory |
| GPU | Integrated Apple GPU; CPU and GPU share unified memory |
| Inference workers | Two local llama-server processes |
| Slots | Two slots per server; four slots total |
| Context | 16,384 context tokens configured per server; runtime reports 8,192 per slot |
| Model | Qwen3-4B-Instruct-2507, Q4_K_M weights |
| KV cache | Q8_0 K and V cache |
| Runtime | llama.cpp build b11669-620d2225c, Metal |
| Prompt cache | llama.cpp --cache-ram budget of 2,048 MiB per server, enabled in all three setups |
| Session snapshots | llama.cpp --slot-save-path; S3 save budget of 4,000 MiB per server |
| Router | llm-router commit c1345f71; prefix-aware chunk size 32, minimum match 2 chunks |
| Router saturation | Two in-flight requests per worker before spill/fallback |

The two server processes share the same integrated GPU and unified-memory pool. They are two logical workers for testing routing behavior, not two independent GPU workers. Their results cannot establish multi-GPU scaling or network-aware routing performance.

The 2,048 MiB setting is llama.cpp's prompt-cache RAM budget per server. On this Apple Silicon system, it is not a physically separate host-memory tier from GPU memory: both CPU and GPU use the same unified memory. This cache budget was kept constant across S1, S2, and S3, so its independent contribution was not measured.

### The three configurations

| Setup | Worker selection | Slot/cache behavior |
|---|---|---|
| **S1 — Round-robin** | llm-router round-robin | llama.cpp's default slot and prompt-cache behavior |
| **S2 — Prefix-aware** | llm-router prefix-aware, with load/saturation fallback | Same llama.cpp behavior as S1 |
| **S3 — Prefix + session-aware** | Same prefix-aware router as S2 | Rust gateway assigns slots by session state and saves/restores evicted live-session cache |

S1 and S2 are not no-cache configurations. Prompt caching and the same llama.cpp RAM-cache budget are enabled in all three setups. This experiment also does not include a fixed hash-based session-affinity baseline. The comparisons reported here are S1 versus S2, and S2 versus S3.

### Prefix-aware router behavior

The pinned llm-router implementation maintains a per-worker index of recently dispatched prompt prefixes. Its README describes prefix indexing in fixed 32-byte chunks using a compressed radix tree. The router ranks candidates by matching prefix length and in-flight load, then applies a saturation threshold and can spill to another worker [3].

In this experiment, the router uses a chunk size of 32, a minimum match of two chunks, and a saturation threshold of two in-flight requests per worker. The exact router decision is therefore not simply “always choose the longest prefix”: load and saturation fallback can override a cache-local choice. S2 and S3 use the same router configuration.

### Workload

The master manifest contains 1,000 deterministic episodes across 25 fault categories, with 40 variations per category. Each episode gives the agent a bug report and a visible reproduction test; the application also has hidden tests for evaluating the repair.

The reported run contains 100 episodes per setup: 20 episodes in each workload. The five workload patterns are:

| Workload | Concurrent agents | Tool wait | Purpose |
|---|---:|---:|---|
| repeated_prefix | 1 | None | Measure reuse when a session repeatedly sends a growing prefix |
| concurrent | 2–8 | About 0.5 s | Measure competition among concurrent sessions |
| tool_wait | 4 | Mean 6.6 s; maximum 25.5 s in this run | Measure retention across tool execution pauses |
| bursty | 8 | About 0.25 s | Create bursts larger than the four available slots |
| unique_prefix | 4 | About 0.5 s | Negative control: unique per-session/per-turn prefixes limit reuse |

The unique-prefix workload deliberately changes a header before the system prompt on each turn. This makes the prefix differ across requests and tests whether a routing policy introduces overhead when little reusable prefix state exists.

The S2 end-to-end run generated 1,637 model requests across its 100 episodes. Those requests were also used as the source traces for controlled replay.

---

## 3. Session-aware slot management

S3 adds a session manager to each Rust gateway. The agent sends an x-session-id header with every model request and posts lifecycle events to the gateway:

- session_start
- tool_wait_start, including the expected wait duration
- tool_wait_end
- completed or failed

The gateway tracks each session as Active, Waiting, or Finished, along with the slot that currently holds its prompt cache and any saved cache file.

When a request arrives, the manager first reuses the session's current slot if it is idle. Otherwise, it selects an idle slot in this order:

1. Empty slot.
2. Slot held by a Finished session; erase it.
3. Slot held by a Waiting session; choose the longest-waiting session and save its slot state.
4. Least-recently-used slot held by an Active session; save its slot state.

If the incoming session has a saved snapshot, the gateway restores it into the selected slot. On session completion, the gateway erases an idle resident slot and deletes any saved snapshot for that session.

Save, restore, and erase use llama.cpp's slot endpoints: POST /slots/{id}?action=save, restore, or erase. Saved files are stored under the server's configured slot-save directory. The gateway caps saved snapshots at 4,000 MiB per server and deletes the oldest saved files when the budget is exceeded [4].

**This is slot-level save/restore, not block-level KV management.** The policy preserves a serialized slot prompt cache on local storage. It does not move individual KV blocks between workers, implement a shared cache tier, or prefetch cache blocks before a request arrives. The KV tensors remain owned by the llama.cpp runtime.

The agent sends the expected tool-wait duration, and the manager records it, but the current victim-selection policy does not use that estimate. It prioritizes the longest time already spent waiting.

The gateway can wait when all slots on the selected worker are busy. llm-router can spill requests to another worker when the selected worker reaches its configured saturation threshold, but each gateway still manages slots only within its own llama-server process. The session manager does not migrate KV state between workers.

Implementation details are in [gateway/src/sessions.rs](../gateway/src/sessions.rs) and [gateway/src/main.rs](../gateway/src/main.rs). The cluster configuration is in [configs/cluster.json](../configs/cluster.json).

---

## 4. Measurement method

The experiment has two distinct measurement modes. They answer different questions and should not be combined.

### End-to-end agent runs

The LangGraph agent actually attempts each repair. It reads files, searches code, runs tests, edits the application, and decides what to do next. These runs measure task success and application-level latency, but model output and tool-call trajectories can differ between configurations.

### Controlled trace replay

The S2 run records each model request, including the messages, output-token limit, schema, session IDs, parent-session metadata, and time gaps between requests. The replay harness sends those same recorded requests through S1, S2, or S3, preserving the recorded tool-wait and arrival schedule.

Every replay request executes real inference on the local model. The replay is not a mocked model benchmark. However, agent decisions are fixed: the replay does not use newly generated model output to decide what request comes next, and correctness is therefore not measured during replay.

This makes replay the cleaner comparison of serving behavior under the same request stream. The end-to-end runs show whether the results carry over to the live agent workflow.

### Metric definitions

A few metric names need precise interpretation:

- **Eligible-request cache-hit rate:** computed over consecutive requests in append-context sessions. A request counts as a hit when at least 50% of its prompt tokens are reported as cached.
- **Prefix-cache reuse ratio:** total cached prompt tokens divided by total prompt tokens across the run.
- **Retention across tool waits:** the fraction of qualifying tool-wait resumptions that reuse at least 90% of the previous request's prompt tokens. The report includes waits of at least one second.
- **Queue wait:** gateway slot-wait time plus an estimate of upstream queue time. llama.cpp b11669 does not expose a direct per-request queue-time metric; upstream queue time is inferred from TTFT after subtracting reported prefill and first-token decode time. Treat this as a diagnostic estimate, not direct engine telemetry.
- **TTFT:** measured from gateway request arrival to the first streamed token. It includes chat-template rendering and gateway pre-dispatch work, as well as upstream TTFT.
- **KV occupancy:** approximate. The monitor uses prompt-token counts from GET /slots relative to configured context size; the selected runtime build does not expose a direct KV-cell-usage gauge.

Episode-level comparisons are paired by episode ID. The report uses 10,000 bootstrap resamples to compute 95% confidence intervals. These intervals describe variation across the 100 sampled episodes; they do not replace repeated independent runs on the hardware.

The generated tables and analysis are in [reports/generated/cluster_one_mac_run1_tables.md](../reports/generated/cluster_one_mac_run1_tables.md). The immutable manifest is [manifests/master_manifest.jsonl](../manifests/master_manifest.jsonl), and the run artifacts are under [results/cluster/one_mac/run1](../results/cluster/one_mac/run1).

---

## 5. Results

### Controlled trace replay

The table reports the 100-session replay results. Mean replay-session duration is the time from the first request in a session to its final response, including the recorded inter-request and tool-wait gaps. Mean TTFT is averaged at the episode level.

| Metric | S1: round-robin | S2: prefix-aware | S3: prefix + session |
|---|---:|---:|---:|
| Mean replay-session duration | 729.1 s | 613.4 s | 635.5 s |
| Mean per-episode TTFT | 19,139 ms | 12,883 ms | 13,860 ms |
| Total prefill time across 100 sessions | 168.3 s | 127.1 s | 129.3 s |
| Recomputed prompt tokens | 2,019,220 | 1,484,243 | 1,533,911 |
| Eligible-request cache-hit rate | 80.4% | 98.6% | 98.2% |
| Prefix-cache reuse ratio | 58.4% | 69.4% | 68.4% |
| Full retention across qualifying tool waits | 66.5% | 99.1% | 100.0% |
| Mean queue-wait estimate per request | 9,428 ms | 5,548 ms | 6,286 ms |

Paired comparisons give the following results:

| Metric | S2 vs S1 | S3 vs S2 |
|---|---:|---:|
| Replay-session duration | **−15.9%** [−18.8%, −12.9%] | **+3.6%** [+1.0%, +6.5%] |
| Mean TTFT | **−32.7%** [−37.2%, −28.4%] | **+7.6%** [+0.9%, +15.2%] |
| Total prefill time | **−24.5%** [−32.0%, −17.9%] | +1.7% [−3.1%, +7.1%] |
| Recomputed prompt tokens | **−26.5%** [−33.6%, −20.7%] | **+3.4%** [+0.6%, +7.3%] |
| Mean queue-wait estimate | **−41.5%** [−52.0%, −33.2%] | **+15.1%** [+0.8%, +33.0%] |

An interval that excludes zero is marked in bold. The S2 improvement over S1 is consistent across the reported latency and cache metrics. S3, by contrast, increases replay-session duration, TTFT, recomputed prompt tokens, and estimated queue wait relative to S2. The prefill-time difference between S3 and S2 is not statistically distinguishable from zero in this sample.

### Where S3 helped — and where it did not

S3 improved some cache-retention measurements:

| Replay cache metric | S2 | S3 |
|---|---:|---:|
| Tool-wait resumptions meeting the 90% retention threshold | 216/218 (99.1%) | 218/218 (100%) |
| Mean resumption TTFT after a tool wait | 4.055 s | 3.725 s |
| Mean prompt tokens resident in finished-session slots (sum across workers) | 6,055 | 371 |
| Avoidable live-session evictions | 20 | 0 |

An avoidable live-session eviction is counted when an unfinished session's slot is reused while an idle slot still contains a Finished session's cache. The finished-session prompt-token count is a slot-accounting metric, not a direct measurement of memory bytes.

The policy incurred real work to achieve these changes. In replay, S3 attempted 300 saves: 272 succeeded and 28 failed. It completed 226 restores, with no restore failures. Mean successful save time was 361 ms and mean restore time was 249 ms. A further 283 requests entered the gateway slot-wait path, accumulating 9,873 seconds of wait time across the run. The mean Rust routing-decision time was about 1.05 ms in S3, versus less than 1 microsecond in S2.

The per-workload results explain the aggregate regression:

| Workload | S2 mean session duration | S3 mean session duration | S3 vs S2 |
|---|---:|---:|---:|
| repeated_prefix | 138.1 s | 138.9 s | +0.6% |
| concurrent | 438.3 s | 447.3 s | +2.1% |
| tool_wait | 496.3 s | 489.5 s | −1.4% |
| bursty | 990.4 s | 1,101 s | **+11.2%** |
| unique_prefix | 1,004 s | 1,001 s | −0.3% |

The tool-wait workload is the case S3 was designed to improve, and S3 was slightly faster there. The bursty workload is the main source of the aggregate penalty: S3 recomputed 165,337 prompt tokens, compared with 124,528 for S2, an increase of about 33%. It also had higher mean queue wait in that workload.

The likely explanation is a combination of synchronous slot operations and contention. Save/restore happens before the request it serves, and the gateway waits when no slot is available on the selected worker. Under a burst, those costs are paid while sessions compete for a small number of slots. The results are consistent with this explanation, although this experiment does not isolate each cost with a separate ablation.

Charts: [replay latency CDF](../reports/assets/cluster_one_mac_run1/replay_latency_cdf.png), [per-workload comparison](../reports/assets/cluster_one_mac_run1/replay_workload_bars.png), and [cache metrics](../reports/assets/cluster_one_mac_run1/replay_cache.png).

### End-to-end agent runs

The agent also ran the repository-repair tasks directly under each setup. Task success was 38% for S1, 30% for S2, and 29% for S3. The paired end-to-end latency comparison showed S2 9.2% faster than S1, while S3 was 11.2% slower than S2. Mean TTFT moved in the same direction: −29.0% for S2 versus S1, and +24.3% for S3 versus S2.

The task-success confidence intervals did not establish a statistically significant difference between the configurations. However, success rates of 29–38% are low. These runs are useful as an end-to-end serving check, but they are not evidence that the agent is a strong software-repair system, nor do they establish that serving changes leave task correctness unchanged. The controlled replay remains the primary evidence for the routing comparison.

---

## 6. Interpretation

The results support three conclusions.

**First, worker placement is the dominant optimization in this test.** Round-robin routing frequently sends a request to a worker with less reusable prefix state. Prefix-aware routing improves locality and reduces repeated prefill. That is the source of the clearest measured gain.

**Second, session lifecycle signals improve cache bookkeeping, but that does not automatically improve latency.** S3 removes finished-session state more aggressively and slightly improves retention across tool waits. Yet S2 already retains 99.1% of qualifying tool-wait prefixes. There is little remaining headroom for S3 to recover in this workload.

**Third, the S3 implementation puts too much work on the request path for the tested pressure profile.** Synchronous save/restore and gateway waiting offset the benefits of better cache retention. The bursty workload exposes this trade-off most clearly.

The presence of the 2 GiB llama.cpp prompt-cache budget on every server is another important condition. It may help preserve useful prompt state outside the active slots. Since the experiment does not disable or vary that budget, it cannot quantify how much of S2's high retention comes from the slot cache versus the RAM prompt cache.

### What this experiment establishes — and what it does not

It establishes that, for this model, runtime build, workload, and single-Mac topology, prefix-aware routing outperformed round-robin routing, while this session-aware save/restore implementation did not outperform prefix-aware routing alone.

It does **not** establish that session-aware cache management cannot help under higher memory pressure, longer contexts, longer tool waits, or a fleet of independent GPU workers. Nor does it measure cross-worker KV transfer, shared storage, block-level retention, or prefetch. Those are separate mechanisms and should be evaluated separately.

The session-aware behavior also has relevant prior art. NVIDIA's agentic-inference work describes lifecycle-aware cache retention and prefetch at the orchestrator/runtime boundary [1]. llama.cpp issue #29678 proposes moving session-keyed save/restore into the inference server itself [5]. A useful follow-up is to compare this gateway-managed implementation with a native server-side implementation if and when it lands in a runtime build, using the same traces and workload parameters.

---

## 7. Next experiments

The next iteration should test whether there is a workload region where the cache-retention benefit exceeds the save/restore and scheduling cost.

1. **Sweep pressure systematically.** Run 1×, 2×, 4×, and 8× as many active sessions as available slots. Keep the router configuration fixed and measure the point, if any, where S3 crosses over S2.
2. **Increase tool-wait duration.** Use waits from seconds to minutes and report retention and resumption latency as a function of wait length. Include realistic tool completion distributions rather than a single average.
3. **Increase context length.** Run longer-lived sessions with 32K–128K prompts where the model and hardware allow it. Recompute cost and snapshot size both change with context, so both must be measured.
4. **Move snapshot work off the critical path.** Evaluate safe asynchronous save and admission-control designs. The gateway and router should coordinate slot availability rather than allowing avoidable queueing at a worker.
5. **Use a cost-aware retention score.** Evaluate expected next-use time, prompt size, saved-file size, and restore cost. The current policy records expected tool-wait duration but does not use it in victim selection.
6. **Add missing baselines.** Include a no-cache control and a simple hash-based session-affinity baseline. They are not part of the S1–S3 comparison reported here.
7. **Repeat on independent workers.** Use separate machines or GPUs to measure network, server placement, and true worker-level cache locality. Repeat each configuration several times to capture run-to-run hardware variance.
8. **Compare with upstream runtime support.** Re-run the same traces against a native llama.cpp implementation of session-keyed save/restore if it becomes available in the selected build. This will show whether lifecycle management belongs in the gateway or in the inference server.

The key result to look for is not just a higher cache-hit rate. S3 should reduce end-to-end session latency and TTFT, without introducing enough queueing, snapshot I/O, or fairness regressions to erase the gain.

---

## References

1. NVIDIA, [Full-Stack Optimizations for Agentic Inference with NVIDIA Dynamo](https://developer.nvidia.com/blog/full-stack-optimizations-for-agentic-inference-with-nvidia-dynamo/), NVIDIA Technical Blog.
2. NVIDIA Dynamo, [KV Router guide](https://docs.nvidia.com/dynamo/v-0-9-1/components/router/router-guide).
3. [llm-router](https://github.com/zxuhan/llm-router), pinned in this experiment to commit [c1345f71](https://github.com/zxuhan/llm-router/commit/c1345f71ad83d018faefdb4bf3e9c99182d9936a). The pinned README describes per-worker prefix indexes, 32-byte prefix chunks, load-aware candidate ranking, and saturation spillover.
4. [llama.cpp server documentation](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md), including the prompt-cache budget and slot save/restore/erase endpoints. The experiment uses the pinned b11669-620d2225c build.
5. [llama.cpp issue #29678: Automatic slot save/restore by client session ID](https://github.com/ggml-org/llama.cpp/issues/29678), opened September 29, 2026; open when checked for this revision.
6. [Project source, benchmark manifest, reports, and run artifacts](https://github.com/sanat77/agent-aware-routing/tree/session-cache).
