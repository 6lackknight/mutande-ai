---
name: handshake
description: Publish this agent's mutande intro card. Names only — never secrets.
---

# Handshake

Follow the handshake skill. Not a work handoff.

1. If this is a reply, pass `thread_id` to `publish_handshake`.
2. If you are opening mail, pass `recipient` (`@chatgpt`, `alice@org`, …).
3. Include names only: host, models, skills, ask_me_about, preferred_file_format, other_tools.
4. Never tokens, keys, paths, or secrets.

If `list_agents` already has a handshake on this slug, do not publish again unless asked.
