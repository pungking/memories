## User Profile

No durable user profile has been established from local memory artifacts yet. The only verified facts from this workspace are that this is the Phase 2 memory repository under `/Users/givet-bsm/.codex/memories/` and that no raw rollout content has been consolidated yet. Treat future profile claims as unsupported until backed by `raw_memories.md` entries or rollout summaries.

## User preferences

- Do not invent preferences, workflows, or reusable knowledge when the memory workspace has no supporting rollout evidence.
- In this repository, prefer no-op or minimal updates over filler when `raw_memories.md` contains no meaningful signal.

## General Tips

- Read `phase2_workspace_diff.md` first on every consolidation run; it is the authoritative routing layer for added, modified, or deleted memory inputs.
- Determine `INIT` vs `INCREMENTAL UPDATE` from artifact presence and the workspace diff before reading deeply.
- If `raw_memories.md` says `No raw memories yet.`, keep changes minimal and avoid creating speculative task groups, skills, or rollout-derived guidance.
- Only cite rollout summaries that actually exist on disk.

## What's in Memory

### Older Memory Topics

#### /Users/givet-bsm/.codex/memories

- empty-state initialization: raw_memories.md, phase2_workspace_diff.md, No raw memories yet.
  - desc: Minimal initialization state for the memory repository with no rollout summaries and no validated task-group memory yet; search this first when a future run needs to confirm why `MEMORY.md` or `skills/` are intentionally sparse in `cwd=/Users/givet-bsm/.codex/memories`.
