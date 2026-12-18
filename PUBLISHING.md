# 大众分发指南：baud-context

## 现在的状态

仓库已经是一个可公开分发的 Claude Code 插件，并且实测通过：

- 从干净环境执行 `claude plugin marketplace add` 和 `claude plugin install` 成功。
- 安装后 MCP 服务 `plugin:baud-context:baud` 自动注册并连接成功。
- `claude plugin validate . --strict` 通过。
- 已具备 LICENSE（MIT）、SECURITY.md、超过 40 字的 README、plugin.json 里的数据披露。

用户安装只需要两条命令：

```bash
claude plugin marketplace add NxcoreAI/baud-context
claude plugin install baud-context@nxcore-ai
```

前提只有一个：同一台电脑上装了 Baud 桌面端并处于运行状态。第一次调用时 Baud 会弹窗要求只读授权。

## 概念先说清

1. 这份技能不是一个独立 App。它读写的是 Baud 桌面端里的数据，没有 Baud 就只是一个说明书，工具调用会返回“Baud 没有运行”。
2. 大众分发的目标是：让装了 Baud 的人，在任何 Claude Code 或 Codex 里一条命令加上这个技能。
3. 公共目录解决的是“被陌生人发现”。技能能正常工作，靠的是 Baud 应用本身。

## 渠道一：Claude Code 公共目录（覆盖全世界 Claude 用户）

图标放在 `assets/icon.png`，由 `plugin.json` 的 `icon` 字段指向，供官方目录显示。

### 入口和门槛

1. 开发者门户 https://claude.ai/directory/manage 。
2. 需要付费 claude.ai 套餐（Pro、Max、Ultra，或 Team、Enterprise 的 Owner）。
3. 需要 GitHub 账号在 claude.ai 上完成连接，并对这个仓库有推送权限。
4. 提交时仓库可以私有，正式上架前必须公开。
5. 提交要选“Plugin bundle”，填仓库地址，点 Validate，再按步骤补数据披露、合规声明。

### 已经满足的

1. 插件结构完整，plugin.json 在仓库根目录的 .claude-plugin/ 下。
2. README 超过 40 字，描述了会运行什么、会读取什么。
3. LICENSE 和 SECURITY.md 齐全。
4. 插件的 MCP 服务用 `node ${CLAUDE_PLUGIN_ROOT}/scripts/mcp.mjs` 启动，是官方推荐的写法。
5. 不安装任何 npm 或 Python 包，没有 hook，没有后台进程。

### 还有风险的点

1. 安全扫描会看数据去向。脚本访问本机 127.0.0.1，并把 Baud 数据交给 Agent。README 和 SECURITY.md 已经写明这是本机回环地址、不外发，但扫描器可能仍要求人工复核。被标“Policy hold”不等于拒绝，等审核员读一遍即可。
2. 有几个脚本是 Agent 或服务在运行时才读的文件，扫描器跟不进去，可能被标“Scripts the validator couldn't follow”，同样会转人工复核。
3. 平台的组件支持表写明：本机 MCP 服务在 claude.ai 网页版被忽略，在 Cowork 里要求会话跑在本机。因此这个插件实际只在 Claude Code 和本地 Cowork 可用。门户提交前会显示支持的端，属于正常提示，不是拒绝理由。
4. 审核周期官方没有承诺时长，只能等邮件通知。

### 建议动作

1. 确认 Baud 团队有付费 claude.ai 套餐和 GitHub 连接权限。
2. 先跑一次 Validate，如果只出现“held for a reviewer”类结果，直接提交。
3. 提交后保持仓库公开，后续版本用 tag 或主分支自动跟进。

## 渠道二：ClawHub（OpenClaw 生态，可低成本铺一份）

### 入口

```bash
npm i -g clawhub
clawhub login
clawhub skill publish ./baud-context --slug baud-context --version 0.3.1
```

也可以在 https://clawhub.ai/import 从 GitHub 导入。

### 需要补的

1. ClawHub 的扫描会和技能里的声明核对环境变量和数据来源，SKILL.md 里已经写明本机访问，基本够用。
2. 建议在发布说明里再贴一句“需要 Baud 桌面端”。

### 注意

这个渠道的用户是 OpenClaw，不是 Claude 用户。它的作用是多一个入口和一条独立的分发线路，不要期待它能带来主力用户。

## 渠道三：skills.sh（自动索引）

1. 没有提交入口，按 `npx skills add NxcoreAI/baud-context` 的安装量自动排行。
2. 让用户在安装说明里顺手跑一次这个命令，就能进入索引。
3. 前提同前：装 Baud、运行 Baud。

## 渠道四：Codex / OpenAI 插件目录

### 现状

1. Codex 没有单独的技能市场。第三方插件走 https://platform.openai.com/plugins 的插件目录。
2. 官方文档写明技能“可以不带 MCP 服务、只靠打包的说明和资源工作”，纯技能插件在技术上受支持。
3. 但提交目录时要求 OpenAI 组织、企业认证、已验证开发者身份；带远程 MCP 的还要域名验证和工具扫描。
4. 纯技能插件的目录审核政策，官方文档没有明确写。

### 不是必须的动作

Codex 用户现在就能用：把文件夹放到 `~/.agents/skills/baud-context` 或 `$REPO/.agents/skills/baud-context`。这是官方支持的分享方式，不需要进目录。

### 如果一定要进目录

1. 需要 OpenAI 组织主体和企业认证。
2. 更现实的做法是等 Baud 提供云端 MCP 服务后，同时提交连接器和插件。

## 渠道五：Muse（Meta）

1. 官方没有开发者页、技能页或发布入口，只有预置连接器。
2. 现在无法上架，只能等内容。不建议为此投入准备。

## 渠道六：第三方汇总目录（最快拿到第一批曝光）

1. ComposioHQ/awesome-claude-skills：通过 GitHub Pull Request 提交，门槛最低。
2. 其他同类仓库的提交入口类似，先搜索 "awesome claude skills"。
3. 提交内容用 README 的简介，附安装命令和“需要 Baud”的前提。

## 推荐执行顺序

1. 今天就能做：Claude Code 自建市场安装命令已经可用，把它写进 Baud 官网的安装页和 README。
2. 本周：提交 Claude 官方目录；在 awesome-claude-skills 提一个 PR；发一份 ClawHub。
3. 持续：每个新版本更新 plugin.json 里的 version，官方目录会自动跟进新提交。
4. 暂缓：OpenAI 插件目录和 Muse，等云端服务或平台开放。

## 参考来源

- Claude 插件提交：https://claude.com/docs/plugins/submit
- Claude 提交前检查清单：https://claude.com/docs/plugins/pre-submission-checklist
- Claude 平台组件支持：https://claude.com/docs/plugins/platform-support
- Claude 目录：https://claude.ai/directory
- ClawHub：https://clawhub.ai/ ，https://docs.openclaw.ai/clawhub/
- OpenAI 纯技能插件说明：https://developers.openai.com/plugins/concepts/skills
- OpenAI 插件提交：https://developers.openai.com/plugins/deploy/submission
- Codex 技能目录：https://learn.chatgpt.com/docs/build-skills
- skills.sh：https://skills.sh
- awesome-claude-skills：https://github.com/ComposioHQ/awesome-claude-skills
- Muse：https://muse.ai/