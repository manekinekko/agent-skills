# General review checklist

Defect patterns that recur across projects. Use it for every review, together
with the repository profile (see `SKILL.md` §0). Examples come from real
review findings; adapt names to the project under review.

## Repository conventions (derive per project)

- Read `AGENTS.md`/`CLAUDE.md`, `CONTRIBUTING.md`, the PR template, CODEOWNERS
  and architecture docs at the PR's **base** commit, and turn their rules into
  checks (domain ownership, auth boundaries, data scoping, migrations,
  docs/changelog, license headers, generated files, dependency notices).
- Lockfiles resolve to the project's public registry with strong integrity
  hashes; flag unrelated registry or integrity rewrites.
- New paths are covered by CI triggers and filters; workflow actions follow the
  project's pinning policy.
- Data migrations are reversible, uniquely ordered against the base branch,
  and compatible with the production database engine.

## Recurring correctness patterns

- **Attempt scoping.** Writes triggered by asynchronous work (job
  completion, evaluation results, webhooks, background reports) must filter by
  the **attempt** or job execution ID, not only by the parent entity ID. Otherwise a delayed
  result from attempt A overwrites attempt B after a retry.
- **Stale async writes.** Validators and background jobs that read a value,
  wait, and then write a result need a revision guard (compare-and-set on the
  revision they validated). Check manual, scheduled and background writers,
  including error paths, and caches that can serve pre-edit values.
- **Crash recovery and claims.** A "processing" claim or a persisted
  "triggered" marker written before the side effect must be recoverable if the
  process dies in between (lease expiry, reclaim or outbox).
- **Batch scans.** A limit applied before an eligibility check, with no
  cursor, starves later candidates.
- **Unbounded waits.** Pools and SDK calls need deadlines on every stage
  (session creation, send acknowledgement, process exit). Keep a killable
  handle until a child process actually exits.
- **Async HTTP listeners.** Anything that can throw before the `try` block
  (for example `new URL(req.url, base)` with a raw `//` target) becomes an
  unhandled rejection that can terminate the process.
- **Credential failure classification.** Treat `Unauthorized`, `Forbidden` and
  `invalid token` consistently wherever credentials are invalidated.
- **Single source of truth.** Versions, IDs and names declared in
  manifests or configuration files must match the runtime constants.
- **Soft delete and restore.** Check overlap with existing cascades on `main`
  and the provenance needed to restore only what the operation deleted.
- **Upgrades preserve state.** Deployment and bootstrap upgrades (for example Helm) must keep previous
  overrides (`--reuse-values` semantics) and must not disable components the
  user skipped in this run.

## Containers, scripts and deployment

- Dockerfile `ARG` and per-`RUN` variables do not reach runtime. Removing an
  `ENV` can silently change agent runtime behavior (for example the npm
  registry on restricted networks).
- Default unit tests must not require Docker, Compose, Podman or the network;
  put those in integration checks.
- Documentation commands must target the active runtime (for example the
  running Podman machine, not the first one listed) and measure what they
  claim (free filesystem capacity vs. reclaimable objects).
- Readiness vs. liveness probes, rollout strategy and migration ordering in
  deployment manifests; render templates locally (for example `helm template`),
  never install or apply them against a live cluster.

## Security lens

- Authorization and IDOR on every new or changed route; project scoping.
- Injection: NoSQL operator objects in request bodies, path traversal (archive
  extraction and symlinks), command injection in scripts, SSRF in
  user-supplied URLs.
- Secrets: never logged, returned or projected in responses; consistency
  between the secret store and the database records that reference it.
- DoS: unbounded reads, arrays or memory; missing timeouts.
- Prompt-injection boundaries for user-controlled text reaching an AI.
- New network listeners: who can reach them in the checked-in deployment, and
  what privilege that adds compared with the base.
- Classify every candidate as **confirmed introduced**, **pre-existing
  hardening note** or **rejected**, with the reasoning.

## Tests

- Assertions strong enough to fail on the bug (for example a negated
  `arrayContaining([a, b])` passes when only one forbidden item is present; use
  separate `not.toContain` checks).
- Fixtures that simulate outcomes instead of exercising the real behavior.
- Tests that assert the defect (for example a compatibility test that locks in
  a changed metric meaning).

## UI and UX

- Edit drafts: snapshot on Edit, keep dirty drafts on background refetch,
  discard on Cancel.
- Mutations show failures, keep the draft and reconcile server state.
- Responses that replace cached detail documents include every projected field.
- Distinguish "not set" from "unable to read" in degraded states.
- Copy is accurate (no contradictory defaults); help text is linked with
  `aria-describedby`; the CTA count matches the real backend effect.
- Follow the repository's own UI conventions (design system, shared
  primitives, accessibility rules).
