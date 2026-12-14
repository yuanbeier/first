# Tasks: upgrade-to-ai-workspace

## 0. 基线与前置检查（RED）

- [x] 0.1 基线确认：在 `d:\MySpace\Code\my-first-project` 运行 `git status --short --branch`、`git ls-files --stage`、`git submodule status`，记录根仓库无提交、无 `.gitmodules`、无 gitlink；运行 `git -C frontend rev-parse --show-toplevel` 与 `git -C backend rev-parse --show-toplevel`（预期均返回根目录而非各自目录，说明二者尚未是独立仓库），并检查 `frontend/.git`、`backend/.git` 不存在（RED，证明子仓库尚未独立化）。
- [x] 0.2 远程与代理检查：设置 `$env:HTTPS_PROXY='socks5h://127.0.0.1:10808'; $env:HTTP_PROXY='socks5h://127.0.0.1:10808'`，依次运行 `git ls-remote https://github.com/yuanbeier/first.git`、`https://github.com/yuanbeier/first_frontend.git`、`https://github.com/yuanbeier/first_backend.git`；预期三个命令退出码均为 0 且输出为空（远程仓库存在且为空）。

## 1. frontend 子仓库独立化与推送

- [x] 1.1 在 `frontend/` 初始化仓库并配置 origin：`git -C frontend init -b main`、`git -C frontend remote add origin https://github.com/yuanbeier/first_frontend.git`；验证 `git -C frontend branch --show-current` 输出 `main`、`git -C frontend remote get-url origin` 输出指定 URL。
- [x] 1.2 核对待提交范围：`git -C frontend status --short`；预期只包含源码与配置（`src/`、`public/`、`package.json`、`package-lock.json`、`index.html`、`vite.config.ts`、`tsconfig*.json`、`README.md`、`.gitignore`、`.vscode/extensions.json`），**不包含** `node_modules/`、`dist/`。
- [x] 1.3 首次提交：`git -C frontend add .`、`git -C frontend commit -m "chore: import frontend into standalone repository"`；验证 `git -C frontend log --oneline -1` 有提交且 `git -C frontend status --short` 为空。
- [x] 1.4 推送 frontend：`git -C frontend push -u origin main`（经代理执行，如需 GitHub 授权由用户完成）；验证 `git ls-remote https://github.com/yuanbeier/first_frontend.git` 输出 `refs/heads/main` 且 SHA 与 `git -C frontend rev-parse HEAD` 一致。

## 2. backend 子仓库独立化与推送

- [x] 2.1 新建 `backend/.gitignore`：包含 `target/`、`.idea/`、`.vscode/`、`*.log`、`.env`、`.env.*`、`.DS_Store`、`Thumbs.db`；验证 `Get-Content backend/.gitignore` 包含以上全部条目。
- [x] 2.2 在 `backend/` 初始化仓库并配置 origin：`git -C backend init -b main`、`git -C backend remote add origin https://github.com/yuanbeier/first_backend.git`；验证 `git -C backend branch --show-current` 输出 `main`、`git -C backend remote get-url origin` 输出指定 URL。
- [x] 2.3 核对待提交范围并首次提交：`git -C backend status --short` 确认 `target/` 未出现；执行 `git -C backend add .`、`git -C backend commit -m "chore: import backend into standalone repository"`；验证 `git -C backend log --oneline -1` 有提交且 `git -C backend status --short` 为空。
- [x] 2.4 推送 backend：`git -C backend push -u origin main`（经代理执行）；验证 `git ls-remote https://github.com/yuanbeier/first_backend.git` 输出 `refs/heads/main` 且 SHA 与 `git -C backend rev-parse HEAD` 一致。
- [x] 2.5 后端基线验证：在 `backend/` 先运行 `docker info` 判断 Docker 可用性；可用时运行 `.\mvnw.cmd test` 预期全部通过，不可用时如实记录阻塞原因（本 change 未修改后端源码）。

## 3. AIWorkSpace 文档与配置更新

- [x] 3.1 更新 `AGENTS.md`：项目名/定位改为 AIWorkSpace；目录地图标注 `frontend/`、`backend/` 为 git submodule 并写明远程 URL；新增子模块协作说明（克隆 `git clone --recurse-submodules`、初始化 `git submodule update --init --recursive`、更新 `git submodule update --remote`、子仓库内先提交推送再回根仓库提交 gitlink）；验证 `Select-String -Path AGENTS.md -Pattern 'AIWorkSpace','first_frontend','first_backend','submodule'` 全部有匹配。
- [x] 3.2 更新 `README.md`：标题/简介改为 AIWorkSpace，目录结构标注 `frontend/`、`backend/` 为 submodule 及远程地址，快速开始补充 clone 后初始化子模块步骤；验证 `Select-String -Path README.md -Pattern 'AIWorkSpace','submodule','first_frontend','first_backend'` 全部有匹配，且命令与 `AGENTS.md` 一致。
- [x] 3.3 更新 `openspec/config.yaml` 的 `context`：补充 AIWorkSpace 工作区定位（根仓库 + frontend/backend 子模块）与跨仓库协作约束；验证 `npx -y @fission-ai/openspec@latest list --json` 正常返回，且 `openspec/specs/notes/spec.md` 未被修改（`git diff -- openspec/specs` 无输出）。

## 4. 根仓库 submodule 接入与首提交

- [x] 4.1 根仓库分支改名并配置 origin：在根目录运行 `git branch -m main`、`git remote add origin https://github.com/yuanbeier/first.git`；验证 `git branch --show-current` 输出 `main`、`git remote -v` 显示指定 URL。
- [x] 4.2 创建根 `.gitmodules` 并登记两个 gitlink：写入 `frontend`（path `frontend`，url `https://github.com/yuanbeier/first_frontend.git`）与 `backend`（path `backend`，url `https://github.com/yuanbeier/first_backend.git`）条目，执行 `git add frontend backend .gitmodules`；验证 `git ls-files --stage frontend backend` 两行模式均为 `160000`，且 SHA 分别等于 `git -C frontend rev-parse HEAD` 与 `git -C backend rev-parse HEAD`。
- [x] 4.3 收纳子仓库 gitdir：运行 `git submodule absorbgitdirs frontend backend` 后执行 `git submodule init frontend backend` 注册子模块配置；验证 `git submodule status` 两行均以提交 SHA 开头且无 `-` 前缀（显示 `(heads/main)`），`Get-Content frontend/.git` 与 `Get-Content backend/.git` 首行均为 `gitdir: ../.git/modules/...`。
- [ ] 4.4 根仓库首次提交：`git add .`、`git commit -m "chore: upgrade to AIWorkSpace workspace with frontend/backend submodules"`；验证 `git status --short` 为空、`git log --oneline -1` 有提交、`git submodule status` 正常显示两个子模块。
- [ ] 4.5 推送根仓库：`git push -u origin main`（经代理执行）；验证 `git ls-remote https://github.com/yuanbeier/first.git` 输出 `refs/heads/main` 且 SHA 与 `git rev-parse HEAD` 一致。

## 5. 集成验证

- [ ] 5.1 submodule 结构与配置集成检查：运行 `git submodule status`、`git ls-files --stage frontend backend`、`git config -f .gitmodules --get-regexp '^submodule\..*\.(path|url)$'`；预期两个子模块均为已初始化状态（无 `-` 前缀）、gitlink 模式为 `160000`、path/url 与 design D1/D2 一致。
- [ ] 5.2 前端测试与构建：在 `frontend/` 运行 `npm run test -- --run` 与 `npm run build`；预期测试全部通过且构建成功。
- [ ] 5.3 文档一致性检查：运行 `Select-String -Path AGENTS.md,README.md,openspec/config.yaml -Pattern 'my-first-project'` 确认三者不再以 `my-first-project` 作为项目名/定位，且目录地图与实际目录结构一一对应。

## Workflow follow-up

- 运行 `npx -y @fission-ai/openspec@latest validate upgrade-to-ai-workspace --strict`，通过后执行 `/openspec-archive-change` 归档（`skip_specs: true`，`openspec/specs/notes/spec.md` 保持不变）。
- 将归档产生的变更（移除 `openspec/changes/upgrade-to-ai-workspace/`、新增 `openspec/changes/archive/` 对应目录）提交并推送根仓库 `origin main`，验证远程 HEAD 与本地一致。
- 可选：在新临时目录执行 `git clone --recurse-submodules https://github.com/yuanbeier/first.git`（经代理）验证完整克隆后可拉取两个子模块。
