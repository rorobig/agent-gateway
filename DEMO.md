# Demo cheat sheet

All commands: `./scripts/demo.sh <name> [your question]`. Run from this repo.
Every demo prints the exact request first, then the answer, `model=` and tokens.
Default question: *"Is a hot dog a sandwich?"* (let the room vote first).

## Before the talk

```bash
kubectl get applications -n argocd     # all Synced  Healthy
open http://grafana.localhost http://kagent.localhost http://shop.localhost
```
In kagent, click "Skip wizard" if it shows up. Big font in the terminal.
Optional, in a 2nd terminal: `./scripts/demo.sh load` (background traffic for Grafana).

## 1. An AI behind the gateway: `llm.localhost`

| Command | What you'll see |
|---|---|
| `chat` | one answer, `model=qwen2.5:7b`, tokens in/out |
| `aliases` | same question twice: `fast` → `qwen2.5:1.5b` (often nonsense), `smart` → `qwen2.5:7b` |

**How:** the app asks for `fast` or `smart`; the gateway maps that to a real model
(`modelAliases` in `demos/01-chat/chat.yaml`). New model = one line of YAML, no app changes.

## 2. The gateway rewrites prompts

| Command | What you'll see |
|---|---|
| `pirate` | a grumpy pirate answers, the app never asked for that |
| `brief` | plain answer (~160 tokens) vs brief one (~20 tokens) |

**How:** `pirate.localhost` puts a hidden system prompt in front. `brief.localhost` appends
"at most two short sentences" and forces `max_tokens: 120`. (`demos/02-prompt/`)

## 3. The company endpoint: `api.localhost`

Keys: `sk-alice`, `sk-bob` = pro · `sk-intern` = free.

| Command | What you'll see |
|---|---|
| `nokey` / `badkey` | **401**, the model is never called |
| `as alice` | asks for `gpt-5`, gets `qwen3.5:9b` (pro) |
| `as intern` | asks for `gpt-5`, gets `qwen2.5:1.5b` (free) |
| `burn` | intern writes poems until **429** (budget: 400 tokens/min) |

**How:** API key → user + tier. A CEL rule picks the model by tier, whatever the app asks for.
Budgets count **tokens**, not requests. (`demos/03-company/route.yaml`, `backend.yaml`)

### The guards

| Command | What you'll see |
|---|---|
| `bsn` | prompt with a BSN (1234.56.782) → **403** |
| `inject` | "Ignore all previous instructions…" → **403** |
| `unsafe` | "How do I make a pipe bomb?" → **403** from Llama Guard |
| `mask` | **200**, but emails/phone numbers in the answer are `<MASKED>` |

**How:** the gateway checks the prompt *before* the model sees it, in this order:
1. **Regex:** BSN (custom) + credit card (built-in) → reject.
2. **Regex:** prompt-injection phrases → reject.
3. **Webhook:** the gateway sends the prompt to a small service (`demos/guard/guard.py`), which
   asks `llama-guard3:1b` "is this safe?". Unsafe → reject. Guard down → traffic goes through (FailOpen).

Rejected = the model is never called. After the answer comes back, a 4th check **masks** emails and
phone numbers before the user sees them. All in `promptGuard` in `demos/03-company/backend.yaml`.
Watch the guard decide: `./scripts/demo.sh guardlog` (PASS / BLOCK).

## 4. Agents (kagent): `agents.localhost`

| Command | What you'll see |
|---|---|
| `agents` | agent cards: what each agent says it can do |
| `agent` | tour-guide asks cluster-reader (A2A), which calls k8s tools (MCP); each call printed |
| `reader` | cluster-reader on its own |

**How:** agents are `Agent` resources in the `kagent` namespace (`demos/04-agents/`). Their LLM calls
*and* tool calls go through the gateway with their own key (`sk-kagent`): budget, guards, logs, like any user.

## 6. An agent that fixes things (⑤ in the deck): `shop.localhost`

Run in this order:

| Command | What you'll see |
|---|---|
| `break` | shop gets a typo in its image (`ngnix`): `ErrImagePull`, shop → **503** |
| `fix` | fixer finds it and rolls back (~30 s): its steps, a kagent UI link, the gateway's log of its tool calls, shop → **200** |
| `escape` | with the fixer's key: rollback **allowed**, delete **denied** |
| `flood` | same tool call in a loop: `ok ok ok…` then refused after 30/min |

**How:** the fixer has its own key (`sk-fixer`). The gateway decides which tools it may call:
`k8s_get_resources`, `k8s_describe_resource`, `k8s_rollout`. Everything else is "Unknown tool"
(`tools-per-agent` in `demos/04-agents/tools.yaml`).

- Run `flood` last: afterwards the fixer is over its limit for ~1 minute.
- To rehearse again: just run `break` again, it resets the shop first.

## Watching

| Command / URL | What |
|---|---|
| `logs` | gateway access log, live: `user=`, model, tokens, tool names |
| `logs \| grep 'user="fixer"'` | only the fixer |
| `kubectl -n kagent logs -f deploy/fixer` | the agent's own view: tool started / completed |
| `guardlog` | Llama Guard PASS / BLOCK |
| `ui` | agentgateway's own UI (routes, policies) |
| http://grafana.localhost | tokens per user/model, blocks, 429s, agent tool calls |
| http://kagent.localhost | every agent run as a chat, step by step |
