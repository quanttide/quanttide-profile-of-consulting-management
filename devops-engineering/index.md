# 工程交付解决方案

## 需求

发布总出事，职责说不清。工程从规划到监控没有统一动作与验收，断在哪一环都没人指得出来。事实源 [stage/](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/index.md)。

对外交付时还有一个缺口：合同里的边界没写清——范围、阶段、源码、平台四件事含糊，验收时就扯皮。

## 意图

分两部分解决。

第一部分，对内把流程做成规范：规划到监控九阶段逐项交付，每阶段有明确动作与验收。

第二部分，对外把边界写成文字：范围、阶段、源码、平台四件在合同里各有一处落点。

## 方案

- [`lifecycle-delivery/`](lifecycle-delivery/index.md) — 工程生命周期交付（已开工）：九阶段逐项交付
- `contract-boundary/` — 工程合同边界四件（scope / stage / source / platform），已确定未展开；事实源 [contract/](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/contract/index.md)

## 验收

- 九个阶段各有可指认的动作与验收文本
- 每次发布留有审计记录
- 合同里的范围、阶段、源码、平台四件都有明文，不靠口头约定
