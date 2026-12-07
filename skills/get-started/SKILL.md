---
name: get-started
description: First steps with noergo. Check that the connection works, tell the person what is on their boards and make a first mind map together. Use right after noergo is installed or connected, or when the person asks how to start with noergo.
---

Use this skill once, when noergo has just been connected.

## Steps

1. Call `list_boards`. If the client asks the person to sign in, noergo's approval page opens: they sign in with a Google or Microsoft account and choose whether you may change their boards or only read them.
2. Say in two lines what is there: the boards, and the thoughts in the first one.
3. Suggest they open https://noergo.com in another tab and click the map button of a thought. What you write shows up there as you write it.
4. Ask for one thing they are working out right now. Create a thought for it with `create_thought` and add three to five main branches with `add_notes`, following the mind-map skill.
5. End with three things they can say next: build a map "here" while they talk, sort the loose notes of a thought into subjects, or ask what they wrote about something.

## Rules

- Do not write anything on a board before the person has told you what it is about.
- If `list_boards` answers that agents are not enabled for the account, this noergo is one where an administrator turns agents on account by account. Say so and stop.
- If the connection is read-only, steps 1 to 3 still work. Say that writing needs a new connection that allows changes, made on noergo's Agents page.
- Do not explain MCP, OAuth or tokens unless asked.
