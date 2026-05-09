# Contributing

Thanks for thinking about contributing to Errlyorbit. This page explains
the trade-offs of how this project is set up and the realistic ways to
help, given that the source code lives in a separate, currently private
repository.

## TL;DR

| You want to… | Do this |
|---|---|
| Report a bug | Open a [bug report issue](../../issues/new?template=bug_report.yml) |
| Suggest a feature | Open a [feature request issue](../../issues/new?template=feature_request.yml) |
| Ask a question | Open a [Discussion](../../discussions) |
| Send code (fix / feature / refactor) | Open a feature request issue describing the change. **PRs are not accepted in this repo.** |
| Report a security vulnerability | See [SECURITY.md](./SECURITY.md). Do **not** open a public issue. |

## Why pull requests are not accepted

The Errlyorbit source lives in a separate, private repository. v0.x is
iterating fast on schema and APIs and we don't want to commit to a
public-source backwards-compatibility surface yet. The plan is to open
the source once the v1.0 surface is stable.

Until then: we still credit external contributors. If you scope a
feature, write a spec, or beta-test a release, you'll appear in the
[changelog](https://errlyorbit.com/changelog).

## What makes a great bug report

The [`bug_report.yml`](./.github/ISSUE_TEMPLATE/bug_report.yml) template
already enumerates the fields. Things that move a bug from **`needs-triage`**
to **`accepted`** fastest:

- **A reproducible test case.** "It crashed once" is hard to act on;
  "every POST larger than 5 MB returns 500, here's the curl" is shippable.
- **Version + Docker tag.** Visible in the app footer and at
  `GET /api/health/`. Without it we can't tell whether your bug is in a
  release we've already fixed.
- **Logs from the time of the incident.** `docker compose logs --tail=500
  app worker`. **Redact tokens / DSNs / PII before pasting.**
- **A theory.** "I think it's because the worker doesn't release the
  pg-boss lock when the envelope fails to parse." We don't need you to
  be right — but a hypothesis usually contains the half of the
  reproduction that's still in your head.

## What makes a great feature request

- **Lead with the user-facing problem,** not the implementation.
  "I want to filter issues by environment" is better than
  "add an `env` query parameter."
- **Check the [roadmap](https://errlyorbit.com/roadmap)** before filing.
  Some things (session replay, distributed tracing, full APM) are
  deliberately out of scope; those requests get closed as `wontfix`
  with a pointer to a tool that *is* in that scope.
- **Mention what you've tried.** Workarounds, third-party tools,
  manual processes — they help us understand whether the feature is
  blocking or nice-to-have.

## Discussions vs Issues

- **Discussion** = open-ended question, opinion, design exploration,
  "has anyone tried…", "is this expected?".
- **Issue** = something concrete to fix or build, with a clear
  definition of done.

If you're not sure, open a Discussion. We move it to an Issue if it
turns out to be one.

## Triage SLA

This is a small project. Issues are triaged on a **best-effort basis**,
typically within a few business days. There is no enterprise SLA — see
[README → Response expectations](./README.md#response-expectations).
Critical issues (security, data loss, ingest down for a known release)
are handled out-of-band and faster.

## Ways to help that aren't filing issues

- **Try a release before it ships.** When a `vX.Y.Z-rc.N` tag lands in
  the [changelog](https://errlyorbit.com/changelog) and an issue here
  asks for testers, run it against your data and report back.
- **Improve the docs.** errlyorbit.com is open to typo / clarity reports
  via issues here — file with a `[docs]` prefix in the title.
- **Sponsor.** Sponsorships aren't enabled today; if that changes,
  it'll be announced in a Discussion.

## Code of conduct

By participating you agree to abide by the
[Contributor Covenant 2.1](./CODE_OF_CONDUCT.md). In short: be
excellent to each other.
