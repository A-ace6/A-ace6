# 数据分析作品集

求职方向：数据分析、经营分析、BI 分析实习。下面四个项目使用各自的数据集，围绕零售经营与客户运营展开。

## 经营分析与客户运营

**销售额为什么反弹？｜零售经营分析与 Power BI 看板**  
2020 年 5 月，标价销售额环比增长 303%，订单从 80 笔回升到 455 笔，客单价却下降了 29%。与上年同月相比，标价销售额仍低 45%。用 SQL 拆解订单量、客单价和渠道贡献，在四页 Power BI 看板中展示销售趋势、品类贡献和客户分层。  
[看四页报表截图](https://github.com/A-ace6/retail-sales-bi/blob/main/docs/dashboard.md) · [下载 Power BI 报表](https://github.com/A-ace6/retail-sales-bi/raw/refs/heads/main/powerbi/Retail.pbix) · [项目代码与分析](https://github.com/A-ace6/retail-sales-bi)

**哪些老客户会在未来 30 天再次购买？｜复购预测**  
每月用此前 180 天的交易给客户打分，再用之后 30 天的真实购买检验排名。在六个月的留出测试中，每月选取前 10% 客户，梯度提升树名单的平均复购率为 **78.16%**，RFM 规则为 **69.71%**。  
[看逐月回测图](https://github.com/A-ace6/retail-repurchase-30d/blob/main/results/holdout.png) · [模型与实验设计](https://github.com/A-ace6/retail-repurchase-30d)

**营销邮件实际多带来了多少购买？｜随机对照实验**  
用 64,000 名客户的三组随机实验衡量营销增量。相比不发邮件，每千名随机分配客户中，男装邮件在两周内多带来约 **6.8 名购买者**，女装邮件约 **3.1 名**。结合置信区间和贡献毛利率，测算两种素材各自能承受的投放成本。  
[读运营决策简报](https://github.com/A-ace6/hillstrom-email-experiment) · [看成本测算](https://github.com/A-ace6/hillstrom-email-experiment/blob/main/results/breakeven.csv)

## 数据仓库与 BI 开发

**电商数仓与 AI 经营分析系统**  
一笔订单可能对应多件商品和多笔支付，直接关联容易重复累计金额。这个项目围绕 99,441 笔 Olist 订单设计分层数仓与 19 个核心指标，并用 Streamlit 和 DeepSeek 将自然语言问题匹配到预审 SQL 模板，让自助查询与看板共用指标口径。  
[系统架构与查询示例](https://github.com/A-ace6/ecommerce-dw-ai) · [八个 Power BI 页面的指标清单](https://github.com/A-ace6/ecommerce-dw-ai/blob/main/powerbi/README.md)
