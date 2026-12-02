# Security Policy

## Reporting a security vulnerability

Please report suspected security vulnerabilities in Foreman by email to [foreman-security@googlegroups.com](mailto:foreman-security@googlegroups.com).
This is a private address for the Foreman security team.
Please do not report vulnerabilities through public issues, pull requests, forums, or social media.

If the issue relates to a particular plugin, mention the plugin in the email so the report can be routed to the most authoritative source.

The Foreman project treats newly reported issues as private while they are evaluated.
Please allow the security team to assess and coordinate a fix before sharing the details publicly.

## What to include

To help the team assess and reproduce the issue, include as much of the following as you can:

- **Title:** A concise summary of the vulnerability.
- **Impacted project or component:** Include a link or identify the Foreman component or plugin involved.
- **Reporter details:** Your name or handle and affiliation, if you would like to be credited.
- **Vulnerability description:** Technical details and the potential impact.
- **Affected versions:** Known affected versions and, if known, the first fixed version.
- **Reproduction steps:** A minimal example or steps to reproduce the issue.
- **Impact assessment:** Any known prerequisites, exploit scenarios, or severity considerations.
- **Suggested fix:** A proposed remediation, if you have one.
- **Disclosure status:** Whether the issue has been shared elsewhere or published, and any plans for disclosure.

## Response and disclosure

The Foreman team will endeavour to resolve high-severity issues in the current stable release and lower-severity issues in the next major release.
The project does not publish a guaranteed response time.

After evaluation, low- and medium-severity issues may be made public.
High-severity issues are handled under an embargo while a fix is prepared.
When a release containing a fix is available to users, the issue will be announced on the [Foreman security page](https://theforeman.org/security.html) and in the **Release Announcements** category of the Foreman community forums.
Researchers will be credited if they wish.

## Supported releases and backports

The Foreman project typically supports one major (`x.y`) release at a time.
High-severity issues may also be fixed in the previous release if it was only recently superseded. Security fixes for other older releases are not guaranteed.

## Security advisories

Published Foreman advisories and additional details about the project's security process are available on the [Foreman security page](https://theforeman.org/security.html).
