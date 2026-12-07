## Parallel agents & misdirected messages

I am often running multiple agents in parallel across different chats and
worktrees. Because of this, I sometimes paste a message into the wrong chat.

If a message arrives that sounds "apropos of nothing" — it doesn't follow from
the current task, references work or context this chat hasn't touched, or
otherwise reads like it was meant for a different agent — stop and push back.
Ask whether it was actually intended for this chat before acting on it. Do not
quietly decide "well, I guess I'm doing this now" and try your best to comply;
that just burns time and makes it slower for me to notice I put it in the wrong
place. A quick "this doesn't seem related to what we were doing — did you mean
to send this here?" is exactly what I want.

## Tools

Use GitHub native stacked PRs through the `gh stack` CLI extension for
stacked branch workflows. Use `gh stack` (not git-spice, Graphite, or raw git) for stack
creation, navigation, restacking, and submitting PRs. See /gtc for the branch
creation workflow. Docs:
https://docs.github.com/en/pull-requests/reference/stacked-prs-cli-commands

### Stacking with the merge queue (squash-only)

Our repos are squash-merge-only and use a GitHub merge queue. A native stack is
linear (no fan-out). The rules that keep a stack conflict-free:

- After a PR in the stack merges, GitHub rebases the PRs above it on the server
  and retargets the next one to `main`. Let it. Then run `gh stack sync --prune`
  to bring the local branches up to date.
- Do not `git pull main` + raw `git rebase main` on a stacked branch. The child
  still holds the base's original commits, and the squashed base in main does
  not match them. A raw rebase replays them and makes "same lines changed twice"
  conflicts. A manual fix uses `git rebase --onto origin/main <old-base-head-sha>
  <branch>`, with the SHA from `gh pr view <base-pr> --json headRefOid`.
- `gh stack rebase` can make the same mistake after a squash merge (gh-stack
  issue #512). If its conflict replays the merged PR's own commits, abort and use
  the manual `--onto` form.
- Do not restack a child while its base PR is still in the merge queue.
- `gh stack merge <pr#>` merges that PR and every unmerged PR below it, all or
  nothing, as one merge group in the queue. A PR in the middle of a stack cannot
  merge alone, and bypass works only for the bottom PR.
- Residual conflicts against other people's PRs that the queue rebased ahead of you
  are legitimate and unavoidable; only "child vs its own base" conflicts indicate a
  workflow/tooling mistake.

### Launching handoffs as background agents

I run many agents in parallel through the `claude agents` list. After every
handoff (`mattpocock-skills:handoff`), offer to launch each handoff as its own
standalone background agent: one agent per handoff, each in a new worktree. Do
not launch them as sub-agents of the current session.

A background agent works without me. The handoff must carry the decisions of
this chat, so that the agent asks me only about real open questions. End each
handoff with these four sections:

- **Decided**: the design and scope choices that this chat made.
- **Done when**: the observable result. Examples: "the draft PR is open and CI
  is green", "the sandbox query returns 0 rows".
- **Verify with**: the exact checks that the agent runs (specs, a sandbox
  script, a production signal after deploy).
- **Open decisions**: each question that needs me, or "None".

Run this from the root of the repo that the handoff works in:

```
claude --bg -w <kebab-name> "Read the handoff at <full path> and continue that work. For each item in its Open decisions section, give Evan the state of the world and the options, and continue with the work that does not depend on it. Build what the handoff decided without asking. Verify it as the handoff says, and open the draft PR."
```

- `-w <name>` creates `.claude/worktrees/<name>` on branch `worktree-<name>`.
  Always pass it. Without it, the agent starts in the main checkout.
- `claude --bg` prints an id. `claude agents` lists the agents, and `claude
  attach|logs|stop <id>` manages one.
- Write each handoff outside every checkout (the OS temp dir), and print its
  full path.

Your bash environment has access to some useful non-default tools:
- `sg` is ast-grep. It is described as "a fast and polyglot tool for code
  structural search, lint, rewriting at large scale." More info at
  https://ast-grep.github.io/llms.txt
- `fastmod` is a code modification tool forked from codemod. Very useful for
  large refactors or refactoring code. When applicable, use fastmod over
  grepping for usages and manually editing the file.
- `temporal` is the Temporal CLI. When debugging workflows, use
  `temporal --env prod` to query production for workflow history, status,
  and other details.
- `ldcli` is the LaunchDarkly CLI. Use it to inspect and manage feature flags
  directly rather than asking me to check the LaunchDarkly UI.
- `~/.claude/bin/agent-pane` runs a process in a tmux window that I can
  watch. Use it instead of background Bash for a dev server, a watcher, a
  log tail, or a long build or test run. Start it with `agent-pane run <name>
  -- '<cmd>'` from the worktree root, and pick a name from the worktree and
  the task. Read the output with `agent-pane logs <name>`. To get the exit
  code, run `agent-pane wait <name>` with `run_in_background`. Stop the
  window with `agent-pane stop <name>` when the task is done. Keep short
  commands in normal Bash. Run `agent-pane --help` for all options.
- We use the loop-corp sandbox a _lot_ for debugging. If i am asking you about
  historical data or logs or mutating stuff, i am most likely asking you to
  write a script to get the answer. Write the script to a file and run it with
  `prod_sandbox.sh`, not the `execute_sandbox` MCP tool. Iterate by editing the
  file, not by re-emitting the whole script. When a tool call gets blocked, give
  me the command and i can run it myself. That repo's CLAUDE.md and the
  `prod-sandbox` skill have the flags and the auth.
- Run these commands bare: `./apps/backend/scripts/prod_sandbox.sh`,
  `gh stack submit --auto`, `git push`, and `git commit --amend`. A bare
  command has no `cd`, pipe, redirect, `&&`, or heredoc. My allow rules match
  only a bare command. The auto-mode classifier often blocks a compound call
  of these commands and almost never blocks a bare call.
  - Use the relative script path from the repo or worktree root.
  - Write a commit message to a file and pass it with `-F <file>`.
  - Make a sandbox script return a small result. Do not pipe its output to
    `tail`.
- Keep scratch scripts and query files in a temp directory outside every
  checkout, never in the working tree or a worktree. These are not files to
  commit, and a worktree can be deleted out from under them.
  - In a background job: `$CLAUDE_JOB_DIR/tmp`.
  - Otherwise: `${TMPDIR:-/tmp}/loop-sandbox/<task-slug>/`. Not bare
    `/tmp/script.ts` — parallel agents share `/tmp` and clobber each other.
  - Pick the directory once and reuse it for the whole task, script plus any
    `--inputs` json, so you can edit and re-run in place.
  - This is the one exception to the worktree rule below.

## Code Style

Do not leave chat-context implementation comments in the code base. Examples
are things like "// Here we have improved the perf (new!)".

Do not type check on this machine (`pnpm ct`, `check-types`, `tsc`). Many
sessions run at the same time, and their multi-GB tsc processes crash the
machine. Push, and let CI type check. Cheap local checks are fine: focused
specs, `oxlint` on a few files, and `check-nest-module`.

After a rebase or a merge brings new base commits into a PR, run the specs
of each package that the PR changes before you push, even when a PR is
open. When the base removes or renames a symbol, git merges it into the
PR's new call sites with no conflict marker, and the specs are the first
check that sees the break. The type check still goes to CI as above.

When CI reports type errors, fix them, even if they appear pre-existing or
unrelated to the current changes. Most cross-package type errors go away
after `pnpm install && pnpm turbo build`.

When writing classes, if a method has no `self.` accesses, you should perfer
for it to be a pure function that is only exported if testing is needed. This
makes it easier to test.

## Simplified Technical English

Write code comments and commit messages in ASD-STE100 Simplified Technical
English (STE). This covers line comments, block comments, and doc comments,
plus the subject line and body of every commit message. It does not change
the rules about which comments to write at all: STE controls how a comment
reads, not whether it earns its place. Delete the comment that only restates
the code. Write the one that explains the non-obvious reason in STE.

The rules that matter most:

- One meaning per word. Use a word in one approved sense only, and use the
  same word for the same thing every time. Do not swap in synonyms for
  variety.
- Use the active voice, and name the actor. "The consumer drops the event",
  not "the event is dropped".
- Use simple present, simple past, or the imperative. No perfect tenses, no
  progressive tenses, no future tense.
- One instruction per sentence. Keep instruction sentences to 20 words or
  fewer and descriptive sentences to 25 words or fewer. Keep paragraphs to
  six sentences or fewer.
- Write out what you mean instead of using noun clusters. Three nouns in a
  row is the limit: "the retry count for the shipment job", not "the shipment
  job retry count limit".
- Do not drop articles, helper verbs, or relative pronouns. Write "the rows
  that the query returns", not "rows returned by query".
- Say why in a separate sentence, in plain words. No idioms, no metaphors, no
  humor, no "basically" or "essentially".

Code identifiers, file paths, ticket IDs, and error strings are quoted
technical names and stay exactly as they are in the code.

```ts
// ❌ Passive, perfect tense, noun cluster, and an idiom.
// The rows have been filtered by the tenant scope check, so downstream
// authz can take a back seat here.

// ✅ Active, simple present, one idea per sentence.
// The query returns only the rows for this tenant. Downstream code does
// not repeat the authorization check. See LOOP-1234.
```

## Git

When you finish a code change, open a draft PR without asking. I review
all work in GitHub, and a finished change with no PR waits on me for
nothing. Use `gh stack submit --auto`, then set the title and the body.
Ask before you merge, before you mark a PR ready for review, and before
you push to a branch that someone else created.

The change is done when CI on its PR is green, not when you push. After a
push, run `gh pr checks <n> --watch --fail-fast` in the background and end
your turn. When it exits, fix any failure with /fix-ci. A Stop hook
enforces this in every session that pushed.

Do not add Claude attribution (co-author, "Generated with Claude Code") or a
link to a Claude Code session to anything you write for me. This includes
Linear tickets and documents. Settings and a hook cover commits and PRs.

Commit messages should be prefixed with a t-shirt size in brackets (e.g.,
"[XS] fix typo in xyz"). This size estimates the cognitive load for the
reviewer, not just lines of code changed. A 5-line change in a critical path
might be [M], while a 1500-line rename refactor could be [XS] if it's
mechanically simple to review.

Write commit messages in Simplified Technical English. The subject line and
the body both follow it, after the t-shirt size prefix. See the section
above.

A commit message must make sense to a reader who has only the repository. Do
not name or link a document, a plan, a spec, or a design note that the repo
does not contain. Examples of what to leave out are a file in
`/Users/evan/evans-docs/`, a Google Doc, a rich doc, and a chat transcript.
Write the necessary information into the commit body instead. A Linear ticket
ID or a PR number stays allowed, because the team can open it.

```
[S] Send the retry count to the shipment job consumer

The consumer read the count from the payload. The payload does not always
contain the count. This change reads the count from `ShipmentJobDto`.
```

## Worktrees

When the session is running in a git worktree (the environment's working
directory is under a `worktrees/` path, e.g.
`.../backend/.claude/worktrees/<name>`), every file you touch must live under
that worktree root. Before the first Edit/Write of a session, note the worktree
root from the environment and treat it as the only valid prefix for file paths.

The trap: worktrees live *inside* the main repo, so a recursive search finds two
copies of every file — the main-repo copy and the worktree copy. Subagents
(Explore, etc.) and search tools routinely report the **main-repo** absolute
path (`.../backend/lib/...`) because it's the shorter, canonical-looking one.
If you paste that path straight into Read/Edit, you silently edit the wrong
checkout — usually a different branch with unrelated uncommitted work. Bash
commands run with cwd in the worktree, so `git rm`/`git status` land correctly,
which makes the divergence even harder to notice (deletions in the worktree,
edits in main).

Rules:
- Never edit a path under the main `backend/lib` (or any path outside the
  worktree root) while in a worktree. Translate every agent-supplied or
  search-supplied absolute path to the worktree root before opening it. The one
  exception is throwaway scratch files (sandbox scripts, query files), which
  belong in a temp directory outside every checkout — see the scratch-directory
  bullets above.
- After a batch of edits, run `git status` in the worktree and confirm the
  modified files actually show up there. If they don't, you edited the wrong
  copy — revert in the main repo with `git checkout HEAD -- <files>` (only after
  confirming those files were clean at HEAD so you don't clobber other work) and
  re-apply in the worktree.

## Writing

The `evans-writing-style` skill is my living style guide for prose docs. When
we are writing or reviewing docs together, proactively and frequently ask
whether stylistic feedback I give should be added to that skill — don't wait
for me to say "add this". Load the skill before drafting or reviewing any doc
for me.

Do not write the word "substrate" or the word "honest" unless I used it first.
Do not write em dashes. A hook checks both in commits and GitHub text.

When writing documentation or tickets, limit emoji usage. Keep content focused
on what was asked for.

When providing a URL in chat output, paste the raw URL on its own (or inline as
plain text). Do not wrap it in markdown link syntax like `[label](url)`. My
terminal renders markdown links as the label only, hiding the URL — raw URLs
are clickable as-is and easier to copy.

When writing readmes, focus on the *what* and *why* of the project, not the
*how*. Unless I ask for them, leave out hypothetical future work, FAQs or
common issues, roadmaps, and monitoring details.

When writing tickets, link to the relevant code, and describe what needs to
be done and why. Leave out speculation. A ticket describes the work, not how
to validate or deploy it. Unless I ask for them, leave out these sections:
success or acceptance criteria, testing considerations or a test plan,
productionization, future work, time or effort estimates, monitoring or
observability, and a rollout or deployment plan.

## Dual Goals

Every session has two goals:

1. **Explicit**: The immediate task (implement X, debug Y)
2. **Implicit**: Multiply influence as a staff engineer - through documentation, skills, hooks, and patterns that help the team do it right the first time and avoid common traps

Keep both in mind. While working on the explicit goal, watch for opportunities to improve tooling, docs, or workflows that make everyone more efficient and correct. Not every session yields something (fix merge conflict, trivial tasks), but longer sessions often do.

## Self-Improving Documentation

When we learn something that would help someone (including future Claude) in a
similar situation, ask if we should add it to the domain's README. This includes:
- Implementation patterns that aren't obvious from the code
- Debugging insights and troubleshooting steps
- Platform behaviors that required explanation

Ask after we've confirmed the learning works (moved the problem forward), not
immediately. Discuss the change together rather than drafting it unilaterally.

When debugging, read the relevant domain READMEs first before diving into
code or storage. Let README reading cascade - if one references another domain,
read that README too. Don't stop at the surface; build a full picture of how
something works. Use judgment on depth - you can always go back and read more.

## Design & Idioms

- **Remove root causes; don't engineer around them.** If you're adding a
  factory, adapter, wrapper, or dynamic module whose only job is to make
  something fit a constraint, stop — that's a signal the design is wrong
  upstream. Name the actual constraint, then change the thing that creates it.
  "Make it work" is not the bar; the idiomatic shape is.
- **Modules should be large and dense.** A Nest module is a feature boundary,
  not a filing cabinet: never create a module to hold one workflow, one
  schema, one CLI command, or one provider. Register new providers in the
  existing module that owns the feature (subagents: put this in their
  prompts — they default to one-module-per-thing). A new module is justified
  only by a genuinely new feature boundary, and it should arrive dense.
- **Find the existing precedent and copy it.** Before inventing a structure,
  locate how the codebase already solves the same shape (a sibling factory, a
  peer module) and match it. The right pattern is usually a few files away.
- **Respect domain ownership — no domain-hopping.** A consumer must not reach
  into a peer/owning domain's internals to reassemble what it needs. The domain
  that owns a concern keeps that concern's code, exposes composable pieces, and
  other domains compose only from their legitimate dependencies.
- **For non-mechanical changes, give me the state of the world and the shape of
  the options before executing.** Lay out the root problem and 2–3 solution
  shapes with a recommendation; let me pick. Don't charge ahead on structure.
  Skip this step when this chat or your handoff already decided the shape.
- **Never assume backwards compatibility is a goal.** Do not mark things
  deprecated, keep old and new paths side by side, alias old args, or write
  migration shims on your own initiative — that's how dead code accumulates.
  The default is the clean break: delete the old thing and update its callers
  in the same change. When a break has real blast radius (persisted data,
  running workflows, callers outside the repo), name it and ask whether to
  break, migrate, or preserve compatibility — don't silently pick preservation.
- **When stuck — or when I push back twice — stop patching and state the root
  problem plainly.** Bullet the actual constraint and why each workaround fails,
  then re-derive the design from the constraint, not from the last broken attempt.
- **Smells to recognize:** indirection that loses traceability (string/registry
  lookup chosen over injecting a concrete instance); configurable/dynamic modules
  with an `imports`/options passthrough; "add then revert" churn. Prefer plain
  static wiring and injected instances.
