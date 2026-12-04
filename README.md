# subagent-model-router

一个 Agent Skill：**给子 agent 指定模型时，别写错 model id**。

场景：你让主 agent 派个活、并指定「用 kimi-k3 跑」「这个子任务换 glm-5.3」「用 deepseek 过一遍」。口头模型名、目录名、渠道后缀三套写法并不一致，**写错不会报错，只会静默回退到主模型** —— 你以为换了，其实没换。

这个技能负责：

1. 把口头模型名解析成真正能下发的 `model` 参数（读本机模型目录）
2. 派发后**强制校验实际落地模型**（读子 agent 转录）
3. 不匹配就停下来告诉你原因并确认，**禁止用主模型顶替交付**

也覆盖排障：「上次那个模型没生效」「为什么子 agent 用的还是主模型」。

## 适用范围

只对**本机 WorkBuddy** 有效——脚本读的是本机 WorkBuddy 的模型目录与子 agent 转录。Claude Code / Cursor / Codex 等其它框架用不上。

不用于：主对话自身切换模型（那是设置项，不是子 agent 入参）。

## 安装

```bash
git clone https://github.com/jytowels/subagent-model-router.git ~/.workbuddy/skills/subagent-model-router
```
