<p align="center">
  <img src="assets/readme/hero.svg" alt="subagent-model-router：把口头模型名解析成可下发的 model id，派发后强制校验实际落地模型，不匹配就停下" width="100%">
</p>

<p align="center">
  <img alt="agent skill" src="https://img.shields.io/badge/Agent%20Skill-SKILL.md-a371f7?style=flat-square&labelColor=161b22">
  <img alt="platform" src="https://img.shields.io/badge/platform-WorkBuddy-58a6ff?style=flat-square&labelColor=161b22">
  <img alt="runtime" src="https://img.shields.io/badge/runtime-Node%20零依赖-3fb950?style=flat-square&labelColor=161b22">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-3fb950?style=flat-square&labelColor=161b22">
</p>

<p align="center">
  <b>给子 agent 指定模型时，别写错 model id。</b>写错不会报错 —— 只会静默回退到主模型，你以为换了，其实没换。
</p>

---

## 它解决什么问题

你说「这个子任务换 kimi-k3 跑」「用 glm-5.3 过一遍」。问题是，同一个模型有**三套写法**：

| 写法 | 例子 | 能不能直接填 `model` |
|---|---|---|
| 产品目录里的 id | `kimi-k3` | ❌ 实测会静默回退 |
| 真正可下发的路由 id | `kimi-k3-1` | ✅ |
| 渠道后缀 / 展示名 / 档位别名 | `kimi-k3-ioa`、`Fast`、`lite` | ❌ 含义完全不同 |

填错**不会有任何报错**，子 agent 照样跑完、照样交付，只是它跑在另一个模型上。这个技能做三件事：解析出真实 id、派发、派完立刻校验落地模型 —— 不一致就停下来问你，而不是拿主模型的产出来顶。

## 三步

```bash
# 1. 解析：用你的原话，不要自己先规范化
node ~/.workbuddy/tools/wbmodel.mjs resolve --want="kimi-3"

# 2. 派发：把上一步的「下发 id」填进 model 参数
#    （仍把用户的原始要求原样写进 prompt，不要因为换了写法就改写任务）

# 3. 校验：派完立刻做
node ~/.workbuddy/tools/wbmodel.mjs check --expect=kimi-k3-1 --session=18a9d252
```

### resolve 的四种裁决

| 裁决 | 含义 | 该怎么做 |
|---|---|---|
| `OK` | 唯一强匹配 | 直接派 |
| `ALIAS` | 你说的是目录名，实际路由是同款模型的另一种写法 | 用「下发 id」派，并在回复里说明按哪条路由下发 |
| `CONFIRM` | 只能近似匹配，或要的版本/档位目录里不存在 | **不派**，把候选列给用户问清楚 |
| `NOT_FOUND` | 没有可信候选 | **不派**，列出近似项问清楚 |

退出码 `0` 可以派；`4` 必须先问用户。

### check 的三种结果

| 退出码 | 含义 | 动作 |
|---|---|---|
| `0` | 实际模型 = 期望模型 | 继续，交付时写明实际模型 |
| `2` | **已静默回退** | 停下，说明归因并让用户重选 |
| `3` | 转录里还没有模型请求 | 等子 agent 真正开始推理再重跑，别误判成失败 |

## 几个坑（脚本已覆盖，但值得知道为什么）

- **目录 id ≠ 路由 id**：`kimi-k3` 是产品目录里的 id，实测会静默回退；可路由写法是 `kimi-k3-1`
- **后缀是渠道不是版本**：`kimi-k3-1` / `kimi-k3-2` / `kimi-k3-ioa` 是三个渠道，不是 3.1 / 3.2
- **不存在的版本号**：`kimi-k3.1-pro` 没有对应条目（K3 无 pro 变体），判 `CONFIRM`，不要顺手改成 `kimi-k3-1` 蒙过去
- **展示名不是 id**：`Fast` / `Balanced` 要映射到 `fast-model` / `balanced-model`
- **`lite` / `reasoning` 是档位别名**，不是模型 id，单独传没有意义
- **日志会轮转**：`ids` 子命令同时读历史日志、子 agent 转录和本地台账，不会因为 `daemon.log` 滚动就忘记哪些 id 有效
- **改 `settings.json` 要重启或开新会话**：桌面端启动时把配置快照传给 CLI，当场改当场测无效

## 适用范围

⚠️ **只对本机 WorkBuddy 有效。**

脚本读的是本机 WorkBuddy 客户端的模型目录、daemon 日志和子 agent 转录。Claude Code / Cursor / Codex / 各类第三方 Agent 框架，以及别的机器上的「子 agent」，都没有这套目录和转录 —— 脚本会找不到条目，校验也无从谈起。

也**不包括**主对话自身换模型：那是设置项，不是子 agent 入参。

## 安装

```bash
git clone https://github.com/jytowels/subagent-model-router.git ~/.workbuddy/skills/subagent-model-router
```

前置：`~/.workbuddy/tools/wbmodel.mjs`（零依赖 Node 脚本，用户级持久）。技能首次运行时会检查它是否存在。

## 维护

| 位置 | 作用 |
|---|---|
| `~/.workbuddy/tools/wbmodel.mjs` | 解析与校验脚本 |
| `~/.workbuddy/tools/.wbmodel-state.json` | 台账：每次 `check` 自动累积，可手工修正误记录 |
| WorkBuddy 安装目录下的 `cli/product.json` | 模型目录来源，客户端升级后路径可能变，脚本会自动重读 |

若客户端升级导致目录路径变化，`resolve` 会报「模型目录里没有任何条目」—— 此时更新脚本里的 `CATALOG_PATHS` 常量即可。

## 文件

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 技能主文件：适用范围、铁律、四步流程、话术对照、排障 |
| `LICENSE` | MIT |
| `assets/readme/hero.svg` | 本页头图，可编辑的纯 SVG |

## 许可

[MIT](LICENSE) —— 随便用、随便改、随便再发布，保留版权声明即可；作者不提供任何担保。
