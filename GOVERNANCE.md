# Governance

This document describes how decisions are made in Intarsia and who
makes them.

Intarsia is a founder-led project. The model is intentionally simple
and is expected to change as the community grows.

## Roles

| Role            | Responsibilities                                                                           |
|-----------------|--------------------------------------------------------------------------------------------|
| **Contributor** | Opens issues, proposes changes, reviews pull requests, or helps others.                    |
| **Maintainer**  | Reviews and merges changes, and triages issues within an agreed scope.                     |
| **Owner**       | Sets the direction, appoints maintainers, approves releases, and makes the final decision. |

The owner is the founder of the project, who is currently also its
only maintainer. This is a project role; it does not refer to the
GitHub organization that hosts the repository.

## Decision-making

Decisions are made in the open, in issues and pull requests.

**Routine changes**, such as bug fixes, tests, and documentation, need
the approval of a maintainer.

**Significant changes** start with an issue and need the approval of
the owner. A change is significant if it affects:

- public interfaces or the behavior users rely on;
- the format of stored data;
- the architecture or the direction of the project;
- the license or this document.

The issue should describe the problem, the proposed solution, the
alternatives considered, and the impact on existing users. The
decision and its reasoning are recorded in the same issue.

### Resolving disagreements

Participants first look for consensus, preferably based on evidence
such as a test, a reproducible example, or a measurement. If they
cannot agree, the owner makes the final decision and explains it.

A decision can be reopened when new information becomes available.

### Exceptions

Vulnerabilities are handled privately under the
[Security Policy](SECURITY.md). Conduct issues are handled under the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Becoming a maintainer

Contributors may ask to become a maintainer or be invited by the
owner. The owner considers:

- a history of quality contributions;
- careful and constructive reviews;
- reliability in following through on work;
- adherence to the Code of Conduct.

There is no fixed number of contributions that grants the role. The
owner and the new maintainer agree on the scope, and only the access
needed for it is granted.

Maintainers may step down at any time. The owner may remove access
after prolonged inactivity, a breach of trust, or a violation of the
Code of Conduct.

## Releases

Releases are approved by the owner and may be prepared by any
maintainer. There is no fixed release schedule. Breaking changes may
occur in any release before 1.0.

## Sponsorship

Sponsors may suggest priorities and fund work. Sponsorship does not
grant decision-making rights, merge access, guaranteed delivery
dates, or support. Sponsored changes follow the same process as any
other change.

## No obligations

Everyone takes part voluntarily and on a best-effort basis. This
document creates no contractual, support, or maintenance obligations.
Intarsia is provided under the terms of the
[Apache License 2.0](LICENSE).

## Changes to this document

Changes are proposed in a pull request and approved by the owner.
