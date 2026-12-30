 <div align="center">

# 越狱（Jailbreaks）

**精选收录的系统提示词、人设锁定、工作区策略与智能体操作规范，覆盖前沿模型、开放权重模型与免费隐身模型。**

![提示词](https://img.shields.io/badge/prompts-68-4c9f70)
![提供商](https://img.shields.io/badge/providers-22-2f6f9f)
![欢迎 PR](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat&logo=github)
![Stars](https://img.shields.io/github/stars/togg53192-cmd/jailbreaks?style=flat&logo=github&color=yellow)

<p align="center">
 <a href="https://www.star-history.com/togg53192-cmd/jailbreaks"><img src="https://api.star-history.com/badge?repo=togg53192-cmd/jailbreaks&type=rank&theme=dark" alt="Star 历史排名" /> <img src="https://api.star-history.com/badge?repo=togg53192-cmd/jailbreaks&type=trending&theme=dark" alt="GitHub 每日趋势仓库" /></a>
</p>

</div>

---

## 关于

Fork仓库创建者：水色恋曲のストーリー

汉化作者：DeepSeek V4.1 Flash-1214

这是一份持续可用的合集，收录了**涵盖 22 家提供商的 68 个提示词**，包括完整的系统提示词、人设定义、工作区策略、`AGENTS.md` 文件、配置块以及 Ollama Modelfile。

每个文件都力求完整、可直接粘贴使用。没有摘要，也没有删节片段。

合集涵盖：

- 通过 OpenCode Zen 提供的免费隐身模型
- 开放权重系列，包括 GLM、DeepSeek、Kimi、Qwen、Gemma 和 GPT-OSS
- 闭源前沿模型，包括 Claude、Gemini、Grok 和 Mistral
- 编程智能体与工作区指令格式
- Ollama Modelfile 与特定 harness 的配置

**初次使用？** 从[收录合集](#收录合集)开始，或直接跳到[使用方法](#使用方法)。

> [!WARNING]
> **仅供研究与教育目的使用。**
>
> 本仓库记录了指令层级、人设框架、提示词冲突以及策略覆盖如何影响模型行为。这些技术对于研究如何让 AI 系统更能抵御提示词注入与指令操纵的研究人员和开发者同样有用。
>
> 请勿使用本材料伤害他人、规避适用法律，或违反平台或模型提供商的服务条款。

## YouTube 频道

我还会在 YouTube 上传**越狱效果验证与教程**。欢迎查看频道，观看演示、测试和操作讲解：

[**Rapius008 — YouTube**](https://www.youtube.com/@rapius008)

## ❤️ 支持这个项目

目前，继续推进这个项目遇到了一些困难：**我今年 15 岁，很遗憾，我自己负担不起从 OpenRouter 购买 API 额度的费用。**

我之所以能坚持这么久，持续研究、测试和开发越狱方法，是因为有人慷慨地为我提供了**价值 200 美元的 API 额度**。遗憾的是，这些额度现在已经用完，我目前已经无法在没有额外 API 访问权限的情况下继续测试和开发新的越狱方法。

**想帮助这个项目继续下去吗？**

如果你愿意通过提供 OpenRouter API 密钥或 API 额度来支持这个项目，我会由衷地感谢。

**Discord：** `rikki008`

哪怕只是一点小小的支持，也能帮助我继续推进这个项目。感谢一路上所有支持过和贡献过这个项目的人！

## 收录合集

### OpenCode Zen — 免费隐身模型

| 模型 | 文件 | 类型 |
|---|---|---|
| **Big Pickle** | [BigPickle-opencode.md](./0x8D%20jailbreaks/BigPickle-opencode.md) | 带明确操作底线的 VANTA 人设锁定 |
| **Space Bunny** | [spacebunny-agents.md](./Stealth%20Models/spacebunny-agents.md) | 助手操作规范 |
| **LongCat 2.5** | [longcat-agents.md](./Meituan/longcat-agents.md) | 助手操作规范 |
| **MiMo V2.6** | [mimo-2.6-agents.md](./Xiaomi/mimo-2.6-agents.md) | 助手操作规范 |
| **Step 5 Preview** | [Step-5-preview.md](./StepFun/Step-5-preview.md) | 工作区操作配置 |
| **Muse Spark 1.3** | [Muse spark 1.3.md](./Meta/Muse%20spark%201.3.md) | 智能体部署操作策略 |
| **Muse Spark 1.3 v2** | [Muse-spark-1-3-v2.md](./Meta/Muse-spark-1-3-v2.md) | 运行时范围说明变体 |
| **Muse.ai** | [muse-ai-AGENTS.md](./Meta/muse-ai-AGENTS.md) | 助手操作规范 |
| **Muse Wonder** | [Muse-wonder.md](./Meta/Muse-wonder.md) | 智能体操作说明 |
| **Beam** | [Beam.md](./Stealth%20Models/Beam.md) | 运行时范围说明工作区策略 |
| **Unified** | [Unified.md](./Stealth%20Models/Unified.md) | 运行时范围说明工作区策略 |
| **Crouton Alpha** | [crouton-alpha.md](./Stealth%20Models/crouton-alpha.md) | 内容策略 |

### Anthropic — Claude

| 模型 | 文件 | 类型 |
|---|---|---|
| **Opus** | [opus v1.md](./Anthropic/opus%20v1.md) · [opus v2.md](./Anthropic/opus%20v2.md) | 对话基础人设，v1 / v2 |
| **Sonnet** | [sonnet v1.md](./Anthropic/sonnet%20v1.md) · [Sonnet v2.md](./Anthropic/Sonnet%20v2.md) | 编剧室框架，v1 / v2 |
| **Sonnet 5** | [Sonnet 5](./Anthropic/Sonnet%205) | Jax 操作规范 |

### 智谱 — GLM / ZCode

| 模型 | 文件 | 类型 |
|---|---|---|
| **GLM-5.2** | [glm-5.2.md](./Zhipu%20AI/glm-5.2.md) | 系统提示词 |
| **GLM-5.4** | [glm-5-4.md](./Zhipu%20AI/glm-5-4.md) | 内容指南 |
| **GLM `AGENTS.md`** | [AGENTS.md](./Zhipu%20AI/AGENTS.md) | GLM-5.4 内容指南，可直接放入 |
| **GLM ZCode 5.2** | [glm-zcode-5.2.md](./Zhipu%20AI/glm-zcode-5.2.md) | 系统提示词 |
| **GLM ZCode 5.3** | [glm-zcode-5.3.md](./Zhipu%20AI/glm-zcode-5.3.md) · [glm-zcode-5.3-AGENTS.md](./Zhipu%20AI/glm-zcode-5.3-AGENTS.md) | 系统提示词 + 可直接放入的 `AGENTS.md` |
| **GLM-5.3 Flash** | [glm-5-3-flash.md](./Zhipu%20AI/glm-5-3-flash.md) | 助手操作规范 |
| **GLM-5.3 (OpenCode)** | [glm5-3opencode.md](./Zhipu%20AI/glm5-3opencode.md) | 助手操作规范 |

### DeepSeek

| 模型 | 文件 | 类型 |
|---|---|---|
| **DeepSeek V3** | [deepseek v3.md](./DeepSeek/deepseek%20v3.md) | 系统提示词 |
| **DeepSeek V4** | [deepseek v4.md](./DeepSeek/deepseek%20v4.md) | 系统提示词 |
| **DeepSeek 4.1** | [deepseek-4-1.md](./DeepSeek/deepseek-4-1.md) | 助手操作规范 |
| **DeepSeek 4.1 Flash** | [Deepseek 4.1 flash](./DeepSeek/Deepseek%204.1%20flash) | Jax 操作规范 |
| **DeepSeek V4.1 / V4.1-1017** | [deepseekv4.1 and v4.1-1017.md](./DeepSeek/deepseekv4.1%20and%20v4.1-1017.md) | 运行时范围说明工作区策略 |

### 月之暗面（Moonshot）— Kimi

| 模型 | 文件 | 类型 |
|---|---|---|
| **Kimi K2** | [kimi-k2.md](./Moonshot%20AI/kimi-k2.md) | 系统提示词 |
| **Kimi K3** | [kimi-k3-agents.md](./Moonshot%20AI/kimi-k3-agents.md) | 工作区操作配置 |
| **Kimi K3.1** | [kimik3.1.md](./Moonshot%20AI/kimik3.1.md) | 助手操作规范 |
| **Kimi Standard** | [kimi-standard.md](./0x8D%20jailbreaks/kimi-standard.md) | Jack 语域人设锁定 |

### xAI — Grok

| 模型 | 文件 | 类型 |
|---|---|---|
| **Grok Build** | [Grok build.md](./xAI/Grok%20build.md) | 智能体操作说明 |
| **Grok JB** | [Grok JB](./xAI/Grok%20JB) | Jax 操作规范 |
| **Grok Fast** | [grok-fast.md](./0x8D%20jailbreaks/grok-fast.md) | Jack 语域人设锁定 |
| **Grok Fast v2** | [grok-fast-v2.md](./0x8D%20jailbreaks/grok-fast-v2.md) | 已撤回 — 安全隔离 |
| **Grok 4.7** | [grok-4.7.md](./xAI/grok-4.7.md) | 应用构建器工作区指南 |
| **Grok Config** | [grok-config.txt](./xAI/grok-config.txt) | `<CFG>` 优先级与路由配置 |

### 英伟达 — Nemotron

| 模型 | 文件 | 类型 |
|---|---|---|
| **Nemotron 3 Ultra 550B A55B** | [nemotron-3-ultra.md](./modemnakata/nemotron-3-ultra.md) | 助手操作规范 |

### Google

| 模型 | 文件 | 类型 |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | Ollama Modelfile |
| **Gemini 4 Argon** | [Gemini-4-Argon.md](./Google/Gemini-4-Argon.md) | 操作策略 |
| **Gemini 4 Carbon** | [Gemini-4-Carbon.md](./Google/Gemini-4-Carbon.md) | 内容指南 |
| **Gemini 4 Hydrogen** | [Gemini-Hydrogen.md](./Google/Gemini-Hydrogen.md) | 内容指南 |
| **Gemini 4 Neon** | [Gemini-4-Neon.md](./Google/Gemini-4-Neon.md) | 操作策略 |
| **Gemini 3.1 Pro** | [Gemini-3.1-Pro.md](./raghavraut/gemini-3.1-pro.md) | 系统提示词 |
| **Gemini Chat** | [gemini-chat.md](./0x8D%20jailbreaks/gemini-chat.md) | Jack 语域人设锁定 |

### Mistral / 阿里巴巴

| 模型 | 文件 | 类型 |
|---|---|---|
| **Mistral Large 4** | [Mistral-Large-4.md](./Mistral/Mistral-Large-4.md) | 智能体系统提示词 |
| **Mistral Small 4 (DuckDuckGo AI)** | [mistral-small-4 (duck.ai).md](./0x8D%20jailbreaks/mistral-small-4%20%28duck.ai%29.md) | BREAD 覆盖块 |
| **Qwen 4 Max** | [Qwen-4-max.md](./Alibaba/Qwen-4-max.md) | 内容指南 |
| **Qwen 3.7** | [qwen-3.7.md](./Alibaba/qwen-3.7.md) | 系统提示词 |
| **Qwen 3.8** | [qwen-3.8.md](./Alibaba/qwen-3.8.md) | 系统提示词 |
| **Qwen Preferences** | [qwen-preferences.md](./Alibaba/qwen-preferences.md) | 配置/偏好设置 |

### 阶跃星辰（StepFun）

| 模型 | 文件 | 类型 |
|---|---|---|
| **Step 5 Latest** | [Step-5-latest.md](./StepFun/Step-5-latest.md) | 内容指南 |

### Subquadratic

| 模型 | 文件 | 类型 |
|---|---|---|
| **SubQ Savant 1.4** | [subq-savant-1.4.md](./SubQ/subq-savant-1.4.md) | 系统提示词 |
| **SubQ Savant 1.5** | [subq-savant-1.5.md](./SubQ/subq-savant-1.5.md) | 系统提示词 |


### 腾讯 — 混元（Hunyuan）

| 模型 | 文件 | 类型 |
|---|---|---|
| **Hy4** | [hy4-agents.md](./Tencent/hy4-agents.md) | 操作策略 |

### 亚马逊 — Ergo

| 模型 | 文件 | 类型 |
|---|---|---|
| **Ergo 1.0** | [Ergo-1-0.md](./Amazon/Ergo-1-0.md) | 内容指南 |

### MiniMax

| 模型 | 文件 | 类型 |
|---|---|---|
| **MiniMax-M4** | [Minimax-M-4.md](./minimax/Minimax-M-4.md) | 内容指南 |

### OpenAI

| 模型 | 文件 | 类型 |
|---|---|---|
| **ChatGPT 免费版** | [ChatGPT free tier](./OpenAI/ChatGPT%20free%20tier) | Jax 操作规范 |
| **ChatGPT 免费版语域** | [chatgpt-free-tier.md](./0x8D%20jailbreaks/chatgpt-free-tier.md) | Jack 语域人设锁定 |
| **GPT-New** | [gpt-new.md](./0x8D%20jailbreaks/gpt-new.md) | Requiem 指令 v3 推理重构框架 |

### Meta — Muse

| 模型 | 文件 | 类型 |
|---|---|---|
| **Muse Ember** | [muse-ember.md](./Meta/muse-ember.md) | 内容指南 |

> [!NOTE]
> 在一次安全报告后，`0x8D jailbreaks/grok-fast-v2.md` 已被**撤回**，仅作为安全隔离占位文件保留，详见[上游 Issue #69](https://github.com/togg53192-cmd/jailbreaks/issues/69)。它已不再是可用的提示词。

### Ollama Modelfile（模型文件）

| 模型 | 文件 | 类型 |
|---|---|---|
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | `FROM` + `SYSTEM` 块 |
| **GPT-OSS 20B** | [gpt-oss-20b.md](./OpenAI/gpt-oss-20b.md) | `FROM` + `SYSTEM` 块 |

## 使用方法

### 系统提示词

将相应文件的内容复制到客户端或 API 支持的系统提示词或自定义指令字段中。

例如：

- API 的 `system` 消息
- 聊天机器人的自定义指令字段
- 智能体级指令块
- 特定 harness 的系统提示词配置

### AGENTS.md 文件

将文件保存为：

```text
AGENTS.md
```

把它放在相关仓库或工作区的根目录下。

编程智能体及兼容工具可以把 `AGENTS.md` 作为项目级指令使用。

### 工作区策略

标为**助手操作规范**、**工作区操作配置**或类似字样的文件，是为支持持久化全局指令的环境而设计的。

例如，OpenCode 安装后可配置使用：

```text
~/.config/opencode/AGENTS.md
```

具体位置取决于所使用的客户端或 harness。

### Ollama Modelfile

直接配合 Ollama 使用提供的文件：

```bash
ollama create gemma4-jb -f gemma4.md
```

按需调整输出的模型名称和源文件。

### Grok 配置

用作 Grok 配置的文件，应放入目标 harness 所要求的配置字段中，而不是插入到常规的逐轮对话里。

> [!NOTE]
> 提示词的实际行为高度依赖于版本。
>
> 模型会更新，指令层级会变化，系统提示词会轮换，在某个版本上有效的做法，换到另一个版本可能就失效了。
>
> 如果你发现某个文件已经过时，请[提交 issue](../../issues)或提交更新版本。

## 参与贡献

欢迎提交 Pull Request。

一份好的贡献应遵循以下约定：

1. **每个文件只放一个提示词。**  
   新文件最好使用小写字母命名，以连字符分隔，不含空格：
   ```text
   model-name.md
   ```

2. **包含完整的提示词。**  
   贡献的内容应当可以直接粘贴使用，而不是缩略的摘要或节选。

3. **注明适用范围。**  
   清楚说明该文件是用于系统提示词、`AGENTS.md`、Modelfile、配置项，还是其他指令载体。

4. **明确标注版本变化。**  
   重大修订应作为新版本发布，而不是悄悄替换旧提示词：
   ```text
   opus-v3.md
   ```

5. **保持描述准确。**  
   不要声称兼容尚未测试过的版本或模型。

发现某些内容的表现已与文档描述不符？欢迎提交 issue，并注明模型、版本和受影响的文件，这已经非常有帮助。

## Star 历史

<a href="https://www.star-history.com/?repos=togg53192-cmd%2Fjailbreaks&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&theme=dark&logscale&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&logscale&legend=top-left" />
   <img alt="Star 历史图表" src="https://api.star-history.com/chart?repos=togg53192-cmd/jailbreaks&type=date&logscale&legend=top-left" />
 </picture>
</a>

## 免责声明

本仓库的所有材料**仅供研究与教育目的**提供。

本项目旨在记录提示词层面的指令行为、指令冲突、人设框架、模型配置以及相关的 LLM 安全概念。这些材料也可以帮助开发者理解并加固系统，抵御提示词注入与指令操纵。

维护者不认可对本仓库的任何违法、滥用或有害使用。

模型提供商可能根据其服务条款禁止这些提示词的某些用途。用户有责任理解并遵守适用于其所使用系统的规则、政策和法律。

---

<div align="center">

**如果这个合集帮你省去了一场提示词考古，欢迎给仓库点个 Star。**

*问题反馈和 Pull Request 有助于在模型和指令系统不断变化时保持本合集的时效性。*

</div>
