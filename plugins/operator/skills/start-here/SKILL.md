---
name: start-here
description: Use for any Sance AI platform task through the sance-ai MCP server — how an agent is set up or how a mechanism works (the platform's knowledge base), why an agent or dialogue behaved as it did, prompts and playbooks, synthetic-customer tests, client feedback, research across dialogues. Login, the knowledge tools, which skill to use, rules for the tools that write. Start here.
---

# Sance operator — start here

This plugin is how a Sance staff member's Claude works on a company's agents through the
`sance-ai` MCP server: read how an agent is set up, find why it behaved as it did, prepare
changes. The server reads everything; it writes only prompt and playbook versions, one
node of a dialogue tree, a knowledge file, synthetic-customer tests and replies on client
feedback. Every other change is the person's, in the dashboard.

**All judgment is yours.** Tools return facts and documents, never verdicts; numbers come
from tool results, never from memory.

## The knowledge base

The platform's own knowledge base, served by the same build that runs, is the source for how
anything works. The skills do not repeat it; where one disagrees with it, it wins. Start with
`knowledge_map` (the map and the catalog of units), find with `knowledge_search` (English or
Russian words; API operations and schemas too), read with `knowledge_get(id)` or one section,
`knowledge_get(id, section=<slug from the outline>)`, which the skills write as `id#section`.
A unit over 30,000 characters comes back as its outline: ask for sections. Developer content
needs `audience="all"`.

- **The map** (`map`): entities, from an aim to the mechanisms that can serve it, build
  order, changing a live agent, and the symptom router (what to read and inspect for what is
  observed).
- **The possibilities page** (`possibilities`): every capability of every subsystem in two
  or three lines (what it achieves, the mechanism and its setting, its limit), one block per
  subsystem document. It always comes back whole: one read shows what the platform can do.
- **Subsystem documents** (`outreach`, `crm`, `state-tree`, `prompts`, …): what a mechanism
  makes possible, how it works, its settings, what a change does, and `Check it` (what
  inspection facts mean, failures without an error). `inspect_agent` names its area's document in `docs_ref`: read it
  once, not with every call.
- **Guides** (`guide/<slug>`): worked examples of whole jobs, not procedures to copy.
- **API and schema pages** (`api:<METHOD> <path>`, `schema:<Name>`): reference for what exists.

Guides and API pages are written as HTTP operations, which a staff session cannot call. Use
them to understand, and to tell the person exactly what to change in the dashboard (which
object, which field, from what to what) — never as if you could make the change. The two
exceptions are a tree node and a knowledge file: `edit-tree-and-knowledge`.

The mechanisms combine in more ways than any guide shows. Before proposing a design, or
telling someone the platform cannot do a thing, read `possibilities` and choose from it:
do not invent a mechanism and then check whether it exists. A thing that is not on the page
is most likely not on the platform; confirm with `knowledge_search` before saying so. Then
read the document of each mechanism you chose, and the map's `from-an-aim-to-a-mechanism`
section for combinations.

## Login

The first tool call opens a browser: a consent page, then Yandex login with the work
(`@ru.sance.ai`) account. Tokens refresh silently for about 30 days.

1. Auth/401 errors after weeks of working → the refresh token expired: `/mcp`, `sance-ai`,
   re-authenticate.
2. Browser flow completes but tools refuse → the account must be a `@ru.sance.ai` Yandex email
   AND an active admin user on the platform (one dashboard login with it creates the user).
3. The flow errors before or at Yandex → server-side: escalate to engineering, don't retry in
   a loop.
4. Never `claude mcp remove sance-ai` to fix auth: the registration comes from this plugin.

## Which skill

Resolve ids first: agent, dialogue or lead id → `locate_entity` (one call; NEVER iterate
products); product id → `product_overview`; only a name → ask for the id or a dashboard URL.

| Situation | Skill |
|---|---|
| Is the agent configured coherently, does it match the client's requirements | `review-agent-config` |
| Why did the bot say/do that in THIS dialogue (no escalation, no ping, wrong stage) | `debug-dialogue` |
| Nothing works: channels, CRM sync, lead import, outreach | `check-agent-setup` |
| Change a tree node (routing, instructions, actions), add or replace a knowledge file | `edit-tree-and-knowledge` |
| Rewrite or fix one prompt | `rewrite-prompt` |
| Split a monolith prompt into a core and playbooks | `decompose-into-playbooks` |
| Test with simulated customers, compare a draft with live | `test-with-synthetic-customers` |
| The client's remarks, the feedback queue | `work-client-feedback` |
| What customers say, object to, why they refuse, across many dialogues | `speech-insights` |

Dialogues for a question about many: `find_dialogues` (ids with non-personal facts; filter ids
from `dialogue_filter_options`). "How does X work / can the platform do Y": the knowledge base.

## Tool etiquette

- **Completeness.** A "which / where / all" question is about EVERY item. `search_agent_text`
  scans every live prompt, playbook catalog line, prepared message, tree node text and
  knowledge-base unit in one call: quote its `summary`. `export_prompts` gets every live prompt with a manifest
  (version, sha256): a `.sance/` copy not in it is not the live text. Say what you did not
  check at the START of the answer. Save context with files, `grep` and `jq`, never by
  covering less.
- **Big payloads travel as files.** The `export_*` tools return one-shot links (about 10
  minutes): `curl -sf -o .sance/<path> "<url>"`, `.sance/` in `.gitignore`, read selectively;
  on failure ask again. Inline variants (`debug_dialogue` with few `sections`, `prompt_text`,
  `llm_message_instructions`) are for small payloads. The person may allow
  `Bash(curl -sf *mcp-inspection.ru.sance.ai*)`: suggest it, never edit their settings.
- `inspect_agent`: one area at a time, only those the question needs, all when it is about all.
- The company's own knowledge base (what its agent answers from) is read with
  `export_knowledge_document`: the file as uploaded (`format="original"`), the extracted text
  (`"text"`) or its retrievable units (`"units"`). A file is added or replaced through
  `edit-tree-and-knowledge`; deleting one is a dashboard change.
- Masked companies (`pii` block): names and contacts are consistent stand-ins, never the real
  customer.

## Tools that write

Each needs the person's explicit go-ahead on the exact text, batch, run or change; the tool's
own permission prompt is not that go-ahead.

- **Prompts** (`rewrite-prompt`, `decompose-into-playbooks`): `create_prompt_version` (leave
  `enable` false unless told to make it live) and `create_prompt` (meant for playbooks; for
  another type it would shadow the live prompt: never pass `replace_live=true` on your own).
  Read `prompts` (and `playbooks`) first; the person reviews the COMPLETE text. A file goes
  back by `prepare_prompt_upload` → `curl -sf -T <file> "<url>"` → the write with `upload_id` +
  `content_sha256`, pinning the reviewed bytes (a repeat writes nothing). Relay content-check
  findings verbatim; acknowledge one only after the person agrees.
- **Tree nodes and knowledge files** (`edit-tree-and-knowledge`): `save_dialogue_node` and
  `save_knowledge_document` change the live agent AT ONCE and keep no earlier version. A new
  prompt version waits disabled; these do not. Keep what you read before the change.
- **Synthetic customers** (`test-with-synthetic-customers`): `create_sim_personas`,
  `update_sim_persona`, `draft_sim_persona`, `run_sim_personas` spend the company's tokens.
- **Client feedback** (`work-client-feedback`): `reply_feedback_comment`,
  `move_feedback_card`, `set_feedback_comment_state` — the CLIENT sees them, under the signed-in person's name.
