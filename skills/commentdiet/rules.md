# commentdiet rules

The code is the primary comment. Read each comment, then the code it
describes, and take the first section below that fits.

## 1. Excuse: the comment covers for bad code

The comment admits, defends or postpones code that is wrong, incomplete or
scaffolding today. The fix is in the code. Deleting, trimming or rewording
the comment only hides the problem, so the comment stays until the code is
fixed.

Scent: TODO, FIXME, HACK, "for now", "temporary", "workaround", "good
enough", "should never happen", "simplified", "placeholder", "stub", "in
production this should", "too risky", and any long justification. Scent says
where to look. Trace the code the comment talks about; the code decides.

- An issue link tracks an excuse without clearing it. Report the link.
- "We chose X over Y" is an excuse when Y is the correct behavior or what the
  signature promises.
- A suppression (`eslint-disable`, `@ts-ignore`, `@ts-expect-error`,
  `# noqa`, `# type: ignore`) of a rule that protects correctness or safety
  is an excuse. Look up the rule. One that suppresses nothing goes to
  section 4.
- A TODO on code that is correct and complete today is a `flag`.
- "Temporary" code that nothing uses is dead code. The fix is to delete it.
- A workaround is an excuse when the cause is in our own code. One forced by a
  dependency, platform, vendor or protocol goes to section 6.
- A `shortcut:` comment that names its limit and when to upgrade is an excuse
  only when real input is known to pass that limit. Otherwise keep it.

Report one finding per defect, citing every comment that covers for it, with
four fields:

- `symbol`: the exact function, branch, parameter or variable at fault.
- `fails`: what the code does not do.
- `wrong today`: yes, no or unknown. Yes means a real input gives a wrong
  result now. For unknown, name what would decide it.
- `fix`: the smallest root-cause fix in one line, or "needs design" when the
  code does not show the right one.

## 2. Delete: the comment adds nothing

No evidence needed beyond the comment itself:

- Narration that restates the next line (`// increment i`, `// return the user`).
- Change history: "updated", "fixed", "changed to", "previously", "now uses",
  dates, author tags. Commits hold history.
- Commented-out code. Git keeps it.
- Section banners and dividers that a function or file boundary already shows.
- Type information the type system already states (`@param {string}` in
  TypeScript, types repeated beside Python annotations).
- Empty or placeholder doc comments (`/** */`, `@param x - x`, a summary
  that only repeats the function's name).

## 3. Make the code say it: rename or extract

The comment explains what the code does or means. Change the code so the
comment becomes narration, then delete it. When the comment and the code
disagree, section 4 applies instead.

- `rename`: a comment explaining what a name holds or does. `t // seconds`
  becomes `timeoutSeconds`; `// true when the user is an admin` above `flag`
  becomes `isAdmin`.
- `extract`: a magic value becomes a named constant; a dense expression
  becomes a named variable or small function; a commented block inside a
  long function becomes a function named after the comment.

The change is local and preserves behavior. Rename a symbol only when every
reference is in scope. A clarity fix that needs a real refactor or a public
API change keeps its comment and becomes `flag`.

A rule that nothing enforces ("do not remove", "keep in sync with", "call X
first") keeps its comment and becomes `flag`, naming the cheapest way to
enforce it: a type, a runtime check, a test or a lint rule.

## 4. Fix the stale: verify first

- Describes behavior the code no longer has: run
  `git log -S '<name>' -- <file>` to see which side changed last. Comment
  outdated: rewrite it to match, or delete it. Code dropped what the comment
  promises, or history does not say: `flag` a possible lost requirement.
- Names a symbol, file or flag that no longer exists (check with one exact
  `rg -F`): fix the name, or delete the comment.
- A suppression that suppresses nothing: delete it. One of a style-only rule
  that gives no reason: add the reason.

## 5. Trim: the why stays, the words go

A comment that earns its place still costs every reader. Cut it to what the
code cannot carry:

- One line where possible. Link the issue, spec or doc in place of
  explaining it.
- Public API doc comments keep only meaning beyond the signature: units,
  ranges, errors raised, side effects, invariants.
- Present tense, describing the code as it is now.

## 6. Keep

- Why-comments on code that is correct as is: intent, constraints, invariants,
  security and performance notes, links to specs or issues.
- Workarounds for something outside our control, on a live path. When the
  claim cannot be checked, `flag` it and name what would prove it.
- Toolchain directives (`// @ts-check`, `"use client"`, `/* @jsx */`,
  suppressions still needed) and legal headers.

When unsure whether a comment says why or what, keep it.

## Actions

Each finding carries one action: `excuse`, `delete`, `rename`, `extract`,
`fix-stale`, `trim`, or `flag`. `flag` marks a spot that needs a human.
