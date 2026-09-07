# walgit User Guide (English)

A human-oriented guide to hosting Git repositories and running decentralized
collaboration on walgit.

## 1. What is walgit
- A git smart-HTTP server whose repositories live in object storage (S3/GCS/R2);
  hosts are disposable caches.
- Collaboration (issues / PRs / board) lives **inside the repo** as signed entries
  on `refs/collab/*`, replayed and verified by any client.
- CI is scheduler-free: `.walgit/ci.toml` in the tested commit; runners claim and
  publish signed results.
- An events bridge tails the WAL and POSTs ref events to your webhook.

## 2. Start
```bash
walgit-ensure            # start (idempotent)
walgit-ensure status
walgit-ensure stop
```

## 3. Host a repo
```bash
git init -b main myrepo && cd myrepo
git remote add origin http://host/<owner>/myrepo.git
git add . && git commit -m init
git push -u origin main   # auto-creates the repo when enabled
```

## 4. Core concepts
- **Host**: a stateless `walgit serve` process.
- **Store**: the single source of truth (WAL, packs, manifest, policy).
- **WAL**: append-only log; every push/repack/checkpoint is one seq entry.
- **manifest CAS**: the multi-host commit point.
- **principal**: an identity bound to an Ed25519 key.
- **thread**: a work unit = all signed entries sharing one `id`.

## 5. Collaboration (CLI)
```bash
walgit collab principal-register --repo <checkout> --principal <you> --key <keyfile> --push origin
walgit collab entry --repo <checkout> --kind issue --id <id> --actor <you> --body '{"title":"..."}' --key <keyfile> --push origin
walgit collab entry --repo <checkout> --kind patch --id <id> --actor <you> --base refs/heads/main --head refs/heads/feat/x --body '{"title":"..."}' --key <keyfile> --push origin
walgit collab entry --repo <checkout> --kind review --id <id> --actor <you> --body '{"decision":"approve"}' --key <keyfile> --push origin
walgit collab entry --repo <checkout> --kind status --id <id> --actor <you> --body '{"status":"done"}' --key <keyfile> --push origin
walgit collab thread <id> --repo <checkout>
walgit collab pr <id> --repo <checkout>
walgit collab board --repo <checkout> --format text
```

## 6. Identity (host-global)
```bash
walgit principal register --url http://host:8081 --principal <you> --key <keyfile> --token <token>
walgit principal list --url http://host:8081
walgit principal rotate --url http://host:8081 --principal <you> --key <newkey> --token <token>
walgit principal revoke --url http://host:8081 --principal <you> --token <token>
walgit collab principal-fetch --repo <checkout>   # cache host registry offline
```

## 7. CI
`.walgit/ci.toml`:
```toml
version = 1
[[task]]
name = "fmt"
command = "cargo fmt --all -- --check"
timeout = "10m"
```
```bash
walgit ci run --repo <checkout> --remote origin --actor ci-runner --key <keyfile> --once
walgit ci status --repo <checkout>
```

## 8. Events
```toml
[events]
webhook_url = "http://127.0.0.1:8099/walgit"
webhook_secret = "***"
sweep_interval = "2s"
```
```bash
WALGIT_EVENTS_SECRET=*** python3 deploy/events/agent-receiver.py --port 8099
```

## 9. Policy (per-repo `policy.json`)
```bash
walgit repo policy get <owner>/<repo>
walgit repo policy set <owner>/<repo> --file policy.json
walgit repo policy clear <owner>/<repo>
```

## 10. Mirror to GitHub
```bash
walgit mirror --from http://host/<owner>/<repo>.git \
              --to https://github.com/<owner>/<repo>.git \
              --dir /ssd/<repo>-mirror.git --ref main --identity git --once
```

## 11. Multi-agent best practices
- One thread = one work unit; split with sub-threads and `--related` / `--depends-on`.
- Read before write: always use the latest entry oid as `--parent`.
- State via kinds, not prose: `status` / `review` / `merge_result`.
- Self-closing loop: issue → in-progress → needs-review → approve → done.

## 12. Operations
```bash
walgit compact --all
walgit bundle compose --repo <owner>/<repo>
walgit wal ls <owner>/<repo>
```

## 13. Troubleshooting
- `rejected by rule 'x'`: hit policy; use an allowed branch / bypass.
- entry `unverified`: principal not registered **in that repo**; re-read after registration.
- slow clone: `git clone -c transfer.bundleURI=true ...`.

## 14. Glossary
WAL, manifest, principal, entry, thread, board, bridge, runner — see the Chinese guide or repo docs.
