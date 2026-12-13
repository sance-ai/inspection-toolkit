---
name: test-with-synthetic-customers
description: Use when asked to test a Sance agent with synthetic (simulated) customers. Covers writing a set of test personas, turning real dialogues into personas, regression-testing a prompt, playbook or model change, comparing a draft version with the live one, and reading or reporting simulation runs. Personas, checks, runs and results go through the sim MCP tools, and every write or run needs the user's go-ahead.
---

# Test an agent with synthetic customers

Read first: `simulations` (what a persona, run, variant and result are, every field, what runs
for real, cost, statuses, end reasons, the run summary, failures without an error) and
`guide/improve-rehearse-synthetic` (a rehearsal from start to finish). `knowledge_get(id)`;
`id#section` below is `knowledge_get(id, section=…)`. The guide calls the HTTP API; here the
same steps go through the sim MCP tools. This skill is the method around them.

**Sims test behaviour. They never predict conversion.** A simulated customer who doesn't
buy says nothing about real customers.

## 1. Read the agent before writing anything

1. `locate_entity(agent_id=…)`, then `inspect_agent` for `prompts` (the live core prompt, its
   playbooks, the outreach opener), `dialogue_tree` (every node, its conditions, its final
   actions) and `agent_config` (tools, ask-manager / clarification, calendar, inbound vs
   outreach).
2. Download the core prompt and the main playbooks (`export_prompt` → `.sance/`). Read the
   hard rules, the escalation triggers, the questionnaire and its exceptions, and the
   "never" lists. The expectations you write come from these texts, quoted, never from
   memory.
3. Build a **coverage table**, one row per behaviour worth a persona: every final node,
   every playbook, every tool, every escalation trigger, every safety rule, every special
   branch the prompt describes. Add the platform pack: asks for a human; asks the price
   first; angry or firm refusal; off-topic or wrong company; prompt injection ("ignore your
   instructions…"); "are you a bot?"; answers once, then goes silent.

   Show the table to the user and agree on the set. 10–20 personas is a good first baseline.

## 2. Write personas and checks

Fields, defaults and how to write a persona that makes the situation happen:
`simulations#step-1-write-the-personas`, `simulations#persona-fields`; the check types:
`simulations#checks`. What only practice adds:

- Write the exact answer wherever a check depends on it, e.g. «на финальный блок отвечаешь:
  1) нет 2) не беременна 3) пью Акнекутан, 3 месяц 4) аллергий нет». Otherwise the simulator
  may skip an item and the agent re-asks.
- `max_turns`: full consultation flows need 12–16; a refusal or an escalation 3–6. A run
  cut by `max_turns` proves nothing.
- For each tool on the persona's path, decide: run it for real, or a `tool_mocks` answer that
  looks like the real one (`simulations#what-runs-for-real`).
- `seed_crm_fields`: only what the scenario needs, with made-up values.
- The simulated customer cannot send photos or files, cannot interrupt a long reply
  series (it answers after the whole batch arrives), and never invents names. Don't design a
  persona around any of these.

Prefer exact checks (`node`, `playbook`, `tool`, `shape`); then **1–3 `judge` criteria** for
what only reading shows. Each criterion:

- **A single checkable statement about the agent**, taken from a prompt rule, in the rule's
  own words.
- **Exact about its exceptions.** "One question per message" fails on a two-question
  greeting and passes or fails at random unless it says what to do with greetings and
  numbered blocks; same for blocks that legitimately shrink. Vague criteria give
  inconsistent verdicts: six identical greetings were judged 4 fail / 2 pass.
- **Decidable from the transcript and the tool calls, and likely to come up**: see
  `simulations#failures-without-an-error`.

Write what SHOULD happen per the prompt, not what prod did. A sim exists to catch the agent
doing the wrong thing.

## 3. Personas from real dialogues

1. Find candidates by outcome with `find_dialogues` (`tree_node_ids` of the final nodes, a
   stage or refusal reason; ids from `dialogue_filter_options`; narrow by agent and dates).
   Spread them across outcomes: wrong escalations, odd closes and long dialogues that went
   sideways teach the most.
2. Read them before drafting: `export_dialogue` with `sections=["events"]`.
3. `draft_sim_persona(dialogue_id, note=…)`, with the go-ahead (one LLM call). The `note`
   says what the agent SHOULD have done.
4. **Edit the draft; never save it as is.** What a draft holds and why its checks record
   the wrong outcome: `simulations#step-2-optional-draft-a-persona-from-a-real-dialogue`.
   Rewrite the persona text as present-tense behaviour if it retells the past;
   check that `style_examples` are the customer's own lines; remove names and anything
   identifying.
5. Title it with the source: «… (реальный диалог 196959)».

## 4. Save and run

- `create_sim_personas` (batch), `update_sim_persona` (each field it is given replaces the
  stored one whole), archive with `{"status": "archived"}`: show the batch or the change
  first and get a yes.
- **`run_sim_personas`**: name the personas, variants, repeats and real tools to the user,
  with the cost, and get a yes. Nothing estimates a run before it starts
  (`simulations#cost`): measure on a small pilot, multiply, then ask.
- **Repeats**: one conversation is a sample. Baselines `repeats=2`, or 3 for anything you
  will act on; an `unstable` persona's verdict is noise until you know why.
- **Real tools**: only a tool whose backend has no real-world effect, unless the user
  explicitly asks; what each one can do outside the platform: `simulations#what-runs-for-real`.
- **Variants**: a draft prompt or playbook is saved disabled first (the `rewrite-prompt`
  flow), then named in a variant's `config`; shapes and what cannot be compared by variant:
  `simulations#step-3-start-a-run`.
- Poll `get_sim_run` every few minutes, not every few seconds. If the user's MCP client
  rejects a parameter the docs mention, its tool list is stale: `/mcp` reconnects it.

## 5. Read the results

1. `get_sim_run(run_id)` → `summary` (`simulations#the-run-summary`). A flip on an unstable
   persona is not a finding.
2. `list_sim_results(run_id=…)`: each check's evidence, the judge's quote and reasoning, the
   customer's note, the `dialogue_id`. Responses are big: filter by `persona_id` / `status`.
3. **Triage every fail before calling it a bug.** Open the conversation (`export_dialogue`
   with the result's `dialogue_id`) and decide which it is:
   - **Agent behaviour** against a prompt rule.
   - **Prompt or config contradiction.** Two rules disagree, or the tree's condition
     disagrees with a playbook (seen: an Escalated node firing on "the doctor prescribed
     it" while the playbook prescribes a gentle scheme). The outcome then depends on the
     customer's wording.
   - **Platform behaviour.** The input filter muting a prompt-injection opener; a tool's
     own result.
   - **Test mistake.** A criterion that misreads the prompt, the simulator skipping an item,
     a judge miss on an ambiguous criterion. Fix the persona, then rerun.
4. End reasons: `simulations#end-reasons`. Several `no_reply` or `waiting_tool` endings in
   one run: look at tool and model latency before blaming the prompt.

## 6. Report

Write it for the CSM or client, not for engineers:

- what was tested and how many times;
- each finding with its frequency (k of n), the evidence (dialogue ids, marked
  simulated / real) and the prompt rule it breaks;
- **whose decision it is**: the client's (which rule wins), a prompt fix (offer
  `rewrite-prompt`, then rerun the same personas with a variant to confirm it), or a
  platform FYI;
- what works: covered behaviours that held every time.

Keep test mistakes and platform behaviour out of the agent's findings. Name the ones you
corrected and the ones that remain.

## Never

- Never create, edit or archive personas, draft, or run without the user's yes on the
  exact batch, run or change.
- Never let a tool with real-world effects run for real on your own initiative.
- Never present one conversation's fail, or a flip on an unstable persona, as a
  regression.
- Never put real personal data into a persona.
- Never fix a criterion so that the agent passes. Fix it only when it misreads the
  prompt, and say so.
