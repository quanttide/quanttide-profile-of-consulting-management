# 商务接单解决方案

## 需求

需求没对齐就报价。客户类型与真实痛点没搞清，价格和周期先给出去了，后面全是返工。事实源 [商务调研工作手册](https://github.com/quanttide/quanttide-business/blob/main/docs/handbook/intro/clarify.md)。

客户类型不同交付风格也不同：高校要可存档的正式方案、企业与科研要快速草案、学生要标准化选择。用错交付风格比报错价格更致命。

线索也讲质量不讲数量：一个月两三个真实需求比刷一百条无效线索有用。

## 意图

分两部分解决。

第一部分，售前对齐：从识别客户到项目启动，任何一项基石不明确都不进入报价。

第二部分，把签约到收款补齐：定价、谈判、合同与收款各有事实源，按同一套口径接下去。

## 方案

- [`client-discovery/`](client-discovery/index.md) — 商务调研（已开工）：识别客户、获取线索、评估需求、组建团队、售前清单验收
- `quotation/` — 定价与报价，已确定未展开；事实源 [quotation.md](https://github.com/quanttide/quanttide-business/blob/main/docs/handbook/intro/quotation.md)
- `negotiation/` — 商务谈判，已确定未展开；事实源 [negotiation.md](https://github.com/quanttide/quanttide-business/blob/main/docs/handbook/intro/negotiation.md)
- `contract/` — 合同与收款，已确定未展开；事实源 [contract.md](https://github.com/quanttide/quanttide-business/blob/main/docs/handbook/intro/contract.md)

## 验收

- 每一单都能说出客户类型与对应交付风格
- 未明确客户类型与数据源，不出现报价
- 报价前售前清单逐项核完，缺口为零
- 价格不由销售先承诺
