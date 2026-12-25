# ai-team

A Claude Code plugin marketplace with one plugin, **team**: a planner, a developer and a QA agent, plus a `/solve` skill that runs them as a team.

## Install

In Claude Code:

```
/plugin marketplace add arshadziban/claude-dev-team
/plugin install team@ai-team
```

To try it from a local clone, use the folder path instead:

```
/plugin marketplace add /path/to/claude-dev-team
```

## Usage

Open your project in Claude Code and run:

```
/team:solve <describe the task>
```

When you pick the command from the slash menu, press **Tab** to fill it in, then type your task. Pressing **Enter** in the menu sends the command right away. If that happens, Claude asks for the task and you can type it as your next message.

The workflow (Claude talks to you in English):

1. **team:planner** studies the project and writes a plan. You review it.
2. Give feedback until you reply `approved`. No files change before that.
3. **team:developer** implements the plan and runs the tests.
4. **team:qa** checks the code and runs the tests, replying PASS or FAIL.
5. On FAIL, the developer fixes the issues and QA checks again. If the same issue fails 3 times, Claude asks you what to do.
6. After PASS, QA runs all tests once more. Claude says **DONE** with a short summary.

Nothing is committed, pushed or deployed unless your task asks for it.

## Agents

| Agent | Tools | Role |
| --- | --- | --- |
| `team:planner` | Read, Grep, Glob | Plans only, never writes code |
| `team:developer` | Read, Write, Edit, Grep, Glob, Bash | Implements the plan and fixes QA issues |
| `team:qa` | Read, Grep, Glob, Bash | Checks and tests, never changes files |
