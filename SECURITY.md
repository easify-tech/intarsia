# Security policy

## Supported versions

Until 1.0, security fixes are made on the `main` branch and included in the next
release. They are not backported to earlier releases.

| Version              | Supported |
|----------------------|-----------|
| `main`               | Yes       |
| Latest 0.x release   | Yes       |
| Earlier 0.x releases | No        |

## Reporting a vulnerability

**Do not report vulnerabilities in public issues, pull requests, or discussions.**

Report them privately on GitHub: open the **Security** tab of this repository
and select **Report a vulnerability**.

Please include:

- the affected version or commit, and the platform;
- the impact, and what an attacker needs to achieve it;
- steps to reproduce, or a proof of concept;
- the relevant configuration;
- a suggested fix or workaround, if you know one.

Use synthetic data and remove credentials, hostnames, and personal data from
logs and configuration files.

## What to expect

| Step                                     | Target  |
|------------------------------------------|---------|
| Acknowledgement of the report            | 7 days  |
| Initial assessment                       | 14 days |
| Fix or mitigation, and public disclosure | 90 days |

Intarsia is maintained on a best-effort basis. These are targets, not
commitments: a response or a fix may take longer or may not be provided. The
project does not offer a bug bounty.

## Coordinated disclosure

Please keep the vulnerability private until a fix is released or 90 days have
passed since the report, whichever comes first. If more or less time is needed,
for example, because the vulnerability is already being exploited, propose
another date in the report or its private discussion.

Confirmed vulnerabilities are normally published as GitHub security advisories
that list the affected versions, the fixed version, and any workarounds. A CVE
identifier may be requested when appropriate. Reporters are credited unless they
prefer to remain anonymous.

## Scope

This policy covers the code in this repository. Report vulnerabilities in
third-party dependencies to their maintainers. If the way Intarsia uses a
dependency makes it exploitable, report that here as well.

## Research guidelines

Test only systems and data that you own or have permission to use. Avoid privacy
violations, data loss, and service disruption. This policy does not authorize
testing of systems operated by third parties.

## No warranty

Intarsia is provided "as is", without warranties or conditions of any kind, as
stated in the [Apache License 2.0](LICENSE). Nothing in this policy creates a
warranty, a support obligation, or any liability beyond the terms of that
license.
