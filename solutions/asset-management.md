# 资产管理解决方案

资产管理方向：管仓族与资产的落位——一个领域从零建起来要哪些仓、每个仓装什么、工具库与平台与实验室怎么合成一个解决方案。方案「初始化领域第二大脑」：建仓库的定式，加工具库、平台、实验室三仓的初始化。

写给下一个到客户现场交付的 FDE 咨询师：你在现场把某个领域的第二大脑立起来，客户第二天就该能按量潮的方式想事做事。这页是照着执行的单子。

## 困境

客户现场第一天要能答三件事：这个领域想做什么、先动哪只脚、什么时候算做完。答案在档位里——意图给想做什么，路线图给先动哪只脚，档案与报告给现状与结果，教程与手册给做法。缺一档，那条就答不出来。

档位决定仓族的形状：根仓下每域一份域仓，域仓里的 `data/`、`docs/` 档位与 `apps/`、`packages/`、`examples/` 都是独立 git 仓，以子模块指针连到域仓、域仓再连到根仓。一个新领域建 **21 个仓**：1 个域仓加 20 个档位仓——应用一个、标准库一个、实验室一个、陈述型资产十一个（语境、日志、档案、意图、洞察、路线图、宣传册、报告、参考、归档、历史）、程序型资产六个（教程、手册、标准、案例集、札记、章程）。标准库、平台、实验室齐了有交付能力，`data/` 十一个与 `docs/` 六个成套了有落脚处。

现场的时间只够建一遍，返工一次就拖过窗口。

## 原因

根因：领域第二大脑的仓族形状与档位规则没有被写成一张照做的单子，每次现场都靠记忆重建。

加剧因素：现场时间只够建一遍，返工一次就拖过窗口；二十个档位仓加一个域仓、三层指针，漏一环就散。

典型表现：漏建低频档位（library / archive / history）；分批挂子模块，收尾总漏；仓名、路径、url 三者不一致；名字相近的仓撞 `Name already exists`。

## 处方

把建仓定式写成一张可照做的单子：一次建满二十个档位，一次挂满子模块，三层指针推平。

### 步骤 1：核存在性

对每个待建的仓名跑 `gh repo view quanttide/<仓名>`。返回 0 的仓已经存在，先看里面有什么、脚手架是哪一代；返回非 0 才建。仓列表按创建时间倒序、条数会截断，拿它判全集会让老仓落出窗口，再建就撞 `Name already exists`。

### 步骤 2：定仓名与 20 个档位

域英文名取 `domains/README.md` 领域清单里那一行的英文命名（如 `产品运营 | product-operation`），短域名取域仓子目录名（如 `operation`）。

| 档位 | 路径 | 仓名 |
| :--- | :--- | :--- |
| 应用 | `apps/qtcloud-<短域>` | 同路径 |
| 标准库 | `packages/quanttide-<短域>-toolkit` | 同路径 |
| 实验室 | `examples/quanttide-<短域>-lab` | 同路径 |
| 陈述型资产 ×11 | `data/{context,journal,profile,intention,insight,roadmap,brochure,report,library,archive,history}` | `quanttide-<资产>-of-<域英文名>` |
| 程序型资产 ×6 | `docs/{tutorial,handbook,specification,gallery,essay,bylaw}` | `quanttide-<资产>-of-<域英文名>` |

`data/` 与 `docs/` 用「资产 + 所属领域」，`apps/`、`packages/`、`examples/` 用短域名。`.gitmodules` 里 key、path、url 三者路径一致。

### 步骤 3：抄骨架

| 仓型 | 骨架 | 许可 |
| :--- | :--- | :--- |
| 域仓 | README（概述、领域边界、子模块清单、许可）+ AGENTS + CHANGELOG + LICENSE | CC BY 4.0 |
| `data/*` | README（`# 仓名` + 一行中文定位）+ LICENSE | CC BY 4.0 |
| `docs/*` | README + `index.md` + `myst.yml` + CHANGELOG + LICENSE | CC BY 4.0 |
| `examples/*-lab` | LICENSE（骨架文件随原型进来再补） | Apache 2.0 |
| `packages/*-toolkit`、`apps/*` | README（一行定位），代码随契约与端进来再补 | Apache 2.0 |

样本：域仓照 `domains/quanttide-legal`，文档仓照任一 `quanttide-tutorial-of-*`，实验室照任一 `*-lab`。只换仓名与一句定位，样本里的其余文件原样带过来。

### 步骤 4：建仓推送

临时目录 `git init -b main` → `git add -A` → `git commit` → `gh repo create quanttide/<仓名> --public --description "<中文定位>" --source . --push`。描述取该仓 README 的中文定位。

### 步骤 5：建域仓，一次挂满 20 个

域仓先落四件文件：README（子模块清单写满 20 行）、AGENTS、CHANGELOG、LICENSE，再逐条 `git submodule add <url> <path>`，最后 `gh repo create quanttide/quanttide-<域> --source . --push`。一次挂满——分批挂到收尾总会漏 `data/library`、`data/archive`、`data/history` 这三个低频档位。

### 步骤 6：推平三层指针

子模块仓 → 域仓（`git add <子模块>` 加 CHANGELOG 记一条）→ 根仓（`git add domains/<域>`）。落根仓时同步两处：根 `README.md` 的「领域轴：N 个领域仓库」加一，`domains/README.md` 的目录树与领域清单各加一行。

### 步骤 7：初始化标准库、平台、实验室

三仓同处一个领域，共用域仓的 `data/` 作事实源，区别在成型度：

| 仓 | 装什么 | 起步判据 |
| :--- | :--- | :--- |
| `packages/<域>-toolkit` | 语言无关的标准库：纯逻辑契约与实现，无界面、无部署 | 第一个真实契约落进来才建包 |
| `apps/qtcloud-<短域>` | 可部署的应用，六个 scope | 六个 scope 全部起骨架 |
| `examples/<域>-lab` | 未定型的原型与实验，结构自由 | 有原型才往里放 |

平台侧的仓根放 `AGENTS.md`、`CONTRIBUTING.md`、`CHANGELOG.md`、`ROADMAP.md`、`STATUS.md`、`LICENSE`、`.gitignore`，另加 `manifests/`、`scripts/`、`tests/` 三处落位。六个 scope 的骨架：

| scope | 形态 | 骨架 |
| :--- | :--- | :--- |
| `docs/` | MyST 文档站 | `myst.yml`（toc：首页、介绍、用户指南、开发者指南、API 参考）+ 五篇 `index.md` + `CHANGELOG.md` |
| `src/cli` | Rust clap | `Cargo.toml`（bin 名不带 `-cli`）+ `src/main.rs` |
| `src/lite` | Vite + React + TypeScript | `package.json`、`index.html`、三个 tsconfig、`vite.config.ts`、`eslint.config.js`、`src/{main,App}.tsx`、`src/vite-env.d.ts` |
| `src/site` | 与 lite 同构 | 同上 |
| `src/provider` | Go 单二进制 | `go.mod`、`cmd/server/main.go`（含 `/healthz`）、`Dockerfile` |
| `src/studio` | Flutter | `pubspec.yaml`、`analysis_options.yaml`、`lib/main.dart`、`test/`、`doc/index.md` 模块划分 |

每个 scope 配 `README.md`、`AGENTS.md`、`CHANGELOG.md`、`ROADMAP.md`，各自打 `<scope>/vX.Y.Z` 标签，出口彼此独立。

三仓合成一个解决方案：标准库出契约与实现，平台出可部署的端，实验室出没定型的原型，事实源只有域仓一份。应用里不存内容数据，原型定型后进平台或标准库。

### 步骤 8：跑验证

- `cd src/cli && cargo build && cargo fmt --check`
- `cd src/provider && go vet ./... && go build ./...`，起服务打 `/healthz` 看回包
- `cd src/lite && npm install && npm run build && npm run lint`，`src/site` 同
- `cd src/studio && flutter analyze && flutter test`
- 仓根 `git submodule status --recursive | grep -c '^-'` 为 0

四个代码 scope 各跑一遍，骨架才算能用。首次 `tsc -b` 报样式导入无声明时，补 `src/vite-env.d.ts`。

## 反馈

- 你能报出 20 个档位路径，并说清哪些用「资产 + 所属领域」、哪些用短域名。
- 按 1–6 步走完，三层指针 0 ahead、未检出为 0。
- 客户问某份内容该落哪个仓，你当场答得出是标准库、平台还是实验室。
- 遇到上一代脚手架的仓（jupyter-book 那代），判得出这是收编而不是新建。
- 信号：现场返工次数与漏建档位数。两者为 0 说明定式立住；收尾还在补 library / archive / history，说明没有一次挂满。

## 蓝图

- **老仓收编**：已存在但脚手架过时的仓怎么迁到现行文档站体例。
- **档位裁剪**：哪些领域可以少于全量档位，判据是什么。
