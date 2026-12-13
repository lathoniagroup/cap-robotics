# cap-robotics

Capability robotics: evidence and checks that unlock it in the readiness engine.

| | |
|---|---|
| Sector | Robotics |
| Kind | capability |
| Default project type | `capability-unlock` |
| Risk tier | high |
| Physical impact | yes |
| Unlocks in phase | Operational |

## Systems in this repository

- `robotics.gantry`: Pruning gantry on the rail corridor

## What every pull request here must pass

- Readiness evidence is complete and current (capability-unlock)
- Assurance sign-off (capability-unlock)
- Independent safety review (capability-unlock)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/cap-robotics/security/advisories/new), never to an issue.
