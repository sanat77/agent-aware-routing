# Medium Publishing Instructions

## Status

✅ **GitHub Upload Complete**
- Commit: `8b13e3e` on branch `session-cache`
- File: `docs/article_draft.md`
- Repository: https://github.com/sanat77/agent-aware-routing/tree/session-cache

✅ **Article Verification**
- Slot snapshot budget: 4,000 MiB per server ✓
- S3 save attempts: 300 total (272 successful, 28 failed) ✓
- S3 restores: 226 successful, 0 failed ✓

✅ **Image URLs Verified**
All three chart images are accessible via HTTPS:
- https://raw.githubusercontent.com/sanat77/agent-aware-routing/session-cache/reports/assets/cluster_one_mac_run1/replay_latency_cdf.png
- https://raw.githubusercontent.com/sanat77/agent-aware-routing/session-cache/reports/assets/cluster_one_mac_run1/replay_workload_bars.png
- https://raw.githubusercontent.com/sanat77/agent-aware-routing/session-cache/reports/assets/cluster_one_mac_run1/replay_cache.png

## Draft Files Created

1. **HTML Version (Medium-ready)**: `docs/medium_draft.html`
   - Complete HTML formatting
   - All images embedded with public GitHub URLs
   - Proper headings, tables, and formatting
   - Clickable references
   - 3,855 words

2. **Markdown Version (reference)**: `docs/medium_draft.md`
   - Clean Markdown formatting
   - 4,016 words

## Article Metadata

**Title**: Does Session-Aware KV-Cache Management Improve Agentic Inference?

**Subtitle**: A single-Mac evaluation of prefix-aware routing and lifecycle-driven slot save/restore.

**Tags** (use these three):
1. `LLM`
2. `AI Infrastructure`
3. `Distributed Systems`

**Publish Status**: DRAFT (not public)

## Publishing Options

### Option 1: Manual HTML Paste (Recommended if no MCP)

1. Log into Medium at https://medium.com/
2. Click "Write" to create a new story
3. Click the "..." menu in the editor
4. Select "Import a story" or paste HTML directly
5. Open `docs/medium_draft.html` in a text editor
6. Copy the entire `<body>` contents (everything between `<body>` and `</body>`)
7. Paste into Medium's editor
8. Add the three tags manually
9. **Save as DRAFT** (do not publish yet)
10. Review the formatting and images
11. When ready, click "Publish" yourself

### Option 2: Medium MCP Server (If Available)

The Medium MCP server is not currently configured in this workspace. If you want to use it:

1. Install the Medium MCP server following Kiro's MCP documentation
2. Add your Medium integration token to `.kiro/settings/mcp.json`:
   ```json
   {
     "mcpServers": {
       "medium": {
         "command": "npx",
         "args": ["-y", "@modelcontextprotocol/server-medium"],
         "env": {
           "MEDIUM_INTEGRATION_TOKEN": "YOUR_TOKEN_HERE"
         }
       }
     }
   }
   ```
3. Restart Kiro
4. I can then publish directly using the MCP tools

## Pre-Publication Checklist

Before publishing to Medium, verify:

- [ ] Title appears as H1 at the top of the article body
- [ ] Subtitle is formatted as italic text below the title
- [ ] All three images load correctly
- [ ] All reference links are clickable
- [ ] Tables are readable (Medium may convert them to text)
- [ ] No Markdown syntax (**, ##, etc.) remains visible
- [ ] GitHub repository link is present and clickable
- [ ] The article is saved as DRAFT, not published
- [ ] The three tags are added: LLM, AI Infrastructure, Distributed Systems

## Image Placement

The three charts should appear at:

1. **Figure 1 (replay_latency_cdf.png)**: After the first results table in Section 5
2. **Figure 2 (replay_workload_bars.png)**: After the per-workload results table
3. **Figure 3 (replay_cache.png)**: After the cache retention metrics table

Each image has alt text and a figure caption.

## Notes

- The HTML is self-contained with no external dependencies except the three GitHub-hosted images
- All numbers match the final GitHub article (commit 8b13e3e)
- No canonical URL is set (this is the original publication)
- Article length: approximately 15-20 minute read
- Target audience: Engineers, infrastructure teams, ML researchers

## Final Steps After Publishing

Once you review the Medium draft and click "Publish":

1. Copy the published Medium URL
2. Consider adding it to the GitHub repository README
3. Optionally share on LinkedIn, Twitter, etc.

## Support

If you encounter issues:
- HTML formatting problems: Medium's editor may need manual cleanup
- Image loading: Verify the GitHub repository is public
- Table rendering: Medium may need tables converted to simpler format
- MCP setup: Check Kiro's MCP documentation

Good luck with your publication!
