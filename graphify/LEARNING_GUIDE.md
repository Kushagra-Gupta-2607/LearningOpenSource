# Graphify — Learning Guide

A walkthrough of the graphify codebase that you can read top-to-bottom. It explains
what each command does, where the work actually happens in the source, and a way
of reading the repo so you can rebuild a mental model without getting lost.

Pair this file with `LEARNING_TRACKER.md` — tick checkboxes there as you go.

> Anchor for everything below: every reference of the form `file.py:NN` means
> "open `graphify/file.py` and jump to line `NN`."

---

## 1. What graphify is, in one paragraph

Graphify is a Python package (`graphifyy` on PyPI, imported as `graphify`) that
turns a folder of files — code, docs, papers, images, even videos — into a
**knowledge graph**. The graph has nodes (concepts, classes, functions, ideas)
and edges (calls, imports, citations, "semantically similar to"). On top of the
graph it runs **community detection** (Leiden / Louvain), picks out **god nodes**
(most-connected hubs) and **surprising connections** (cross-community bridges),
and emits four artefacts into `graphify-out/`: `graph.json`, `graph.html`,
`GRAPH_REPORT.md`, and a SHA-256 cache so re-runs are cheap.

The same package also ships a **skill** — a long Markdown file
(`graphify/skill.md`) that an AI coding assistant (Claude Code, Codex, Cursor,
etc.) reads as instructions. When you type `/graphify .`, the assistant does
not call one Python function — it follows the steps in `skill.md`, calling
small Python helpers along the way. Understanding this two-layer split is the
single most important key to the codebase.

```
   user types /graphify .          (in Claude Code / Codex / etc.)
            │
            ▼
   assistant reads skill.md        (the orchestration script, in Markdown)
            │
            ▼
   assistant runs many small        (detect, extract, build, cluster, …
   `python -c "..."` snippets        each is one library function)
            │
            ▼
   library writes graphify-out/    (graph.json, graph.html, GRAPH_REPORT.md)
```

So the "command" is really a **recipe**: a Markdown file telling the assistant
which library functions to glue together. The library has no internal "main()"
that runs the whole pipeline end-to-end.

---

## 2. The 30,000-foot map

### The pipeline (ARCHITECTURE.md, simplified)

```
detect → extract → build_graph → cluster → analyze → report → export
```

| Stage | Module | What it does | Output type |
|------|--------|--------------|-------------|
| detect | `detect.py` | walk the folder, classify each file (code / doc / paper / image / video) | dict of file lists |
| extract (AST) | `extract.py` | parse code with tree-sitter, emit `nodes` + `edges` for classes / functions / imports / calls | extraction dict |
| extract (semantic) | the **assistant** dispatches subagents | read docs / images, return concepts and relationships as JSON | extraction dict |
| build | `build.py` | merge AST + semantic dicts into a NetworkX `Graph` | `nx.Graph` |
| cluster | `cluster.py` | run Leiden / Louvain to find communities | `{cid: [node_ids]}` |
| analyze | `analyze.py` | god nodes, surprising connections, suggested questions | analysis dict |
| report | `report.py` | render `GRAPH_REPORT.md` from the analysis | string |
| export | `export.py` | write `graph.json`, `graph.html`, optionally Obsidian / SVG / GraphML / Cypher / Neo4j | files |

Side modules:

| Module | Purpose |
|--------|---------|
| `cache.py` | SHA-256 per-file extraction cache so unchanged files aren't re-processed |
| `security.py` | URL validation, SSRF guards, label sanitisation, path traversal guards |
| `validate.py` | schema check on extraction dicts before they reach `build_graph` |
| `ingest.py` | `graphify add <url>` — fetch web pages, tweets, arXiv PDFs into `./raw` |
| `transcribe.py` | run faster-whisper on video / audio files into transcripts |
| `hooks.py` | install git `post-commit` / `post-checkout` hooks for auto-rebuild |
| `watch.py` | `graphify watch` — debounced filesystem watcher → `_rebuild_code()` |
| `serve.py` | MCP stdio server for live agent queries; also helpers used by the CLI |
| `wiki.py` | `--wiki` flag — agent-crawlable Markdown wiki, one file per community |
| `benchmark.py` | report token reduction vs reading the whole corpus |
| `manifest.py` | constants for the file modification manifest |
| `__main__.py` | the CLI entry point — every subcommand lives here |

### The package layout in one screen

```
graphify/
  __init__.py          tiny lazy re-export shim
  __main__.py          the CLI — every subcommand dispatches from main()
  detect.py            file walk + classifier
  extract.py           tree-sitter dispatch + AST→nodes/edges (largest file)
  build.py             nodes/edges dicts → NetworkX graph
  cluster.py           Leiden / Louvain
  analyze.py           god nodes, surprises, suggested questions
  report.py            GRAPH_REPORT.md generator
  export.py            graph.json / .html / .svg / Obsidian / etc.
  cache.py             SHA-256 per-file extraction cache
  security.py          SSRF / path / label guards
  validate.py          extraction-dict schema check
  ingest.py            graphify add <url>
  transcribe.py        Whisper integration
  hooks.py             git hooks installer
  watch.py             filesystem watcher
  serve.py             MCP server + scoring/BFS/DFS helpers
  wiki.py              Markdown wiki generator
  benchmark.py         token-reduction benchmark
  manifest.py          one-line constant module
  skill*.md            skill files for each platform (Claude/Codex/etc.)
tests/                 one test file per module
worked/                example corpora (httpx, karpathy-repos, mixed-corpus)
docs/                  logos + 30 README translations
```

---

## 3. The two layers, in detail

### 3.1 The library layer — small, deterministic functions

These are pure Python. Inputs and outputs are dicts and `networkx.Graph` objects.
You can call them from a notebook without the AI assistant.

The whole library hangs off the **extraction dict** schema
(see `ARCHITECTURE.md:34-46` and `validate.py:10`):

```json
{
  "nodes": [
    {"id": "session_validatetoken",
     "label": "ValidateToken",
     "source_file": "src/auth/session.py",
     "source_location": "L42"}
  ],
  "edges": [
    {"source": "session_validatetoken",
     "target": "session_decoder",
     "relation": "calls",
     "confidence": "EXTRACTED",
     "confidence_score": 1.0}
  ],
  "hyperedges": []
}
```

Once you can read that shape, every module is just a function that takes one of
those dicts (or a `networkx.Graph` built from one) and returns another shape.

### 3.2 The skill layer — the assistant follows a recipe

`graphify/skill.md` is the actual program when you type `/graphify .`. It tells
the assistant to:

1. Detect Python interpreter and ensure `graphify` is installed (`skill.md:90-119`).
2. Call `detect()` and dump JSON to `.graphify_detect.json` (`skill.md:121-150`).
3. Optionally transcribe videos (`skill.md:152-196`).
4. **In parallel:** run AST `extract()` on code files **and** dispatch
   general-purpose subagents that read docs/images and return their own JSON
   chunks (`skill.md:197-396`).
5. Merge AST + semantic results, call `build_from_json()`, `cluster()`,
   `god_nodes()`, `surprising_connections()`, `report.generate()`,
   `export.to_json()`, `export.to_html()` (`skill.md:399-609`).
6. Optionally export Obsidian, Wiki, SVG, GraphML, Neo4j, MCP server
   (`skill.md:525+`).
7. Clean up temp files.

Twelve sibling files — `skill-codex.md`, `skill-opencode.md`, `skill-cursor.md`,
etc. — are platform-specific variants that handle different tool/agent APIs
(e.g. Codex parallel agents, Cursor rules, Aider's lack of a hook system).

When you understand that "the skill is the recipe and the library is the
ingredients", the CLI in `__main__.py` falls into place: it exists mostly to
**install** the skill and to provide a few standalone library entry points
(`query`, `path`, `explain`, `clone`, `merge-graphs`, `update`, `watch`,
`benchmark`, `add`, `cluster-only`, `check-update`, `save-result`, `hook`).

---

## 4. How each command actually works

The list below covers every subcommand the CLI accepts. For each one I name
the function it calls and what touches the disk. Read with the source open.

### 4.1 `graphify install [--platform P]`
Entry: `__main__.py:1045` → `install()` at `__main__.py:131`.
What happens: the platform-specific `skill-*.md` file is copied to a
location like `~/.claude/skills/graphify/SKILL.md`. A version stamp file
`.graphify_version` is written next to it. For the Claude platform a
`SKILL_REGISTRATION` block is appended to `~/.claude/CLAUDE.md` and a
PreToolUse hook is added to `~/.claude/settings.json` so that whenever the
assistant calls `Glob` or `Grep`, a shell snippet checks for
`graphify-out/graph.json` and, if present, injects "read GRAPH_REPORT.md
first" into the assistant's context (`__main__.py:39-51`).

The variants `graphify claude install`, `graphify codex install`,
`graphify cursor install`, etc. either delegate to `install(platform=...)`
or call platform-specific helpers (`_cursor_install`, `_kiro_install`,
`_antigravity_install`, `_install_opencode_plugin`, `_install_codex_hook`).

**Key idea:** "install" never builds a graph. It only wires the assistant
so that typing `/graphify` does the right thing.

### 4.2 `/graphify .` (the big one — typed inside Claude Code, etc.)
This is **not** a CLI command. It is parsed by the AI assistant, which
loads `skill.md` and runs the recipe. Trace:

1. The assistant runs `python -c "from graphify.detect import detect; ..."`
   → `detect.py:337` walks the tree, classifies each file via
   `classify_file()` (`detect.py:81`), filters with `.graphifyignore`
   (`_load_graphifyignore` at `detect.py:266`), drops noise dirs and
   sensitive files, and writes a JSON summary.
2. If videos were found, `transcribe.py:114` runs faster-whisper with a
   domain prompt assembled from god-node labels.
3. AST extraction: `python -c "from graphify.extract import extract; ..."`
   → `extract.py:3199`. Per file, the dispatch table at `extract.py:3235`
   picks the right `extract_<lang>` function (one per language). Each
   language extractor parses with tree-sitter, walks the syntax nodes, and
   emits `nodes` + `edges`. Cached results live in `graphify-out/cache/`
   (see `cache.py:73`). Cross-file Python and Java import resolution and
   global call-graph stitching happen at `extract.py:3324-3374`.
4. Semantic extraction: the assistant dispatches **multiple subagents in
   parallel** (one Agent tool call per chunk of 20-25 files). Each subagent
   gets the prompt at `skill.md:289-341` — a strict JSON schema with the
   same `nodes/edges` shape — and writes its result to
   `graphify-out/.graphify_chunk_NN.json`.
5. AST + semantic dicts are merged, deduplicated by node id, and
   passed to `build_from_json()` (`build.py:42`). That function adds nodes
   to a NetworkX graph, normalises edge endpoint IDs (`build.py:32`) so a
   semantic node `Session_ValidateToken` matches the AST node
   `session_validatetoken`, drops dangling edges to stdlib imports, and
   stores hyperedges on `G.graph["hyperedges"]`.
6. `cluster()` at `cluster.py:59` tries Leiden first (`graspologic`) and
   falls back to Louvain. Communities larger than 25% of the graph are
   re-clustered into smaller pieces (`_split_community` at `cluster.py:107`).
7. `god_nodes()` (`analyze.py:39`) sorts by degree and skips file-hub
   nodes. `surprising_connections()` (`analyze.py:61`) finds either
   cross-file or cross-community bridges depending on whether the corpus is
   single- or multi-source.
8. `report.generate()` (`report.py:15`) builds `GRAPH_REPORT.md`. It
   counts EXTRACTED / INFERRED / AMBIGUOUS percentages, lists god nodes,
   surprising connections, communities with cohesion scores, and a
   "Knowledge Gaps" section for isolated nodes and thin communities.
9. `export.to_json()` (`export.py:282`) serialises the graph (with a
   safety check that refuses to overwrite a larger graph — the "shrink
   guard" you saw in the recent CHANGELOG). `export.to_html()`
   (`export.py:362`) emits a self-contained HTML page with a Plotly /
   d3-style network visualisation; for graphs over 5000 nodes it
   aggregates communities into meta-nodes (see the loop in `skill.md:582+`).

So a "simple `/graphify .`" expands into roughly twenty separate Python
invocations. Each one is intentionally small — that is how the library
remains testable (one test file per module under `tests/`).

### 4.3 `graphify clone <github-url>`
Entry: `__main__.py:1466` → `_clone_repo()` at `__main__.py:914`.
Validates the URL, runs `git clone` into `~/.graphify/repos/<owner>/<repo>`,
or `git pull` if already cloned. Prints the local path so the assistant can
chain `/graphify <local-path>` after it.

### 4.4 `graphify merge-graphs g1.json g2.json [...] --out merged.json`
Entry: `__main__.py:1425`. Loads each `graph.json`, tags every node with a
`repo` attribute derived from the parent directory name, then calls
`networkx.compose_all()` and writes the union. No deduplication beyond
shared node IDs. Useful for cross-project dependency maps.

### 4.5 `graphify add <url> [--author N] [--contributor N] [--dir ./raw]`
Entry: `__main__.py:1331` → `ingest.py:184`. Detects URL type
(`_detect_url_type` at `ingest.py:27`) — tweet, arXiv, generic webpage —
and saves the content as Markdown with YAML frontmatter (so cache
invalidation only happens when the body changes — see `cache._body_content`
at `cache.py:10`). Does **not** rebuild the graph. The assistant prints
"Run /graphify --update".

### 4.6 `graphify update <path>` and `graphify watch <path>`
`update`: one-shot AST rebuild → `watch.py:_rebuild_code` at `watch.py:36`.
Re-extracts code files only (no LLM, free), then preserves any semantic
nodes/edges from the existing `graph.json` so docs aren't lost.
`watch`: same thing in a loop with a 3-second debounce
(`watch.py:165`).

### 4.7 `graphify cluster-only <path>`
Entry: `__main__.py:1371`. Loads existing `graph.json`, re-runs `cluster()`
+ `analyze()` + `report.generate()`, overwrites `GRAPH_REPORT.md` and
`graph.html`. Useful when you want to retune clustering without paying for
a full re-extraction.

### 4.8 `graphify query "<question>" [--dfs] [--budget N]`
Entry: `__main__.py:1160`. Steps:
1. Load `graph.json` into a NetworkX graph.
2. Score every node against the question's words (`serve._score_nodes` at
   `serve.py:48`) — substring match on label and source path.
3. Take the top 5 starting nodes.
4. Run BFS (`serve._bfs` at `serve.py:60`) or DFS (`--dfs`) to depth 2.
5. Render the resulting subgraph as text, capped at `--budget` tokens
   (`serve._subgraph_to_text` at `serve.py:92`).

This is the deterministic GraphRAG retrieval — no LLM call at all.

### 4.9 `graphify path "A" "B"`
Entry: `__main__.py:1237`. Same scoring as `query`, then
`networkx.shortest_path()`. Prints `A --calls [EXTRACTED]--> B --uses
[INFERRED]--> C` so you see relation type and confidence on every hop.

### 4.10 `graphify explain "X"`
Entry: `__main__.py:1287`. Looks up the node, prints id / source /
community / degree, and the top 20 neighbours sorted by degree with the
relation and confidence on each edge.

### 4.11 `graphify save-result --question Q --answer A [--nodes …]`
Entry: `__main__.py:1218` → `ingest.save_query_result` at `ingest.py:238`.
Writes a Markdown file under `graphify-out/memory/` with YAML frontmatter
and a list of cited nodes. Because `detect.py:351-355` always includes
`graphify-out/memory/` in the scan, the next `/graphify --update` re-
extracts those answers as new doc nodes — the **graph feedback loop**.

### 4.12 `graphify check-update <path>`
Entry: `__main__.py:1418` → `watch.check_update`. Cron-safe poll: prints
whether the graph is stale relative to the current files (compares mtime
manifest from `detect.save_manifest`).

### 4.13 `graphify benchmark [graph.json]`
Entry: `__main__.py:1485` → `benchmark.run_benchmark`. Compares "tokens to
read the whole corpus" vs "tokens needed to read the relevant subgraph"
and prints a multiplier (the ~71x figure on the README homepage).

### 4.14 `graphify hook [install|uninstall|status]`
Entry: `__main__.py:1148` → `hooks.py:195`. Writes a shell script into
`.git/hooks/post-commit` (and `post-checkout`) that re-runs
`watch._rebuild_code` after each commit. The shell script auto-detects
which Python has `graphify` importable (`hooks.py:12-43`), works around
PATH issues across pipx / uv / venv installs.

### 4.15 The platform-install commands
`graphify claude install`, `graphify codex install`,
`graphify gemini install`, `graphify vscode install`, etc. — each writes
a small block to a per-platform config file (`CLAUDE.md`, `AGENTS.md`,
`.cursor/rules/graphify.mdc`, `.github/copilot-instructions.md`,
`.kiro/steering/graphify.md`, …) and, where the platform supports it, a
hook that fires before file-search tool calls and injects the "read
GRAPH_REPORT.md first" reminder. Mapped at `__main__.py:62-128` in the
`_PLATFORM_CONFIG` dict.

The point: a one-line install is doing two things —
1. Teach the assistant **when** to read the graph (the always-on rule),
2. Teach the assistant **how** to invoke `/graphify` (the skill registration).

---

## 5. The data flow, step by step

If you want one mental picture, hold this:

```
folder of files
    │ detect()
    ▼
{files: {code:[...], doc:[...], paper:[...], image:[...], video:[...]},
 total_files, total_words, warning, skipped_sensitive}
    │ extract()           ┌──── subagents (LLM) for non-code ────┐
    ▼                     │                                       ▼
{nodes:[...],            └─── merge by id, AST+semantic ─────► {nodes, edges, hyperedges}
 edges:[...],
 hyperedges:[...]}
    │ build_from_json()  (validate.py runs here)
    ▼
networkx.Graph (or DiGraph if --directed)
    │ cluster()
    ▼
{community_id: [node_ids]}
    │ analyze.god_nodes / surprising_connections / suggest_questions
    ▼
analysis dict
    │ report.generate()         export.to_json / to_html / to_obsidian / …
    ▼                          ▼
GRAPH_REPORT.md               graphify-out/*.json | *.html | obsidian/*.md
```

Two design choices fall out once you see this:
- **Every stage is replaceable.** You can swap Leiden for Louvain (already
  the fallback), or write a new language extractor without touching `build`.
- **Persistence is just `graph.json`.** Everything downstream — the MCP
  server, `query`, `path`, `explain`, `cluster-only`, `merge-graphs`, the
  benchmarks — only ever needs that one file. That is why the README says
  "ask questions weeks later without re-reading."

---

## 6. The non-obvious cleverness

These are the ideas that make graphify more than a wrapper around
tree-sitter, and that explain a lot of "why is this code shaped that way?"
moments.

1. **Confidence is a first-class column.** Every edge carries
   `EXTRACTED | INFERRED | AMBIGUOUS` plus a `confidence_score`. The report
   surfaces ambiguous edges in their own section so you can see what was
   guessed (`report.py:128-137`). The skill prompt at `skill.md:330-336`
   forces subagents to score their own outputs.
2. **Two-pass dedup.** Subagents running in parallel can produce the same
   concept under slightly different IDs (`achille_varzi` and
   `achille_varzi_c4`). `build.deduplicate_by_label` at `build.py:135`
   collapses them by normalised label, preferring IDs without chunk
   suffixes (`_c\d+`).
3. **Shrink guard.** `export.to_json` (`export.py:282`) refuses to
   overwrite a larger existing graph. This is what protects you from
   `--update` with a partial chunk list silently destroying half the graph.
4. **SHA-256 cache that ignores Markdown frontmatter.** `cache.file_hash`
   strips YAML frontmatter from `.md` files before hashing
   (`cache.py:10-17`), so you can edit `reviewed: true` without busting
   every cache entry.
5. **Cross-file call resolution as a second pass.** Each language extractor
   stashes unresolved calls in `raw_calls`. After all files are extracted,
   `extract.py:3345-3374` walks the global label table and adds INFERRED
   `calls` edges with `confidence_score=0.8`.
6. **The graph is the similarity index.** No embeddings, no vector DB.
   Subagents emit `semantically_similar_to` edges directly, and Leiden
   discovers communities through edge density. This is why `query` works
   with plain BFS.
7. **The "memory loop."** `graphify save-result` writes to
   `graphify-out/memory/`, which `detect.py` always includes in its scan.
   So Q&A turns into more nodes, and the graph slowly learns from its own
   answers.
8. **SSRF defence even for redirects.** `security._NoFileRedirectHandler`
   at `security.py:67` re-validates **every** redirect target so that an
   `http://` URL can't bounce to `file://` or to AWS metadata.

---

## 7. Recommended reading order

If you read the modules in this order, each new file makes sense in terms
of what came before it.

1. `ARCHITECTURE.md` — the one-page map. (You've already seen it summarised
   in section 2 above.)
2. `pyproject.toml` — confirm dependencies. Note the `[project.scripts]`
   line: `graphify = "graphify.__main__:main"`.
3. `graphify/__init__.py` (28 lines) — see the lazy-import map; this is
   the public surface of the library.
4. `graphify/validate.py` (72 lines) — the schema. Once you can read the
   schema, the rest of the library is just functions that produce or
   consume that shape.
5. `graphify/detect.py` — start at `classify_file` (line 81), then read
   `detect()` (line 337). Skip `convert_office_file` and the manifest
   helpers on a first pass.
6. `graphify/cache.py` — short and self-contained. Anchors how
   re-runs stay cheap.
7. `graphify/extract.py` — **don't** read top-to-bottom. Start at
   `extract()` (line 3199), follow the dispatch table, then read **only one**
   `extract_<lang>` function (Python is most readable: line 1392 →
   the helpers it calls in the top half of the file). Come back later for
   other languages.
8. `graphify/build.py` — read all 234 lines; it is the schema-to-graph
   bridge.
9. `graphify/cluster.py` — short. Note the Leiden→Louvain fallback and the
   `_split_community` re-cluster.
10. `graphify/analyze.py` — three independent functions: `god_nodes`,
    `surprising_connections`, `suggest_questions`. Read each separately.
11. `graphify/report.py` — pure templating, easy after analyze.
12. `graphify/export.py` — long but most of it is the HTML / Obsidian /
    Cypher serialisation helpers. Read `to_json` first (line 282), then
    skim `to_html`, then skim Obsidian.
13. `graphify/serve.py` — `_score_nodes`, `_bfs`, `_subgraph_to_text`.
    These are reused by the `query` / `path` / `explain` CLI commands too.
14. `graphify/__main__.py` — read **only** `main()` (line 967). It is one
    big `if/elif` over `cmd`. Each branch shows you which library
    functions the command stitches together; reading this last is much
    easier than reading it first.
15. `graphify/skill.md` — read top to bottom, then read the smaller
    siblings (`skill-codex.md`, `skill-vscode.md`) to see what changes
    per platform.
16. `graphify/security.py`, `ingest.py`, `transcribe.py`, `hooks.py`,
    `watch.py`, `wiki.py`, `benchmark.py` — read these last; each is
    a self-contained bolt-on.
17. `tests/` — reading a test file is the fastest way to confirm your
    mental model of the corresponding module. Start with
    `tests/test_pipeline.py` (the integration test).

Estimated time, with notes: **8-12 focused hours** to fully internalise.
For a "good enough to navigate" pass, ~3 hours covering steps 1-9, 13, 14
is enough.

---

## 8. A reading method that works for most repos (and how it applies here)

A general method, with concrete examples from this repo so you see how it
maps:

1. **Read the README first, then the architecture doc.**
   In graphify's case the README pitches the user-facing story and
   `ARCHITECTURE.md` gives the module-by-module table. Most repos have
   either a README or a docs site that already wrote down the mental
   model — re-deriving it from code is slower than reading what someone
   already wrote.

2. **Find the entry point from `pyproject.toml` / `package.json` /
   `Cargo.toml`.**
   Here it's `graphify = "graphify.__main__:main"`. That single line
   means "if you want to know what the CLI does, read `__main__.py:main`."
   For a Node project look at `"bin"` or `"scripts"`. For a Rust project
   look at `[[bin]]`. For a service look at `Dockerfile.entrypoint` or
   `Procfile`.

3. **Trace one command end-to-end before you read modules in isolation.**
   Pick the most representative command — for graphify that is `/graphify .`.
   Note every function name it calls; look up each function only when you
   reach it in the trace. This forces a depth-first reading order matched
   to actual data flow rather than alphabetical filename order.

4. **Find the data shape that everything carries.**
   Most non-trivial repos have one or two core data shapes that flow
   through every module. Here it's the extraction dict (nodes/edges) and
   the NetworkX graph. In a web framework it might be the Request object;
   in a compiler the AST node type. Find it, write down its schema in a
   notebook, and the rest of the code becomes "function from this shape to
   that shape."

5. **Skim the test file for each module before reading the module.**
   Tests show you the **happy path inputs and outputs** in 30 lines, which
   is much faster than reading the production code with no fixtures in
   your head. `tests/test_build.py` is two minutes to read and tells you
   exactly what `build_from_json` expects.

6. **Distinguish the "library" from the "orchestration".**
   In graphify the orchestration is `skill.md` (a Markdown file an LLM
   reads). In a Django project the orchestration is `urls.py` + middleware.
   In a data pipeline it's the DAG. The library does the work; the
   orchestration decides the order. Reading the library top-down without
   ever opening the orchestration leaves you with disconnected functions.

7. **Find the boundaries between deterministic and non-deterministic code.**
   Graphify draws a sharp line: AST extraction (`extract.py`) is
   deterministic and free; semantic extraction (subagents) is the only
   place LLM calls happen. That line is also the testability line — every
   library module is fully unit-testable because none of them call an LLM.
   Repos that mix the two layers tend to be hard to test; repos that
   separate them well give you a roadmap for free.

8. **Read the CHANGELOG to find recent design decisions.**
   The last few `## Unreleased` / `## 0.5.0` entries tell you what changed
   and why — usually with PR numbers you can chase. For graphify, the
   recent shrink guard (`#479`), `build_merge`, and chunk-suffix dedup are
   all there.

9. **Use grep as a discovery tool, not a search tool.**
   `grep -nE "^def |^class "` to map out a file's surface area. `grep -n
   "raise "` to see error contracts. `grep -rn "TODO\|FIXME\|XXX"` for
   known weak spots. For graphify-specific: `grep -nE "EXTRACTED|INFERRED|
   AMBIGUOUS"` shows you every place confidence labels matter.

10. **End with the integration test.**
    `tests/test_pipeline.py` is the fastest way to confirm that everything
    you read fits together as you think it does. If you can predict what
    the test does before reading it, your model is right.

### What is unusual about this repo specifically

- **Two layers (library + skill).** Most Python projects have one layer.
  Read `skill.md` *as code*, not as documentation, or you will keep
  expecting a `pipeline.py` that doesn't exist.
- **The CLI is mostly an installer for the skill.** The interesting
  pipeline doesn't run from the CLI; it runs from the assistant
  following `skill.md`.
- **The 12 platform-specific `skill-*.md` files** look duplicated but each
  works around a real difference in how that platform exposes parallel
  agents and tool-use hooks. Diff two of them when you're ready —
  `diff graphify/skill.md graphify/skill-codex.md` is illuminating.
- **`extract.py` is 3,440 lines** because it carries a LanguageConfig +
  one extractor function per language. Read one language extractor and
  the rest are variations on the same pattern.
- **`tests/` is one-file-per-module.** Use it as a directory listing of
  what's worth understanding.

---

## 9. Quick reference: where to look first

| You want to understand… | Open this first |
|---|---|
| What `/graphify .` actually does | `graphify/skill.md` |
| What `graphify <subcommand>` does | `graphify/__main__.py:main` (line 967) |
| The shape of nodes / edges | `graphify/validate.py` |
| How files are classified | `graphify/detect.py:classify_file` (line 81) |
| How code becomes nodes/edges | `graphify/extract.py:extract` (line 3199) |
| How the graph object is built | `graphify/build.py:build_from_json` (line 42) |
| How communities are found | `graphify/cluster.py:cluster` (line 59) |
| Where god nodes come from | `graphify/analyze.py:god_nodes` (line 39) |
| Why edges have confidence labels | `ARCHITECTURE.md:49-55` and `report.py:29-37` |
| How the cache decides "unchanged" | `graphify/cache.py:file_hash` (line 20) |
| How URLs are validated | `graphify/security.py:validate_url` (line 26) |
| How `query` finds answers | `graphify/serve.py:_bfs / _score_nodes` (line 48) |
| How install wires up the assistant | `graphify/__main__.py:install` (line 131) and `_PLATFORM_CONFIG` (line 62) |

---

That's the whole map. Now go check things off in `LEARNING_TRACKER.md` as
you read.
