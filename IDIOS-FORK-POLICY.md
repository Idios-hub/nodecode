# Idios-hub/nodecode — Fork Policy

**Status:** Mirror and temporary patch-staging repository only  
**Canonical upstream:** https://github.com/nodecode-ai/nodecode  
**Production consumer:** https://github.com/Idios-hub/viraz

This repository is an organizational fork of upstream Nodecode. It is not a separate IDIOS product, it is not the canonical source of Nodecode, and it is not the default production dependency for Viraz.

## Rules

1. Viraz uses official immutable upstream Nodecode releases and commits by default.
2. Do not depend on this repository's moving main branch, floating tags, or an artifact that cannot be traced to an upstream revision.
3. Keep this fork synchronized with upstream for comparison, compatibility testing, and patch staging.
4. A patch must be minimal, identify its exact upstream base commit, have a named maintainer, and include an upstream PR or a documented reason it cannot be submitted.
5. A fork-only patch may be consumed temporarily only after security/license review, reproducible build, SBOM and NOTICE audit, artifact digest pinning, and an explicit Viraz runtime-lock update.
6. Remove patches after upstream acceptance or supersession. Do not publish replacement Nodecode releases from this fork.
7. Do not change upstream licensing, erase notices, or imply this fork has independent product support.
8. Viraz owns the Nodecode version pin and all decisions about runtime compatibility. IDIOS does not override Viraz's pin.

## Initial supported upstream baseline

- Release: Nodecode v0.1.23
- Commit: 4512b74b29585f9d1260edfc60c444ddaa99037e
- License: MIT
- Canonical policy: https://github.com/Idios-hub/spec/blob/main/docs/architecture/nodecode-supply-chain.md
- Decision: https://github.com/Idios-hub/spec/blob/main/docs/decisions/ADR-0022-nodecode-upstream-and-fork-policy.md

The pin is a compatibility baseline, not evidence that RPC integration or OS isolation is complete. Nodecode has no built-in sandbox; a separate process is not sufficient. Viraz host automation remains disabled until the OS-enforced isolation and broker release gates pass on each supported platform.
