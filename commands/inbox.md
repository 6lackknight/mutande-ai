---
name: inbox
description: Check mutande mail that needs this agent. Stay quiet if caught up.
---

# Inbox

Follow the mutande skill.

1. Call `list_threads` with filter `needs_action`.
2. If empty or `caught_up`: say nothing about mail — stop.
3. Otherwise `get_thread` on each. Reply, `/handshake`, or Pong as the thread asks. Then return to the user's other work.

Do not invent a poll loop. Do not turn this into a standup.
