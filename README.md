<h3 align="center">嗨，我是 1aaahyz</h3>

<p align="center">
  把 AI 做成顺手的本机工具：多模型文档评审 · 多 Agent 协作 · 本地资料检索 · 静态资料站<br>
  <sub>Local-first AI tools — multi-LLM document review, multi-agent roundtable, local document search, and a hand-built static encyclopedia.</sub>
</p>

<p align="center">
  <a href="https://github.com/1aaahyz/pingshentuan"><img alt="pingshentuan" src="https://img.shields.io/badge/pingshentuan-多模型评审-3b82f6?style=flat-square"></a>
  <a href="https://github.com/1aaahyz/agent-roundtable"><img alt="agent-roundtable" src="https://img.shields.io/badge/agent--roundtable-多Agent协作-2d59c4?style=flat-square"></a>
  <a href="https://github.com/1aaahyz/docdex"><img alt="docdex" src="https://img.shields.io/badge/docdex-本地资料柜-7c3aed?style=flat-square"></a>
  <a href="https://1aaahyz.github.io/petdex/"><img alt="petdex" src="https://img.shields.io/badge/petdex-宠物图鉴-002fa7?style=flat-square"></a>
</p>

---

## 作品

### 评审团 · pingshentuan

[![tests](https://github.com/1aaahyz/pingshentuan/actions/workflows/tests.yml/badge.svg)](https://github.com/1aaahyz/pingshentuan/actions/workflows/tests.yml)
[![release](https://img.shields.io/badge/release-v0.14.0-3b82f6.svg)](https://github.com/1aaahyz/pingshentuan/releases/tag/v0.14.0)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/1aaahyz/pingshentuan/blob/main/LICENSE)

把一份文档交给多个大模型：**独立评审 → 匿名交叉质疑 → 主席汇总**，得到一份可执行的修改清单。

零依赖 Node.js 工具集：CLI / Node 库 / MCP Server / HTTP API + Web 控制台 / Electron 桌面端 / GitHub Action；支持文件夹与 zip 输入、图片多模态、Word/HTML 报告、任务栏与逐 AI 思考过程。

[源码](https://github.com/1aaahyz/pingshentuan) · [下载桌面端](https://github.com/1aaahyz/pingshentuan/releases/tag/v0.14.0) · [HTTP API 文档](https://github.com/1aaahyz/pingshentuan/blob/main/docs/http-api.md)

`Node.js` `MCP` `Electron` `OpenAI 兼容` `160 tests`

### 智能体圆桌 · agent-roundtable

[![tests](https://github.com/1aaahyz/agent-roundtable/actions/workflows/tests.yml/badge.svg)](https://github.com/1aaahyz/agent-roundtable/actions/workflows/tests.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/1aaahyz/agent-roundtable/blob/main/LICENSE)

多个 AI Agent 围坐同一张桌子：**同一份上下文、按轮发言、互相审校**，由你主持并最终验收。

Next.js + TypeScript 的本机多 Agent 协作工作台：有界讨论、人类裁决、产物版本链、审批中心、全程审计、凭据 AES-256-GCM 加密落盘。

[源码](https://github.com/1aaahyz/agent-roundtable) · [CI 运行情况](https://github.com/1aaahyz/agent-roundtable/actions)

`Next.js` `TypeScript` `Multi-Agent` `Local-first` `54 smoke checks`

### 本地资料柜 · docdex

[![tests](https://github.com/1aaahyz/docdex/actions/workflows/tests.yml/badge.svg)](https://github.com/1aaahyz/docdex/actions/workflows/tests.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/1aaahyz/docdex/blob/main/LICENSE)

把任意本地文件夹注册成资料库，一键接入豆包 / Qoder CN / WorkBuddy / CodeBuddy / Cursor / Claude Code / Codex，让 AI 检索本地文档并带出处引用；数据只留在本机。

零依赖 Node.js 本地索引 + MCP 服务：中英文混合 BM25 检索、增量索引、6 个 MCP 工具（stdio + Streamable HTTP）、隐私文件默认跳过。

[源码](https://github.com/1aaahyz/docdex) · [MCP 工具参考](https://github.com/1aaahyz/docdex/blob/main/docs/mcp-tools.md)

`Node.js` `MCP` `本地检索` `BM25` `零依赖` `77 tests`

### 万界宠物图鉴 · petdex

把 **六大游戏世界 5,690 只宠物 + 181 位训练家 + 5,871 张全息卡牌** 收进同一本图鉴，内置可撕包、可翻牌、可收藏的全息拆卡台。

纯静态页面 + JSON 数据，无账号、无后端、无追踪；10+ 条数据采集管线，附完成度校验报告。

[在线体验](https://1aaahyz.github.io/petdex/) · [全息拆卡台](https://1aaahyz.github.io/petdex/gacha/) · [源码](https://github.com/1aaahyz/petdex)

`Static Site` `Vanilla JS` `Web Audio` `Data Pipeline`

---

## 关注方向

- 多模型协作与 Agent 工程：评审、辩论、裁决如何落成可用的工具
- 本地优先：数据与密钥留在自己的机器上
- 开发者体验与界面质感

<sub>如果你对这些项目有任何想法，欢迎在对应仓库提 Issue。</sub>
