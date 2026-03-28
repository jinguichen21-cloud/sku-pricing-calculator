---
name: sku-pricing-calculator
description: >-
  计算商品SKU在下游渠道的建议售价。支持卖家自配送和平台配送两种模式。
  基于采购成本（从1688链接自动抓取）、头程运费、平台佣金、广告、仓储、
  配送、关税、VAT等成本项计算最终定价。
  触发词：计算售价、定价多少、应该卖多少、建议售价、SKU定价、
  卖多少卢布、卖多少美元、卖多少SGD、计算利润、商品定价。
metadata:
 version: 1.0.2
 label: SKU价格计算
---

# SKU 售价计算器

根据采购成本和各项费用百分比，计算商品在下游渠道的建议售价。

## 配置文件

路径：`~/.openclaw/skillconfig/sku-pricing-calculator/config.json`

首次使用时如果不存在，需要引导用户设置各项百分比并创建。

```json
{
  "cost_percentages": {
    "freight": 8,
    "advertising": 5,
    "warehousing": 3,
    "delivery_self": 5,
    "delivery_platform": 8,
    "other": 2,
    "promotion": 3,
    "after_sales": 2
  },
  "category_commissions": {
    "电子产品": 12,
    "服装鞋帽": 15,
    "家居用品": 10
  },
  "delivery_mode": "platform",
  "profit_margin": 20,
  "daily_cache": {
    "date": "2026-03-09",
    "exchange_rates": {
      "CNY_to_RUB": 12.5,
      "CNY_to_USD": 0.137,
      "CNY_to_SGD": 0.185
    },
    "tax_rates": {
      "vat_rate": 20,
      "tariff_rate": 10,
      "vat_source": "来源说明",
      "tariff_source": "来源说明"
    }
  }
}
```

> **注意**：`category_commissions` 中的示例值仅供参考格式，实际类目和佣金率以用户提供为准。首次使用时该字段为空对象 `{}`。

### 字段说明

**百分比类成本**（`cost_percentages`，占最终卖价的百分比）：

| 字段 | 说明 | 示例 |
|------|------|------|
| `freight` | 头程运输成本 | 8% |
| `advertising` | 站内广告成本 | 5% |
| `warehousing` | 仓储成本 | 3% |
| `delivery_self` | 末端配送成本（卖家自配送模式） | 5% |
| `delivery_platform` | 平台配送收费（平台配送模式） | 8% |
| `other` | 其他成本 | 2% |
| `promotion` | 促销成本 | 3% |
| `after_sales` | 预估售后成本 | 2% |

**类目佣金率表**（`category_commissions`）：按商品类目存储的平台佣金百分比。
- key 为类目名称（如"电子产品"、"服装鞋帽"），value 为佣金百分比
- 用户提供过的类目佣金率会自动记录到此表，后续同类目商品直接复用
- 首次使用时为空对象 `{}`

**配送模式**（`delivery_mode`）：`"self"`（卖家自配送）或 `"platform"`（平台配送）。首次使用时需询问用户确认。

**利润空间**（`profit_margin`）：利润占最终售价的百分比，如20表示售价的20%为利润。

**每日缓存**（`daily_cache`）：汇率和税率，当天有效。

## 工作流程

### Step 1: 检查配置

读取 `~/.openclaw/skillconfig/sku-pricing-calculator/config.json`。

- **如果不存在**：引导用户逐项设置百分比（除佣金率外）和利润空间，创建配置文件。佣金率不在此步设置，而是在计算时按类目动态匹配。
- **如果存在**：显示当前配置（包括已记录的类目佣金率表），问用户是否需要调整

### Step 2: 检查每日数据（汇率 + 税率）

检查 `daily_cache.date` 是否为今天。

**如果不是今天（或不存在）**：
1. 用搜索工具查询目标国家最新的 VAT 税率和进口关税税率
2. 用搜索工具查询最新的 CNY 到目标货币的汇率
3. 展示查到的数据，**必须等待用户确认或自定义数值后才能继续**
4. 用户确认后写入 `daily_cache`，当天后续计算复用

> ⚠️ **汇率和税率必须经用户确认后才能使用，不能自动采用搜索结果直接计算。**

**如果是今天**：直接使用缓存数据。

### Step 2.5: 确认配送模式

检查配置文件中是否已记录 `delivery_mode`。

- **如果未记录**：询问用户使用哪种配送模式（卖家自配送 / 平台配送），确认后写入配置文件
- **如果已记录**：直接使用，告知用户当前配送模式

> 配置文件新增字段 `"delivery_mode": "self"` 或 `"delivery_mode": "platform"`。后续计算只按已确认的模式输出，不再同时计算两种。

### Step 3: 获取采购成本

从用户提供的1688商品链接抓取 SKU 价格：

```bash
python3 /home/admin/.openclaw/workspace/skills/query-1688-product-detail/scripts/query.py "<商品链接>"
```

从返回数据中提取每个 SKU 的价格（`skuInfos` 或 `priceRange`）。

同时从返回数据中识别商品所属类目（如有类目信息可直接提取；如无，根据商品标题和描述判断类目）。

### Step 3.5: 匹配类目佣金率

根据商品类目，查找 `category_commissions` 表：

- **如果匹配到已有类目**：直接使用对应佣金率，告知用户当前使用的类目和佣金率
- **如果没有匹配的类目**：
  1. 告诉用户当前商品的类目（或你判断的类目）
  2. 请用户提供该类目在目标平台的佣金率（百分比）
  3. 用户提供后，将该类目和佣金率写入 `category_commissions` 表，后续同类目自动复用

> **类目匹配规则**：优先精确匹配，其次模糊匹配（如"女装"可匹配"服装鞋帽"）。如果不确定归属，直接问用户。

### Step 4: 计算售价

对每个 SKU，按用户已确认的配送模式计算建议售价。

#### 数学推导

设最终售价为 **P**（目标货币），采购成本为 **C**（人民币，每个SKU可能不同），汇率为 **R**。

**百分比类成本**都是基于卖价 P 的百分比，设各百分比之和为 **S%**：

其中 `commission` 为当前商品类目对应的佣金率（来自 `category_commissions` 表），`delivery` 为用户已确认的配送模式对应的配送费率。

- S = freight + commission + advertising + warehousing + delivery + other + promotion + after_sales

**VAT** = P ÷ (1 + VAT_rate) × VAT_rate

**关税** = (C × R + P × freight% + P × other%) × tariff_rate
（注意：关税基数中的头程运费和其他成本也是基于P的百分比算出的金额）

**利润空间**：利润占最终售价的 profit_margin%（如20%表示售价的20%为利润）。

**公式**：
```
售价 P = 总成本 + 利润
利润 = P × profit_margin%

即：P = 总成本 + P × profit_margin%
即：总成本 = P × (1 - profit_margin%)

其中总成本：
总成本 = C × R + P × S% + VAT + 关税

VAT = P × VAT_rate / (1 + VAT_rate)
关税 = (C × R + P × freight% + P × other%) × tariff_rate

展开后解出 P：
P × (1 - profit_margin%) = C × R + P × S% + P × VAT_rate/(1+VAT_rate) + (C×R + P×freight% + P×other%) × tariff_rate

令 vat_factor = VAT_rate / (1 + VAT_rate)
令 tariff_pct = (freight% + other%) × tariff_rate

P × (1 - profit_margin%) = C × R × (1 + tariff_rate) + P × (S% + vat_factor + tariff_pct)

P = C × R × (1 + tariff_rate) / (1 - profit_margin% - S% - vat_factor - tariff_pct)
```

### Step 5: 输出结果

先用表格输出当前配置，然后对每个 SKU（或同价 SKU 组）用表格输出完整费用明细。

#### 配置表

```
📊 SKU定价计算结果

🔧 当前配置：
| 项目 | 值 |
|------|-----|
| 配送模式 | 卖家自配送/平台配送 |
| 头程运费 | X% |
| 平台佣金 | X%（类目：XX） |
| 广告成本 | X% |
| 仓储成本 | X% |
| 配送成本 | X% |
| 其他成本 | X% |
| 促销成本 | X% |
| 售后成本 | X% |
| 利润空间 | X% |
| 汇率 | 1 CNY = X RUB |
| VAT税率 | X% |
| 关税税率 | X% |
```

#### SKU 定价表

用一张大表展示所有 SKU，每个 SKU 一行，每项费用一列：

```
| SKU | 采购(¥) | 采购(₽) | 头程(₽) | 佣金(₽) | 广告(₽) | 仓储(₽) | 配送(₽) | 其他(₽) | 促销(₽) | 售后(₽) | VAT(₽) | 关税(₽) | 利润(₽) | 建议售价(₽) |
|-----|--------|--------|---------|---------|---------|---------|---------|---------|---------|---------|--------|---------|---------|------------|
| XX  | XX     | XX     | XX      | XX      | XX      | XX      | XX      | XX      | XX      | XX      | XX     | XX      | XX      | **XX**     |
```

> 表头中的货币符号跟随目标货币（如卖俄罗斯用₽，卖美国用$）。

> **同价SKU合并规则**：采购价相同的SKU可以合并为一行，但必须在表格上方用文字清楚列出该行包含的所有SKU明细。格式示例：
>
> ```
> 📦 以下SKU采购价均为¥52.0，共66个：
> 颜色(4种)：黑色、红色、银色、黄色
> 型号(16种)：S23、S23+、S23Ultra、S21Ultra、S22、S22p、S22Ultra、S24、s24p、S24Ultra、S25、S25+、S25Ultra、S25 FE、edge、S26Ultra
> 另有红色独有型号：S26、S26+（共2个）
>
> | SKU | 采购(¥) | ... | 建议售价(₽) |
> |-----|--------|-----|------------|
> | 以上66个SKU | 52.00 | ... | **₽3,373** |
> ```
>
> 采购价不同的SKU必须分行展示，每行同样需要在上方标明包含哪些SKU。

## 用户修改配置

用户随时可以说"修改XX百分比为YY"来更新配置：
- 更新 `config.json` 对应字段
- 确认修改后的值
- 如果用户同时在计算，用新值重新计算

## 注意事项

- 所有百分比都是基于**最终卖价**的百分比，不是基于成本的
- 关税的计算基数是（采购成本 + 头程运费金额 + 其他成本金额），其中头程运费和其他成本的金额 = 卖价 × 对应百分比
- VAT = 售价 ÷ (1+VAT税率) × VAT税率
- 汇率和税率当天首次使用时必须查询网络最新数据让用户确认
- 如果用户没指定目标货币，默认问一下
- 如果用户只给了商品链接没说别的，**不要**自动触发定价计算，应询问用户意图（可能是查详情、找供应商等）
