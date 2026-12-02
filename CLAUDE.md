# linux-qol

Quality-of-life scripts for Linux and Proxmox (PVE) deployment, used in the
ikt-fag.no lab network at Bleiker vgs.

## Related projects

| What | Where |
|---|---|
| Claude.ai Project "ikt-fag.no" (lab-network documentation, IP plan) | https://claude.ai/project/01a08f7b-1d0d-73a8-981a-9a2f4ccca7f2 |
| GitHub Project board for this repo (issues, milestones, iterations) | https://github.com/users/Pontifex-Programmerer/projects/13 |

Tools in a Claude Code session cannot read the claude.ai Project directly.
GitHub Project 13 can be read with `gh` (for example
`gh project view 13 --owner Pontifex-Programmerer`) when the active `gh` account
has access and the `project` scope.

## Repository layout

| Folder | Contents |
|---|---|
| `pve-rollout/` | `proxy-pool-*.sh`: create, enable and report Nginx HTTP/stream configs for pool domains (`<pool>.bleikervgs.no`) |
| `utilities/` | `change-ip.sh`: set a static IP via netplan on Ubuntu |

Each folder has its own `README.md` with details.

## Working agreements

- Work on a branch and open a pull request against `main`. Do not push to `main` directly.
- The repo owner reviews and merges.
- Explain what scripts and commands do, not just what to run.
