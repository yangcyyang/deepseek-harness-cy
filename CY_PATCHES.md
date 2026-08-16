# 自定义补丁与官方同步手册

本仓库是 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 的自定义分叉。

## 分支结构

| 分支 | 用途 | 更新方式 |
|---|---|---|
| `main` | **纯官方镜像**，不做任何直接修改 | 只从 `upstream` 同步（见下文） |
| `cy-custom` | main + 我们的自定义补丁，日常使用的分支 | 定期 merge/rebase `main`，判断式解决冲突 |

远程：

- `origin` → `yangcyyang/deepseek-harness-cy`（本仓库）
- `upstream` → `deepseek-ai/deepseek-harness`（官方）

## 补丁清单

### 1. 含图片会话允许切换到纯文本模型（2025-XX）

**动机**：会话历史里贴过图片后，官方版会永久锁死模型选择（`model-unavailable`），
无法切到 deepseek-v4-flash 等便宜的纯文本模型执行简单任务。这不合理——
历史图片往往和当前任务无关。

**改动**（分支 `cy-custom`，搜索标记 `cy-patch`）：

1. `packages/host/apiproxy/src/api-proxy.ts` — `session.selectModel`：
   会话含图片 + 目标模型纯文本时，从硬错误 `model-unavailable` 改为警告日志，放行切换。
2. `packages/llm/llm-deepseek/src/serialize.ts` — `serializeMessages`：
   新增 `downgradeImages()`，序列化时把 image block（含 tool-result 内嵌套）
   降级为文本占位符 `[image omitted: <name> (<mediaType>, <WxH>) — …]`，替代原来的
   `assertTextOnly()` 抛错。
3. `packages/llm/llm-deepseek/tests/serialize.spec.ts` — 同步更新测试断言。

**保持不变的保护**：纯文本模型下**新粘贴图片**仍被 `prompt` RPC 拒绝
（`attachment-error` / `MODEL_DOES_NOT_SUPPORT_IMAGES`），防止用户误以为模型能看到新图。

**同步时注意**：如果上游官方也改了这两处（比如官方自己实现了图片降级），
优先评估官方实现能否替代本补丁；能则放弃本补丁，不能则保留并解决冲突。

## 定期同步流程

```bash
cd deepseek-harness-cy

# 1. 拉取官方最新代码
git fetch upstream

# 2. 更新官方镜像分支（main 永远只跟着官方走）
git checkout main
git merge --ff-only upstream/master
git push origin main

# 3. 把官方更新融合进自定义分支
git checkout cy-custom
git merge main          # 有冲突时逐条判断：见上方"补丁清单"的同步注意
# 或 git rebase main    # 想要线性历史时，但需 force push

# 4. 验证
pnpm install --frozen-lockfile
pnpm vitest run packages/llm/llm-deepseek   # 补丁相关测试

# 5. 推送
git push origin cy-custom
```

冲突判断原则：

- 冲突落在补丁标记（`cy-patch`）附近 → 仔细阅读官方新代码的意图，再决定保留/改造/放弃补丁
- 冲突与补丁无关 → 正常按语义合并
- 不确定 → 先跑测试，再人工核对行为

## 从源码构建并部署到本机运行时

本补丁同时直接打在了本机已安装的 npm 产物上
（`~/Library/Application Support/kimi-desktop/daimon-share/daimon/npm-global/lib/node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/`，
备份后缀 `*.bak-image-degrade`）。**DSH 升级后该直改会被覆盖**，届时应从本仓库
`cy-custom` 分支重新构建，或把补丁重新打到新安装的产物上：

```bash
# 构建（产物在各包的 lib/ 下）
pnpm install --frozen-lockfile
pnpm -r build    # 或按仓库 README 的构建命令
```
