# TEXT OFF source handoff and release gate

## Current handoff

The ChatGPT-prepared source archive is named `TEXT_OFF_v0.27.83_backend_ci_handoff.zip`.

- SHA-256: `c29c00337e8ba3b724f4be47d3b149b0dc1b56ba35c4c41fc9484ebbff27fb39`
- Archive integrity: checked successfully.
- Contract tests in the prepared workspace: 136 passed.
- Static dependency-manifest check: passed.
- Static migration-order audit: passed (13 migrations; this is not a live PostgreSQL migration run).
- Release-package structure/version/runtime-boundary checks: passed.

The archive is a handoff artifact outside this repository. It has **not** been imported into this GitHub branch by this commit.

## Release blockers that remain

1. Import the actual source tree from the handoff archive into this repository.
2. Add and commit a server package lockfile, then install dependencies in CI.
3. Run Prisma validation/generation and apply migrations against a real PostgreSQL test service.
4. Run backend build and PostgreSQL integration tests in GitHub Actions and fix any failures.
5. Build and test the Flutter Android application with the Android workflow; verify the resulting APK and checksum.
6. Implement and independently review a production-qualified Signal-compatible end-to-end encryption provider. The current mobile provider boundary is an interface, not a completed production cryptographic implementation.
7. Keep payment/subscription features disabled until provider configuration, webhook verification, and end-to-end tests are complete.

## Runtime boundary

GitHub is build and delivery infrastructure only. The TEXT OFF app runtime must not depend on GitHub APIs or GitHub credentials.

## Status

This document is a transparent handoff checklist, not a declaration of production readiness. No APK, live database integration pass, or production E2EE qualification is claimed by this commit.
