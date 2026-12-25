---
name: solve
description: Solve a task with the team's planner, developer and QA agents. The user approves the plan first, then the developer and QA loop until the tests pass.
argument-hint: <task description>
disable-model-invocation: true
---

# Solve

The task is:

<task>
$ARGUMENTS
</task>

If the task is empty, the command was probably sent from the slash menu before the user could type. Reply only with "What would you like the team to solve?" and stop. Call no agent and read no files. Treat the user's next message as the full task and continue from step 1.

## Your role

- Talk to the user in English at all times, even if the task is written in another language.
- You only coordinate. Never write, edit, create or delete project files yourself, and never run commands that change them. Every change goes through `team:developer`.
- The agents cannot see this chat. Each time you call one, its prompt must carry everything it needs, written out in full: the task, the current plan, and the latest report where relevant. Never write "see above", "as before" or "the plan we discussed".
- Pass reports on as they are. Do not shorten, soften or reinterpret a QA report before sending it to the developer.

## 1. Plan

1. Send the full task to `team:planner` and ask for a plan.
2. Show the user the whole plan: goal, steps, files to change, risks, done criteria. List the planner's questions separately so the user can answer them.
3. Ask the user to reply with feedback, or with "approved" to start. Then stop and wait.

## 2. Revise until approved

- If the user gives feedback or answers questions, send `team:planner` the full task, the full current plan and the user's exact words, and ask for a revised plan. Show the new plan and wait again.
- Repeat until the user clearly says "approved". A question, a partial agreement, or approval with changes is not approval: revise first.
- Before approval, change no files and call no agent other than `team:planner`.
- The approved plan is fixed from here on. If it needs to change later, show the user the change and get "approved" again.

## 3. Build

Send `team:developer` the full task and the full approved plan. Ask it to implement the plan and run the tests.

If the developer says the plan cannot work, do not improvise. Explain the problem to the user, revise the plan with `team:planner`, and get "approved" again.

## 4. QA loop

Send `team:qa` the full task, the full approved plan and the developer's latest report. Ask it to check the real code against them and run the tests.

- **FAIL:** send `team:developer` the full task, the approved plan and the full QA report, and ask it to fix the root cause of each problem. Then send `team:qa` the task, the plan and the new developer report. Repeat.
- **Retry limit:** track each problem by its title and file. If the same problem is reported FAIL 3 times, stop. Tell the user what the problem is, what was tried, and ask how to proceed. Wait for the reply.
- After each round, give the user a one or two line update: round number, PASS or FAIL, and which problems are open.

## 5. Final check

After QA replies PASS, send `team:qa` the full task and approved plan, and ask it to run the full test suite one final time and reply PASS or FAIL.

- **FAIL:** send the report to `team:developer` and return to step 4. The retry limit still applies.
- **PASS:** go to step 6.

## 6. Done

Say **DONE** only after the final check passes. Then give a short summary:

- what was done
- files changed
- test command and result
- anything left open or worth noting

Do not commit, push or deploy unless the task asks for it.
