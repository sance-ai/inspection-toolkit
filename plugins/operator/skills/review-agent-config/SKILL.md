---
name: review-agent-config
description: Use when reviewing a Sance agent's configuration for coherence — prompts vs dialogue tree vs pings vs prepared messages vs settings — or checking it against a client's requirements document. The full config-review methodology for the sance-ai MCP tools.
---

# Review an agent's configuration

Read first: `map` (the entities of an agent setup and the document of each), `prompts`
(capability alignment, how the prompt of a reply is chosen) and `state-tree` (how one routing
decision is made, failures without an error). Each `inspect_agent` result names its area's
document in `docs_ref`: read its `Check it` section once (`knowledge_get(docs_ref,
section="check-it")`) before the area's `state`/`facts`. `id#section` below is
`knowledge_get(id, section=…)`.

Goal: find places where the agent's parts contradict each other or promise things the
configuration cannot deliver. The tools hand you facts; the incoherences are yours to
spot. Work through the phases in order — later phases need the earlier context.

## Phase 1 — orient

1. `knowledge_map` (once per session).
2. Only the agent id known? → `locate_entity(agent_id=...)` resolves the product in
   one call (never iterate products). Then `product_overview(product_id)` → confirm
   which agent is meant, note its channels and campaigns.

## Phase 2 — collect the five core areas

Run `inspect_agent` for: `agent_config`, `prompts`, `dialogue_tree`,
`schedule_and_pings`, `prepared_messages`. Add `crm_integrations` when the review touches
stages/CRM, `knowledge_base` when it touches RAG.

## Phase 3 — read the prompts that matter

From the prompts area result, identify: the main prompt for the default language, and
every prompt referenced by tree conditions, ping steps and campaigns (`referenced_by`
maps). Fetch bodies with `prompt_text` — only the ones you need.

## Phase 4 — the coherence checklist

Structural (the facts usually flag these directly; what each fact means is in the area's
`Check it`):

- Dangling references: tree `llm_db` conditions pointing at missing prompts, message
  sources pointing at missing prepared messages/files, prompts with no enabled version.
- Shadowed prompts: is the one the client edits the one that actually runs
  (`prompts#how-the-prompt-of-a-reply-is-chosen`)?
- Tree nodes that are never reached or never left (`state-tree#failures-without-an-error-routing`).
- Template variables in prepared messages/prompts that don't exist among the lead CRM
  fields (`prepared-messages#check-it`).
- Ping steps that can never fire for this agent's traffic shape (`schedules-and-follow-ups#check-it`).

Semantic (read the texts, think):

- Prompt vs knowledge base: export the documents that cover what the prompt talks
  about (`export_knowledge_document`, `format="text"` — the text the bot's knowledge is
  built from) and check for contradictions (prices, program names, deadlines,
  conditions stated differently in the two), and for knowledge pasted into the prompt
  that belongs in the knowledge base (`prompts#what-does-not-belong-in-the-main-prompt`).
  Report findings first; a fix the user asks for goes through `edit-tree-and-knowledge`.
- The prompt instructs behaviour the config disables or the platform cannot do: check every
  instruction against `prompts#capability-alignment` and the `agent_config` facts.
- Tree conditions that overlap semantically — two nodes whose conditions both match the
  same user intent (`state-tree#how-one-decision-is-made`).
- Double-messaging: a ping and a tree action (or stage-triggered message) covering
  the same trigger window.
- Stage names in prompt text diverging from the product's stages and the CRM stage map
  (`crm#pipelines-and-stage-maps`).
- Language mismatches: prompt language vs agent default vs the client's audience.

## Phase 5 — against the client's requirements

If the user supplies a requirements document, map each requirement to the config
element that implements it and mark: implemented / partially / contradicted / absent.
Quote the config evidence (ids, field values) for every verdict. For an absent or partial
one, say which mechanisms could implement it (`map#from-an-aim-to-a-mechanism`, then
`what-it-makes-possible` in each candidate's document) before calling it impossible.

## Report format

Lead with a one-paragraph verdict. Then findings grouped by severity — "breaks now" /
"will break under condition X" / "cosmetic" — each with the evidence (tool + field)
and the concrete fix in dashboard terms. Skip the checklist items that passed;
mention only what the reader should act on.
