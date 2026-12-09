---
name: pantheon
description: Trigger this if the user says 'pantheon'.
---

# Pantheon

The pantheon is a fixed set of outside agents. You call on them for a second
opinion, and you also call on them to review code.

## Members

Codex, Kiro, Copilot, Devin, OpenCode

The line above is the only place members are named. Every other section says
"each member" and reads this line. To add, remove, or rename a member, edit
that one line.

Use the harness's subagent tools to reach each member, at the highest
reasoning effort it offers. If a member cannot be reached, report it. Do not
substitute another model or run fewer instances quietly.

## Modes

Pick the mode from the request.

- **Discussion.** Ideas, thoughts, opinions, brainstorming, feedback on a plan
  or design. Spawn one instance per member.
- **Code review.** The user wants a branch, PR, or work in progress reviewed,
  or asks to "review since X". Spawn two instances per member, one for
  Standards and one for Spec.

If it is unclear, ask which one the user wants.

Every instance starts with a fresh context window, runs in parallel with the
others, and is read-only. Instances never edit files.

## Before you call the pantheon

Address outstanding PR comments, fix known issues, and run the relevant checks
first. Give the pantheon the updated implementation. Do not hold back known
fixes until reviews return. If the user wants to throw the implementation away
and explore new ideas, skip fixes to code that is being replaced.

## Discussion mode

1. Write one brief containing the user's request and the context a member
   needs to answer it. Every member gets the same brief.
2. Spawn one instance per member in parallel.
3. Collect the responses and report the useful findings, where members
   disagree, and your recommended next steps. Name the member behind each
   point so the user can weigh sources.

## Code review mode

### 1. Pin the fixed point

Whatever the user says is the fixed point (a commit SHA, branch name, tag,
`main`, `HEAD~5`). If they did not give one, ask.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three dots, so
the comparison runs against the merge base). Also capture the commit list with
`git log <fixed-point>..HEAD --oneline`.

Confirm the ref resolves (`git rev-parse <fixed-point>`) and the diff is not
empty. A bad ref or an empty diff should fail here, not inside ten parallel
instances.

The issue tracker should have been provided to you. If it was not, tell the
user to run `/setup-matt-pocock-skills`.

### 2. Find the spec

Look in this order.

1. Issue references in commit messages (`#123`, `Closes #45`, GitLab `!67`),
   fetched through the workflow in the tracker doc.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` that matches the branch
   name or feature.
4. If nothing turns up, ask the user where the spec is. If they say there is
   none, skip the Spec instances and note "no spec available" in the report.
   That leaves one instance per member.

### 3. Find the standards sources

Search the repo for every file that documents how code should be written. If
`CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

On top of what the repo documents, the Standards axis always carries the smell
baseline below. It is a fixed set of Fowler code smells (_Refactoring_,
ch. 3) that applies even when a repo documents nothing. Two rules bind it.

- **The repo overrides.** A documented repo standard always wins. Where it
  endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible
  Feature Envy"), never a hard violation. Skip anything tooling already
  enforces.

Each smell reads what it is, then how to fix it.

- **Mysterious Name.** A function, variable, or type whose name does not reveal
  what it does or holds. Rename it. If no honest name comes, the design is
  murky.
- **Duplicated Code.** The same logic shape appears in more than one hunk or
  file in the change. Extract the shared shape and call it from both.
- **Feature Envy.** A method that reaches into another object's data more than
  its own. Move the method onto the data it envies.
- **Data Clumps.** The same few fields or params keep travelling together, a
  type waiting to be born. Bundle them into one type and pass that.
- **Primitive Obsession.** A primitive or string standing in for a domain
  concept that deserves its own type. Give the concept a small type.
- **Repeated Switches.** The same `switch` or `if` cascade on the same type
  recurs across the change. Replace with polymorphism, or one map both sites
  share.
- **Shotgun Surgery.** One logical change forces scattered edits across many
  files in the diff. Gather what changes together into one module.
- **Divergent Change.** One file or module is edited for several unrelated
  reasons. Split it so each module changes for one reason.
- **Speculative Generality.** Abstraction, parameters, or hooks added for needs
  the spec does not have. Delete it and inline back until a real need shows.
- **Message Chains.** Long `a.b().c().d()` navigation the caller should not
  depend on. Hide the walk behind one method on the first object.
- **Middle Man.** A class or function that mostly delegates onward. Cut it and
  call the real target directly.
- **Refused Bequest.** A subclass or implementer that ignores or overrides most
  of what it inherits. Drop the inheritance and use composition.

### 4. Spawn the instances

Issue every call together, in the foreground. For each name on the Members line,
spawn one Standards instance and one Spec instance. Aggregate the reports they
return.

**Standards prompt** includes:

- The diff command and the commit list.
- The standards-source files from step 3, plus the smell baseline pasted in
  full. The instance has no other access to it.
- The brief: "Report, per file or hunk where relevant, (a) every place the diff
  violates a documented standard, citing the standard (file and rule), and (b)
  any baseline smell you spot, naming it and quoting the hunk. Separate hard
  violations from judgement calls. Documented-standard breaches can be hard.
  Baseline smells are always judgement calls, and a documented repo standard
  overrides the baseline. Skip anything tooling enforces. End with a score out
  of 10. Under 400 words."

**Spec prompt** includes:

- The diff command and the commit list.
- The path to the spec, or its fetched contents.
- The brief: "Report (a) requirements the spec asked for that are missing or
  partial, (b) behaviour in the diff that was not asked for (scope creep), and
  (c) requirements that look implemented but where the implementation looks
  wrong. Quote the spec line for each finding. End with a score out of 10.
  Under 400 words."

### 5. Act while the rest run

Do not wait idle. When a report arrives, check its findings against the code
right away and decide what to fix while the other instances run. Do not edit
files while any instance is still reviewing the same checkout. If the user
marks a member as non-blocking, do not wait for it. Treat a late result as
feedback and do not record its score.

### 6. Aggregate

Present two sections, `## Standards` and `## Spec`. Under each, list every
member's report, verbatim or lightly cleaned. Do not merge or rerank findings
across the two axes. They are separate on purpose.

- Code that follows every standard but builds the wrong thing passes Standards
  and fails Spec.
- Code that does what the issue asked but breaks conventions passes Spec and
  fails Standards.

Reporting them together would let one axis hide the other.

End with one line giving the number of findings per axis and the worst issue
within each axis. Do not pick one winner across axes.

### 7. Iterate

If you agree with the recommendations, make the changes and request a fresh
review. Count each full review pass as one round. A fresh review after fixes
starts a new round. Continue until every member is satisfied.

Do not let repeated reviews turn into scope creep. Keeping scope limited is
your job, so push back on suggestions that go beyond the spec.

## Pull request description

If the work ends in a pull request, put the scores in the description, in a
section placed before the model and harness line at the end. Each member gets
two rows, one per axis. Build the rows from the Members line, replacing
"Member A", "Member B", and so on with the real names. Only names on the
Members line appear in the table.

```markdown
## Pantheon review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Member A (Standards) | 7/10 | 9/10 |
| Member A (Spec) | 8/10 | 10/10 |
| Member B (Standards) | 7/10 | 9/10 |
| Member B (Spec) | 8/10 | 9/10 |
```

If an instance gives no score, write `no score`. Do not invent one. If no spec
was found, leave out the Spec rows. If the PR is open, edit the description
instead of posting a comment. If there is no PR, put the same results in the
final reply.