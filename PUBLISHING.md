# 上架指南：baud-context 到各技能平台

## 先说结论

1. 这个技能包不能给陌生人直接安装使用。它靠 Baud 桌面端的本机服务干活，用户必须先装 Baud 并完成授权。因此它适合"配套分发"：技能和 Baud 应用一起提供。
2. 四个平台里只有两个有真正的公共上架流程。
3. Claude Code：公共目录可以提交，但审查会卡在"引用外部 MCP 服务"这一点。
4. Codex：没有独立技能市场，要走插件目录，必须绑定一个 OpenAI 能验证的远程 MCP 服务，Baud 现在没有。
5. ClawHub：可以发布，但目标用户是 OpenClaw，不是 Claude Code 或 Codex。
6. Muse（Meta 的个人 AI 代理）：没有技能市场，也没有发布入口。

## 通用前置：完成品的形态

一个标准的 Agent Skill 就是"一个文件夹 + SKILL.md"。本仓库现在的结构已经满足 Claude Code 和 Codex 对技能目录的要求：

- SKILL.md：技能说明，YAML 头里有 name 和 description。
- scripts/：辅助脚本。
- .claude-plugin/plugin.json 和 marketplace.json：Claude Code 插件外壳，已通过官方校验。

## 平台一：Claude Code

### 上架方式

有两种。

1. 自建市场（今天就能用）。本仓库的 .claude-plugin/marketplace.json 已经登记为 nxcore-ai 市场。用户执行：

```bash
claude plugin marketplace add NxcoreAI/baud-context
claude plugin install baud-context@nxcore-ai
```

2. 官方目录（面向所有人）。开发者门户 https://claude.ai/directory/manage 提交插件包。要求：GitHub 仓库、已连接 GitHub 账号、付费 claude.ai 套餐、仓库最终公开。审查按版本走，先自动扫描，再按需人工复核。

### 问题

1. 审查会卡在外部依赖。这个技能的真正能力来自本机 Baud 的 MCP 工具，不是插件自己声明的组件。官方扫描会问数据发往哪里、是否依赖未声明的服务。按现在的形态，大概率被"发送数据到未披露的目的地"或"依赖未声明的 MCP 服务"拦住。
2. 本地 MCP 在托管端跑不起来。即使审查通过，claude.ai 网页版和 Cowork 的云端环境没有 Baud 桌面端，技能在那里没有工具可用。Claude Code 命令行和桌面版本地运行，可以正常用。
3. 需要向普通用户解释"先装 Baud"。目录页没有这个前置说明的位置，容易装完不能用，引发差评。

### 建议

短期只做自建市场，用户从 Baud 内部或官网按需安装。要进公共目录，需要先把 Baud 的 MCP 服务做成官方可识别的连接器（Claude 目录里同时提交 MCP connector 和插件两项），并加好隐私说明、支持链接、服务条款。

## 平台二：Codex（OpenAI）

### 上架方式

Codex 没有独立的技能市场。第三方技能的统一分发路径是插件目录，ChatGPT 和 Codex 共用。

1. 在 https://platform.openai.com/plugins 的插件面板上传 ZIP。
2. 需要 OpenAI 组织、企业认证、已验证开发者身份。
3. 每个插件只能连接一个远程 MCP 服务，服务必须随包提交，并通过域名验证和工具扫描。
4. 复审通过后手动点发布。

### 问题

1. 必须有远程 MCP 服务。这个技能依赖本机 Baud，没有公网 HTTPS 服务端。按规则，"事后给纯技能插件加 MCP"不受支持，所以现在提交会被拒。
2. 不允许密钥形式的认证。公共提交不支持 API Key、固定令牌或自定义请求头，只支持 OAuth 或公开服务。Baud 用的是本机授权令牌，形态对不上。
3. 组织认证门槛。需要企业验证和已认证的开发者身份，个人开发者走不通。

### 建议

如果只面向 Codex 用户，不用上目录，按官方支持的仓库技能方式交付：把文件夹放进 .agents/skills/baud-context，或用内置 skill-installer 从本仓库安装。这本就是官方认可的分享方式。要做公共目录，只能等 Baud 提供云端 MCP 服务。

## 平台三：ClawHub（OpenClaw 的技能与插件中心）

### 上架方式

```bash
npm i -g clawhub
clawhub login
clawhub skill publish ./baud-context --slug baud-context --version 0.3.1
```

也可以在 https://clawhub.ai/import 从 GitHub 仓库导入。要求：GitHub 账号达到最低注册时长、SKILL.md、语义化版本号。发布默认开放，自动安全扫描，接受举报和人工审查。单个包上限 50MB。

### 问题

1. 平台和本次需求对不上。ClawHub 是 OpenClaw 生态的目录，装在 Claude Code 或 Codex 上的人不会来这里找。发布在这里对目标用户几乎没有曝光。
2. 安全扫描会盯环境变量声明。脚本读取多个环境变量和数据目录路径，扫描器会把这些和 SKILL.md 里的声明比对。声明不全就会被标"元数据不符"，可能被下架待审。
3. 技能本身依赖 Baud 运行。ClawHub 的安装页不会说明这一点，用户装完会报"Baud 桌面端没有运行"。

### 建议

可以低成本发一份，作为存在感入口。但不要把它当主渠道。

## 平台四：Muse

### 现状

Muse 是 Meta 的个人 AI 代理，官方站点 https://muse.ai 只有使用帮助、安全说明和连接器列表。站点地图里没有任何开发者页、技能页或发布页。它目前支持的是预置连接器（Adobe、Notion、Slack 等），没有第三方技能市场，也没有 SKILL.md 这类格式。

### 问题

1. 没有可用的上架入口。
2. 素材不公开。外部无法按它的规则准备文件。

### 建议

暂时无法上架，只能等它开放开发者通道后再看。

## 补充：还可以考虑的渠道

1. skills.sh（https://skills.sh）：通用技能索引，按 GitHub owner/repo 收录，安装命令是 `npx skills add NxcoreAI/baud-context`。是否自动收录官方文档没有写明，可以主动联系或观察。
2. Anthropic 官方示例仓库 anthropics/skills：以示例为主，收第三方技能的可能性低。
3. 第三方汇总目录，例如 ComposioHQ/awesome-claude-skills：通过 GitHub 的 Pull Request 提交，门槛最低，适合拿到第一批曝光。

## 建议执行顺序

1. 守住自建市场和 GitHub 仓库安装，覆盖 Claude Code 和 Codex 用户。
2. 在 README 和安装页写清楚"先装 Baud 并完成授权"这个前提。
3. 低成本补一个到 awesome-claude-skills 的 Pull Request 和 ClawHub 发布。
4. 把 Claude 官方目录和 OpenAI 插件目录放到"有云端 MCP 服务以后"再说。

## 参考来源

- Claude Code 插件市场与发布：https://code.claude.com/docs/en/plugin-marketplaces ，https://code.claude.com/docs/en/plugins/publish
- Claude 目录提交：https://claude.com/docs/plugins/submit
- Codex / ChatGPT 技能与插件：https://learn.chatgpt.com/docs/build-skills ，https://developers.openai.com/plugins/deploy/submission
- ClawHub：https://clawhub.ai/ ，https://docs.openclaw.ai/clawhub/ ，https://docs.openclaw.ai/clawhub/skill-format
- Muse：https://muse.ai/ ，https://muse.ai/business
- 通用目录：https://skills.sh ，https://github.com/ComposioHQ/awesome-claude-skills