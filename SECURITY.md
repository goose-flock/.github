# Security policy

## Reporting a vulnerability

Please report security problems privately. **Do not open a public issue, discussion or pull request for a vulnerability.**

Use one of these:

- **GitHub private vulnerability reporting:** on the affected repository, open the Security tab and choose "Report a vulnerability".
- **Email:** security@gooseapps.eu

Please include:

- the affected app, package or service, and the version or commit;
- what an attacker can do, and the steps to reproduce it;
- any proof of concept, logs or screenshots;
- whether you want to be credited, and under which name.

## What happens next

- We acknowledge your report within 7 days.
- We investigate, keep you informed of progress and tell you when a fix is released.
- Please give us reasonable time to fix the problem before you disclose it publicly. We will agree a disclosure date with you. If we have not agreed one, please wait 90 days from your report.
- With your permission, we credit you in the release notes or the advisory.

## Scope

In scope:

- the apps in the goose-flock organisation;
- the shared packages in the goose-flock organisation;
- the hosted services these apps and packages talk to on gooseapps.eu and its subdomains (sign-in, sync and the app APIs).

Out of scope:

- builds that Goose Data SRL did not publish (self-built or forked builds), unless the problem is also in our source code;
- denial-of-service through traffic volume, spam and social engineering;
- findings from automated scanners without a demonstrated impact;
- problems in third-party services or libraries that are not specific to our use of them; please report those to their maintainers.

When you test, use your own accounts and data only. Do not access, change or delete other people's data, and do not degrade the service for others. Do not run automated scanners, fuzzers or load tests against our hosted services.

## Bug bounty

There is no bug bounty programme. We are grateful for every report and credit reporters who want it.
