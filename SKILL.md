---
name: subagent-model-router
description: 【仅限 WorkBuddy 指派的子 agent 使用】当用户要给 WorkBuddy 派出的子 agent / 子任务指定模型时使用，例如"派个子任务用 kimi-k3"、"用 kimi-K3.1-pro 做 UI 审美"、"这个子 agent 换 glm-5.3 跑"、"用 deepseek 跑一遍"、"换个模型重新派"、"子 agent 用 K2.8"。负责把用户口头说的模型名解析成真正可下发的 model id（目录名、展示名、渠道后缀三套写法不一致，写错会静默回退主模型且不报错），派发后强制校验实际落地模型，一旦不匹配就停下来向用户说明原因并确认，禁止用主模型顶替交付。也用于"上次那个模型没生效""为什么子 agent 用的还是主模型""校验子 agent 实际模型"等排查场景。不用于：主对话自身切换模型（那是设置项，不是子 agent 入参）；也不适用于 WorkBuddy 之外的任何智能体——脚本读的是本机 WorkBuddy 的模型目录与子 agent 转录，其他智能体（Claude Code / Cursor / Codex / 各类第三方 Agent 框架等）用不上，手法无效。
---

# 子 agent 指定模型：解析 → 派发 → 校验 → 不匹配就停

## 适用范围（先看这一条）

**这套流程只解决一件事：给 WorkBuddy 自己派出的子 agent 指定模型。**

- 对象：WorkBuddy 通过 Agent / 子任务工具派出的子 agent（就是 `model` 参数能填的那个场景），以及它们的转录与落地校验。
- 依据：`wbmodel.mjs` 读的是**本机 WorkBuddy 客户端**的模型目录（`product.json`）、daemon 日志和子 agent 转录，路径全是 WorkBuddy 自己的。
- **其他智能体没用**：Claude Code、Cursor、Codex、各类第三方 Agent / 多智能体框架，以及别的电脑或别的产品上的"子 agent"，都没有这套目录和转录，脚本会找不到条目、校验也无从谈起。遇到这类需求不要套用本文流程，也不要把 WorkBuddy 的 model id 硬塞给它们。
- 也**不包括**主对话自身换模型——那是设置项，不是子 agent 入参。

## 铁律（违反其中任一条都算任务失败）

1. **不许凭记忆或印象写 `model` 参数**。必须先用脚本解析出真实 id。
2. **裁决为 `CONFIRM` / `NOT_FOUND` 时，不许派发**。先就"你要的是哪个模型"问用户，拿到答复再派。
3. **裁决为 `ALIAS` 时可以直接用脚本给的下发 id**，因为它与用户说的模型同名同价，只是路由写法不同；但必须在回复里一句话说明"按 X 的路由 id 下发"。
4. **派发后必须校验**，退出码非 0 就是没跑成。
5. **校验失败时立刻停下**，把原因和候选告诉用户，等用户重新指定。**绝对禁止**把主模型的产出当成目标模型的产出交付，也不许"反正跑完了就先用着"。
6. 给用户的最终回复里要写明"实际模型 = <id>"，别只写"已完成"。

## 标准流程（四步）

### 第 1 步：解析

```bash
node "C:/Users/Administrator/.workbuddy/tools/wbmodel.mjs" resolve --want="<用户原话里的模型名>"
```

`--want` 用**用户的原话**，不要自己先规范化（"kimi-3"、"Kimi K3"、"kimi-k3.1-pro" 原样传进去）。

看 `裁决` 字段：

| 裁决 | 含义 | 该怎么做 |
|---|---|---|
| `OK` | 唯一强匹配，id 可用 | 用 `下发 id` 直接派 |
| `ALIAS` | 用户说的是目录名，实际路由是**同款模型**的另一个写法 | 用 `下发 id` 派，并说明路由写法 |
| `CONFIRM` | 只能近似匹配，或用户要的版本/档位目录里不存在 | **不派发**，把候选列给用户，问清要哪个 |
| `NOT_FOUND` | 没有任何可信候选 | **不派发**，把近似项列给用户，问清模型名 |

退出码：`0` 可派发；`4` 必须先问用户。

`ALIAS` 只会在"同一个模型条目"内发生（同名同价）。脚本不会把 A 模型替换成 B 模型——目录里 `gpt-6-astra` 的 lite 档指向 GPT-5.6-Luna 这种跨型号的档位，已被排除，遇到就是 `OK` 或 `CONFIRM`。

### 第 2 步：派发

`model` 填上一步的 `下发 id`，并把用户的原始要求原样写进子 agent 的 prompt（不要因为换了写法就改写任务内容）。

### 第 3 步：校验（派完立刻做，不要等）

```bash
node "C:/Users/Administrator/.workbuddy/tools/wbmodel.mjs" check --expect=<下发id> --session=<子agent id 的前 8 位>
```

`--session` 优先用 Agent 工具返回的 agent id 前 8 位（如返回 `agent-18a9d252-...`，就传 `--session=18a9d252`）。同会话里可能同时跑多个子 agent，不指定 session 会有拿错对象的可能；只有确认只有一个在跑时才用 `--latest`。

| 退出码 | 含义 | 动作 |
|---|---|---|
| `0` | 实际模型 = 期望模型 | 继续，交付时写明实际模型 |
| `2` | 已静默回退 | **停止**，走第 4 步 |
| `3` | 转录里还没有模型请求 | 等子 agent 真正开始推理后重跑，不要误判为失败 |

### 第 4 步：不匹配时怎么说

脚本会打印 `归因`（是目录名、是账号没开通、是版本号写错了……）和 `下一步`。照着说：

> 派出去的子任务没跑在 <目标模型> 上，实际落在了 <实际模型>，原因是 <归因那一行>。
> 可选：<候选里最接近的两个，带价格和是否读图>
> 你要我用哪个？（A / B / 或者换个模型）

然后**等答复**。不要自己挑一个继续做。用户确认后，用新 id 重新派、重新校验。

## 常见坑（脚本已覆盖，但要知道为什么）

- **目录 id ≠ 路由 id**：`kimi-k3` 是产品目录里的 id，实测会静默回退；同一个模型的可路由写法是 `kimi-k3-1`（`relatedModels.lite` 指向它）。这类差异脚本会判成 `ALIAS`。
- **后缀是渠道不是版本**：`kimi-k3-1` / `kimi-k3-2` / `kimi-k3-ioa` 是不同渠道，不是 3.1 / 3.2。
- **不存在的版本号**：`kimi-k3.1-pro` 没有对应条目（K3 无 pro 变体）。脚本判 `CONFIRM`，不要顺手改成 `kimi-k3-1` 蒙过去。
- **展示名不是 id**：`Fast` / `Balanced` 这类展示名要映射到 `fast-model` / `balanced-model`，脚本已处理。
- **`lite` / `reasoning` 是档位别名**，不是模型 id，单独传没有意义。
- **日志会轮转**：`ids` 子命令现在同时读历史日志、子 agent 转录和本地台账 `.wbmodel-state.json`，不会因为 `daemon.log` 滚动就"忘记"哪些 id 有效。台账由每次 `check` 自动累积，这是跨会话的实证记忆。
- **改 settings.json 需要重启/新会话**：桌面端启动时把 settings 快照传给 CLI，当场改当场测无效。

## 用户话术对照

| 用户说 | 你的动作 |
|---|---|
| "派子任务用 kimi-3" | `resolve --want="kimi-3"` → 通常 `ALIAS` → 用 `kimi-k3-1` 派 |
| "用 kimi-k3.1-pro 做 UI" | `resolve` → `CONFIRM` → 问："目录里没有 K3.1-pro，Kimi-K3 只有 kimi-k3-1（x1.62，不是 pro）。要用 Kimi-K3，还是换别的？" |
| "子任务换 glm5.3" | `resolve --want="glm5.3"` → `OK` → `glm-5.3` |
| "上次那个模型是不是没生效" | `check --expect=<上次的id> --session=<上次的agent id>` 看归因 |

## 维护

> 下面这些路径都是**本机 WorkBuddy 专用**（用户级 `~/.workbuddy/` 与客户端安装目录）。换到其他智能体或别的机器上全部失效，这也是本技能不适用于其他智能体的根本原因。

- 工具：`C:/Users/Administrator/.workbuddy/tools/wbmodel.mjs`（零依赖 node，用户级持久）
- 台账：`C:/Users/Administrator/.workbuddy/tools/.wbmodel-state.json`（`check` 自动写，可手工修正误记录）
- 模型目录来源：`E:/Program Files/WorkBuddy/resources/app.asar.unpacked/node_modules/@genie/agent-harness/cli/product.json`（客户端升级后目录可能变，脚本会自动重读，无需维护）
- 若客户端升级导致目录路径变化，`resolve` 会报"模型目录里没有任何条目"——此时更新 `CATALOG_PATHS` 常量即可。
