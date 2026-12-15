# LocalMaster: handoff

Holds only what stays true. Open work: GitHub Issues (`gh issue list`).

- Run: `make dev`. Package: `make app`, then open
  `apps/desktop/src-tauri/target/release/bundle/macos/LocalMaster.app`. Tests: `make test`.
- Decisions: `docs/decisions/`. Engine contract: `packages/shared/api-contract.md`. Design law for
  UI work: `.design/localmaster-desktop.md`.
- Distribution: DistroKid has no public API, so a release-ready export profile was chosen over
  becoming a distributor (2026-07-05, `docs/research/2026-07-05-distribution-landscape.md`).
  Revisit aggregator APIs only with a decision brief if LocalMaster becomes a product.

## Standing rules

- Never say "AI mastering": it is deterministic, analysis-driven DSP.
- Reference-matching changes are spec-only; never read the GPL source (ADR 002).
- UI and theme changes need rendered-screenshot verification.
- The engine is loopback-only with an app-origin CORS allowlist; do not loosen it.
