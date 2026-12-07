# PitQuant Open Data（公开数据与一手原始链接存档库）

存放 `PitQuant` 旗下所有研究、开源书、数据可视化与回测项目的**公开权威数据与一手原始来源链接**。

> **核心原则**：凡进本仓的数据，必须附带可核验的一手原始链接（官方统计公报、政府政策原文、央行报告、上市公司年报、学术工作论文等），并标明发布日期、抓取日期与统计口径。绝不把二手营销号、知乎段子或无源截图当数据。

## 关联项目

- 📖 开源书与互动项目：[pitquant/china-life-backtest](https://github.com/pitquant/china-life-backtest)（《中国人生回测指南（1978–2026）》）

## 已收录数据集总览

| 分类 | 文件路径 | 内容摘要 | 核验状态 |
|---|---|---|---|
| **中国宏观 · GDP** | [datasets/china-macro/gdp-1978-2025.csv](datasets/china-macro/gdp-1978-2025.csv) | 1978–2025 现价 GDP（含 2006–2025 逐年官方数据与 1978–2000 关键节点） | 已核验（国家统计局 / 商务部） |
| **中国宏观 · 货币与社融** | [datasets/china-macro/m2-and-social-financing.csv](datasets/china-macro/m2-and-social-financing.csv) | 1990–2025 广义货币 M2 关键节点与 2025 年末社融存量明细 | 已核验（中国人民银行） |
| **中国宏观 · 城镇化** | [datasets/china-macro/urbanization-1978-2025.csv](datasets/china-macro/urbanization-1978-2025.csv) | 1978–2025 城镇化率与城镇常住人口大迁徙序列 | 已核验（国家统计局） |
| **人类经济史横向对比** | [datasets/global-history/super-cycles-comparison.csv](datasets/global-history/super-cycles-comparison.csv) | 英国工业革命、美国镀金时代、战后日本 1955–1973、亚洲四小龙 vs 中国 1978–2025 | 已核验（含 RIETI 等出处） |
| **关键历史政策原文** | [datasets/policy-and-events/key-policies.csv](datasets/policy-and-events/key-policies.csv) | 1998 房改 23 号文、2021 双减等改变行业与个人命运轨迹的政策发文字号与 gov.cn 原文链接 | 首批已核验，持续扩充 |
| **全仓原始链接总台账** | [sources/INDEX.md](sources/INDEX.md) / [sources/registry.json](sources/registry.json) | 所有公开信息的一手官网 URL、发文机构、发布日期、核心数字与抓取日期总索引 | 持续更新 |

## 规划补齐的公开数据板块

- [datasets/china-wages-and-assets/](datasets/china-wages-and-assets/README.md)：国家统计局历年城镇非私营/私营平均工资、CPI、一线/强二线住宅均价、A股/纳指/黄金/比特币年度回报基准；
- [datasets/china-education-and-exams/](datasets/china-education-and-exams/README.md)：教育部历年高考报名/录取人数与录取率、各省 985/211 录取率、研究生扩招与国考报录比。

## 许可协议

- 原始政府公报与公共统计数据版权归原发布机构所有；
- 本仓整理的结构化 CSV/JSON 与索引文档采用 **CC BY 4.0** / **MIT** 开源。
