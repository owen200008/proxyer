# Research Outline & Decisions

**Feature**: 前后端分离代理服务  
**Branch**: 001-go-vue-proxy-service  
**Date**: 2025-10-17

## Unknowns & Tasks

- Vue 版本与依赖选择（Router/状态管理）：研究最佳实践与稳定版本。
- Go 版本与 HTTP 框架（net/http vs echo/gin）：比较稳定性与维护成本。
- 数据库类型与连接策略：选择适配端点静态配置的持久化方案。
- 测试框架与覆盖策略：前端（Vitest/Cypress）、后端（go test + 集成/契约）。
- 部署平台与环境：容器化与日志/观测方案边界。
- 性能目标与约束：转发���延迟与错误模型可观测性。

## Decisions

- Vue 3 + Vue Router + Pinia：
  - Rationale: 社区成熟、组合式 API 有利于状态管理与测试。
  - Alternatives: Vuex（已被 Pinia 取代）、纯路由状态（不适合复杂交互）。

- Go 1.22 + net/http：
  - Rationale: 标准库稳定、依赖少、易于契约测试；后续可用中间件模式扩展。
  - Alternatives: gin/echo（更易上手但引入额外依赖与抽象）。

- 数据库：PostgreSQL 存储端点静态配置：
  - Rationale: 可靠、易迁移、结构化配置适配；支持事务一致性。
  - Alternatives: 文件配置（变更流程不易控）、SQLite（单机可行但扩展性受限）。

- 测试：前端 Vitest + Cypress；后端 go test + 集成/契约：
  - Rationale: 单元与 E2E 覆盖主要流，契约测试保障接口一致性。
  - Alternatives: Jest（更偏 React 生态）、其他 E2E 框架（维护成本相近）。

- 部署：Linux 容器化（含结构化日志输出与会话跟踪）：
  - Rationale: 易于运维与扩缩；与可观测性集成良好。
  - Alternatives: 裸机部署（运维成本高）、无���（对代理转发控制不利）。

- 性能与约束：
  - Decision: 以用户感知即时为目标；列表准确率≥99%；限制高频切换与重试。
  - Alternatives: 过度指标化（偏技术细节，违背规范的技术无关性）。

## Consolidated Rationale

上述选择遵循“HTTP API 优先、契约优先、测试优先、可观测与简洁”原则，便于后续演进与治理。
