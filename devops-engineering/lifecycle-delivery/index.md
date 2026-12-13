# 工程生命周期交付

## 困境

工程从规划到监控没有统一动作与验收，代价是发布总出事、职责说不清。事实源 [stage/](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/index.md)，每个阶段一篇手册。

九个阶段各自成篇，缺哪一环就断在哪一环：规划没有任务管理、开发没有子模块边界、Git 没有提交与分支约定、构建状态没人管、测试覆盖率不明、发布没有审计、部署靠手工、运维没有节奏、监控没有指标。

靠口头同步阶段状态也不行——构建、测试、发布三个节点的状态必须能查。

## 原因

根因：阶段没有被定死成「逐项交付 + 明确动作与验收」，每段做法随人而异，交接处最薄。

加剧因素：阶段状态靠口头与会议同步，构建、测试、发布三个关键节点没有可查的落点。

典型表现：九环里总有几环缺失；出事时没人指得出断在哪一环，只能找当时的人问。

## 方案

把九阶段逐项定死，每阶段给动作、执行者、场合与验收，下游拿得到上游产物。方法本体在手册 stage 目录，这里给阶段、执行者与场合。

1. **规划**（研发负责人，项目启动）——需求与任务管理（[plan.md](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/plan.md)）
2. **开发**（研发工程师，开发期）——子模块化开发管理（[develop.md](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/develop.md)）
3. **Git 规范**（研发工程师，每次提交）——提交类型、分支命名与子模块维护（[git.md](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/git.md)）
4. **构建**（研发工程师，合入前）——构建状态管理（[build.md](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/build.md)）
5. **测试**（研发工程师，合入前）——测试状态与覆盖率（[test.md](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/test.md)）
6. **发布**（发布负责人，每次发版）——版本发布与审计（[release/](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/release/index.md)）
7. **部署**（研发工程师，发版后）——持续部署（[deploy.md](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/deploy.md)）
8. **运维**（研发工程师，日常）——日常运维（[operate.md](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/operate.md)）
9. **监控**（研发工程师，持续）——运行监控（[monitor.md](https://github.com/quanttide/quanttide-devops/blob/main/docs/handbook/stage/monitor.md)）

## 反馈

- 九个阶段各有可指认的动作与验收文本，断在哪一阶段能指出来。
- 每次发布留有审计记录，事后能查这次发了什么。
- 构建与测试状态在系统里查得到，不靠口头或会议同步。
- 阶段交接时，下游拿得到上游的产物。
- 信号：发布出事时几分钟内能指到具体阶段与缺失动作，说明链条可用；仍要「找当时的人问」，说明某阶段的验收没落地。
