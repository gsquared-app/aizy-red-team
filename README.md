# aizy-pentest

An [Aizy](https://aizy.gsquared.app/) way of working for an **authorized internal penetration test**. It coordinates several Claude sessions the way a real engagement team is run: one lead holds the rules of engagement, sweepers cover assigned targets methodically, hunters roam within scope, and an arbiter reproduces and validates every finding.

The design follows Anthropic's Frontier Red Team finding that a coordinating swarm and a set of assigned agents find largely *different* vulnerabilities (only 12 of hundreds in common), so this way runs both — and their finding that agents given conflicting directives sabotage each other, so every target here has exactly one owner and no session has authority over another's work.

## Roles

| Role | Who starts it | What it does |
|------|---------------|--------------|
| `aizy-pentest:lead` | you (one per project) | Records the rules of engagement as its scope, starts the testers, keeps the finding log, routes findings to the arbiter. Runs no scans itself. |
| `aizy-pentest:sweeper` | the lead | Tests one assigned target methodically, within scope, to proof only. |
| `aizy-pentest:hunter` | the lead | Roams the in-scope surface with a given focus; builds its own tools and specializes. |
| `aizy-pentest:arbiter` | the lead (one per engagement) | Reproduces each reported finding and rules it confirmed, unconfirmed, duplicate, or out of scope. Does not hunt. |

## Authorization and safety, built into the roles

- The lead **starts no tester until the written rules of engagement are recorded** as its scope, and records who authorized the test, the in-scope targets, what is out of scope, the time window, and any forbidden technique.
- Every testing session carries the scope and **stays inside it** — one assigned target for a sweeper, the in-scope surface for a hunter — and **stops at proof**: no exfiltration beyond a minimal proof, no pivoting, no persistence, no disruption.
- **No session acts on a finding.** Remediation, and anything that would change or disrupt a target, is the user's call, asked as a question.
- A live intrusion found during testing is handed to the user, not chased from here — that is incident response (see `aizy-incident`).

> Use this only against systems your organization has authorized you to test, within the recorded rules of engagement.

## Install

```sh
aizy plugin add https://github.com/<your-org>/aizy-pentest.git   # or a local path
aizy project set <project> --way aizy-pentest
aizy session new <project> --role aizy-pentest:lead
```

Then tell the lead the rules of engagement; it records them and starts the testers from there. See [Your own way of working](https://aizy.gsquared.app/ways-of-working/) for how ways are added, updated and shared across machines.
