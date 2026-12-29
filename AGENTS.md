# Nodecode Fork Agent Guide

## 1. Repository identity
Idios-hub/nodecode is an organizational fork of the official Nodecode project (canonical upstream: nodecode-ai/nodecode). This repository is a mirror and temporary patch-staging area for Viraz compatibility work. It is not an IDIOS product, not an independently maintained agent runtime, and not the default production dependency for Viraz.

The upstream project is a self-modifying agent runtime implemented around SBCL/Common Lisp. Its gateway, CLI, session, provider, Cell, and runtime behavior belong to upstream Nodecode.

## 2. Source-of-truth and dependency policy
- Canonical source and releases are owned by https://github.com/nodecode-ai/nodecode.
- Viraz consumes immutable official upstream releases/commits by default.
- Viraz, not this fork and not IDIOS, owns the Nodecode version pin and compatibility decision.
- Never make Viraz depend on this fork's moving main branch, floating tags, or an artifact that cannot be traced to an exact upstream revision.
- Keep this fork synchronized with upstream unless a narrowly scoped, explicitly approved patch is being staged.
- Do not publish independent Nodecode releases from this fork or imply independent product support.
- Do not change upstream licensing, copyright notices, attribution, or security disclosures.

## 3. Permitted work
Normal work in this repository is limited to:
1. Mirroring and synchronizing official upstream history.
2. Comparing an exact upstream revision against the selected Viraz compatibility baseline.
3. Staging a minimal, temporary patch when a concrete Viraz integration blocker is demonstrated.
4. Recording patch provenance, rationale, test evidence, upstream submission status, and removal condition.
5. Maintaining this fork policy and documentation that explains the fork's limited role.

Do not add Viraz product features, assistant policy, permissions, memory, UI, host broker, or an alternative RPC implementation here. Those belong in Viraz.

## 4. Patch admission requirements
A fork-only patch is exceptional and must:
- Identify the exact upstream base commit and affected upstream files.
- Explain the concrete incompatibility/blocker and why a Viraz-side adapter cannot solve it.
- Be minimal and isolated from unrelated refactors.
- Have an identified maintainer and linked Viraz Issue.
- Include focused regression tests and the relevant upstream test suite evidence.
- Include a corresponding upstream PR, or a written reason why submission is not possible.
- Receive security and license review.
- Preserve upstream notices and license terms.
- Have reproducible build provenance, SBOM/NOTICE audit, and artifact digest pinning before any temporary consumption.
- Be explicitly selected in Viraz's runtime lock/configuration; no implicit fork adoption.
- State its removal condition and be removed after upstream acceptance or supersession.

A patch is not production-ready merely because it compiles or passes local tests.

## 5. Security and trust
Nodecode runs with the authority of its operating-system process and does not provide a built-in sandbox. A separate process, Cell manifest, working directory, prompt instruction, or allowlist is not a security boundary.

- Do not weaken upstream security behavior or hide known limitations.
- Treat model output, Cells, imported content, provider responses, and RPC payloads as untrusted.
- Do not add host-operation privileges or Viraz-specific policy decisions to Nodecode.
- Do not place credentials, user files, or personal workspace data in fixtures, commits, logs, or issue comments.
- Viraz must enforce its own policy/broker boundary and OS isolation; this fork cannot be treated as a substitute for those controls.
- No real model-driven Nodecode session or host automation may be run on an OS until Viraz's required isolation proof passes for that OS. Any earlier protocol feasibility work must use a disposable restricted environment with no user files, secrets, writable personal workspace, or unrestricted network.

## 6. Upstream compatibility and protocol work
When examining Nodecode behavior:
- Pin every claim to an exact upstream commit or release.
- Prefer documented public CLI/RPC/Cell contracts over internal implementation details.
- Record protocol version, message/frame semantics, event durability, replay behavior, cancellation, process lifecycle, and compatibility caveats.
- Do not assume a CLI command, schema file, or internal Lisp function is a stable public API without upstream evidence.
- Do not reinterpret a command-admission response as completed work.
- Keep protocol compatibility fixtures in the consumer (Viraz) when they describe Viraz's expectations; only patch upstream protocol behavior here when a justified upstream defect requires it.

## 7. Source changes and coding conventions
If an approved patch is staged:
- Follow the upstream language, formatting, naming, module, and test conventions in the exact pinned revision.
- Keep changes idiomatic to the affected upstream subsystem; do not introduce a new framework or build system for the fork.
- Preserve public interfaces unless the patch explicitly addresses a documented compatibility defect.
- Avoid broad reformatting, renaming, or unrelated cleanup that makes upstream synchronization difficult.
- Keep commits small and easy to compare/rebase onto upstream.
- Add regression coverage for the changed behavior and run the relevant upstream checks.
- Never claim the full upstream test suite passed if only focused tests ran.
- Record exact SBCL/runtime/tool versions and commands where reproducibility matters.

## 8. Synchronization and maintenance
- Compare upstream tags/commits before syncing; do not blindly overwrite an active patch branch.
- Keep upstream history and attribution intact.
- Resolve conflicts with a minimal diff and re-run affected tests.
- Remove temporary patches promptly after upstream acceptance.
- Keep the fork policy, patch inventory, and Viraz pin references accurate.
- If no active patch exists, prefer a clean mirror over speculative modifications.

## 9. Change review checklist
Before merging any change, confirm:
- It belongs in the fork rather than Viraz or IDIOS.
- The upstream base commit is exact and recorded.
- The patch is minimal, justified, and linked to a Viraz Issue.
- License/NOTICE and security implications are reviewed.
- Tests and toolchain evidence are truthful.
- No secret, personal data, or unsafe artifact is committed.
- Viraz's pin is not silently changed.
- Upstream submission/removal plan is recorded.

## 10. Repository workflow
Use focused branches and pull requests for any patch. Never force-push over upstream history or overwrite an active staging branch without reviewing it. Do not treat this repository's CI as proof that Viraz integration or OS isolation is secure. The canonical fork policy is IDIOS-FORK-POLICY.md; the cross-product supply-chain baseline is maintained in Idios-hub/spec.
