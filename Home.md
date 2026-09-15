# Piniverse 文档中心

**Piniverse** 是基于 [Pi](https://github.com/earendil-works/pi)（`@earendil-works/pi-coding-agent`）的对等会话网络。本 wiki 是 [`Hab1nA/Piniverse`](https://github.com/Hab1nA/Piniverse) 仓库 `docs/` 目录的镜像；代码、构建说明与开发约定（AGENTS.md）请回主仓库查看。

快速路径：`00 → 01 → 11`。

| 页面 | 内容 |
| --- | --- |
| [00 · 愿景与核心思想](00-vision) | 为什么反对机构式层级；八条设计原则；诚实清单 |
| [01 · 术语与核心概念](01-concepts) | 全部术语的规范定义 + 概念关系图 |
| [02 · 总体架构](02-architecture) | 五层模型、四个组件、`.piniverse/` 文件布局、消息端到端路径 |
| [03 · 消息协议（PVMP）](03-message-protocol) | 11 字段信封、16 种消息类型、投递语义、Pi 注入对齐 |
| [04 · 控制关系与任务契约](04-control-relations) | 契约状态机、权利义务表、"关系即协议"、无环规则 |
| [05 · 注册与生命周期](05-registry-lifecycle) | 身份（PID）、注册表分片、发现、spawn 语义、崩溃恢复 |
| [06 · 网络动力学](06-network-dynamics) | 自发组织、死锁防护、失控四件套、终止性论证 |
| [07 · 上下文与信息流](07-context-information) | 传指针不传全文、逐跳摘要、与 compaction 协同 |
| [08 · 安全与治理](08-safety-governance) | 策略文件、钩子执行点、预算计量、审计、操作员权力 |
| [09 · 场景走查](09-scenarios) | 三个端到端剧本（时序图），即未来的集成测试脚本 |
| [10 · 范式对比](10-comparison) | 对机构式子代理、handoff、群聊、A2A 的系统对比 |
| [11 · 实现路线](11-implementation) | Pi API 映射表、组件布局、里程碑 M1–M4 |
| [开放问题](open-questions) | 15 个未决事项 + 轻量 ADR 约定 |
| [ADR](ADR) | 架构决策记录（实现期收敛立档处） |
