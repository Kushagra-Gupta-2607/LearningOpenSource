# Graphify — Learning Tracker

Tick boxes as you go. Each section maps to a section in `LEARNING_GUIDE.md`.
Add notes underneath any box where something didn't click yet, or where you
want to come back. Date stamps are optional but help when you put this down
for a few days.

> Tip: when you finish a module, write **one sentence** in your own words
> about what it does. If you can't, you haven't read it yet.

---

## Phase 0 — Orientation (~30 min)

- [ ] Skimmed `README.md`
- [ ] Read `ARCHITECTURE.md` (one page)
- [ ] Read `LEARNING_GUIDE.md` sections 1, 2, 3
- [ ] I can answer in one sentence: "what is graphify?"
- [ ] I can name the seven pipeline stages without looking
- [ ] I understand the "library + skill" split

Notes:
-

---

## Phase 1 — The shape of the data (~30 min)

- [ ] Read `pyproject.toml` — confirmed entry point is `graphify.__main__:main`
- [ ] Read `graphify/__init__.py` (lazy-import shim)
- [ ] Read `graphify/validate.py` — I can describe a node dict and an edge dict
- [ ] Glanced at `tests/test_validate.py` to see the schema in action

Notes:
-

---

## Phase 2 — Discovery and caching (~45 min)

- [ ] Read `graphify/detect.py:classify_file` (line 81)
- [ ] Read `graphify/detect.py:detect` (line 337)
- [ ] Understood `.graphifyignore` matching (`_load_graphifyignore`, `_is_ignored`)
- [ ] Read `graphify/cache.py` end to end
- [ ] I can explain why Markdown frontmatter is stripped before hashing
- [ ] Read `tests/test_detect.py` and `tests/test_cache.py`

Notes:
-

---

## Phase 3 — Extraction (the biggest module) (~2 hours)

- [ ] Read `extract.py:extract` (line 3199) — the dispatcher
- [ ] Read `extract.py:collect_files` (line 3384)
- [ ] Picked one language and read its `extract_<lang>` function:
    - [ ] Python (`extract_python`, line 1392)
    - [ ] One other (note which): _________
- [ ] Understood the "raw_calls → cross-file resolution" second pass (line 3345)
- [ ] Read `tests/test_extract.py` and one of `tests/test_languages.py`
- [ ] I can describe what happens when an LLM emits `Session_ValidateToken`
      but the AST extractor produced `session_validatetoken`

Notes:
-

---

## Phase 4 — Graph construction (~30 min)

- [ ] Read `graphify/build.py:build_from_json` (line 42)
- [ ] Read `graphify/build.py:build` (line 109) and `build_merge` (line 181)
- [ ] Read `deduplicate_by_label` (line 135) — understood the chunk-suffix rule
- [ ] Read `tests/test_build.py`
- [ ] I understand why edges to stdlib imports are silently dropped

Notes:
-

---

## Phase 5 — Clustering (~20 min)

- [ ] Read `graphify/cluster.py` end to end
- [ ] I can explain the Leiden→Louvain fallback in one sentence
- [ ] I understand `_split_community` and the 25%-of-graph rule
- [ ] Read `tests/test_cluster.py`

Notes:
-

---

## Phase 6 — Analysis & report (~45 min)

- [ ] Read `graphify/analyze.py:god_nodes` (line 39)
- [ ] Read `graphify/analyze.py:surprising_connections` (line 61) and the
      multi-source vs single-source branch
- [ ] Read `graphify/analyze.py:suggest_questions` (line 337)
- [ ] Read `graphify/report.py:generate` (line 15) — top to bottom
- [ ] Read `tests/test_analyze.py` and `tests/test_report.py`
- [ ] I can explain the EXTRACTED / INFERRED / AMBIGUOUS percentages in
      `GRAPH_REPORT.md`

Notes:
-

---

## Phase 7 — Export (~45 min)

- [ ] Read `graphify/export.py:to_json` (line 282) including the shrink guard
- [ ] Skimmed `to_html` (line 362) — at least the `_html_script` template
- [ ] Skimmed `to_obsidian` (line 490) — at least the directory layout it writes
- [ ] Glanced at `to_canvas`, `to_cypher`, `push_to_neo4j`, `to_svg`, `to_graphml`
- [ ] Read `tests/test_export.py`

Notes:
-

---

## Phase 8 — Query / path / explain (~30 min)

- [ ] Read `graphify/serve.py:_score_nodes` (line 48), `_bfs` (line 60),
      `_dfs` (line 76), `_subgraph_to_text` (line 92)
- [ ] Skimmed `serve.py:serve` (line 150) — the MCP stdio server
- [ ] Read `tests/test_serve.py`
- [ ] I can explain what `graphify query "<question>"` actually does, with no LLM

Notes:
-

---

## Phase 9 — The CLI (~45 min)

- [ ] Read **only** `__main__.py:main` (line 967)
- [ ] For each subcommand below, I know which library functions it calls:
    - [ ] `install` / platform installs (`_PLATFORM_CONFIG`, line 62)
    - [ ] `clone`
    - [ ] `merge-graphs`
    - [ ] `add`
    - [ ] `update`
    - [ ] `watch`
    - [ ] `cluster-only`
    - [ ] `query`
    - [ ] `path`
    - [ ] `explain`
    - [ ] `save-result`
    - [ ] `check-update`
    - [ ] `benchmark`
    - [ ] `hook install/uninstall/status`

Notes:
-

---

## Phase 10 — The skill layer (~1 hour)

- [ ] Read `graphify/skill.md` from the top through Step 9
- [ ] I can describe how an AST extraction and a semantic extraction run in
      parallel and merge afterwards
- [ ] I understand why `subagent_type="general-purpose"` is mandatory for
      semantic extraction
- [ ] Diffed `skill.md` vs one platform variant (`skill-codex.md` or
      `skill-vscode.md`) and noted what changed and why

Notes:
-

---

## Phase 11 — Side modules (~1 hour)

- [ ] `security.py` — I can explain `_NoFileRedirectHandler`
- [ ] `ingest.py` — I can name the three URL types it handles
- [ ] `transcribe.py` — I know what `build_whisper_prompt` does and why
- [ ] `hooks.py` — I can explain why the script auto-detects the Python interpreter
- [ ] `watch.py:_rebuild_code` — I understand the "preserve semantic nodes"
      logic on AST-only rebuilds
- [ ] `wiki.py` — I know what `--wiki` writes and where
- [ ] `benchmark.py` — I can explain the corpus-vs-subgraph token comparison

Notes:
-

---

## Phase 12 — Tying it together (~30 min)

- [ ] Read `tests/test_pipeline.py`
- [ ] Ran the pipeline locally on a small folder and looked at
      `graphify-out/GRAPH_REPORT.md`, `graph.json`, `graph.html`
- [ ] Ran `graphify query "..."` on that graph
- [ ] Ran `graphify explain "..."` and `graphify path "A" "B"`
- [ ] Read the most recent `## Unreleased` and `## 0.5.0` entries in
      `CHANGELOG.md`

Notes:
-

---

## After you finish

When every box above is ticked, write a short summary here in your own
words. Three paragraphs is plenty. If you can answer all of the questions
below from memory, you understand the codebase well enough to extend it.

- What does `/graphify .` do, end to end?
- Where would you add support for a new language extractor?
  (hint: `ARCHITECTURE.md:57-63` lists the five places.)
- Where would you add a new export format (e.g. Mermaid)?
- How would you add a new CLI subcommand `graphify foo`?
- If a `--update` produced a smaller graph than what's on disk, what stops
  it from overwriting the bigger one?
- If two subagents extract the same concept under different IDs, what
  collapses them into one node?
- Where does the assistant get told to "read `GRAPH_REPORT.md` before
  searching files"?

Your summary:
-

---

## Open questions / things to revisit

Use this section as a parking lot for anything that didn't click. When
you come back to the repo later, this is the first thing to read.

-
