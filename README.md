# Errlyorbit — public issue tracker

Welcome. This repository is the **public issue tracker** for
[Errlyorbit](https://errlyorbit.com), a self-hosted, Sentry-protocol-
compatible error tracker, cron heartbeat monitor, and uptime checker.

The source code itself is **not** in this repository. Errlyorbit is
distributed as a Docker image:

- **Docker Hub:** [`errlyorbit/errlyorbit`](https://hub.docker.com/r/errlyorbit/errlyorbit)
- **Install guide:** https://errlyorbit.com/install
- **License:** [Business Source License 1.1](./LICENSE), converting to
  Apache 2.0 on 2030-05-09. See https://errlyorbit.com/license.

## I want to…

| | Where to go |
|---|---|
| **Report a bug** — something's broken or behaves unexpectedly | [New bug report](../../issues/new?template=bug_report.yml) |
| **Request a feature** — something's missing | [New feature request](../../issues/new?template=feature_request.yml) |
| **Ask a question** — "is this expected?", "how do I configure X?" | [Discussions](../../discussions) |
| **Report a security vulnerability** | **Do not** open a public issue — see [SECURITY.md](./SECURITY.md) |
| **Read existing reports** | [Issues tab](../../issues) · [Project board](../../projects) |
| **See what's planned** | https://errlyorbit.com/roadmap |
| **See what's shipped** | https://errlyorbit.com/changelog |

## Before you open an issue

1. **Search [existing issues](../../issues?q=is%3Aissue) and
   [Discussions](../../discussions)** — your problem may already have an
   answer.
2. **Have your version number handy.** It's in the app footer and in
   `GET /api/health/`. Without it we can't tell whether the bug is in
   your build or a release we've already fixed.
3. **Have logs ready.** `docker compose logs --tail=500 app worker`
   from the time of the incident. Redact any tokens / DSNs / PII.
4. **Be reproducible.** "It crashed once last week" is hard to act on;
   "every POST to `/api/.../envelope/` larger than 5 MB returns 500" is
   actionable. Use the issue template fields — they exist for a reason.

## Pull requests

We don't accept pull requests in this repository — the Errlyorbit source
lives in a separate, private repository. If you have a code change in
mind, **open a feature request issue** describing what you'd build.
We'll discuss it there; if it lands, you'll be credited in the
[changelog](https://errlyorbit.com/changelog).

This is a deliberate trade-off: keeping source closed in v0.x lets the
maintainer iterate fast on schema and APIs without a public-API
backwards-compatibility commitment. The plan is to open the source
once the v1.0 surface is stable.

## Response expectations

This is a small project. Issues are triaged on a **best-effort basis**
— typically within a few business days. There is **no enterprise SLA**.
If you need that level of guarantee, you can [contact licensing](https://errlyorbit.com/contact)
about a commercial support arrangement.

## Code of conduct

By participating in this repository you agree to abide by the
[Contributor Covenant](./CODE_OF_CONDUCT.md). In short: be excellent
to each other, no harassment, focus on the technical merits.

## License of this repository

The contents of *this* repository (issue templates, README, security
policy) are released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) —
public domain dedication. Errlyorbit itself is BSL 1.1; that license
ships with the Docker image and is reproduced in [LICENSE](./LICENSE)
here for reference.
