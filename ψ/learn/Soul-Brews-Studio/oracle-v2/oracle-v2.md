# oracle-v2 Learning Index

## Source
- **Origin**: ./origin/
- **GitHub**: https://github.com/Soul-Brews-Studio/oracle-v2

## Explorations

### 2026-04-24 1258 (default — soul-sync)
- [2026-04-24/1258_ARCHITECTURE](2026-04-24/1258_ARCHITECTURE.md)

**Key insights**:
- oracle-v2 = production MCP memory layer — philosophy made queryable infrastructure
- Supersession not deletion: rows never overwritten, timestamps are truth
- Hybrid search (SQLite FTS + vector DB) — patterns visible across time
- CLI + HTTP + MCP triple interface — same data, different access patterns
- 22 MCP tools, all read-only by design (External Brain, Not Command in code)
