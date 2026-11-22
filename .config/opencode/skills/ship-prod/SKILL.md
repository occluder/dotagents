---
name: ship-prod
description: >-
  Use when the user says "push and deploy", "deploy", "ship it", "update prod",
  "restart <app>" or otherwise wants a project they are working on in this repo
  to go live on the production VPS. Each project has an Ansible
  playbook on the server under /root/playbooks/updates/ that pulls from GitHub,
  builds, and restarts the production service. Also use for read-only ops on
  that server (logs, service status, docker) via the Hermes peer channel.
version: 2.0.1
license: MIT
tags:
  - deploy
  - vps
  - ops
  - ansible
  - playbooks
  - hermes
allowed-tools:
  - Bash(hermes peer *)
  - Bash(git *)
  - Bash(hermes chat *)
---

# Deploy playbooks on the VPS

Production is driven by Ansible playbooks in
`/root/playbooks/updates/`. Each playbook is `hosts: localhost`, runs as root,
and does the whole cycle for one app: `git pull` from GitHub, build, restart the
systemd unit — **but only when the pull actually changed something**.

So "push and deploy" is two steps you own end to end: get the code pushed to the
branch the playbook reads, then run that one playbook through the VPS agent, then
prove the service is up on the commit you pushed.

## The channel

One command reaches the VPS agent (full root shell, its own skills and memory):

```
hermes peer dm vps "<task>"
```

You are not opening a shell — you are handing a job to an operator. Write the
task so it can act without your context: name the exact playbook path, the
command to run, what to paste back, and what is off-limits.

## Playbook index

There is one `*.yml` per app, and the set grows. Discover it; do not trust a list
baked into this skill:

```
hermes peer dm vps "Read-only. List /root/playbooks/updates/ and, for each playbook, its repo: and version: lines. Do not change anything."
```

Every playbook is one of two shapes:

- **your app** — `git pull` from your repo, build, restart the matching unit;
- **upstream artifact** — pull a published container image or release binary.
  Not your working tree, so a "deploy" there only makes sense when a new image
  or release exists.

Match by the app you are working on, not by folder name. Exactly one candidate or
you ask the user which one — never guess, never run more than one.

## 1. Preflight (local, before touching the server)

- Read the playbook's own expectations instead of assuming: `repo:` and
  `version:` inside the playbook are the source of truth. Known trap — a local
  `origin` can name a different repo than the URL the playbook pulls (renamed
  repos still redirect on GitHub, so the deploy works anyway); check the push
  landed on the branch the playbook reads rather than trusting the name match.
- Working tree must be clean and the commit must exist on the remote branch the
  playbook pulls: `git status --porcelain` empty, `git log origin/<branch>..HEAD`
  empty. Anything unpushed simply is not in the deploy — the playbook only ever
  pulls from GitHub.
- Commit/push only because the user asked to push and deploy. If the tree is
  dirty, stop and show them what is uncommitted; do not invent a commit message
  and do not `--force` anything.

## 2. Run one playbook

```
hermes peer dm vps "Deploy <app>. Run exactly: ansible-playbook /root/playbooks/updates/<file>.yml — do not edit the playbook or run any other playbook. Then paste: the full PLAY RECAP, systemctl status <unit> --no-pager -n 5 (for a container-based app: docker ps --filter name=<container>), and git -C ~/github/<repo> rev-parse --short HEAD."
```

Facts that make this work: `ansible-playbook` (core 2.16.3) is on root's PATH,
no inventory is needed for `hosts: localhost`, and the git pulls authenticate
with a passphrase-less deploy key already mapped in root's `~/.ssh/config` — so
no ssh-agent setup step is needed. Do not run a shell-environment bootstrap
playbook as part of a deploy; those only set interactive-shell variables.

A dotnet build deploy takes 30–180 s. Give the bash call a generous timeout
(≥300000 ms), or for anything longer use the async form:

```
hermes peer run vps --idempotency-key deploy-<app>-<sha> < task.txt
hermes peer status vps <run_id>
```

## 3. Prove it

Success is three facts quoted from the remote agent, never inferred from an exit
code:

1. the recap shows `changed>=1` (or an explicit "already up to date" you can see),
2. `systemctl is-active <unit>` is `active` and the journal tail has no new errors,
3. the deployed `rev-parse --short HEAD` equals the SHA you pushed.

The playbooks gate everything after the pull on `git_result.changed`. A recap of
`ok=1 changed=0` with `skipping: Build` means **nothing was deployed** — the
commit never reached the branch being pulled, or it was already live. Say that
plainly instead of reporting a deploy.

If the unit is not active after the restart, that is an incident: report it
immediately with the journal tail, and do not "try again" by re-running the
playbook without saying so.

## Guardrails

- One playbook per deploy. Never the run-everything wrapper script — it deploys
  every service on the box.
- No editing playbooks during a deploy. If a playbook is wrong, quote the wrong
  part and stop.
- No force pushes, no branch rewrites, no `git reset` on the server, no touching
  the network layer or anything outside the app's own unit.
- Playbooks pinned to an upstream project deploy published artifacts, not your
  working tree: a "deploy" only makes sense there when a new image or release
  exists.
- Never put secrets in the task text; the server has its own per-app `.env` and
  config files.
- If the peer channel is down (`Connection refused` / timeout on the peer port),
  report it. Do not SSH in and run the playbook by hand unless the user
  explicitly asks — a deploy is the operation you do not improvise.

## Read-only ops (same channel)

```
hermes peer dm vps "Read-only. Show: systemctl status <unit> --no-pager -n 20 and the last 50 lines of its journal. Do not change anything."
```

Logs of past deploys: `/root/playbooks/logs/updates-<timestamp>.log`. Say
"read-only" explicitly for these — the remote agent will otherwise fix things it
notices, which is not what you asked for.
