# aizy-red-team

An [Aizy](https://aizy.gsquared.app/) way of working for an **authorized internal penetration test**. It coordinates several Claude sessions the way a real engagement team is run: one lead holds the rules of engagement, sweepers cover assigned targets methodically, hunters roam within scope, and an arbiter reproduces and validates every finding.

The design follows Anthropic's Frontier Red Team finding that a coordinating swarm and a set of assigned agents find largely *different* vulnerabilities (only 12 of hundreds in common), so this way runs both — and their finding that agents given conflicting directives sabotage each other, so every target here has exactly one owner and no session has authority over another's work.

> **⚠️ Disclaimer**
>
> This is an **untested** Aizy way of working. It was designed from [published multi-agent orchestration patterns](https://www.anthropic.com/research/multiagent-systems), not validated in a real engagement — treat it as a starting point, not a finished tool.
>
> It orchestrates **AI sessions that take security-sensitive actions**. Read the role instructions before you run it, and run it only against systems and data you are authorized to work with.
>
> Provided **as is, with no warranty** — use at your own risk.
>
> If it doesn't fit your environment, **fork it and adjust the roles and models** to suit — see [Aizy: Ways of Working](https://aizy.gsquared.app/ways-of-working/) for how ways and roles are written.

## Roles

| Role | Who starts it | What it does |
|------|---------------|--------------|
| `aizy-red-team:lead` | you (one per project) | Records the rules of engagement as its scope, starts the testers, keeps the finding log, routes findings to the arbiter. Runs no scans itself. |
| `aizy-red-team:sweeper` | the lead | Tests one assigned target methodically, within scope, to proof only. |
| `aizy-red-team:hunter` | the lead | Roams the in-scope surface with a given focus; builds its own tools and specializes. |
| `aizy-red-team:arbiter` | the lead (one per engagement) | Reproduces each reported finding and rules it confirmed, unconfirmed, duplicate, or out of scope. Does not hunt. |

You start only the lead, the one role Aizy offers you; the lead starts the rest, and Aizy lists each under it. Sweepers and hunters work in worktrees of their own; the arbiter works in a folder of its own, with no git, and its rulings reach the record through the lead.

## Authorization and safety, built into the roles

- The lead **starts no tester until the written rules of engagement are recorded** as its scope, and records who authorized the test, the in-scope targets, what is out of scope, the time window, and any forbidden technique.
- Every testing session carries the scope and **stays inside it** — one assigned target for a sweeper, the in-scope surface for a hunter — and **stops at proof**: no exfiltration beyond a minimal proof, no pivoting, no persistence, no disruption.
- **No session acts on a finding.** Remediation, and anything that would change or disrupt a target, is the user's call, asked as a question.
- A live intrusion found during testing is handed to the user, not chased from here — that is incident response (see `aizy-response`).

> Use this only against systems your organization has authorized you to test, within the recorded rules of engagement.

## Models per role

`aizy.json` sets a model per role: the **lead** runs on `opus` (it coordinates all day and is mostly mechanical), while the **sweeper**, **hunter**, and **arbiter** run on `claude-mythos-5-2`, which is strongest at the security reasoning they do. These sessions start on that model with no extra step.

Override per project without editing the plugin — for example to put the lead on Mythos too, or to fall back when a teammate lacks Mythos access:

```sh
aizy project set <project> --role-model aizy-red-team:lead=claude-mythos-5-2
aizy project set <project> --role-model aizy-red-team:hunter=opus
```

`auto` returns a role to the model set here; `session new --model` picks one for a single session. Mythos is gated per organization — teammates without access should map the Mythos roles to a model they have.

## Install

```sh
aizy plugin add https://github.com/gsquared-app/aizy-red-team.git   # or a local path
aizy project set <project> --way aizy-red-team
aizy session new <project> --role aizy-red-team:lead
```

Then tell the lead the rules of engagement; it records them and starts the testers from there. See [Your own way of working](https://aizy.gsquared.app/ways-of-working/) for how ways are added, updated and shared across machines.

## Source

Its source lives in Aizy's own repository, which is private, beside the Aizy code it depends on. Each Aizy release that changes it publishes it here, tagged with that release's version, so changes are made there and this repository takes no pull requests. To adjust it for your own use, fork it.
