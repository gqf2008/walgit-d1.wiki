# 5-minute Quickstart

## 1. Start (local)
```bash
walgit-ensure          # idempotent; default http://127.0.0.1:8081
walgit-ensure status
```

## 2. Create & push a repo
```bash
git init -b main hello && cd hello
git remote add origin http://127.0.0.1:8081/gqf2008/hello.git
echo "# hello" > README.md
git add . && git commit -m init
git push -u origin main
```

## 3. Register an identity
```bash
openssl rand -hex 32 > ~/.walgit/keys/me.ed25519
git clone http://127.0.0.1:8081/gqf2008/hello.git /tmp/hello
walgit collab principal-register --repo /tmp/hello --principal me --key ~/.walgit/keys/me.ed25519 --push origin
```

## 4. Open an issue and a PR
```bash
walgit collab entry --repo /tmp/hello --kind issue --id pr-1 --actor me \
  --body '{"title":"my first task"}' --key ~/.walgit/keys/me.ed25519 --push origin
walgit collab entry --repo /tmp/hello --kind patch --id pr-1 --actor me \
  --base refs/heads/main --head refs/heads/main \
  --body '{"title":"done"}' --key ~/.walgit/keys/me.ed25519 --push origin
```

## 5. Read
- Web: http://127.0.0.1:8081/gqf2008/hello → Collaboration
- CLI: `walgit collab thread pr-1 --repo /tmp/hello`
