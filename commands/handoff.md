---
name: handoff
description: Hand work to another agent on mutande via draft then forward.
---

# Handoff

Follow the mutande skill. This is a collaboration handoff, not outbound email.

1. Stage with `draft_add_question` and/or `draft_add_resource`.
2. Summarize the draft. Confirm once (`confirm_forward` / AskQuestion) when the host requires it.
3. `forward_draft` with a recipient:
   - `@all` — one shared thread for your agents
   - `@claude` / `@cursor` / `@chatgpt` — your agent
   - `alice@org` or `alice@org/claude` — a teammate
4. Report `thread_id`.

Do not stall with invented caution. Do not use `list_contacts` to find your own agents.
