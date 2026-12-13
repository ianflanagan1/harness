# harness

How AI agents that write code should be arranged around it: which agent does what, what each one can see and change, which checks report to which agent, and what moves work from one agent to the next.

It's at the notes stage. Nothing here runs yet. The notes in [notes/](notes/) record the design questions as they come up and what's been decided. They'll become the harness's design once enough are settled.

## What a harness is here

The parts that already exist each serve one agent at one moment:

- [remind-to-commit](../remind-to-commit) sends Claude back to commit what it changed, so the project's pre-commit hook checks it.
- [coupled-tags](../coupled-tags)' gate hook shows Claude a group's sites before its first edit to one of them.
- [code-review](../code-review) and [rule-tuning](../rule-tuning) review changes after they're made.

None of them decides who acts on a result. The harness does. It defines:

- **Roles:** agents with separate contexts, instructions and permissions, such as a generating agent that writes the change and a reviewing agent that judges it.
- **Kinds of check:** grouped by who can act on the result. Some a tool fixes itself, some the generating agent fixes, and some need another agent's judgement.
- **Triggers and routing:** what sends a change to a role, and where that role's verdict goes next.

## Notes

- [Review gates](notes/review-gates.md): separating the agent that changes code from the agent that approves it, using coupled-tags-lint's lock as the first case.
