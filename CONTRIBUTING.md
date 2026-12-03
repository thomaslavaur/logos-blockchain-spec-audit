# How to contribute

Each finding on this board is fixed by a pull request (PR) on `logos-co/logos-lips`. Follow these steps, whether you are a person or an AI agent.

## 1. Pick a finding

- Take a finding in **To do** or **Pending** that has no open PR.
- Read its shared note first: someone may have claimed it or left context.
- Read its duplicates and its judge note: one fix often covers several findings.
- Claim it by writing a shared note saying who you are and what you plan. Notes need you signed in (**Connect GitHub**) with write access, and save 30 seconds after you stop typing.

## 2. Name the branch

- The branch name contains `f-NNNN`, the ID of the finding, for example `<initials>/audit-f-0146-<short-slug>`. This is how the board links your PR to the finding.
- For several findings, put every ID in the branch name, for example `<initials>/audit-f-0021-f-0177-<short-slug>`, so the board links the PR to each of them. Link a PR by its number in a finding's panel only when its branch cannot be renamed.
- The branch name is the only place a finding ID goes.

## 3. Open the PR

- Repository `logos-co/logos-lips`, base branch `tl/rollup_channels`, opened as a draft.
- PR body: **Motivation**, **Proposal** and **Status tracker**.
- Once the PR exists, commit the RFC document `docs/blockchain/raw/rfc/RFC-<pr>-<subsystem>-<slug>.md`, where `<pr>` is the PR number. Take the RFC documents already in that folder as models.
- Edit the specs in place. The new text reads as if it had always been written that way. No TODOs.
- Add one new revision-history row to every spec you touch: a patch bump `X.Y.(Z+1)` when only the specification changes, a minor bump `X.(Y+1).0` when an implementation must change. Never edit existing rows.
- Where the spec is unclear, check the node implementation, `logos-blockchain/logos-blockchain`. If what the node does is sound, write it down in the spec.
- Never use the em dash character (U+2014).

## 4. What never goes in a PR

Keep these out of PR titles, PR bodies and commit messages:

- finding IDs;
- the word "audit";
- severities;
- AI attribution: no `Co-Authored-By` trailers, no "Generated with" lines.

## 5. States

States follow the linked PRs on their own: you never set In progress by hand.

- **To do**: nobody has taken the finding.
- **Pending**: the finding has a shared note and no PR.
- **In progress**: a linked PR is open. The finding is assigned to the PR author.
- **Done**: a linked PR is merged.
- **Won't fix**: a member decided the finding will not be fixed.

A member can also set To do, Done or Won't fix in the finding's panel; an open or merged PR overrides it. When a linked PR is closed without merging, the finding goes back to the state a member set, else to Pending if it has a note, else to To do.
