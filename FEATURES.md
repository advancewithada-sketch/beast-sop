# The Automated Beast SOP: features and how to change them

There is no PROMPT.md in this repo. The SOP you write from [`TEMPLATE.md`](TEMPLATE.md) is what an agent works from, so changing the SOP changes what the agent does.

## Every SOP is a recurring task with a quarterly review reminder

**What it does.** Each SOP lives in your project management tool as a recurring task, assigned to its owner, with a quarterly reminder. At each review you ask: what's working, what's breaking, what can we automate next? Then you update the "Last reviewed" date at the top of the SOP.

**Why it's there.** SOPs that get written once end up gathering dust. The reminder makes sure it gets reviewed.

**How to change it.**
- Review more or less often: change the recurrence on the task. Quarterly is the default.
- Change the review: replace the three questions with your own, and keep them on the task so the owner sees them.
- Turn it off: delete the recurring task. The SOP still works; nobody is reminded to check it.

## A Littlebird routine watches for missing SOPs, drifting SOPs and new bottlenecks

**What it does.** A routine in Littlebird watches for drift: where the team's real work no longer matches what's written, the steps that have quietly started slowing everything down, and new procedures that need an SOP of their own.

**Why it's there.** The reminder makes sure the SOP gets reviewed. The routine tells you what to review.

**How to change it.** The routine's setup is not in this repo. What you can change is what you ask it to watch for:
- Narrow it: watch for one of the three (for example, only drift between the work and the SOP).
- Widen it: add something else you want flagged at review time.
- Swap it: use another tool that can see your team's work and compare it with what the SOP says, or drop it and rely on the quarterly review alone.

## One template written for humans and AI agents alike

**What it does.** [`TEMPLATE.md`](TEMPLATE.md) has seven parts, in order: owner and last reviewed date, prerequisites, purpose, workflow, procedure, roles and responsibilities (RACI), and policy. You write it for the newest person on your team, with action verbs.

**Why it's there.** A set template means the SOP actually gets written. The workflow diagram sits near the top because most people only need the big picture, and when they know they can skim it, they're more likely to reference it at all. The procedure and the RACI are written by hand, by the person who owns the process, because writing it is how you fully understand it: the why, the exceptions, the hand-offs.

**How to change it.**
- Rename or reorder parts in [`TEMPLATE.md`](TEMPLATE.md) to match how your team reads.
- Add a part your process needs, for example a section for exceptions. Keep the owner, the RACI and the policy: the agent needs them to check the work and cover the handover.
- Use a recorder for screenshots if you like. The procedure and the RACI still need a person who owns them.

## Handed to an agent, it runs the process, answers the team, checks the work and covers the handover

**What it does.** Give the finished SOP to an agent in Claude, ChatGPT or a custom bot. It runs the process from start to finish. It answers the team, so a new hire asks the agent instead of messaging you. It checks the work against the SOP's policy before anything goes out. When someone is out or moves on, it keeps following the SOP while the RACI shows who's accountable.

**Why it's there.** A person writes and owns the SOP; the agent works from it and reviews against it. That makes the SOP the heart of the process.

**How to change it.**
- Use one job, not four: tell the agent which one ("answer questions about this SOP", "check this work against the Policy section") when you hand it over.
- Change what it checks: edit the Policy section. That is the standard the agent reviews against.
- Change who approves: edit the RACI. Anything client-facing, financial or legal needs the A to approve it, and the A is never the model.
