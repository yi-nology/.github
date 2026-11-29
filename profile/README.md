<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./banner.svg">
    <img src="./banner.svg" alt="yi-nology — 把复杂运维变简单" width="100%"/>
  </picture>

  <p>
    <em>Developer tools for Kubernetes, Git infrastructure &amp; Agent-native ops.</em><br/>
    面向研发与运维团队的 Go / Rust / TypeScript 工具箱——把集群、代码仓库与智能体，接进同一套可观测、可编排、可交付的工程链路。
  </p>

  <p>
    <a href="https://github.com/orgs/yi-nology/repositories"><img src="https://img.shields.io/badge/54%20repos-3B82F6?style=flat-square&logo=github&logoColor=white" alt="54 public repos"/></a>
    <a href="https://yi-nology.github.io"><img src="https://img.shields.io/badge/官网-22D3EE?style=flat-square&logo=googlechrome&logoColor=black" alt="site"/></a>
    <a href="https://murphyyi.com"><img src="https://img.shields.io/badge/murphyyi.com-34D399?style=flat-square&logo=googlechrome&logoColor=black" alt="web"/></a>
  </p>

  <p>
    <sub>
      <a href="#产品矩阵">产品矩阵</a> ·
      <a href="#工程链路">工程链路</a> ·
      <a href="#更多仓库">更多仓库</a> ·
      <a href="#技术栈">技术栈</a> ·
      <a href="#成员">成员</a>
    </sub>
  </p>
</div>

---

## 产品矩阵

### k7s · Lens 风格 Kubernetes 可视化监控 `兄弟组织 kube-mate`

Tauri 2 + Rust + React 构建的集群监控与运维工具：实时资源表格、服务拓扑、PromQL 即时查询、RBAC 越权审计，内置 AI 助手与 96 个 MCP 工具。桌面 / Web / iPad / Android 四形态。产品线已迁至兄弟组织 [kube-mate](https://github.com/kube-mate)，仍在活跃开发。

[![k7s](https://img.shields.io/badge/k7s-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://github.com/kube-mate/k7s) `Rust` `TypeScript` `Tauri 2`

### GitFerry「摆渡」· 跨网 Git 同步微服务

一站式 Git 同步中枢：任务式跨平台同步（cron / webhook / 手动）、开源发布镜像仓、可恢复冷备、双仓历史回迁。健康分 / RPO / 漂移检测 / 审计哈希链，CLI + MCP + Agent Skills 三种驱动。

[![git-ferry](https://img.shields.io/badge/git--ferry-F05032?style=flat-square&logo=git&logoColor=white)](https://github.com/yi-nology/git-ferry) [`git-ferry-core`](https://github.com/yi-nology/git-ferry-core) `Go` `MCP`

### go-git-platform · 7 大 Git 平台统一 Go SDK

GitHub / GitLab / Gitea / Forgejo / Gitee / GitCode / 工蜂共用一套接口。17 个可选能力接口按需声明，凭证轮转、幂等 ensure、CI 失败日志诊断、字段投影，附 MCP Server。

[![go-git-platform](https://img.shields.io/badge/go--git--platform-00ADD8?style=flat-square&logo=go&logoColor=white)](https://github.com/yi-nology/go-git-platform) [`go-gitcode`](https://github.com/yi-nology/go-gitcode) `Go` `SDK`

### rainbow_bridge 虹桥 · 配置与资源管理平台

编辑有工作区，发布有快照，业务读取有明确版本。文案、主题色、JSON、图片与文件的统一管理，网站 / 客户端 / 后端服务通过 API 读取当前版本，也可锁定指定版本。

[![rainbow_bridge](https://img.shields.io/badge/rainbow__bridge-22D3EE?style=flat-square&logo=letsencrypt&logoColor=white)](https://github.com/yi-nology/rainbow_bridge) `Go` `配置管理`

### code-review-service · AI 代码评审网关

接入 GitHub / GitLab / Gitea / Forgejo / Gitee / GitCode / 工蜂 / Gerrit，用 Open Code Review 做多智能体评审，把可执行的反馈回写为行内评论与 commit status。

[![code-review-service](https://img.shields.io/badge/code--review--service-A78BFA?style=flat-square&logo=codeclimate&logoColor=white)](https://github.com/yi-nology/code-review-service) `Go` `Agent` `Code Review`

### Argus · PR 自动审查与受控变更

给它一个 PR，它读代码、对需求、派多个审查专家，把带证据的报告回帖到 PR 并给出 APPROVE / COMMENT / REQUEST_CHANGES 结论；高危修复走审批票，合并与推送走 preview→confirm 受控写。R1-R5 全管线 + 24 个 MCP 工具，生产 k3s 在役。

[![argus-service](https://img.shields.io/badge/argus--service-A78BFA?style=flat-square&logo=codeclimate&logoColor=white)](https://github.com/yi-nology/argus-service) [`argus`](https://github.com/yi-nology/argus) [`argus-frontend`](https://github.com/yi-nology/argus-frontend) `Go` `TypeScript` `Multi-agent`

### zentao 禅道系 · 轻量项目管理与发布

Wails + Vue 桌面端项目管理，HTTP API 对接禅道数据；发布单管理、部署地址记录、发布快照与导出。

[![zentao-mini](https://img.shields.io/badge/zentao--mini-3B82F6?style=flat-square)](https://github.com/yi-nology/zentao-mini) [`zentao-max`](https://github.com/yi-nology/zentao-max) `Go` `Wails`

### Agent 基础设施 · 编排内核与记忆内核

「编排是代码，LLM 只做单环节」——goagent-kernel 提供确定性编排机制面（报告协议 / 状态机 / 事件总线 / 副作用闸 / 续跑契约 / 介入面），runtime 装配成内存 / SQLite / PostgreSQL 集群三档模板；「记忆是代码，LLM 只做单次提炼」——agent-memory 长期记忆内核覆盖捕获 / 提炼 / 晋升 / 召回 / 存储 / 迁移。

[![goagent-kernel](https://img.shields.io/badge/goagent--kernel-34D399?style=flat-square&logo=robotframework&logoColor=white)](https://github.com/yi-nology/goagent-kernel) [`goagent-runtime`](https://github.com/yi-nology/goagent-runtime) [`agent-memory`](https://github.com/yi-nology/agent-memory) `Go` `Agent` `Memory`

### pulse · 本地优先项目管理 CLI

任务 / 版本 / 成员 / 活动全部存在本机 SQLite，单人离线可用；v1.1 起覆盖研发交付闭环六实体（需求 / 评审 / 会议 / bug / 提测单 / 发版记录），多人协作走飞书多维表格双向同步，内置 MCP Server，可被编码代理直接驱动。

[![pulse](https://img.shields.io/badge/pulse-34D399?style=flat-square&logo=rocket&logoColor=white)](https://github.com/yi-nology/pulse) `Go` `CLI` `MCP`

### bianque 扁鹊 · 智能运维多智能体平台

望闻问切——采集、判读、根因、方案。专家即外置领域包，接入新领域只放包不改平台代码；控制台 / MCP 工具面 / OpenAI 兼容端点 / 外部接入面，四条对外通路。

[![bianque-hub](https://img.shields.io/badge/bianque--hub-F59E0B?style=flat-square&logo=files&logoColor=white)](https://github.com/yi-nology/bianque-hub) `Go` `Agent` `MCP`

### JumpServer MCP · 堡垒机管理面 + 执行面

管理面管资产、账号、授权、命令过滤与审计检索（97 个工具），执行面经堡垒机跑命令、传文件（15 个工具）；共用 kit 底座——协议层、门禁、输出契约、留痕与凭据脱敏。

[![jumpserver-mgmt](https://img.shields.io/badge/jumpserver--mgmt-22D3EE?style=flat-square&logo=jumpserver&logoColor=white)](https://github.com/yi-nology/jumpserver-mgmt) [`jumpserver-exec`](https://github.com/yi-nology/jumpserver-exec) [`jumpserver-kit`](https://github.com/yi-nology/jumpserver-kit) `Go` `MCP`

### shellkit · Bash 库 · 脚手架 · CLI 框架

写运维 shell 的起点：Bash 库 + 脚手架生成器 + CLI 框架，基线 Bash 3.2+，Homebrew 一键安装。

[![shellkit](https://img.shields.io/badge/shellkit-89E051?style=flat-square&logo=gnubash&logoColor=white)](https://github.com/yi-nology/shellkit) [`homebrew-shellkit`](https://github.com/yi-nology/homebrew-shellkit) `Bash` `CLI`

### SidecarOneStep「随航一步」· macOS Sidecar 一键增强

一键连接 iPad 随航、远程控制、自动化集成与 MCP 接入。把 macOS 原生 Sidecar 从「能连」变成「好用」。

[![sidecarOneStep](https://img.shields.io/badge/sidecarOneStep-64748B?style=flat-square&logo=apple&logoColor=white)](https://github.com/yi-nology/sidecarOneStep) `macOS` `MCP`

---

## 工程链路

<p align="center">
  <picture>
    <source media="(max-width: 720px) and (prefers-color-scheme: dark)" srcset="./chain-mobile.svg">
    <source media="(max-width: 720px) and (prefers-color-scheme: light)" srcset="./chain-mobile-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="./chain-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./chain.svg">
    <img src="./chain.svg" alt="工程链路：观测集群 → 流转代码 → 把关交付 → 驾驭智能" width="100%"/>
  </picture>
</p>

---

## 更多仓库

- **脚手架与模板** — [cloudwego-template](https://github.com/yi-nology/cloudwego-template) · [scaffold](https://github.com/yi-nology/scaffold)：CloudWeGo Hertz/Kitex 微服务模板、业务脚手架
- **工程与工具** — [git-manage-service](https://github.com/yi-nology/git-manage-service) · [iam-deploy](https://github.com/yi-nology/iam-deploy) · [promQLInsights](https://github.com/yi-nology/promQLInsights) · [sdk](https://github.com/yi-nology/sdk) · [shell](https://github.com/yi-nology/shell)：Git 管理、IAM 部署、PromQL 分析、Go SDK、常用脚本
- **Go 公共库** — [gopkg](https://github.com/yi-nology/gopkg) · [go-gongfeng](https://github.com/yi-nology/go-gongfeng) · [open-voice-bridge](https://github.com/yi-nology/open-voice-bridge)
- **站点与内容** — [yi-nology.github.io](https://github.com/yi-nology/yi-nology.github.io) · [cv](https://github.com/yi-nology/cv) · [ework](https://github.com/yi-nology/ework) · [go-book](https://github.com/yi-nology/go-book)：组织官网、个人主页、导航站、Golang 入门书
- **简历与演示** — [resume](https://github.com/yi-nology/resume) · [resume-go](https://github.com/yi-nology/resume-go) · [mdresume](https://github.com/yi-nology/mdresume) · [film](https://github.com/yi-nology/film) · [WechatShare](https://github.com/yi-nology/WechatShare)
- **归档** — [agentkit](https://github.com/yi-nology/agentkit)（已迁移至 `oagentkit/*`）· [common](https://github.com/yi-nology/common) · [zentao-release-center](https://github.com/yi-nology/zentao-release-center) · [home-system](https://github.com/yi-nology/home-system) · [home-system-f2e](https://github.com/yi-nology/home-system-f2e) · [sso-system](https://github.com/yi-nology/sso-system) · [wifi-qr](https://github.com/yi-nology/wifi-qr)

---

## 技术栈

<p align="center">
  <img src="./langbar.svg" alt="语言分布" width="100%"/>
</p>

<p align="center"><sub>按 42 个活跃自有仓的主语言计 · 共 54 个公开仓（k7s 产品线在兄弟组织 kube-mate）</sub></p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,rust,react,ts,vue,python,java,kubernetes,docker,git&theme=dark&perline=10" alt="tech stack"/>
</p>

---

## 成员

<div align="center">
  <a href="https://github.com/zy84338719"><img src="https://github.com/zy84338719.png" width="88" height="88" alt="zy84338719"/></a>
  <br/><br/>
  <sub><a href="https://github.com/zy84338719">MurphyYi</a></sub>
</div>

---

<div align="center">

[全部仓库](https://github.com/orgs/yi-nology/repositories) · [组织官网](https://yi-nology.github.io) · [murphyyi.com](https://murphyyi.com) · [k7s（kube-mate）](https://github.com/kube-mate/k7s) · [GitFerry](https://github.com/yi-nology/git-ferry) · [Argus](https://github.com/yi-nology/argus-service)

<sub>© yi-nology · 把复杂运维变简单</sub>

</div>
