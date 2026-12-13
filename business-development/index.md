# 商务接单解决方案

## 困境

需求没对齐就报价。客户类型与真实痛点没搞清，价格和周期先给出去了，后面全是返工。事实源 [商务调研工作手册](https://github.com/quanttide/quanttide-business/blob/main/docs/handbook/intro/clarify.md)。

客户类型不同交付风格也不同：高校要可存档的正式方案、企业与科研要快速草案、学生要标准化选择。用错交付风格比报错价格更致命。

线索也讲质量不讲数量：一个月两三个真实需求比刷一百条无效线索有用。

## 原因

根因：售前没有一道「对齐后才能进报价」的关卡，识别客户、评估需求、报价各自独立，先报价后对齐成了常态。

加剧因素：客户类型与交付风格没有绑定；线索真伪没有前置筛选，无效线索直接消耗评估资源。

典型表现：报价出去后返工；一套标准打所有客户；客户类型没搞清就进入评估。

## 方案

从识别客户到收款，每道关都有事实源与前置条件，任一项基石不明不报价。

- [`client-discovery/`](client-discovery/index.md) — 商务调研（已开工）：识别客户、获取线索、评估需求、组建团队、售前清单验收
- `quotation/` — 定价与报价，已确定未展开；事实源 [quotation.md](https://github.com/quanttide/quanttide-business/blob/main/docs/handbook/intro/quotation.md)
- `negotiation/` — 商务谈判，已确定未展开；事实源 [negotiation.md](https://github.com/quanttide/quanttide-business/blob/main/docs/handbook/intro/negotiation.md)
- `contract/` — 合同与收款，已确定未展开；事实源 [contract.md](https://github.com/quanttide/quanttide-business/blob/main/docs/handbook/intro/contract.md)

## 反馈

- 每一单都能说出客户类型与对应交付风格。
- 未明确客户类型与数据源，不出现报价。
- 报价前售前清单逐项核完，缺口为零。
- 价格不由销售先承诺。
- 信号：返工单占比。返工多说明对齐关卡没拦住；返工趋零且报价后改动少，说明关卡起了作用。
