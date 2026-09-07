# 5 分钟快速上手

## 1. 启动（本机）
```bash
walgit-ensure          # 幂等启动，默认 http://127.0.0.1:8081
walgit-ensure status
```

## 2. 建仓 + 推代码
```bash
git init -b main hello && cd hello
git remote add origin http://127.0.0.1:8081/gqf2008/hello.git
echo "# hello" > README.md
git add . && git commit -m init
git push -u origin main
```

## 3. 注册身份（协作前提）
```bash
openssl rand -hex 32 > ~/.walgit/keys/me.ed25519
git clone http://127.0.0.1:8081/gqf2008/hello.git /tmp/hello
walgit collab principal-register --repo /tmp/hello --principal me --key ~/.walgit/keys/me.ed25519 --push origin
```

## 4. 开 issue + 提 PR
```bash
walgit collab entry --repo /tmp/hello --kind issue --id pr-1 --actor me \
  --body '{"title":"我的第一个任务"}' --key ~/.walgit/keys/me.ed25519 --push origin
walgit collab entry --repo /tmp/hello --kind patch --id pr-1 --actor me \
  --base refs/heads/main --head refs/heads/main \
  --body '{"title":"完成"}' --key ~/.walgit/keys/me.ed25519 --push origin
```

## 5. 查看
- Web：http://127.0.0.1:8081/gqf2008/hello → Collaboration
- CLI：`walgit collab thread pr-1 --repo /tmp/hello`
