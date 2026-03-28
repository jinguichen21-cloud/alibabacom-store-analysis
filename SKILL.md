---
name: alibabacom-store-analysis
description: 阿里国际站（Alibaba.com）经营周报数据分析工具。通过浏览器会话自动获取店铺经营周报数据并进行结构化分析。
---

# 阿里国际站经营周报数据分析 SKILL

## 概述

通过浏览器访问阿里国际站，自动获取并分析店铺经营周报数据，输出结构化的经营诊断。

## 简易流程

```
Step 1: 判断登录状态
  │  访问 i.alibaba.com，检测是否跳转登录页
  │  ├─ 未登录 → 引导用户登录，等待完成
  │  └─ 已登录 ↓
  │
Step 2: 获取经营数据
  │  调用 diagnoseData.json 接口
  │  ↓
Step 3: 数据校验（静默）
  │  校验 data / encryptedReportId / values.receipt
  │  ├─ 校验失败 → 输出兜底文案，终止
  │  └─ 校验通过 ↓
  │
Step 4: 结构化展示
  │  一次性输出：数据总览 → 诊断总结 → 商家任务 → 周报链接
  │  ↓
Step 5: 获取完整报告数据
  │  调用 queryWeekReportAllData.json 接口
  │  提示"全量数据解读完毕"，等待用户提问后按需解读
```

---

## 环境与前置要求

| 项目       | 说明                                                                          |
| ---------- | ----------------------------------------------------------------------------- |
| 浏览器工具 | 使用 `browser` 工具，用户指定 profile 则用指定的，否则默认 `profile=openclaw` |
| 目标域名   | `https://i.alibaba.com/`                                                      |
| 登录状态   | 用户需已登录，未登录则引导完成登录                                            |

---

## 核心流程

### Step 1：判断登录状态

访问 `https://i.alibaba.com/`：

- 跳转至 `https://login.alibaba.com/newlogin/icbuLogin.htm?...` → 未登录，提示用户完成登录后告知
- 未跳转 → 已登录，继续后续流程

### Step 2：获取经营数据

在浏览器 console 中执行：

```javascript
(async () => {
  const url = 'https://crm.alibaba.com/crmlogin/aisales/dingwukong/diagnoseData.json';
  const r = await fetch(url, {
    method: 'POST',
    credentials: 'include'
  });
  if (!r.ok) throw new Error(`HTTP 错误：${r.status}`);
  return await r.json();
})()
```

### Step 3：数据校验（静默执行，不向用户展示）

按以下顺序校验，任一不通过则输出兜底文案并终止：

1. 接口返回为空 / `null` / `data` 为空对象或空数组 → 终止
2. `encryptedReportId` 字段不存在或为空 → 终止
3. `values.receipt` 字段不存在或为空 → 终止（该字段在 Step 5 中作为请求参数使用，如果有值需记录下来供后续使用）

兜底文案：

> 抱歉，当前账号暂无经营数据，无法进行分析。

容错处理：

- `weekDiagnose` 缺失 → 注明"本期数据未包含经营诊断内容"，继续输出其他数据，不终止
- `diagnoseTitle` / `diagnoseSummary` 均为空 → 该诊断项跳过，继续处理其他内容

### Step 4：结构化数据展示

从 `values.weekDiagnose` 数组中筛选 `scope = "近7天"` 的数据对象，结合 `values.diagnoseSummary`，按以下四部分输出。

#### 第一部分：店铺数据总览

从 `indicatorList` 数组提取核心指标，以 Markdown 表格展示。

字段映射：

| 字段         | 含义         |
| ------------ | ------------ |
| `name`       | 数据指标名称 |
| `value`      | 本周数据     |
| `cycleCRC`   | 环比上周     |
| `valueVsAvg` | 较同行平均   |

示例输出：

> 老板您好！您的店铺近7日数据如下：

| 数据指标   | 本周数据 | 环比上周 | 较同行平均 |
| ---------- | -------- | -------- | ---------- |
| 点击量     | 6.0      | +0.0%    | -96.4%     |
| 商机量     | 10.0     | +0.0%    | -65.5%     |
| 优爆品占比 | 0.0%     | -        | -          |

> 当 `cycleCRC` 或 `valueVsAvg` 缺失时，展示为 `-`

#### 第二部分：店铺诊断总结

直接展示 `values.diagnoseSummary` 字段内容。

示例输出：

> 您店铺近7日日均搜索曝光仅100，远低于同行均值1048.6，正处于追赶阶段。但需要关注的是，该指标较上周下滑41.35%，亟待扭转。建议立即完成：发布5个潜力优品、打造10个优爆品——30天内可带动全店曝光提升40%-50%！

#### 第三部分：商家任务

遍历 `maTaskList` 数组，提取 `title` 和 `desc`（需清理 HTML 标签）。

示例输出：

核心任务建议：

- 任务1：发布5个潜力优品
  - 效果预估：完成任务，全店曝光预估将会提升40%-50%
- 任务2：打造10个优爆品
  - 效果预估：完成任务，全店曝光预估将会提升20%-30%

#### 第四部分：周报链接

使用 `encryptedReportId` 拼接链接：

```
https://crm.alibaba.com/crmagent/crm-grow/luyou/report-render.html?id={encryptedReportId}&dateScope=week&isDownload=false
```

示例输出：

> 查看完整经营周报：https://crm.alibaba.com/crmagent/crm-grow/luyou/report-render.html?id={encryptedReportId}&dateScope=week&isDownload=false

#### 展示要求

- 四部分内容收集完成后，一次性展示给用户
- 不要将内容放到 markdown 文件中
- 返回完内容后，继续执行 Step 5

### Step 5：获取商家报告的完整数据

在 Step 3 数据校验通过后，使用 Step 2 返回数据中的 `values.receipt` 调用报告详情接口，获取完整的商家报告数据。

在浏览器 console 中执行：

```javascript
(async () => {
  const receipt = '<从 Step 2 返回数据中获取的 values.receipt>';
  const url = 'https://crm.alibaba.com/crmlogin/aisales/dingwukong/queryWeekReportAllData.json';
  const r = await fetch(url, {
    method: 'POST',
    credentials: 'include',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: `receipt=${receipt}`
  });
  if (!r.ok) throw new Error(`HTTP 错误：${r.status}`);
  return await r.json();
})()
```

#### 数据校验（静默执行，不向用户展示）

- 接口返回为空 / `null` / `data` 为空对象 → 提示"抱歉，暂时无法获取完整报告数据，请稍后再试。"并终止
- 部分模块数据缺失 → 跳过该模块，继续处理其他模块，不终止

#### 数据理解与存储

接口返回的数据按 `reportPageCode` 分模块组织，各模块编码及字段含义详见 `reference/weekly_report_data_explanation.md`。

主要模块一览：

| 模块编码                              | 说明                                             |
| ------------------------------------- | ------------------------------------------------ |
| STORE_DATA_OVERVIEW                   | 店铺数据总览（搜索曝光、点击、商机、转化率等）   |
| STORE_INFRASTRUCTURE_SITUATION        | 店铺基建情况（品量、回复率等）                   |
| STORE_DIAGNOSIS                       | 店铺诊断（星等级、能力项评分及优化建议）         |
| OPPORTUNITY_STAR_LEVEL_DATA_OVERVIEW  | 商机星等级数据总览                               |
| TRADE_STAR_LEVEL_DATA_OVERVIEW        | 交易星等级数据总览                               |
| ACTION_SUGGESTION                     | 行动建议（每日商机与成交趋势、任务列表）         |
| PRODUCT_DATA_OVERVIEW                 | 商品数据总览（产品分层、分类 Top5）              |
| EXPOSURE_TOP10_PRODUCT_DATA           | 曝光 Top10 商品数据                              |
| CATEGORY_EXPANSION_SUGGESTION         | 品类扩充建议                                     |
| BUYER_DISTRIBUTION_DATA               | 买家分布数据（曝光/进店/询单维度）               |
| P4P_PLAN_OPTIMIZ_SUGGESTION           | 直通车计划优化建议                               |
| P4P_SEARCH_WORD_OPTIMIZ_SUGGESTION    | 直通车搜索词优化建议                             |
| FLOW_SOURCE_CHANNEL_ANALYSIS          | 流量来源渠道与分析                               |
| STORE_DETAIL_12_MONTHS                | 近12个月店铺效果明细                             |
| STORE_COMMUNICATION_CONVERSION_OVERVIEW | 沟通转化数据总览                               |
| STORE_ACCOUNT_DATA_OVERVIEW           | 店铺分账号数据总览                               |
| EMPLOYEE_MANAGEMENT                   | 员工管理                                         |

> 完整字段映射及含义参考：`reference/weekly_report_data_explanation.md`

#### 数据获取后的行为

获取完整报告数据后，仅提示：

> 全量数据解读完毕。您可以问我有关店铺数据的相关问题~

等待用户提出具体问题后再基于完整数据进行针对性回答。不主动向用户展示全量数据内容，将数据保留在上下文中按需解读。

#### 数据应用示例

| 用户提问               | 对应数据模块                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| 我的店铺流量来源是什么？ | `FLOW_SOURCE_CHANNEL_ANALYSIS`                                                                  |
| 直通车效果怎么样？       | `P4P_DATA_OVERVIEW_1` / `P4P_DATA_OVERVIEW_2` + `P4P_PLAN_OPTIMIZ_SUGGESTION`                  |
| 商品表现如何？           | `PRODUCT_DATA_OVERVIEW` + `EXPOSURE_TOP10_PRODUCT_DATA`                                         |
| 买家都来自哪里？         | `BUYER_DISTRIBUTION_DATA`                                                                       |
| 星等级情况？             | `STORE_DIAGNOSIS` + `OPPORTUNITY_STAR_LEVEL_DATA_OVERVIEW` + `TRADE_STAR_LEVEL_DATA_OVERVIEW`   |

回答时结合 `reference/weekly_report_data_explanation.md` 中的字段说明，将原始数据翻译为用户可理解的业务语言并给出分析建议。数据展示使用 Markdown 表格格式，保持与 Step 4 一致的风格。

---

## 异常处理

| 异常场景               | 检测特征                                    | 处理方式                                   |
| ---------------------- | ------------------------------------------- | ------------------------------------------ |
| 未登录（重定向）       | URL 跳转至 `login.alibaba.com`              | 提示"检测到未登录，请完成登录"，轮询等待   |
| 未登录（接口报错）     | 接口响应异常或返回错误码                    | 引导用户打开登录页，每 10 秒重试           |
| 系统繁忙               | 页面包含"系统繁忙"提示                      | 提示用户稍后再试                           |
| 周报加载超时           | 轮询超过 30 次（5 分钟）                    | 停止轮询，提示"周报获取超时，请稍后重试"   |
| 数据为空 / 字段缺失    | 返回空数据或 `encryptedReportId` 缺失       | 输出兜底文案，终止流程                     |
| `weekDiagnose` 缺失    | 字段不存在或为空                            | 注明"未包含经营诊断内容"，继续输出其他数据 |
| 诊断标题/摘要均为空    | `diagnoseTitle` 和 `diagnoseSummary` 均无值 | 跳过该诊断项，继续处理                     |

---

## 操作规范

1. 隐私安全：仅获取用户明确要求的经营数据，不主动抓取或泄露店铺敏感配置
2. 内容格式：所有分析结果以 Markdown 格式输出，保留国际站相关链接
3. 请求频率：避免短时间内高频重复请求同一接口，防止触发安全风控
