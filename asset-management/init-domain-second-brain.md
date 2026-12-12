# 初始化领域第二大脑

## 需求

一个领域从零到能干活，要建域仓加全部档位仓，工具库、平台、实验室三仓齐了才算有交付能力。现在这件事没有定式，靠当场回忆，代价是漏档位、把已存在的仓当不存在、把没检出当成没建仓。

## 意图

分两部分解决。

**部分一：建仓库的定式。** 交付物是步骤 1–6——核存在性、定仓名与档位、抄骨架、建仓推送、推平三层指针、跑验证，21 个仓按序建完挂满。

**部分二：工具库、平台、实验室三仓初始化，合成一个解决方案。** 交付物是步骤 7——三仓各装什么、骨架照谁起，使它们围绕同一处事实源成为「标准库 + 可部署端 + 原型」的一体三面，而不是三个各自为政的空壳。

## 方案

角色先立：执行者 agent，逐条执行并跑验证；判据归 human，仓名与目录名由 human 定，agent 不自造。

### 步骤 1：核存在性

对每个待建的仓名跑 `gh repo view quanttide/<仓名>`，用返回码判定。存在就核内容——仓里已有什么、脚手架是哪一代；不存在才建。**不用 `gh repo list` 的输出做全集判断**：它按创建时间倒序、条数一截断，老仓就落出窗口，据此判「不存在」会直接撞 `Name already exists`。

### 步骤 2：定仓名与 20 个档位

域英文名取 `domains/README.md` 领域清单里那一行的英文命名（如 `产品运营 | product-operation`），短域名取域仓子目录名（如 `operation`）。命名分两类：

| 档位 | 路径 | 仓名 |
| :--- | :--- | :--- |
| 应用 | `apps/qtcloud-<短域>` | 同路径 |
| 标准库 | `packages/quanttide-<短域>-toolkit` | 同路径 |
| 实验室 | `examples/quanttide-<短域>-lab` | 同路径 |
| 陈述型资产 ×11 | `data/{context,journal,profile,intention,insight,roadmap,brochure,report,library,archive,history}` | `quanttide-<资产>-of-<域英文名>` |
| 程序型资产 ×6 | `docs/{tutorial,handbook,specification,gallery,essay,bylaw}` | `quanttide-<资产>-of-<域英文名>` |

`data/` 与 `docs/` 用「资产 + 所属领域」，`apps/`、`packages/`、`examples/` 用短域名，两套不能混。`.gitmodules` 里 key、path、url 三者路径一致。

### 步骤 3：抄骨架

| 仓型 | 骨架 | 许可 |
| :--- | :--- | :--- |
| 域仓 | README（概述、领域边界、子模块清单、许可）+ AGENTS + CHANGELOG + LICENSE | CC BY 4.0 |
| `data/*` | README（`# 仓名` + 一行中文定位）+ LICENSE | CC BY 4.0 |
| `docs/*` | README + `index.md` + `myst.yml` + CHANGELOG + LICENSE | CC BY 4.0 |
| `examples/*-lab` | LICENSE，骨架文件随原型进来再补 | Apache 2.0 |
| `packages/*-toolkit`、`apps/*` | README（一行定位），代码随契约与端进来再补 | Apache 2.0 |

样本：域仓照 `domains/quanttide-legal`，文档仓照任一 `quanttide-tutorial-of-*`，实验室照任一 `*-lab`。只换仓名与一句定位，样本没有的文件不加。

### 步骤 4：建仓推送

临时目录 `git init -b main` → `git add -A` → `git commit` → `gh repo create quanttide/<仓名> --public --description "<中文定位>" --source . --push`。描述取该仓 README 的中文定位，不另编。

### 步骤 5：建域仓，一次挂满 20 个

域仓先落自己的四件文件（README 的子模块清单写满 20 行、AGENTS、CHANGELOG、LICENSE），再逐条 `git submodule add <url> <path>`，最后 `gh repo create quanttide/quanttide-<域> --source . --push`。**一次挂满，不分批**——分批最容易漏 `data/library`、`data/archive`、`data/history` 这三个低频档位。

### 步骤 6：推平三层指针

子模块仓 → 域仓（`git add <子模块>` 加 CHANGELOG 记一条）→ 根仓（`git add domains/<域>`）。落根仓时同步两处：根 `README.md` 的「领域轴：N 个领域仓库」加一，`domains/README.md` 的目录树与领域清单各加一行。

### 步骤 7：初始化工具库、平台、实验室，合成一个解决方案

三仓同处一个领域，是因为共用同一处事实源（域仓的 `data/`），只是成型度不同：

| 仓 | 装什么 | 起步判据 |
| :--- | :--- | :--- |
| `packages/<域>-toolkit` | 语言无关的标准库：纯逻辑契约与实现，无界面、无部署 | 第一个真实契约落进来才建包 |
| `apps/qtcloud-<短域>` | 可部署的应用，六个 scope | 六个 scope 全部起骨架 |
| `examples/<域>-lab` | 未定型的原型与实验，结构自由 | 有原型才往里放，不预铺目录 |

平台侧仓根纪律文件：`AGENTS.md`、`CONTRIBUTING.md`、`CHANGELOG.md`、`ROADMAP.md`、`STATUS.md`、`LICENSE`、`.gitignore`，另加 `manifests/`、`scripts/`、`tests/` 三处落位。

六个 scope 的落位与骨架：

| scope | 形态 | 骨架 |
| :--- | :--- | :--- |
| `docs/` | MyST 文档站 | `myst.yml`（toc：首页、介绍、用户指南、开发者指南、API 参考）+ 五篇 `index.md` + `CHANGELOG.md` |
| `src/cli` | Rust clap | `Cargo.toml`（bin 名不带 `-cli`）+ `src/main.rs` |
| `src/lite` | Vite + React + TypeScript | `package.json`、`index.html`、三个 tsconfig、`vite.config.ts`、`eslint.config.js`、`src/{main,App}.tsx`、`src/vite-env.d.ts` |
| `src/site` | 同上，与 lite 同构 | 同上 |
| `src/provider` | Go 单二进制 | `go.mod`、`cmd/server/main.go`（含 `/healthz`）、`Dockerfile` |
| `src/studio` | Flutter | `pubspec.yaml`、`analysis_options.yaml`、`lib/main.dart`、`test/`、`doc/index.md` 模块划分 |

每个 scope 配 `README.md`、`AGENTS.md`、`CHANGELOG.md`、`ROADMAP.md`，各自打 `<scope>/vX.Y.Z` 标签，没有统一出口。

三者合成一个解决方案的方式：**工具库出契约与实现，平台出可部署的端，实验室出没定型的原型，事实源只有域仓一份。** 应用里不另存内容数据，原型定型后进平台或工具库，不进实验室第二遍。

### 步骤 8：跑验证

- `cd src/cli && cargo build && cargo fmt --check`
- `cd src/provider && go vet ./... && go build ./...`，起服务打 `/healthz` 看回包
- `cd src/lite && npm install && npm run build && npm run lint`，`src/site` 同
- `cd src/studio && flutter analyze && flutter test`
- 仓根 `git submodule status --recursive | grep -c '^-'` 为 0

四个代码 scope 各跑一遍才算骨架能用；没跑过的骨架只算文件在位。首次 `tsc -b` 若报样式导入无声明，补 `src/vite-env.d.ts`。

## 验收

- 能说清为什么先 `gh repo view` 再建——列表会截断，据此判「不存在」会撞名；
- 能不看文档报出 20 个档位路径，并说清哪些用「资产 + 所属领域」、哪些用短域名；
- 能在新领域一次走完 1–6 步，推完三层指针 0 ahead、未检出为 0；
- 能对着工具库、平台、实验室三个仓说清某份东西该落哪一个，以及为什么应用里不另存事实；
- 遇到老仓（jupyter-book 那代脚手架）能判断出这是收编不是新建，不把 `_toc.yml` 当现行骨架抄。
