---
name: decompose-into-playbooks
description: Use when a Sance agent's main prompt is a monolith (tens of thousands of characters, scripts and examples for every situation) and the user wants it split into a short core prompt plus playbooks, or wants new playbooks created for an agent. The pilot-proven decomposition workflow around the create_prompt / create_prompt_version tools; every write needs the user's explicit approval.
---

# Decompose a monolith into a core prompt + playbooks

Read first, every time: `guide/structure-core-and-playbooks` (the split from start to
finish), `playbooks` (authoring method, writing a playbook, creation order, what to measure)
and `prompts` (writing method, anatomy of a main prompt, capability alignment, the cache
breakpoint). `knowledge_get(id)`; `id#section` below is `knowledge_get(id, section=…)`. The
guide calls the HTTP API; a staff session makes the same moves through the MCP tools below,
and what no tool can do (a playbook's description added later, enabling a version) the
person does in the dashboard.

## Phase 1 — read

1. `locate_entity` / `product_overview` to fix the agent; `inspect_agent(prompts)` to
   find the main prompt that really runs; `export_prompt` + `curl -sf -o .sance/<suggested_path>`
   to get the monolith as a FILE (one-shot link; `.sance/` in `.gitignore`). Work on
   it section by section using the returned outline — never pull 100k characters
   into the conversation at once.
2. `inspect_agent(agent_config)`, `inspect_agent(dialogue_tree)`,
   `inspect_agent(knowledge_base)`: what the agent can actually do, the stage names
   the core must use, what knowledge already lives in RAG (never becomes a playbook).

## Phase 2 — sort every rule

Walk the monolith top to bottom and give each rule one home, as `playbooks#authoring-method`
lays out. Present the sort as a table (rule → destination) to the user before writing
anything.

## Phase 3 — write

Every piece as a file first: `.sance/<agent>/core.md`, `.sance/<agent>/playbooks/<name>.md`,
plus a small catalog (name, description, conditions per file). The user reviews files, not
chat walls.

- Playbooks: `playbooks#writing-a-playbook` (body, size, the description as a trigger, no
  variables, language). Conditions only for facts the platform knows before the model runs:
  check the variable list in `inspect_agent(prepared_messages)`.
- The core last: `prompts#anatomy-of-a-main-prompt`, `prompts#writing-method`. It names the
  playbooks it expects per stage but never pastes their content or the catalog.
- Language: keep the monolith's own; offer the switch (`prompts#the-language-of-the-instructions`).

## Phase 4 — save, in this order, one approval per item

Each save is: `prepare_prompt_upload` → `curl -sf -T <file> "<url>"` (returns the sha256) →
the write tool with `upload_id` + `content_sha256`. Get a yes on each file before its call.

1. Stage playbooks first, in funnel order, then situational ones
   (`playbooks#creation-order` says why) — `prepare_prompt_upload(product_id, agent_id=…)`,
   upload, then `create_prompt` with `type="playbook"`, `name`, `description`,
   `crm_fields_conditions`, `upload_id`, `content_sha256`. A playbook with a description is
   offered to new dialogues at once; the guide's staged alternative (no description until the
   switch) leaves the description to the person in the dashboard.
2. The core LAST, and as a **new version of the existing main prompt** —
   `prepare_prompt_upload(product_id, prompt_id=<live main prompt>)`, upload, then
   `create_prompt_version(…, upload_id, content_sha256, enable=false)` — never as a new
   prompt row: a new `type="prompt"` row would go live the instant it exists. The user
   enables the version in the dashboard when ready — or asks you to pass `enable=true`
   explicitly.
3. Relay every content-check finding verbatim; `vars_in_playbook` means a variable leaked
   into a playbook — fix, don't acknowledge.

## Phase 5 — hand-off

Report: the sort table, the created playbooks (id, name, trigger line), the core version
number and that it is disabled, and what to watch after enabling (`playbooks#what-to-measure`).
Recommend rehearsing first (`test-with-synthetic-customers`) and an A/B bucket pinned to the
old version vs the new one (`guide/improve-confirm-ab`) rather than a hard switch.

## Never

- Never create the core as a new prompt row (`create_prompt` with `type="prompt"`).
- Never create anything without showing its full text and getting an explicit yes.
- Never turn knowledge-base material into playbooks, or restate a core gate inside a
  playbook.
- Never paste the playbook catalog or lead data into the core — the platform injects
  both.
