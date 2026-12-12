# Repository profile template

Copy this file to `references/repos/<owner>-<repo>.md` (for example
`references/repos/octo-org-octo-app.md`) for repositories you review often.
The skill loads it automatically when reviewing a PR in that repository.

Keep each rule short, checkable, and backed by a link to the repository's own
documentation, so the profile can be re-verified when conventions change.

```markdown
# <owner>/<repo> review profile

Sources: AGENTS.md, CONTRIBUTING.md, docs/architecture/… (verify at the PR's base commit)

## Commands
- Install: `<frozen-lockfile install command>`
- Targeted tests: `<test command> <files>`
- Build / type check: `<command>`
- Local preview for UI changes: `<dev server command(s)>`

## Invariants
| Invariant | What to check | Source |
|---|---|---|
| <e.g. data access scoping> | <every query filters by tenant/project ID> | <doc link> |
| <e.g. migrations> | <reversible, unique ordering, engine-compatible> | <doc link> |
| <e.g. docs> | <user docs updated with behavior changes> | <doc link> |

## Recurring defects seen in past reviews
- <pattern>: <how to spot it>

## Review etiquette
- <e.g. contributor-facing tone, required labels, draft policy>
```
