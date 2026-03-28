# 阿里国际站经营周报数据字段说明

## 概述

周报数据通过统一聚合接口返回，字段按报告页编码（reportPageCode）分模块组织。
接口：`com.ali.crm.customer.api.data.service.ServiceReportService#queryReportAllData`

报告类型：`reportType = "WEEKLY"`（周报）/ `"MONTHLY"`（月报）

---

## 报告页编码总览

| 编码 | 报告页名称 |
|------|-----------|
| STORE_DATA_OVERVIEW | 店铺数据总览 |
| STORE_DATA_OVERVIEW_MONTHLY | 店铺数据总览（月报） |
| STORE_INFRASTRUCTURE_SITUATION | 店铺基建情况 |
| ACTION_SUGGESTION | 行动建议 |
| OPPORTUNITY_STAR_LEVEL_DATA_OVERVIEW | 商机星等级数据总览 |
| TRADE_STAR_LEVEL_DATA_OVERVIEW | 交易星等级数据总览 |
| STORE_DIAGNOSIS | 店铺诊断 |
| PRODUCT_DATA_OVERVIEW | 商品数据总览 |
| EXPOSURE_TOP10_PRODUCT_DATA | 曝光Top10商品数据 |
| CATEGORY_EXPANSION_SUGGESTION | 品类扩充建议 |
| HOT_PRODUCT_RECOMMEND | 热门商品推荐 |
| BULLET_PRODUCT_RECOMMEND | 爆品定招推荐 |
| BUYER_DISTRIBUTION_DATA | 买家分布数据 |
| P4P_PLAN_OPTIMIZ_SUGGESTION | 直通车计划优化建议 |
| P4P_SEARCH_WORD_OPTIMIZ_SUGGESTION | 直通车买家搜索词优化建议 |
| WENDING_AND_TOP_EXPRESS_EFFECT_DATA | 问鼎&顶展效果数据 |
| BRAND_AD_EFFECT_DATA | 品牌聚量效果数据 |
| BRAND_AD_OPPORTUNITY_RENEWAL_WORD | 品牌广告商机-续约词 |
| BRAND_AD_OPPORTUNITY_NEW_OPPORTUNITY | 品牌广告商机-新商机 |
| STORE_CONVERSION_RATE_ANALYSIS | 店铺转化率分析 |
| STORE_COMMUNICATION_CONVERSION_OVERVIEW | 沟通转化数据总览 |
| STORE_ACCOUNT_DATA_OVERVIEW | 店铺分账号数据总览 |
| BUSINESS_ASSISTANT_USAGE_DATA | 生意助手使用概览 |
| SUPPLY_PRODUCT_INTRODUCTION | 供应链产品介绍 |
| SUPPLY_MARKETING_INTRODUCTION | 供应链营销活动介绍 |
| SUPPLY_MARKETING_DRILL_DOWN | 供应链营销活动-钻享计划 |
| FLOW_SOURCE_CHANNEL_ANALYSIS | 流量来源渠道与分析 |
| P4P_DATA_OVERVIEW_1 | 直通车数据总览（1） |
| P4P_DATA_OVERVIEW_2 | 直通车数据总览（2） |
| FULL_SITE_PROMOTION_DATA_OVERVIEW | 全站推数据总览 |
| STORE_DETAIL_12_MONTHS | 近12个月店铺效果明细 |
| EMPLOYEE_MANAGEMENT | 员工管理 |

---

## 各模块字段详解

### 1. STORE_DATA_OVERVIEW - 店铺数据总览

返回类型：对象

| 字段 | 含义 |
|------|------|
| seImpsCntValue | 搜索曝光次数 |
| seImpsCntRivalAvg | 搜索曝光次数-同行平均 |
| seImpsCntRivalGood | 搜索曝光次数-同行优秀 |
| seImpsCntCycleCrc | 搜索曝光次数-环比 |
| seImpsCntVsGood | 搜索曝光次数-较同行优秀 |
| campImpsCntValue | 营销曝光次数 |
| campImpsCntRivalAvg | 营销曝光次数-同行平均 |
| campImpsCntRivalGood | 营销曝光次数-同行优秀 |
| campImpsCntCycleCrc | 营销曝光次数-环比 |
| campImpsCntVsGood | 营销曝光次数-较同行优秀 |
| seClkCntValue | 搜索点击次数 |
| seClkCntRivalAvg | 搜索点击次数-同行平均 |
| seClkCntRivalGood | 搜索点击次数-同行优秀 |
| seClkCntCycleCrc | 搜索点击次数-环比 |
| seClkCntVsGood | 搜索点击次数-较同行优秀 |
| pvCntValue | 店铺访问次数 |
| pvCntRivalAvg | 店铺访问次数-同行平均 |
| pvCntRivalGood | 店铺访问次数-同行优秀 |
| pvCntCycleCrc | 店铺访问次数-环比 |
| pvCntVsGood | 店铺访问次数-较同行优秀 |
| abCntValue | 商机人数 |
| abCntRivalAvg | 商机人数-同行平均 |
| abCntRivalGood | 商机人数-同行优秀 |
| abCntCycleCrc | 商机人数-环比 |
| abCntVsGood | 商机人数-较同行优秀 |
| uvAbRate | 商机转化率 |
| uvAbRateRivalAvg | 商机转化率-同行平均 |
| uvAbRateRivalGood | 商机转化率-同行优秀 |
| uvAbRateCycleCrc | 商机转化率-环比 |
| uvAbRateVsGood | 商机转化率-较同行优秀 |
| sucOrdAmt | 信保实收金额 |
| sucOrdAmtRivalAvg | 信保实收金额-同行平均 |
| sucOrdAmtRivalGood | 信保实收金额-同行优秀 |
| sucOrdAmtCycleCrc | 信保实收金额-环比 |
| sucOrdAmtVsGood | 信保实收金额-较同行优秀 |
| crtOrdCnt | 起草订单个数 |
| crtOrdCntRivalAvg | 起草订单个数-同行平均 |
| crtOrdCntRivalGood | 起草订单个数-同行优秀 |
| crtOrdCntCycleCrc | 起草订单个数-环比 |
| crtOrdCntVsGood | 起草订单个数-较同行优秀 |
| uvPayordRate | 支付转化率 |
| uvPayordRateRivalAvg | 支付转化率-同行平均 |
| uvPayordRateRivalGood | 支付转化率-同行优秀 |
| uvPayordRateCycleCrc | 支付转化率-环比 |
| uvPayordRateVsGood | 支付转化率-较同行优秀 |

---

### 2. STORE_INFRASTRUCTURE_SITUATION - 店铺基建情况

返回类型：对象

| 字段 | 含义 |
|------|------|
| self7dImps | 搜索曝光量 |
| self7dVisitorUv | 访问次数 |
| self7dLUv | 访问转化率 |
| self7dAb | 商机个数 |
| self7dDAb | 商机个数转化率 |
| self7dAbPay | 成交转化率 |
| self7dSucOrdCnt | 信保成交订单数 |
| platformTotal | 总品量 |
| platformGood | 优品量 |
| platformSuper | 爆品量 |
| fiveMinReplyRate | 极速回复率（我的店铺） |
| fiveMinReplyRateAvg | 极速回复率-同行平均 |
| fiveMinReplyRate20th | 极速回复率-同行优秀 |
| replyTime | 平均回复时长（我的店铺，单位：小时） |
| replyTimeAvg | 平均回复时长-同行平均 |
| replyTime20th | 平均回复时长-同行优秀 |

---

### 3. STORE_DIAGNOSIS - 店铺诊断

返回类型：对象（StarLevelConclusionDto）

| 字段 | 含义 |
|------|------|
| conclusion | 整体结论（如：当前评定星等级、预测星等级、是否有降星风险） |
| advice | 保星/升星建议概述 |
| type | 所用星等级类型：`custom`=商机星等级，`rts`=交易星等级 |
| starAdviceVOList | 建议细化措施列表 |
| starAdviceVOList[].indicatorName | 指标名称 |
| starAdviceVOList[].adviceDetails | 该指标的优化建议列表 |
| starAbilityVOList | 能力项及指标值列表 |
| starAbilityVOList[].abilityItem | 能力项名称（如：商品力、营销力、交易力、服务力） |
| starAbilityVOList[].abilityItemValue | 能力项得分（含单位，如"96分"） |
| starAbilityVOList[].abilityItemPureValue | 能力项得分（纯数字） |
| starAbilityVOList[].abilityStarLevel | 该能力项对应的星等级 |
| starAbilityVOList[].starIndicatorVOList | 该能力项下的具体指标列表 |
| starAbilityVOList[].starIndicatorVOList[].indicatorName | 指标名称 |
| starAbilityVOList[].starIndicatorVOList[].indicatorValue | 店铺表现（含单位） |
| starAbilityVOList[].starIndicatorVOList[].indicatorPureValue | 店铺表现（纯数字） |
| starAbilityVOList[].starIndicatorVOList[].indicatorNextLevelAvgValue | 下一级平均（含单位） |
| starAbilityVOList[].starIndicatorVOList[].indicatorNextLevelAvgPureValue | 下一级平均（纯数字） |

---

### 4. OPPORTUNITY_STAR_LEVEL_DATA_OVERVIEW - 商机星等级数据总览

返回类型：对象（StarLevelDataOverviewDTO）

**starLevelDataDto - 星等级信息**

| 字段 | 含义 |
|------|------|
| star | 评定星等级 |
| realTimeStar | 预测星等级 |
| realTimeStarType | 当前预测星等级类型：`custom`=商机星等级，`rts`=交易星等级 |
| customStar | 预测商机星等级 |
| rtsStar | 预测交易星等级 |

**companyIndexesDto - 能力项指标**

结构同 STORE_DIAGNOSIS 中的 starAbilityVOList，包含商品力、营销力、交易力、服务力四个能力项及其下属指标。

> 注：商机星等级的交易力指标使用近90天数据（如近90天站内交易额），与交易星等级（近60天）有所不同。

---

### 5. TRADE_STAR_LEVEL_DATA_OVERVIEW - 交易星等级数据总览

结构与 OPPORTUNITY_STAR_LEVEL_DATA_OVERVIEW 完全相同，区别在于交易力能力项下的指标使用近60天数据（如近60天站内交易额、近60天RTS支付转化率等）。

---

### 6. ACTION_SUGGESTION - 行动建议

返回类型：对象

| 字段 | 含义 |
|------|------|
| busCount | 本周商机量 |
| busCountRivalAvg | 行业均值 |
| busCountRivalGood | 行业优秀 |
| shopSellData | 近期每日商机与成交数据列表 |
| shopSellData[].statDate | 统计日期 |
| shopSellData[].busCount | 商机个数（我的效果） |
| shopSellData[].busCountRivalAvg | 商机个数-同行平均 |
| shopSellData[].busCountRivalGood | 商机个数-同行优秀 |
| shopSellData[].orderCount | 成交个数（我的效果） |
| shopSellData[].orderCountRivalAvg | 成交个数-同行平均 |
| shopSellData[].orderCountRivalGood | 成交个数-同行优秀 |
| warningMaTask | 行动建议任务列表 |
| warningMaTask[].title | 任务标题（建议内容） |
| warningMaTask[].status | 任务完成状态：`DONE`=已完成，`DOING`=未完成 |
| warningMaTask[].actionUrl | 跳转链接 |
| warningMaTask[].coreTask | 是否核心任务 |

---

### 7. PRODUCT_DATA_OVERVIEW - 商品数据总览

返回类型：对象

**productLayer - 产品分层**（列表）

| 字段 | 含义 |
|------|------|
| stageCode | 产品层级：`PLATFORM_SUPER`=平台爆品，`PLATFORM_GOOD`=平台优品，`POTENTIAL`=潜力优品，`NORMAL`=普通品，`LOW_QUALITY`=低质品 |
| prodCnt | 该层级商品数量 |
| prodCntRatio | 店铺该层级商品占比 |
| cateAvgProdCntRatio | 同行平均该层级商品占比 |
| mainCateAvgProdCntRatio | 同行优秀该层级商品占比 |
| avgDuvCnt30d | 近30天品池品均访问量 |
| avgWideFbUv90d | 近90天品池品TM+询盘人数 |
| avgPbCnt90d | 近90天品池品支付人数 |

**top5Category - 产品分类Top5**（列表）

| 字段 | 含义 |
|------|------|
| type | 产品分类（三级路径） |
| total | 产品数 |
| views | 总搜索曝光 |
| clicks | 总搜索点击 |
| visitors | 总访问人数 |
| inquiries | 总询盘数 |
| inquiriesRate | 总询盘率 |

---

### 8. EXPOSURE_TOP10_PRODUCT_DATA - 曝光Top10商品数据

返回类型：列表

| 字段 | 含义 |
|------|------|
| subject | 商品名称 |
| prodImage | 商品主图URL |
| sumProdShowNum | 搜索曝光量 |
| sumProdFbNum | 询盘个数 |
| sumProdFbRate | 询盘率 |
| atmFbUv | TM咨询人数 |
| isShowcase | 是否加入橱窗（Y/N） |

---

### 9. CATEGORY_EXPANSION_SUGGESTION - 品类扩充建议

返回类型：列表

| 字段 | 含义 |
|------|------|
| sceneName | 场景名称（英文） |
| sceneNameCn | 场景名称（中文，即叶子类目） |
| sceneId | 场景ID |
| statDate | 统计日期 |
| top3HotKw | 机会品类热门关键词（前3，竖线分隔） |
| expImgUrl | 展示图片URL |
| needsIndex | 需求指数 |
| needsIndexQoq | 需求指数-环比 |
| needsIndexDayList | 需求指数-每日数据（格式：日期:值\|日期:值） |
| supplyIndex | 供给指数 |
| supplyIndexQoq | 供给指数-环比 |
| supplyIndexDayList | 供给指数-每日数据 |
| cateLv1Id / cateLv2Id / cateLv3Id / cateLeafId | 类目ID（一级/二级/三级/叶子） |
| cateLeafDesc | 叶子类目名称（英文） |
| cateLeafCnDesc | 叶子类目名称（中文） |

---

### 10. HOT_PRODUCT_RECOMMEND - 热门商品推荐

返回类型：列表（按场景分组）

| 字段 | 含义 |
|------|------|
| sceneId | 场景ID |
| sceneNameCn | 场景名称（中文） |
| hotProductList | 该场景下的热门商品列表 |
| hotProductList[].prodName | 商品名称 |
| hotProductList[].prodImage | 商品图片URL |
| hotProductList[].priceRange | 商品价格范围（如"4.68~4.98"，单位USD） |
| hotProductList[].statDate | 统计日期 |

---

### 11. BULLET_PRODUCT_RECOMMEND - 爆品定招推荐

返回类型：列表

| 字段 | 含义 |
|------|------|
| topicId | 话题ID |
| topicName | 话题名称（中文） |
| priceTo | 最高价格（USD） |
| topicExpImgUrl | 话题展示图片URL |

---

### 12. BUYER_DISTRIBUTION_DATA - 买家分布数据

返回类型：对象，包含三个维度的买家地区分布列表

| 字段 | 含义 |
|------|------|
| impsCnt | 曝光买家地区分布（Top10） |
| clickCnt | 进店买家地区分布（Top10） |
| businessLeadsCnt | 询单买家地区分布（Top10） |
| 各列表[].region | 国家/地区名称 |
| 各列表[].cnt | 对应数量 |

---

### 13. P4P_PLAN_OPTIMIZ_SUGGESTION - 直通车计划优化建议

返回类型：列表

| 字段 | 含义 |
|------|------|
| campaignTitle | 计划名称 |
| campaignTypeName | 计划类型（如：搜索-爆品助推、搜索-关键词推广） |
| impressionCnt | 曝光量 |
| fiClickCnt | 点击量 |
| ctr | 点击率 |
| cpc | 平均点击成本 |
| onlineBudget | 花费 |
| businessLeadsCnt | 意向商机量 |
| fiGrowthClickRate | L1+点击占比 |

---

### 14. P4P_SEARCH_WORD_OPTIMIZ_SUGGESTION - 直通车买家搜索词优化建议

返回类型：对象，包含三类搜索词列表

| 字段 | 含义 |
|------|------|
| HIGH_EXPOSURE_LOW_CLICK | 高曝光低点击搜索词列表 |
| LOW_EXPOSURE_HIGH_CLICK | 低曝光高点击搜索词列表 |
| LOW_RELEVANCE | 低相关度搜索词列表 |
| 各列表[].keyword | 关键词 |
| 各列表[].impressionCnt | 曝光量 |
| 各列表[].fiClickCnt | 点击量 |
| 各列表[].ctr | 点击率 |
| 各列表[].cpc | 平均点击成本 |
| 各列表[].cost | 花费 |
| 各列表[].businessLeadsCnt | 意向商机量 |
| 各列表[].fiGrowthClickRate | L1+点击占比 |

---

### 15. WENDING_AND_TOP_EXPRESS_EFFECT_DATA - 问鼎&顶展效果数据

返回类型：对象，包含两个子对象

| 字段 | 含义 |
|------|------|
| wendingEffectData | 问鼎效果数据 |
| topEffectData | 顶展效果数据 |

两个子对象字段相同（WendingAndTopBrandDataDto）：

| 字段 | 含义 |
|------|------|
| impsCnt | 曝光次数 |
| clkCnt | 点击次数 |
| dpvCnt | 到店次数 |
| browsedCnt | 产品详情浏览次数 |
| browsedProdCnt | 浏览产品数量 |
| onlineWords | 在投关键词数 |
| yearPaymentAmount | 近12月投入 |
| compareRatioImpsCnt | 曝光次数-月环比 |
| compareRatioClkCnt | 点击次数-月环比 |
| compareRatioDpvCnt | 到店次数-月环比 |
| compareRatioBrowsedCnt | 产品详情浏览次数-月环比 |
| compareRatioBrowsedProdCnt | 浏览产品数量-月环比 |
| compareRatioOnlineWords | 在投关键词数-月环比 |
| peerAverageImpsCnt | 曝光次数-同行平均 |
| peerAverageClkCnt | 点击次数-同行平均 |
| peerAverageDpvCnt | 到店次数-同行平均 |
| peerAverageBrowsedCnt | 产品详情浏览次数-同行平均 |
| peerAverageBrowsedProdCnt | 浏览产品数量-同行平均 |
| peerAverageOnlineWords | 在投关键词数-同行平均 |
| peerAverageYearPaymentAmount | 近12月投入-同行平均 |
| peerTopImpsCnt | 曝光次数-同行优秀 |
| peerTopClkCnt | 点击次数-同行优秀 |
| peerTopDpvCnt | 到店次数-同行优秀 |
| peerTopBrowsedCnt | 产品详情浏览次数-同行优秀 |
| peerTopBrowsedProdCnt | 浏览产品数量-同行优秀 |
| peerTopOnlineWords | 在投关键词数-同行优秀 |
| peerTopYearPaymentAmount | 近12月投入-同行优秀 |

---

### 16. BRAND_AD_EFFECT_DATA - 品牌聚量效果数据

结构与 WENDING_AND_TOP_EXPRESS_EFFECT_DATA 相同，字段含义一致。

| 字段 | 含义 |
|------|------|
| wendingBrandEffectData | 问鼎品牌聚量效果数据 |
| topBrandEffectData | 顶展品牌聚量效果数据 |

---

### 17. BRAND_AD_OPPORTUNITY_RENEWAL_WORD - 品牌广告商机-续约词

返回类型：对象

| 字段 | 含义 |
|------|------|
| wendingRenewWordVo | 问鼎续约词数据 |
| topCanRenewWordVo | 顶展续约词数据 |

两个子对象字段相同：

| 字段 | 含义 |
|------|------|
| canRenewStatisticsDesc | 续约词统计描述（如"当前立即续约词8个,次月开始可续约词7个"） |
| currentCanRenewStatisticsInfo | 当前可立即续约词数量 |
| nextMonthCanRenewStatisticsInfo | 次月开始可续约词数量 |
| canRenewWordList | 续约词列表 |
| canRenewWordList[].keyword | 关键词 |
| canRenewWordList[].channel | 投放终端（PC端/无线端） |
| canRenewWordList[].renewDesc | 续约状态（可立即续约/次月开始可续约） |
| canRenewWordList[].canRenewDeadlineCn | 续约截止时间 |
| canRenewWordList[].localPrice | 折扣后价格 |
| canRenewWordList[].baseLocalPrice | 原价 |
| canRenewWordList[].discount | 折扣 |
| canRenewWordList[].currency | 币种 |

---

### 18. BRAND_AD_OPPORTUNITY_NEW_OPPORTUNITY - 品牌广告商机-新商机

返回类型：对象

| 字段 | 含义 |
|------|------|
| wendingNewOpportunityInfoVoList | 问鼎新词列表 |
| topRankingInfoVoList | 顶展新词列表 |

两个列表元素字段相同：

| 字段 | 含义 |
|------|------|
| keyword | 关键词 |
| channel | 投放终端 |
| purchaseAdvice | 购买建议（如"可预定"） |
| recReasons | 推荐理由列表（如"询盘量排名前30%"） |
| localPrice | 折扣后价格 |
| baseLocalPrice | 基准价格 |
| discount | 折扣 |
| currency | 币种 |

---

### 19. STORE_CONVERSION_RATE_ANALYSIS - 店铺转化率分析

返回类型：列表（按日期，近30天每日数据）

| 字段 | 含义 |
|------|------|
| statDate | 统计日期 |
| shopPv | 访问次数（我的效果） |
| shopPvRivalAvg | 访问次数-行业平均 |
| shopPvRivalGood | 访问次数-同行优秀 |
| impsToVisitorRate | 访问转化率（我的效果） |
| impsToVisitorRateRivalAvg | 访问转化率-行业平均 |
| impsToVisitorRateRivalGood | 访问转化率-同行优秀 |
| busCount | 商机个数（我的效果） |
| busCountRivalAvg | 商机个数-行业平均 |
| busCountRivalGood | 商机个数-同行优秀 |
| visitorToBusRate | 商机个数转化率（我的效果） |
| visitorToBusRateRivalAvg | 商机个数转化率-行业平均 |
| visitorToBusRateRivalGood | 商机个数转化率-同行优秀 |
| orderCount | 成交个数（我的效果） |
| orderCountRivalAvg | 成交个数-行业平均 |
| orderCountRivalGood | 成交个数-同行优秀 |
| busToOrdRate | 订单转化率（我的效果） |
| busToOrdRateRivalAvg | 订单转化率-行业平均 |
| busToOrdRateRivalGood | 订单转化率-同行优秀 |

---

### 20. STORE_COMMUNICATION_CONVERSION_OVERVIEW - 沟通转化数据总览

返回类型：对象

**coreDataIndicatorsComparisonDto - 核心指标及同行对比**

| 字段 | 含义 |
|------|------|
| statsDate | 统计日期 |
| fiveMinReplyRate | 极速回复率（当前值） |
| fiveMinReplyRateAvg | 极速回复率-同行平均 |
| fiveMinReplyRate20th | 极速回复率-同行优秀 |
| fiveMinReplyRateLastMonth | 极速回复率-较上月 |
| replyTime | 平均回复时长（当前值，单位：小时） |
| replyTimeAvg | 平均回复时长-同行平均 |
| replyTime20th | 平均回复时长-同行优秀 |
| replyTimeLastMonth | 平均回复时长-较上月 |
| evaluationScore | 服务满意度（当前值） |
| evaluationScoreAvg | 服务满意度-同行平均 |
| evaluationScore20th | 服务满意度-同行优秀 |
| evaluationScoreLastMonth | 服务满意度-较上月 |
| buyerRnrRate | 买家已读未回率（当前值） |
| buyerRnrRateAvg | 买家已读未回率-同行平均 |
| buyerRnrRate20th | 买家已读未回率-同行优秀 |
| buyerRnrRateLastMonth | 买家已读未回率-较上月 |
| buyerAb3Rate | 商机转化率（当前值） |
| buyerAb3RateAvg | 商机转化率-同行平均 |
| buyerAb3Rate20th | 商机转化率-同行优秀 |

**sellerChatQualityCheckDto - 异常接待会话预警**

| 字段 | 含义 |
|------|------|
| offlineMsgCount | 拉线下消息数量 |
| evaluateUnsatisfiedCount | 评价不满意数量 |
| onlyHiCount | 只打招呼消息数量 |
| repeatReplyCount | 回复内容重复数量 |
| replyOver12hCount | 超12小时未回复数量 |
| notFollowCount | 未跟进数量 |

---

### 21. STORE_ACCOUNT_DATA_OVERVIEW - 店铺分账号数据总览

返回类型：列表（每个子账号一条）

| 字段 | 含义 |
|------|------|
| firstName | 名 |
| lastName | 姓 |
| loginId | 登录ID |
| statsDate | 统计日期 |
| newBuyerNum | 新商机沟通买家数 |
| buyerAb3Rate | 商机转化率 |
| fiveMinReplyRate | 极速回复率 |
| replyTime | 平均回复时长（单位：小时） |
| evaluationScore | 服务力评价分 |
| buyerRnrRate | 买家已读未回率 |

---

### 22. BUSINESS_ASSISTANT_USAGE_DATA - 生意助手使用概览

返回类型：对象

| 字段 | 含义 |
|------|------|
| dateRange | 统计日期范围 |
| usageConsumption | 使用消耗情况列表 |
| usageConsumption[].benefitCategory | 权益分类（如"i豆数"） |
| usageConsumption[].benefitType | 权益类型（如"套餐内充值"） |
| usageConsumption[].usedPoints | 已使用数量 |
| usageConsumption[].remainingPoints | 剩余数量 |
| functionUsageList | 功能使用情况列表 |
| functionUsageList[].abilityCode | AI能力名称（如"访客接待"、"自动接待"、"主动跟进"等） |
| functionUsageList[].usageCount | 调用次数 |
| functionUsageList[].adoptionRate | 采纳率（百分比，无数据时为"--"） |
| functionUsageList[].useRatio | 使用率（小数） |

---

### 23. SUPPLY_PRODUCT_INTRODUCTION - 供应链产品介绍

返回类型：Map

| 字段 | 含义 |
|------|------|
| ta_ord_amt_3m | 近30天交易规模（USD） |
| is_ta_cust | 是否开通资金及交易保障服务基础版（Y/N） |
| is_taplus_admit | 是否符合资金及交易保障服务升级版条件（Y/N） |
| taplus_suggestion | 升级版建议列表（字符串数组） |
| taplus_action | 升级版行动建议列表（字符串数组） |

> 渲染逻辑：`is_ta_cust=N` 时展示开通基础版引导；`is_ta_cust=Y` 时展示基础版使用建议；`is_taplus_admit=Y` 时额外展示升级版建议。

---

### 24. SUPPLY_MARKETING_INTRODUCTION - 供应链营销活动介绍

返回类型：Map，取 `service_fee_right` 字段（列表，展示前两条）

| 字段 | 含义 |
|------|------|
| fwffd_target_data | 近90天目标实收（USD） |
| fwffd_current_data | 当前实收（USD） |
| fwffd_quantity | TA基础版服务费封顶金额 |
| fwffd_start_time | 近90天开始时间 |
| fwffd_end_time | 近90天结束时间 |

> 差值可通过 `fwffd_target_data - fwffd_current_data` 计算。

---

### 25. SUPPLY_MARKETING_DRILL_DOWN - 供应链营销活动-钻享计划

返回类型：Map

| 字段 | 含义 |
|------|------|
| zx_target_data | 年度在线交易目标（USD） |
| zx_current_data | 当前完成值（USD） |

> 财年周期：每年4月1日至次年3月31日。差值可通过 `zx_target_data - zx_current_data` 计算。

---

### 26. FLOW_SOURCE_CHANNEL_ANALYSIS - 流量来源渠道与分析

返回类型：列表（每个渠道一条）

| 字段 | 含义 |
|------|------|
| statDate | 统计日期 |
| channelType | 渠道名称（中文，如"搜索"、"系统推荐"、"直接访问"等） |
| channelTypeRoot | 渠道根分类（用于分组） |
| detailUv | 访问人数 |
| detailUvCycleCrc | 访问人数-环比 |
| tmUv | TM咨询人数 |
| tmUvCycleCrc | TM咨询人数-环比 |
| fbUv | 询盘人数 |
| fbUvCycleCrc | 询盘人数-环比 |
| uvAbRate | 商机转化率 |
| uvAbRateCycleCrc | 商机转化率-环比 |

主要渠道类型：搜索、系统推荐、会场、询盘、信保、站内收藏、直接访问、店内、站外、其他，以及各营销频道（Saving spotlight、Weekly Deals、Top-Ranking Products/Suppliers、New Arrival等）。

---

### 27. P4P_DATA_OVERVIEW_1 / P4P_DATA_OVERVIEW_2 - 直通车数据总览

两个模块结构相同，区别在于对比基准的同行范围不同（1用主营二级行业，2用三级行业）。

返回类型：对象，包含两个子对象

**peerExposureAndClick - 曝光与点击数据**

每个指标包含 `main`（自身）、`_nd_peer_average`（同行平均）、`_nd_peer_top`（同行Top10）三个维度：

| 字段 | 含义 |
|------|------|
| impressionCnt | 曝光量 |
| fiClickCnt | 点击量 |
| ctr | 点击率 |
| cpc | 平均点击成本 |
| cost | 推广花费 |
| businessLeadsCnt | 意向商机量 |
| fiGrowthClickRate | L1+点击占比 |
| c2f2 | 点击转询盘率 |
| cvr2 | 点击转商机数 |
| timeUs | 统计时间范围 |

**peerClickAndEnquiry - 点击与询盘数据**（P4P_DATA_OVERVIEW_2特有）

每个指标包含 `main`、`_peer_average`、`_peer_top`，以及 `_compare_amount.32d`（环比变化量）、`_compare_ratio.32d`（环比变化率）：

| 字段 | 含义 |
|------|------|
| impsCnt | 搜索曝光量 |
| clkCnt | 搜索点击量 |
| pv | 店铺访问次数 |
| uv | 店铺访问人数 |
| fbCnt | 询盘数 |
| fbUv | 询盘人数 |
| ctr | 点击率 |
| cateLv1Desc / cateLv2Desc / cateLv3Desc | 类目名称（一/二/三级） |
| compLevel | 竞争等级 |
| compStar | 竞争星等级 |

---

### 28. FULL_SITE_PROMOTION_DATA_OVERVIEW - 全站推数据总览

返回类型：对象（p4PDetailVOMap）

每个指标包含 `main`（自身）、`peerAverage`（同行平均）、`peerTop`（同行优秀）三个维度，主要指标：

| 字段 | 含义 |
|------|------|
| impressionCnt | 曝光量 |
| fiClickCnt | 点击量 |
| ctr | 点击率 |
| cpc | 平均点击成本 |
| cost | 推广花费 |
| businessLeadsCnt | 意向商机量 |
| fiGrowthClickRate | L1+点击占比 |
| c2f2 | 点击转询盘率 |
| cvr2 | 点击转商机数 |
| timeUs | 统计时间范围 |

---

### 29. STORE_DETAIL_12_MONTHS - 近12个月店铺效果明细

返回类型：列表（每月一条，共12条）

| 字段 | 含义 |
|------|------|
| statDateRange | 月份（格式：YYYY-MM） |
| statDate | 月份开始日期 |
| shopPv | 访问次数 |
| shopUv | 访问人数 |
| searchImps | 搜索曝光量 |
| p4pExposureCnt | 直通车曝光量 |
| totalImpsCnt | 总曝光量 |
| natureExposureCnt | 自然曝光量 |
| campMeetImps | 营销曝光量 |
| totalClkCnt | 总点击量 |
| natureClickCnt | 自然点击量 |
| p4pClickCnt | 直通车点击量 |
| searchClicks | 搜索点击量 |
| campMeetClicks | 营销点击量 |
| impsToVisitoRate | 访问转化率 |
| busCount | 商机个数 |
| busByrCnt | 商机买家数 |
| visitorToBusRate | 商机个数转化率 |
| uvAbRate | 商机转化率（UV维度） |
| fbUv | 询盘人数 |
| fbPv | 询盘次数 |
| tmUv | TM咨询人数 |
| orderCount | 成交个数 |
| orderAmount | 成交金额（USD） |
| busToOrdRate | 订单转化率 |
| uvPayordRate | 支付转化率（UV维度） |
| abPayordRate | 商机支付转化率 |
| addCartCnt | 加购次数 |
| addCartByrCnt | 加购买家数 |
| fst5minReplyRate30d | 极速回复率 |
| replyRate | 回复率 |
| avgReplyTime | 平均回复时长（小时） |
| highQualityFbUvRate | 高质量询盘率 |
| highQualityShopUvRate | 高质量访客率 |

---

### 30. EMPLOYEE_MANAGEMENT - 员工管理

返回类型：列表（每个子账号一条）

| 字段 | 含义 |
|------|------|
| fullName | 子账号姓名 |
| loginId | 登录ID（不展示，仅用于标识） |
| memberSeq | 成员序号 |
| impression | 产品曝光量 |
| clicks | 产品点击量 |
| totalProductCount | 产品总数 |
| newProductCount | 新发产品数 |
| alterProductCount | 修改产品数 |
| fbPv | 询盘个数 |
| uvFbAtm | TM咨询人数 |
| reviewedRfq | RFQ审核通过数 |
| fst5minReplyRate30d | 极速回复率 |
| replyRate | 回复率 |
| replyAvgTime | 平均回复时长（小时） |
| onlineTime | 在线时长（小时） |
| rcvdAmt | 实收金额（USD） |
| drawupMordCnt | 起草订单数 |
| prepayMordCnt | 预付订单数 |
| busToOrdRate | 订单转化率 |
| opAppTime | App操作时长（小时） |
| opPcTime | PC操作时长（小时） |

---

### 31. STORE_DATA_OVERVIEW_MONTHLY - 店铺数据总览（月报）

返回类型：列表（每月一条）

每条数据包含两个子模块：

**productData - 产品分层数据**（结构同 PRODUCT_DATA_OVERVIEW 中的 productLayer）

**storeOverviewData - 店铺核心指标**

每个指标包含 `value`（自身）、`rivalAvg`（同行平均）、`rivalGood`（同行优秀）、`cycleCrc`（环比）、`level`（对比等级，部分指标有）：

主要指标与 STORE_DETAIL_12_MONTHS 基本一致，额外包含：

| 字段 | 含义 |
|------|------|
| statDateRange | 月份（格式：YYYY-MM） |
| nrOrdCnt30d | 近30天新买家订单数 |
| onTimeRate30d | 近30天按时发货率 |
| visitorPremiseOrderCount | 访客前提订单数 |
| visitorPremiseBusCount | 访客前提商机数 |
| impsToClickRate | 曝光点击率 |
| level | 指标对比等级（`data.adviser.cate.compare.excellent`=优秀，`data.adviser.cate.compare.medium`=中等，`data.adviser.cate.compare.lower`=偏低） |

---

## 通用说明

- **环比字段**（cycleCrc / CycleCrc）：正数表示增长，负数表示下降，如 `0.35` 表示环比增长35%，`-0.2` 表示环比下降20%。
- **较同行优秀字段**（vsGood）：负数表示低于同行优秀水平，如 `-0.9992` 表示比同行优秀低约99.9%。
- **null 值**：部分字段在数据不足或不适用时返回 null，分析时需做空值判断，不展示或标注"暂无数据"。
- **同行对比基准**：所有同行平均（RivalAvg/peerAverage）和同行优秀（RivalGood/peerTop）均基于商家所在主营二级行业的同期数据。
