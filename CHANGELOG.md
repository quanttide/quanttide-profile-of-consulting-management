# Changelog

## [Unreleased]

### Changed

- 根 README 随方案迁出更新：去掉五个方向与 `solutions/` 组织说明，改列已迁出方案的案例集与手册去向。

## [0.1.3] - 2026-12-15

### Changed

- 学习管理方案改写：困境根因分层，补事实源与组织分工、五条验收；在班补「加分」机制（任何一项加分须有第二个人经手），出班补「班委周会」五条自运转判据；事实源分层与「总结归班助」的分工未动。
- 软件工程方案修订：失效归档保留记录，反馈补两个率与适用边界，修复 frontmatter。
- 补齐 `vibe-coding` 与 `vibe-working` 方案：补 frontmatter，处方落成可照做的步骤，反馈落成可验证的判据。

### Removed

- 固化方案升为案例，迁入 `docs/gallery/solutions/`，档案不留副本：`learning-management`（含四个生命周期子方案）、`vibe-working`、`vibe-coding`、`software-engineering` 与 `consulting-management`（后两者主方案与 clarify / summarize / verify 三个子方案先合并为单篇）。方向目录随之删除，根 README 方向清单由九个改为五个。
- 五个方向方案迁出档案，不留副本：`game-development` 迁入 quanttide-game 手册 `docs/handbook/feedback/index.md`，`asset-management` 迁入 quanttide-asset 手册 `docs/handbook/initialization/index.md`；`product-development`、`infrastructure`、`meta-engineering` 三篇删除。方向目录与 `solutions/` 删除。

## [0.1.2] - 2026-12-14

### Added
- 新增学习管理解决方案文档，涵盖事实源分层、组织三层结构、收评公示与反馈即作业机制

### Changed
- 将学习管理方案按生命周期拆分为四个阶段的子方案，分别对应招生、入学、参与和退出四个阶段
- 精简学习管理方案描述与处方开头的表述

## [0.1.1] - 2026-12-13

### Changed

- 四段文法第三段由「方案」更名为「处方」，避免与整体「解决方案」重复；体例说明、方向页与子方案同步。

## [0.1.0] - 2026-12-13

### Added

- 初始化档案仓，按「方向 → 方案 → 步骤」三层组织，方案正文统一为 困境 → 原因 → 方案 → 反馈 四段。
- 方向清单（九个）：`product-development`（需求与设计）、`software-engineering`（软件工程）、`vibe-working`（AI 办公工作流）、`vibe-coding`（AI 编程）、`game-development`（游戏研发）、`infrastructure`（基础设施）、`meta-engineering`（元工程）、`asset-management`（资产落位）、`consulting-management`（咨询管理）。
- `software-engineering`：主方案与 `clarify.md`（问题澄清）、`summarize.md`（总结：从日志到档案）、`verify.md`（验证：从软件方案到对外口径）。
- `consulting-management`：方向页把咨询工作本身写成可执行、可移交的方案；`clarify.md`（接触澄清）以日志为唯一入口，`summarize.md`（日志到方案）按四段总结、锚在会重演的困境上，`verify.md`（从咨询方案到对外口径）把价值总结进 `data/brochure/solutions/`。
- `asset-management`：老仓收编与档位裁剪两条蓝图；首个方案 `init-domain-second-brain.md`。
- `meta-engineering`：派活与验收、档案与代码同步、判据的收与删三条蓝图；首个方案 `domain-switching.md`。
- `infrastructure`：资产清点与变更回滚两条待建方案。
- `game-development`：方案 `feedback.md`，四角色与判据清单。
- `vibe-working`：AI 办公平台选择并入方向页，WorkBuddy + 腾讯文档组合。
- `product-development`：方向页与 `clarify.md`，主线「解释只讲一次」。

### Changed

- 全部内容文档按四段重写；方案落位从一个方案一个目录改为一方案一文件。
- 根 README「档案体例」四段定为 困境 / 原因 / 方案 / 反馈。

### Removed

- 删除方向 `business-development`（商务接单）、`devops-engineering`（工程交付）、`human-resources`（人才培养与雇佣）及其子方案 `client-discovery`、`lifecycle-delivery`、`talent-development`。
