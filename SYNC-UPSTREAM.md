# 同步上游并发布 @zhictory/whistle

本仓库是 [avwo/whistle](https://github.com/avwo/whistle) 的定制分支（`feat/bootstrap5-ui`），
在上游基础上加入了：`@zhictory/whistle` 包名与 `w3` 命令、内置 `whistle.inspect`（定制 eruda）、
内置 `whistle.proxy-badge`、looseleaf 皮肤等。

同步上游 = **merge 上游 master 到本分支**（不要 rebase，32+ 个本地提交重放代价太大）。

- `origin` → `git@github.com:zhictory/whistle.git`
- `upstream` → `git@github.com:avwo/whistle.git`

## 0. 版本号约定（重要）

上游 npm 包叫 `whistle`，我们叫 `@zhictory/whistle`，两者版本号互相独立，但语义上要能对应：

> **合并上游 `vX.Y.Z` 之后，下一次发布取 `X.Y.(Z+1)`。**

原因：上游发布 `vX.Y.Z` 时，我们往往已经先发布过同号的 `@zhictory/whistle`（本仓库历史上
2.10.15、2.10.16 都已被占用），npm 不允许覆盖同版本号。所以固定用 patch +1 表示
"上游 vX.Y.Z + 本地补丁"。

## 1. 准备

```bash
cd /Users/randolf/Documents/whistle
git status                          # 必须干净，有改动先提交或 stash
git branch backup/before-sync-$(date +%Y%m%d)   # 留退路
```

## 2. 同步上游

```bash
npm run sync:upstream
# 等价于：git fetch upstream --tags && git merge --no-edit upstream/master
```

也可以在网页 UI 里点更新后手动执行，效果一样。合并冲突时 git 会列出文件，看第 3 步。

## 3. 解决冲突

合并前可先预览会冲突哪些文件（不改工作区）：

```bash
git merge-tree --write-tree --name-only upstream/master HEAD
```

绝大多数文件会 auto-merge（`lib/config.js`、`lib/util/common.js`、`package-lock.json`
以及大部分 UI 文件都是自动合并）。真正需要手工处理的通常只有两类：

| 类型 | 文件 | 处置 |
| --- | --- | --- |
| 上游重构过、我们也重写过的 UI | `biz/webui/htdocs/src/js/{about,export-dialog,https-settings,index,online}.js` | **以我们为准**，把上游的**结构改动**搬进我们的实现 |
| 包元数据 | `package.json` | 手工合并，两边都保留（见下） |
| 依赖锁 | `package-lock.json` | 若冲突：`git checkout --ours package-lock.json` 后跑 `npm install` 重新生成 |

上游近几次的 UI 改动套路固定，按这个清单逐条搬即可：

1. **CSS 类名重命名**：`w-about-dialog`→`w-about`、`w-choose-file-type`→`w-choose-type`、
   `w-confirm-reload`→`w-reload` 等（同批 commit 会改对应的 `.css`，那部分一般自动合并）。
   搬的时候要么同步改我们的 looseleaf 样式选择器，要么保留旧类名——**二选一，别半改**。
2. **原生 `<input>` → `<Input>` 组件**：`require('./input')`，同时把
   `this.refs.x.value.trim()` 改成 `this.state.filename.trim()`（受控组件）。
3. **用 ref 取代全局 jQuery 选择器**：例如 `$('.w-reload-data-tips')` → `$(self.refs.reloadTips)`，
   记得在 JSX 上加 `ref="reloadTips"`。
4. `globalWin.showWhistleWebUI = globalWin.showWhistlePage = ...` 这类别名要一起带上。

### package.json 必须保住的字段

合并后逐项核对，上游 `Release vX.Y.Z` 提交只会改 version 和依赖，但冲突块容易误删：

```jsonc
{
  "name": "@zhictory/whistle",
  "appName": "Whistle",
  "cmdName": "w3",
  "bin": { "w3": "...", "whistle": "...", "w2": "...", "wproxy": "..." },
  "repository": { "url": "https://github.com/zhictory/whistle.git" },
  "bugs": { "url": "https://github.com/zhictory/whistle/issues" },
  "homepage": "https://github.com/zhictory/whistle",
  "scripts": { "w3u": "...", "w3u:deps": "npm install", "w2u": "npm run w3u", "sync:upstream": "..." }
}
```

`version` 按第 0 条取上游版本 patch +1，同时吸收上游的依赖版本变更（例如 `node-forge`）。

### 其它注意

- `.npmignore`：上游新增了 `/skills`（不随包发布），无需处理；但要确认 `builtin_plugins/`
  **仍然不被排除**（我们的内置插件靠它随包分发）。
- `lib/util/common.js`：我们的改动是 `getLogFile` 用安全日志名，与上游的新增函数通常不冲突。
- `lib/config.js`：我们的改动是 `appName` 优先显式值、`getDataDir` 用 `dataDirname`。
- 解决完执行 `git add -A && git commit`（merge commit）。

## 4. 验证

```bash
# 语法
for f in $(git diff --name-only HEAD~1 -- '*.js' | grep -v node_modules); do node --check "$f" || echo "FAIL $f"; done

# 构建前端（bundle 被 .gitignore 忽略，但会随 npm 包发布，发布前必须重建）
npm run build:web

# 隔离实例冒烟（不要动 8899）
env WHISTLE_PATH=/tmp/w3-sync-probe node bin/whistle.js run -p 8900 -P 8900
```

冒烟清单（另开终端）：

```bash
curl -s localhost:8900/cgi-bin/server-info | grep -o '"cmdName":"[^"]*"'   # 期望 w3
curl -s localhost:8900/cgi-bin/plugins/get-plugins | grep -o 'proxy-badge:\|inspect:'
curl -s -x localhost:8900 http://example.com/ | grep -c __whistleProxyBadge  # 配 whistle.proxy-badge:// 后应 >0
```

单元测试（可选，跑得慢）：`npm test`（会自动 `lintfix`，注意它可能改动文件）。

## 5. 发布

```bash
npm version patch --no-git-tag-version     # 或按约定手改
# 缓存戳要同步（上游 Release 提交会改它，合并后必须自己再改一次）
sed -i '' "s|js/index.js?v=[0-9.]*|js/index.js?v=$(node -p "require('./package.json').version")|" biz/webui/htdocs/index.html
# CHANGELOG.md / CHANGELOG-en_US.md 加一条 vX.Y.Z
npm run build:web
npm pack --dry-run | grep -E "builtin_plugins|htdocs/js/index.js|total files"
git add -A && git commit -m "chore: release v$(node -p "require('./package.json').version")"
git push origin feat/bootstrap5-ui
npm publish --access public --otp <6位验证码>
```

npm 账号开了 2FA，`npm publish` 必须带 `--otp`；若报 `E401 Unauthorized`（`npm whoami` 也 401）
说明 token 过期，先 `npm login` 再发布。

## 6. 发布后验证

```bash
npm view @zhictory/whistle version dist.tarball
npm i -g @zhictory/whistle@$(node -p "require('./package.json').version")
w3 --help          # Usage: w3 <command>
w3 start           # Rules 加：* whistle.proxy-badge:// 验证徽标
```

## 7. 回滚

- 代码：`git reset --hard backup/before-sync-<日期>`（已 push 则用 `git revert -m 1 <merge>`）
- npm：已发布版本 72 小时内可 `npm unpublish @zhictory/whistle@<ver>`，超过只能
  `npm deprecate @zhictory/whistle@<ver> "..."` 并发布新版本修复。
