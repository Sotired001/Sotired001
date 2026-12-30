# AI agents for e-commerce operations

I built **Thread Ops**, the software an apparel shop uses to manage orders from Shopify, Etsy and the front counter. I run it on Linux and support the people who use it.

I wrote the **Rust MCP server** that lets AI agents work inside Thread Ops. It has **300+ tools**. An agent’s API key controls which ones it can discover and call.

## How it works in the shop

**Restocking.** An agent compares stock on hand, incoming shipments and supplier availability by size and color. It prepares a purchase order for the owner to review. Drafting the order sends nothing to the supplier.

**Publishing.** A listing preview shows exactly what will change. If someone edits the saved listing before publication, the old preview no longer works. The agent has to fetch a fresh one.

## Open source

**[mcp-agent-tools-core](https://github.com/Sotired001/mcp-agent-tools-core)** — A reusable Rust server core with scoped keys, access requests and contract tests. The [stock adjustment contract](https://github.com/Sotired001/mcp-agent-tools-core/blob/main/contract/bike_stock_adjust.json) shows which changes the bike shop demo accepts and which it refuses.

**[coding-agents-kit](https://github.com/Sotired001/coding-agents-kit)** — My workflow for Claude Code and Codex, adapted for other repos. Each task gets a Git worktree. The [check script](https://github.com/Sotired001/coding-agents-kit/blob/main/src/check.ts) records which code passed, and the deploy queue can roll back a failed release.

## Thread Ops in use

The Thread Ops code is private. These screenshots show the demo store with fictional data.

<p>
  <a href="https://raw.githubusercontent.com/Sotired001/Sotired001/main/assets/thread-ops-home.png"><img src="https://raw.githubusercontent.com/Sotired001/Sotired001/main/assets/thread-ops-home.png" alt="Home page: orders due, stock needed and sales" width="48%" /></a>
  <a href="https://raw.githubusercontent.com/Sotired001/Sotired001/main/assets/thread-ops-orders.png"><img src="https://raw.githubusercontent.com/Sotired001/Sotired001/main/assets/thread-ops-orders.png" alt="Orders by channel and stage" width="48%" /></a>
  <br />
  <a href="https://raw.githubusercontent.com/Sotired001/Sotired001/main/assets/thread-ops-purchasing.png"><img src="https://raw.githubusercontent.com/Sotired001/Sotired001/main/assets/thread-ops-purchasing.png" alt="Purchase orders awaiting approval or delivery" width="48%" /></a>
  <a href="https://raw.githubusercontent.com/Sotired001/Sotired001/main/assets/thread-ops-production.png"><img src="https://raw.githubusercontent.com/Sotired001/Sotired001/main/assets/thread-ops-production.png" alt="Embroidery work by due date" width="48%" /></a>
</p>

I also test local language models for tool selection, latency and concurrency. In one load test on a single AMD Strix Halo system, four requests ran at once and a fifth waited in the queue, then completed.

**Stack:** Rust · TypeScript · React · SQLite · Linux · Model Context Protocol (MCP)
