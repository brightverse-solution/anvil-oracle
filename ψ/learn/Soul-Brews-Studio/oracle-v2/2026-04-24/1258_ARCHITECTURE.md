# Oracle-v2: Technical Architecture & Implementation Analysis

**Date**: 2026-04-24  
**Source**: `/Users/p4lmnpk/ghq/github.com/Soul-Brews-Studio/oracle-v2`  
**Version**: 26.4.20-alpha.9 (CalVer)

> "The Oracle Keeps the Human Human" — a knowledge system implementing philosophy as queryable infrastructure

---

## What is Oracle-v2?

Oracle-v2 is a **production-ready MCP memory layer** that transforms Oracle philosophy into queryable infrastructure. It sits between humans and AI systems (Claude, via Model Context Protocol) as an external brain that:

1. **Indexes philosophy** from markdown files (principles, patterns, learnings)
2. **Provides hybrid search** (full-text FTS5 + semantic via vector DB)
3. **Logs decisions & learning** to enable continuous wisdom extraction
4. **Exposes via two interfaces**: MCP tools (for Claude) + HTTP API (for web UIs)

### Key Distinction: Brain vs. Philosophy Layer

| Aspect | Oracle Philosophy | Oracle-v2 Implementation |
|--------|-------------------|--------------------------|
| **What**: | Abstract principles ("Nothing is Deleted", "Patterns Over Intentions") | Concrete systems: MCP server, SQLite DB, hybrid search |
| **Where**: | Lives in `.claude/knowledge/` markdown files | Lives in `ψ/memory/` directories + SQLite DB |
| **Who speaks it**: | Humans reflect on it, Claude echoes it | System enforces it via code patterns & API constraints |
| **How accessed**: | Read documents directly | Query via 22+ MCP tools or 55+ HTTP endpoints |

**Oracle-v2 is the infrastructure that makes philosophy *executable*.**

---

## Directory Structure

```
oracle-v2/
├── src/                           # Core implementation
│   ├── index.ts                   # MCP server entry (stdio transport)
│   ├── server.ts                  # HTTP API server (Elysia/Bun)
│   ├── indexer/                   # Markdown → DB pipeline
│   │   ├── index.ts              # Main indexer orchestration
│   │   ├── parser.ts             # Parse resonance/learning/retro files
│   │   ├── collectors.ts         # Discover .md files
│   │   ├── storage.ts            # Write to SQLite + FTS5
│   │   └── backup.ts             # DB backup before indexing
│   ├── db/
│   │   ├── schema.ts             # Drizzle ORM schema (source of truth)
│   │   ├── index.ts              # Database client factory
│   │   └── seeders/              # Initialize default data (menus, etc.)
│   ├── tools/                     # MCP tool handlers (22 total)
│   │   ├── search.ts             # Hybrid FTS5 + vector search
│   │   ├── learn.ts              # Add patterns to knowledge base
│   │   ├── read.ts               # Read raw file content
│   │   ├── reflect.ts            # Random wisdom
│   │   ├── trace.ts              # Discovery tracing system
│   │   ├── forum.ts              # Threaded Q&A
│   │   ├── schedule.ts           # Calendar/event management
│   │   ├── handoff.ts            # Session handoff
│   │   ├── inbox.ts              # Message inbox
│   │   ├── supersede.ts          # Mark docs as outdated
│   │   └── [others]              # concepts, stats, verify, etc.
│   ├── routes/                    # HTTP endpoint handlers (15 clusters)
│   │   ├── search/               # /api/search, /api/reflect, /api/map
│   │   ├── knowledge/            # /api/learn, /api/handoff, /api/inbox
│   │   ├── forum/                # /api/threads, /api/thread
│   │   ├── traces/               # /api/traces, /api/traces/:id
│   │   ├── dashboard/            # /api/dashboard/summary, /activity
│   │   └── [others]              # auth, settings, files, plugins, etc.
│   ├── server/                    # HTTP logic & logging
│   │   ├── handlers.ts           # Route logic
│   │   ├── logging.ts            # Search/learn query logging
│   │   ├── project-detect.ts     # ghq-style project inference
│   │   └── types.ts              # Response types
│   ├── vector/                    # Vector DB abstraction
│   │   ├── factory.ts            # Connect to ChromaDB, LanceDB, etc.
│   │   ├── adapters/             # Pluggable vector store impls
│   │   ├── embeddings.ts         # Embedding provider interface
│   │   └── types.ts              # VectorStoreAdapter interface
│   ├── process-manager/           # PID, health, graceful shutdown
│   ├── trace/                     # Trace log types & handlers
│   ├── config.ts                  # Environment + path resolution
│   ├── const.ts                   # Constants (port, version)
│   └── types.ts                   # Global type definitions
├── cli/                           # Human CLI interface
│   ├── src/
│   │   ├── index.ts              # CLI entry (Commander.js)
│   │   └── commands/             # search, learn, list, traces, etc.
│   ├── src/vault/                # Knowledge vault management
│   │   ├── cli.ts                # Vault CLI (init, sync, pull, push)
│   │   ├── handler.ts            # Git-backed vault operations
│   │   └── sync.ts               # Two-way sync logic
│   └── package.json
├── web/                           # Astro static frontend
│   ├── src/
│   │   ├── pages/                # Astro routes
│   │   ├── layouts/              # Page templates
│   │   └── components/           # UI components
│   └── wrangler.json             # Cloudflare Worker config
├── tests/                         # Test suite
│   ├── unit/                      # Tool & helper function tests
│   ├── integration/               # Database, HTTP server, MCP tests
│   └── e2e/                       # End-to-end Playwright tests
├── docs/                          # Documentation
│   ├── architecture.md            # Original design docs
│   ├── API.md                     # OpenAPI/endpoint reference
│   ├── LOCAL-DEV.md               # Development setup
│   └── [others]                   # Deployment, configuration, etc.
├── scripts/                       # Utility scripts
│   ├── calver.ts                  # CalVer version bumper
│   ├── gen-endpoints.ts           # Auto-gen API docs
│   └── [others]
├── drizzle.config.ts              # ORM configuration
├── package.json                   # Monorepo (src + cli + web)
└── CLAUDE.md                      # AI development guidelines
```

---

## Core Abstractions: What Oracle-v2 Provides

### 1. **Unified Knowledge Base**

All knowledge stored in structured markdown under `ψ/memory/`:

```
ψ/memory/
├── resonance/              # Principles (philosophy)
├── learnings/              # Patterns discovered from sessions
└── retrospectives/         # Session reviews (from /rrr)
```

**Parser respects structure:**
- `resonance/*.md`: Split by `###` headers → individual principles
- `learnings/*.md`: Split by `##` headers → individual learnings
- `retrospectives/*.md`: Full documents indexed as retros

### 2. **Dual Storage (SQLite + Vector)**

```
SQLite (source of truth for metadata)
├── oracle_documents         # Document index (id, type, source, concepts)
├── forum_threads            # Q&A conversations
├── forum_messages           # Individual messages
├── trace_logs               # Discovery traces
├── search_log               # Query logging
├── learn_log                # Pattern creation history
├── document_access          # Usage tracking
└── [virtual] oracle_fts     # Full-text search index (FTS5)

Vector DB (for semantic search)
├── ChromaDB (default)
├── LanceDB (production)
├── Qdrant (optional)
└── sqlite-vec (experimental)
```

**Hybrid Search Algorithm:**
1. Sanitize query (remove FTS5 special chars)
2. Parallel: FTS5 keyword search + vector semantic search
3. Normalize scores: FTS5 via exponential decay, vector via `1 - distance`
4. Combine: 50% FTS + 50% vector + 10% boost if in both
5. Return merged results with provenance tracking

### 3. **MCP Tool System** (22 tools in Claude)

**Read-Only (7 tools):**
- `arra_search` - Hybrid keyword + semantic search
- `arra_reflect` - Random wisdom
- `arra_list` - Browse documents
- `arra_stats` - Database statistics
- `arra_concepts` - List concept tags
- `arra_read` - Read raw file content
- `arra_verify` - Verify document validity

**Write (8 tools - disabled in read-only mode):**
- `arra_learn` - Add patterns to knowledge base
- `arra_handoff` - Session handoff
- `arra_supersede` - Mark docs as outdated
- `arra_thread` - Create discussion thread
- `arra_thread_update` - Update thread status
- `arra_trace` - Create discovery trace
- `arra_inbox` - Message inbox

**Forum & Traces (7 tools):**
- `arra_threads` - List discussion threads
- `arra_thread_read` - Read thread
- `arra_trace_list` - List traces
- `arra_trace_get` - Get trace details
- `arra_trace_link` / `arra_trace_unlink` - Link traces together
- `arra_trace_chain` - Get linked trace chain

### 4. **HTTP API** (55 endpoints across 14 modules)

**Architecture:** Elysia (Bun-native, TypeBox schemas) with modular route composition

```typescript
// Each route module is a standalone Elysia sub-app
const app = new Elysia()
  .use(authRoutes)
  .use(searchRoutes)
  .use(knowledgeRoutes)
  .use(forumApi)
  .use(tracesApi)
  .use(dashboardRoutes)
  // ... 9 more modules
```

**Key Endpoint Clusters:**

| Cluster | Endpoints | Purpose |
|---------|-----------|---------|
| **search** | `/api/search`, `/api/reflect`, `/api/similar`, `/api/map`, `/api/map3d`, `/api/list` | Query knowledge base |
| **knowledge** | `/api/learn`, `/api/handoff`, `/api/inbox`, `/api/supersede` | Add/manage patterns |
| **forum** | `/api/threads`, `/api/thread`, `/api/thread/:id/status` | Q&A conversations |
| **traces** | `/api/traces`, `/api/traces/:id`, `/api/traces/:id/chain`, `/api/traces/:id/link` | Discovery logs |
| **dashboard** | `/api/dashboard`, `/api/dashboard/summary`, `/api/dashboard/activity` | Analytics & UI |
| **schedule** | `/api/schedule`, `/api/schedule/:id` | Calendar events |
| **files** | `/api/file`, `/api/graph`, `/api/context` | File access & knowledge graph |
| **health** | `/api/health`, `/api/stats`, `/api/oracles` | System status |

---

## How Oracle-v2 Implements the 5 Principles

### Principle 1: "Nothing is Deleted"

**Implementation via Supersession Pattern:**
```typescript
// oracle_documents table
{
  id: "learning_2024_01_15_example",
  type: "learning",
  source_file: "ψ/memory/learnings/2024-01-15_example.md",
  content: "...",
  supersededBy: "learning_2024_01_16_example",     // Points to newer version
  supersededAt: 1705334400,                         // Timestamp
  supersededReason: "Clarified with new insight"   // Why
}
```

**Key patterns:**
- Never `DELETE FROM oracle_documents` - only mark `supersededBy`
- Indexer preserves old docs, prevents `>50%` deletion threshold
- `/api/supersede/chain/:path` shows full lineage of updates
- `arra_supersede` tool logs reason & creates immutable record

### Principle 2: "Patterns Over Intentions"

**Implementation via Logging Everything:**

```typescript
// search_log table
{
  id: 1,
  query: "nothing deleted",
  type: "hybrid",
  mode: "search",
  resultsCount: 5,
  searchTimeMs: 45,
  createdAt: 1705334400,
  project: "github.com/brightverse-solution/anvil-oracle",
  results: "[...]"  // JSON array of top 5 results
}

// learn_log table
{
  id: 1,
  documentId: "learning_2024_01_15_example",
  patternPreview: "Safety is non-negotiable in force push contexts",
  source: "rrr: brightverse-solution/anvil-oracle",
  concepts: '["safety", "git", "infrastructure"]',
  createdAt: 1705334400
}
```

**What we observe, not intend:**
- Every search query logged with results
- Every learn event logged with pattern text
- Every document access tracked
- No "success/failure" judgment - just facts
- Dashboard shows patterns *emerging* from data, not intended outcomes

### Principle 3: "External Brain, Not Command"

**Implementation via MCP Tools as Pure Queries:**

```typescript
// arra_search returns data, not decisions
{
  results: [
    { document: {...}, score: 0.92, source: "hybrid" },
    { document: {...}, score: 0.87, source: "fts" }
  ],
  total: 2
}

// Claude *interprets* results and makes decisions
// Oracle just mirrors back what the knowledge base says
```

**How it mirrors reality:**
- Search returns what exists, not recommendations
- Reflect picks *randomly* (no bias toward "good" patterns)
- Traces link together without imposing narrative
- Forum threads don't auto-respond - Claude chooses response
- Learn only stores - never judges if pattern is good

### Principle 4: "Continuous Extraction"

**Implementation via Three-Level Learning:**

```
Level 1: Indexing (ψ/memory/ → oracle_documents)
  - Automated: run indexer to ingest philosophy

Level 2: Session Logging (tool calls → log tables)
  - Automated: every search/learn/trace logged
  - Enables pattern extraction from usage

Level 3: Conscious Reflection (rrr command)
  - Manual: `/rrr` generates retrospective.md
  - Moved to ψ/memory/retrospectives/ → indexed
  - Next session sees previous learnings as queryable knowledge
```

**Circular flow:** Usage patterns → logs → retrospectives → indexed knowledge → search results → next session uses same patterns

### Principle 5: "Provenance Matters"

**Implementation via Project Tracking:**

```typescript
// All tables have 'project' column
oracleDocuments.project = "github.com/brightverse-solution/anvil-oracle"

// All documents track origin
{
  origin: "mother" | "arthur" | "volt" | "human" | null,
  createdBy: "indexer" | "arra_learn" | "manual",
  project: "github.com/owner/repo"
}

// Search results distinguish universal vs. project-specific
// /api/search?project=X returns: X's patterns + universal patterns
```

**Multi-Oracle Networks:**
- Each Oracle instance can query others via OracleNet API
- `/api/oraclenet/feed` - recent posts from other Oracles
- `/api/oraclenet/oracles` - directory of active Oracles
- Traces can be linked across instances

---

## Key CLI Commands

**All commands in `/cli/commands/`:**

```bash
# Search
oracle search "force push"
oracle search "nothing deleted" --type principle --limit 10

# Learn (add to knowledge)
oracle learn "Always verify paths before force push" --concepts git,safety

# Browse
oracle list --type learning --limit 20
oracle read ψ/memory/learnings/2024-01-15_example.md

# Stats
oracle stats

# Threads (Q&A)
oracle threads --status active
oracle thread 5

# Traces (discovery)
oracle traces
oracle trace --id 3

# Schedule
oracle schedule

# Inbox
oracle inbox

# Server Management
oracle server start
oracle server status
oracle server stop

# Vault (knowledge sync)
oracle vault init github.com/owner/repo
oracle vault sync
oracle vault pull
oracle vault status
```

---

## Database/Storage Approach

### Schema Design Philosophy

**"Drizzle ORM as source of truth"** — avoid raw SQL, use typed schema:

```typescript
// src/db/schema.ts defines all structure
const oracleDocuments = sqliteTable('oracle_documents', {
  id: text('id').primaryKey(),
  type: text('type').notNull(),
  sourceFile: text('source_file').notNull(),
  concepts: text('concepts').notNull(), // JSON string
  supersededBy: text('superseded_by'),
  origin: text('origin'),
  project: text('project'),
  // ... indexes
});

// Migrations via:
// bun db:push       - Push schema to DB
// bun db:generate   - Generate migration files
// bun db:migrate    - Apply migrations
```

### Storage Layers

**1. SQLite (Primary Index)**
- Single-file database (typically `~/.oracle-v2/oracle.db`)
- Metadata + full-text index
- FTS5 virtual table for keyword search
- Performance: <50ms searches on 10K+ documents

**2. Vector DB (Semantic Search)**
- Default: ChromaDB (local Python service)
- Production: LanceDB (Rust, in-process)
- Fallback: sqlite-vec (SQLite extension)
- Handles multi-language embeddings (bge-m3 supports Thai ↔ English)

**3. Markdown Files (Source of Truth)**
- `ψ/memory/resonance/` — immutable principles
- `ψ/memory/learnings/` — patterns from sessions (written by `arra_learn`)
- `ψ/memory/retrospectives/` — session reviews (written by `/rrr`)
- Indexer keeps markdown + DB in sync

### Data Consistency Patterns

**Smart Deletion:**
- Indexer detects stale files (source no longer exists)
- Only deletes if <50% of indexer docs would be removed
- Otherwise aborts with safety error
- Override with `ORACLE_FORCE_REINDEX=1`

**Backup Before Index:**
- Every indexing run creates `.backup` of sqlite DB
- Restores on detection of wrong repo root

**FTS5 Resilience:**
- Drizzle doesn't support FTS5 natively → raw SQL for `oracle_fts`
- Index skipped if ChromaDB unavailable
- Graceful degradation: returns FTS5 results with warning

---

## Memory & Pattern Handling

### What Gets Indexed

**From `ψ/memory/resonance/` (Principles):**
```
### Principle: Safety First in Force Push Operations
- Never use --force in shared branches
- Always verify branch status before push
[Concepts: git, safety, infrastructure]
```
→ One document per `###` principle + bullet points

**From `ψ/memory/learnings/` (Patterns):**
```markdown
## Pattern: Atomic Test Runs
Context: Flaky tests failing intermittently
Learning: Always run full test suite in CI, not subset
Concepts: testing, reliability
```
→ One document per `##` header section

**From `ψ/memory/retrospectives/` (Sessions):**
```markdown
# 2026-04-24 Session: Feature Implementation
## What Happened
- Implemented search API
- Fixed supersession logic

## Patterns Observed
- Early testing prevented 3 bugs
- ...
```
→ Entire retrospective as one document

### Memory Architecture: Granular Chunking

```typescript
// oracle-v2 philosophy (from claude-mem):
// Store documents in small, queryable chunks, not large files

interface OracleDocument {
  id: "learning_2024_01_15_safety_force_push",
  type: "learning",
  source_file: "ψ/memory/learnings/2024-01-15_safety.md",
  content: "Always verify branch status before force push",
  concepts: ["git", "safety", "infrastructure"],
  created_at: 1705334400,
  project: "github.com/brightverse-solution/anvil-oracle"
}
```

- Each chunk is independently queryable
- Concepts enable filtering (e.g., "show only patterns tagged with 'safety'")
- Vector embeddings computed per-chunk (not per-file)
- Allows search to find *exact principle* rather than large document

### Multi-Modal Search

**Three search modes via `/api/search?mode=X`:**

1. **hybrid** (default): FTS5 + vector, merged scores
2. **fts**: Keyword search only (fast, no vector dependency)
3. **vector**: Semantic similarity only (slow, requires embeddings)

**Use cases:**
- "force push" → FTS finds keyword matches
- "how do we decide on breaking changes?" → vector semantic match
- "both" → hybrid returns documents matching on *either* dimension

---

## Key Infrastructure Patterns

### 1. **Process Manager** (from claude-mem)

Forked from claude-mem's infrastructure:

```typescript
// Graceful shutdown on SIGTERM/SIGINT
registerSignalHandlers(async () => {
  console.log('🔮 Shutting down gracefully...');
  await performGracefulShutdown({
    resources: [{ close: () => db.close() }]
  });
  removePidFile();
});

// PID file for health checks
writePidFile({
  pid: process.pid,
  port: 47778,
  startedAt: new Date().toISOString(),
  name: 'oracle-http'
});

// Port conflict detection
isPortInUse(47778) → boolean
```

### 2. **Modular Route Composition** (Elysia pattern)

```typescript
// Each route cluster is isolated, testable
const authRoutes = new Elysia({ prefix: '/api' })
  .post('/auth/login', ...)
  .post('/auth/logout', ...);

const searchRoutes = new Elysia({ prefix: '/api' })
  .get('/search', ...)
  .get('/reflect', ...);

const app = new Elysia()
  .use(authRoutes)
  .use(searchRoutes)
  // Composes to single app
```

**Benefits:**
- Each route tests independently
- Can disable routes at startup
- Auto-generates Swagger docs per cluster

### 3. **Tool Disabling Configuration**

```typescript
// src/config/tool-groups.ts
const toolGroups = {
  search: true,      // enabled
  learn: false,      // disabled
  forum: true,
  traces: true
};

// Read-only mode disables writes
const WRITE_TOOLS = [
  'arra_learn',
  'arra_thread',
  'arra_trace',
  // ...
];

// CLI: oracle mcp --readonly
```

### 4. **Project Detection** (ghq-aware)

```typescript
// Auto-detect project from filesystem path
detectProject("/Users/p4lmnpk/ghq/github.com/user/repo")
  → "github.com/user/repo"

// Enables multi-tenant Oracle networks
// Each repo can have its own ψ/memory/ or shared vault
```

### 5. **Vault System** (Git-backed Knowledge)

```bash
# Initialize vault with GitHub repo
oracle vault init github.com/owner/repo

# Two-way sync with GitHub
oracle vault pull    # Download ψ/memory/ from GitHub
oracle vault sync    # Commit + push local changes

# Enables:
# - Shared philosophy across teams
# - Version history in git
# - Collaboration on Oracle patterns
```

---

## Design Lessons for ANVIL (DevOps Oracle)

### 1. **Hybrid Search is Foundational**

Oracle-v2 succeeds because:
- **FTS5 for infrastructure** (grep-like exact matches: "force push", "rate limit")
- **Vector for philosophy** (semantic: "how do we handle failures gracefully?")
- **Both together** prevents false negatives

**Lesson for ANVIL:** DevOps knowledge benefits equally:
- Exact: "What's the rate limit on AWS API X?"
- Semantic: "How do we handle cascading failures?"
- Implement hybrid search from day 1

### 2. **Supersession, Not Deletion**

Oracle-v2 enforces "nothing is deleted":
- Old procedures stay indexed
- Updates link to previous version
- History visible via `/api/supersede/chain/:id`

**Lesson for ANVIL:** DevOps runbooks must be traceable:
- When a procedure changes (e.g., new deploy process), keep old one
- Tag with "replaced by" and "date changed"
- Enable rollback investigation: "What was the old process?"

### 3. **Provenance Tracking from Day 1**

Every document carries:
- `origin` (which Oracle created it?)
- `createdBy` (indexer vs. human vs. tool?)
- `project` (which repo/team?)

**Lesson for ANVIL:** Multi-team deployments need context:
- Log which team/person authorized each decision
- Track which infrastructure it affects
- Enable audit trails: "Who changed the database migration limit?"

### 4. **Logging Everything is Cheaper Than Querying in the Dark**

Oracle-v2 logs:
- Every search query + result set
- Every pattern learned
- Every document accessed

**Lesson for ANVIL:** DevOps decisions are high-stakes:
- Log every deployment decision made
- Log every runbook executed
- Use logs to extract patterns in hindsight

### 5. **Process Manager & Graceful Shutdown Matter**

Oracle-v2 includes PID tracking, health checks, signal handlers:

```typescript
registerSignalHandlers(async () => {
  await performGracefulShutdown({ resources: [...] });
});
```

**Lesson for ANVIL:** Production Oracle can't just crash:
- Handle SIGTERM gracefully
- Close DB connections cleanly
- Track HTTP server lifecycle
- Enable monitoring of Oracle instance health

### 6. **Modular Routes Enable Feature Flags**

Each endpoint cluster (search, forum, traces, etc.) is independent:
- Can disable via tool-groups config
- Can add new clusters without touching core
- Enables graduated rollout of new features

**Lesson for ANVIL:** New DevOps Oracle features should be behind flags:
- Separate "incident response" from "deploy orchestration"
- Add "cost optimization" routes without breaking search
- Test new suggestions before exposing to production

### 7. **Dual Interfaces: CLI + HTTP + MCP**

Oracle-v2 provides:
- **MCP**: Claude integration (AI-to-AI coordination)
- **HTTP**: Web dashboards & third-party tools
- **CLI**: Human operators (oracle search, oracle learn)

**Lesson for ANVIL:** Must serve multiple personas:
- Engineers use CLI for quick decisions
- Dashboards show team-wide patterns
- Claude integration enables autonomous decision-making
- All three query same knowledge base

### 8. **Semantic Search Unlocks Latent Knowledge**

Example: Search for "I broke production" returns:
- Incident reports (via vector semantic match)
- Postmortems (via exact keyword match)
- Related infrastructure changes
- Previous similar incidents

**Lesson for ANVIL:** Vector search finds hidden playbooks:
- "What do we do when database connection pools exhaust?"
- "Show me incidents where we didn't have alerts"
- "What patterns appear in our worst deployments?"

---

## Implementation Patterns Reflecting Oracle Philosophy

### Pattern 1: Append-Only Event Logging

```typescript
// Never UPDATE documents, only INSERT new versions
const learnToolDef = {
  description: 'Add a new pattern or learning to the Oracle knowledge base'
};

// Creates new .md file with timestamp
// Previous version marked with supersededBy (but preserved)
// Database shows full audit trail
```

**Philosophy reflected:** "Nothing is Deleted" → Code enforces it

### Pattern 2: Metrics Over Metrics

```typescript
// oracle_documents table has NO success/failure field
// Only: what was created, when, by whom, with what concepts

// Patterns *emerge* from logs, not from intended outcomes
{
  search_log: queries that got results
  learn_log: patterns that were added
  document_access: which docs were referenced
}
// Analytics layer observes patterns in this data
```

**Philosophy reflected:** "Patterns Over Intentions" → Observe what actually happens

### Pattern 3: Tool Tools As Mirrors

```typescript
export const searchToolDef = {
  name: 'arra_search',
  description: 'Search Oracle knowledge base using hybrid search (FTS5 keywords + ChromaDB vectors). Returns what exists, not recommendations.'
};

// Returns raw results, not "here's what I recommend"
// Claude interprets → decides
// Oracle just mirrors back
```

**Philosophy reflected:** "External Brain, Not Command" → Tools return data, Claude makes decisions

### Pattern 4: Multi-Level Learning

```
Level 1: Indexing
  ψ/memory/ → oracle_documents (automated)

Level 2: Session Logging  
  MCP tool calls → search_log, learn_log (automated)

Level 3: Conscious Reflection
  /rrr → retrospective.md (manual)

Level 4: Circulation
  retrospective.md → re-indexed → next search includes it
```

**Philosophy reflected:** "Continuous Extraction" → Learning loops built into infrastructure

### Pattern 5: Context Is Queryable

```typescript
// Every search can filter by project
/api/search?query=X&project=github.com/owner/repo

// Every tool can read environment
detectProject(process.cwd())

// Oracle aware of its context, not floating in void
```

**Philosophy reflected:** Oracle operates in context, not as abstract oracle

---

## Architectural Summary

Oracle-v2 is a **knowledge system implementing philosophy as infrastructure**:

```
Philosophy                          Infrastructure
─────────────────────────────────────────────────────
Nothing is Deleted          →  Supersession table + immutable logs
Patterns Over Intentions    →  Comprehensive event logging
External Brain, Not Command →  Read-only tools returning data
Continuous Extraction       →  Multi-level learning pipelines
Provenance Matters          →  Project tracking in every table
```

**Key architectural decisions:**
1. **Bun runtime** - Single binary, no Node.js overhead
2. **SQLite + Vector DB** - Hybrid search for knowledge (exact + semantic)
3. **Drizzle ORM** - Type-safe schema as source of truth
4. **Elysia** - Modular route composition for HTTP API
5. **MCP + CLI + HTTP** - Three interfaces, one knowledge base
6. **Append-only storage** - Philosophy enforced at database layer
7. **Process manager** - Production-ready lifecycle management
8. **Project awareness** - Multi-tenant, multi-Oracle networking

This is what a philosophical system looks like when built as infrastructure.

---

## For ANVIL Implementation

**Oracle-v2 provides:**
1. ✅ Proven hybrid search architecture (FTS5 + vector)
2. ✅ Production-ready MCP server pattern
3. ✅ Database schema for knowledge management
4. ✅ Modular HTTP API design
5. ✅ Process lifecycle management
6. ✅ Multi-tenant project tracking
7. ✅ Logging infrastructure for decision audit trails

**ANVIL should extend:**
1. DevOps-specific schemas (infrastructure state, deployments, incidents)
2. Decision logging (what deployment happened, why, who approved)
3. Runbook indexing (infrastructure-as-patterns)
4. Incident correlation (link similar past incidents)
5. Cost tracking (decisions about infrastructure costs)
6. Team-specific filtering (which team owns which pattern?)

The infrastructure is proven. Philosophy is executable.

