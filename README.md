# Agent harness config from my legal-AI research project

This is the Claude Code setup I used on my MEng research project at UofT. The project predicts Federal Court of Appeal outcomes from the lower court's decision. The code and data are private, but the harness itself is shared here.

**`CLAUDE.md`** is the standing context every session reads first. It holds the ground rules, a pre-flight checklist that runs before any paid API call, the commands, and a list of gotchas that grew every time something broke. Its main job is to let a fresh session pick up where the last one stopped without me re-explaining the project.

**`.claude/agents/`** holds two subagents I used to rebuild the benchmark:

- `packet-builder` reads an actual FCA judgment and writes a case summary using only what was known before the court decided. That means no outcome words, no party names, and equal space for both sides.
- `packet-auditor` reads only the finished packet, never the judgment or the label. It flags any sentence that leaks the outcome, checks whether the packet favours one side, and tries to guess the result. If it guesses well above chance, the packets are leaking.

I split them on purpose. The agent that writes a packet shouldn't be the one that checks it. The auditor can't see the answer, so it can't quietly agree with the builder.
