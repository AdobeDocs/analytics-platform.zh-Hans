---
title: Customer Journey Analytics 文档更新
description: 列出 Customer Journey Analytics 文档集自 2019 年 12 月以来的内容更新。
exl-id: 1cfb9810-e083-4a68-9c58-295e674da8d7
solution: Customer Journey Analytics
feature: Release Notes
autotag-review: '2026-05-19T11:00:09.733Z'
TQID: 'https://experienceleague.adobe.com/hHcvSYqGtYuKbPLvtu2qALBNLA0cogWxEUYxu-ktUvM'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: b743a5d9-dc51-41ed-8b2f-86a1f8de430f
    internal-label: Analytics dashboards
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
  - id: e634a07b-b7ca-4af3-a124-3024ce559e17
    internal-label: Workspace panels
  - id: e75a4a9c-d354-4ca4-9b02-1afeca73fa5e
    internal-label: Integrations
  - id: eb00932f-4d46-46bc-b1d8-10de7588db8d
    internal-label: Data governance
subfeature_v2:
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bcc5edb5-84c3-4940-9f84-ed88b6c16274
    internal-label: Experimentation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '7634'
ht-degree: 90%
---

# Customer Journey Analytics - 文档更新

Customer Journey Analytics 文档自创建以来进行了以下更新。

## 2026

| 功能 | 描述 |
|---|---|
| **2026年12月** | |
| 转换和过滤数据 | 添加了[转换和过滤数据](/help/getting-started/transform-filter-data.md)，用于比较Experience Platform和Customer Journey Analytics中转换和过滤数据的选项。 对于每个选项，本文介绍了它在数据流中的位置，它是否影响历史数据和其他Experience Platform应用程序，以及它的优势和限制。 |
| B2B人员帐户拼接的护栏 | 为每个帐户的可报告行添加了[护栏](/help/technotes/guardrails.md)，并将B2B人员添加到帐户拼接回顾窗口和重播频率。 还删除了重复行并阐明了数据视图护栏的名称。 |
| 每年每个连接的行数的护栏 | 对于某些数据中心，更新了每年[&#128279;](/help/technotes/guardrails.md#data-transfer-limits)每个连接行数的护栏，上限较高。 |
| **2026年11月** | |
| 升级到Customer Journey Analytics时使用合作者 | 更新了[从Adobe Analytics升级到Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md)，其中包含指向新Adobe CX Enterprise Coworker功能的链接，如生成升级步骤和验证数据。 |
| 指标去重范围 | 删除了将[量度的重复数据删除范围设置为“人员](/help/data-views/component-settings/metric-deduplication.md)”时所应用的警告，该设置表明已使用完整的日历月评估该量度。 对于将重复数据删除范围设置为“人员”的量度，重复数据删除现在仅适用于选定的报表窗口。 |
| **2026年10月** | |
| 数据视图的护栏 | 更新了组织最大数据视图数的[guadrail](/help/technotes/guardrails.md)（从2,000到5,000）。 |
| 将付费媒体数据与Web数据连接起来 | [用例指南](/help/use-cases/cross-channel/paid-media-web.md)如何将付费媒体数据与Web数据联接。 |
| 锁定可视化图表的选择 | 已重新构建[管理数据源](/help/analysis-workspace/visualizations/t-sync-visualization.md)，以将配置数据源设置与锁定选择分开。 还阐明当可视化图表锁定到自由格式表中的行时，[锁定选择](/help/analysis-workspace/visualizations/t-sync-visualization.md#lock-selection)的工作方式，包括当锁定的划分行不再位于表中时发生的情况。 |
| 区段运算符区分大小写 | 阐明了当您使用[标准运算符](/help/components/segments/seg-operators.md#standard-operators)时，结果不区分大小写，但&#x200B;**[!UICONTROL 匹配]**&#x200B;和&#x200B;**[!UICONTROL 不匹配]**&#x200B;除外。 |
| 表格列的键盘导航 | 记录如何使用键盘（包括屏幕阅读器反馈）在Analysis Workspace中[调整](/help/analysis-workspace/workspace-faq/aw-accessibility.md#resize-columns)和[重新排列](/help/analysis-workspace/workspace-faq/aw-accessibility.md#rearrange-columns)表列。 还向热键添加了[表列操作](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#table-column-actions)部分。 |
| AI助手和Data Insights Agent由同事替代 | 删除了AI助手和Data Insights Agent文章。 Adobe CX Enterprise Coworker取代了这两项功能。 有关详细信息，请参阅[使用同事聊天分析数据](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/data-insights/analytics-overview)。 还更新了[Customer Journey Analytics功能支持](/help/getting-started/aa-vs-cja/cja-aa.md#cja-not-aa)以反映此更改。 |
| Content Analytics付费媒体频道 | 有关自动配置数据集和数据视图组件的全面[文档](/help/content-analytics/config/paid-media.md)，这些组件源自使用付费媒体源连接器（如Google Ads或Meta Ads）以及配置和启用Content Analytics付费媒体渠道。 |
| 对话洞察 | [文档](/help/conversation-insights/overview.md)以了解对话见解。 |
| 品牌可见度 | 更新了[品牌可见度入站集成](/help/integrations/bv/bv.md#inbound-integration)的文档，提供了更多详细信息。 |
| **2026年9月** | |
| 箭头和流失的历程画布比较 | 更新了[中的“[!UICONTROL 与]”比较设置。配置历程画布可视化图表](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)以显示历程中的每个节点、箭头和流失上现在显示日期范围之间的百分比变化。 |
| 已合并的博客帖子 | 合并了以下博客帖子：<ul><li>[在Adobe CJA中处理“无值”的完整行动手册](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/the-complete-playbook-for-handling-no-value-in-adobe-cja-12769?lang=zh_cn#M598)</li><li>[Adobe Experience Platform和Customer Journey Analytics数据出口用例深入探讨](https://experienceleaguecommunities.adobe.com/adobe-analytics-3/adobe-experience-platform-customer-journey-analytics-data-egress-use-cases-deep-dive-12725?lang=zh_cn)</li></ul>在我们的[数据导出](/help/use-cases/data-export/overview.md)用例和新的[无值](/help/use-cases/data-views/no-value.md)用例文章中。 |
| 新的调整大小快捷方式操作 | Analysis Workspace中新增的键盘快捷键现在允许您[调整面板或可视化图表的大小](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#resize-panel-or-visualization)：更宽、更窄、更高或更短。 |
| **2026年8月** | |
| 明确了有关刷新受众的信息 | 当[发布受众](/help/components/audiences/publish.md#audience-builder)时，说明了可以计划刷新的受众数量取决于您的Customer Journey Analytics授权，介于75和150之间。 |
| **2026年7月** | |
| 品牌可见度 | 有关[品牌可见度入站集成](/help/integrations/bv/bv.md#inbound-integration)的文档。 |
| 使用界面 | 对连接的[使用接口](/help/connections/manage-connections.md#usage)文档的更新。 |
| 子事件分析 | [子事件分析](/help/components/segments/sub-event.md)和[自定义容器](/help/data-views/create-dataview.md#custom-containers)的文档。 |
| 内联分类 | [内联分类](/help/analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md#inline-classifications)的文档。 |
| **2026年6月** | |
| 新的GA4指南 | 添加了[从Google Analytics 4过渡到Customer Journey Analytics](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/compare-aa-cja/ga-to-cja/home)。 |
| **2026 年 5 月** | |
| 用于 Content Analytics 的 JavaScript 库 | 有关如何使用 [Content Analytics Javascript 库](/help/content-analytics/config/tags-agnostic.md)为网页渠道实施 Content Analytics 而不需要 Experience Platform 数据收集标记的文档。 |
| Data Mirror 考虑因素 | [文档](/help/data-mirror/considerations.md)介绍了您在设置 [Data Mirror 数据集](/help/data-mirror/data-mirror.md)时应考虑的因素。 |
| Content Analytics 移动渠道 | [Content Analytics 文档](/help/content-analytics/content-analytics.md)的更新，说明了 Content Analytics 移动渠道的功能和配置。 |
| **2026 年 4 月** | |
| 派生字段指南 | 添加了有关使用派生字段的[指南](/help/use-cases/data-views/derived-fields/guidelines.md)（最佳实践、护栏和常见陷阱）的文章。 |
| 添加了缺失的有关集成 Journey Optimizer 时可包含的两个数据集的文档 | 为您的 IMS 组织启用高吞吐量事务型消息附加组件后，连接中会[额外包含系统生成的两个非轮廓数据集](/help/integrations/ajo.md#high-throughput-add-on-datasets)。 |
| 更新了同类群组分析用例 | 根据反馈，向同类群组分析用例中添加了Analysis Workspace示例。 |
| **2026 年 3 月** | |
| 划分面板 | 重新整理了[&#128279;](/help/analysis-workspace/c-panels/panels.md#drop-zone)面板放置区域文档的结构，以支持新的[划分](/help/analysis-workspace/c-panels/panels.md#break-down-a-panel)功能。 |
| 有关错误 ID (BAVID) 的技术说明 | 新的[有关错误 ID 的技术说明](/help/technotes/badids.md)。 此技术说明解释了错误 ID 的定义，在 Customer Journey Analytics 界面中的什么地方使用错误 ID，以及如何调查您连接中的数据以确定错误 ID。 |
| 重新设计连接中的数据集预览 | 更新了当您在基于人员的连接中[添加](/help/connections/create-connection.md#add-datasets)或[编辑](/help/connections/create-connection.md#edit-a-dataset)数据集时，获得改进的数据预览体验的文档，包括用于启用了拼接的数据集的[拼接预览信息](/help/stitching/use-stitching-ui.md#datasets-preview)的额外文档。 |
| Content Analytics 缩略图和预览 | 有关 Content Analytics 中其他可视化图表的[缩略图](/help/content-analytics/report/report.md#thumbnails)和[预览](/help/content-analytics/report/report.md#previews)的文档。 |
| **2026 年 2 月** | |
| 标头覆盖 | 有关用于 Content Analytics 的额外[标头覆盖配置](/help/content-analytics/config/guided.md#header-overrides)的文档。 |
| 计算量度护栏 | 更新了[组织的最大计算量度数量的护栏](/help/technotes/guardrails.md#segments-and-calculated-metrics)。 最大数量现在是 50,000。 |
| 独立 Content Analytics | 添加了有关 [Content Analytics 的独立配置的文档](/help/content-analytics/config/standalone.md)。 |
| **2026 年 1 月** | |
| 架建架构 | 在[构建用于 Customer Journey Analytics 的架构](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md)中添加了大量信息和上下文。 |


## 2025

| 功能 | 描述 |
| --- | --- |
| **2025 年 12 月** | |
| 沙盒更改的含义 | 在[删除和重置的后果](/help/technotes/deletion.md)文章中添加了删除沙盒或进行重置带来的影响。 |
| **2025 年 11 月** | |
| 连接中每日行数的护栏 | 新增了有关连接中每日平均最大行数的[数据传输限制护栏信息](/help/technotes/guardrails.md)。 |
| **2025 年 10 月** | |
| 管理对 Data Insights 代理的访问权限 | 更新了[启用数据视图的权限要求和流程](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-overview/cja-b2c-overview/data-analysis-ai)。 |
| 归因配置 | 其他更新，以反映模型、容器和回顾窗口的新归因配置选项。 |
| 摄取和使用 Experience Platform 受众 | 更新了关于如何[摄取和使用 Experience Platform 受众](/help/use-cases/data-ingestion/ingest-aep-segments.md)的用例文章。 |
| 让您的组织做好准备，以升级到 Customer Journey Analytics | 添加了关于如何[准备组织以升级到 Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md) 的信息。 |
| 关于 LLM 和 AI 生成流量的报告 | 添加了关于如何使用派生字段作为基础来生成关于 LLM 和 AI 生成流量的报告的[用例文章](/help/use-cases/data-views/derived-fields/ai-traffic.md)。 此文章基于博客文章[在 Adobe Customer Journey Analytics 中跟踪和分析 LLM 和 AI 生成的流量](https://experienceleaguecommunities.adobe.com/t5/adobe-analytics-blogs/tracking-and-analyzing-llm-and-ai-generated-traffic-in-adobe/ba-p/771967?profile.language=zh-Hans)。 |
| **2025 年 9 月** | |
| 1900 年之前的日期 | 新增了一条[说明](/help/connections/create-connection.md#datasets)，介绍 Customer Journey Analytics 如何处理 1900 年之前的日期。 |
| 实时报告 | 添加了有关 Customer Journey Analytics 中[实时报告](/help/components/real-time/real-time.md)的文档。 |
| 使用界面 | 添加了有关连接中更新的[使用界面](/help/connections/manage-connections.md#usage)的文档。 |
| 拼接 Journey Optimizer 数据集 | 记录了[个自动生成的、可用于拼合的Journey Optimizer数据集](/help/stitching/overview.md#journey-optimizer-datasets)列表。 |
| 上下文标签 | 添加了有关数据视图组件中[上下文标签](/help/data-views/component-settings/overview.md#context-labels)的使用和目的的更多背景信息。 |
| **2025 年 8 月** | |
| 新的 Adobe Advertising 集成 | 添加了有关[集成 Adobe Advertising](/help/integrations/advertising.md) 的信息。 |
| 新增的派生字段函数 | 新增的派生字段函数的相关文档：[日期运算](/help/data-views/derived-fields/derived-fields.md#date-math)、[深度](/help/data-views/derived-fields/derived-fields.md#depth)和[类型转换](/help/data-views/derived-fields/derived-fields.md#typecast)。 |
| **2025 年 7 月** | |
| 调试程序 | 新文章介绍如何在 Analysis Workspace 中启用、使用及禁用项目调试器。 |
| 流量可视化性能推荐 | 新增信息指出，在单个流量可视化中展开超过 10 个节点可能会影响报告加载时间。 |
| 授予 Adobe Azure App 访问密钥的替代方法 | 在为 Azure 上的 Customer Journey Analytics [设置客户管理密钥](/help/privacy/cmk.md#set-up-customer-managed-keys-for-customer-journey-analytics-on-azure)时，现已新增有关通过授权同意方式授予权限的信息。 |
| **2025 年 6 月** | |
| 新的快捷键操作 | 现在，Analysis Workspace 中的新键盘快捷键允许您[在项目中上下移动工作区面板](/help/analysis-workspace/build-workspace-project/fa-shortcut-keys.md#move-panel-actions) 。 |
| **2025 年 5 月** | |
| Customer Journey Analytics [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} | 即将发布的 Customer Journey Analytics B2B Edition 的草稿文档，包括： <ul><li>新的[概述](/help/getting-started/cja-b2b-edition.md)、[概念和特点](/help/getting-started/cja-b2b-concepts-features.md)、[快速入门指南](/help/getting-started/cja-b2b-quick-start-guide.md)、[过渡指南](/help/getting-started/cja-b2b-transition.md)和[用例](/help/use-cases/b2b/b2b-edition/use-cases-overview.md)文章，以及</li><li>对现有文档的大量更新。</li></ul>Customer Journey B2B Edition 文档、文章和功能均带有 [!BADGE B2B Edition]{type=Informative url="https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-overview/cja-b2b/cja-b2b-edition" newtab=true tooltip="Customer Journey Analytics B2B Edition"} 标志。 |
| 验证拼接 | 添加了文档，用于[验证](/help/stitching/validate.md)身份标识拼接如何影响身份验证成功率和人员识别总体效果。 |
| 事件深度维度 | 新事件深度维度的文档，作为[标准维度](/help/components/dimensions/overview.md#standard-dimensions)的一部分用于数据视图。 |
| **2025 年 4 月** | |
| 增加了完整表格导出的限制 | 更改了[列数](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/export/export-cloud#comparison-of-full-table-export-in-customer-journey-analytics-to-data-warehouse-in-adobe-analytics)客户可以使用的完整表格导出从 5 个维度和 5 个量度更改为 10 个维度和 10 个量度。 |
| 连接 | 为即将推出的 Customer Journey B2B Edition 重新编写并更新了 Customer Journey Connections 文档。 |
| 产品分析用例 | 添加了 [Customer Journey Analytics 中的产品分析](/help/use-cases/product-analysis.md)。 |
| 共享量度和维度 | 添加了[共享量度和维度](/help/data-views/shared-metrics-dimensions/smd-overview.md)功能的文档。 |
| Report Builder | 审查并更新了 [Report Builder](/help/report-builder/rb-overview.md) 文档。 |
| 查看和管理使用情况 | 重新编写了有关如何[查看](/help/connections/manage-connections.md#usage)和[管理](/help/technotes/estimate-usage.md) Customer Journey Analytics 使用情况的文档 |
| Adobe Content Analytics | [Content Analytics](/help/content-analytics/content-analytics.md) 可让您快速轻松地调查大量内容数据，以发现趋势、识别异常、判断内容疲劳度，并从内容曝光度获得洞察。 |
| 已更新用于将流媒体数据收集到 Adobe Experience Platform 的 XDM 字段 | 将流媒体数据收集到 Adobe Experience Platform 时，流媒体参数文档中“XDM 字段路径”标题下显示的 XDM 字段路径不应再使用。 这些字段路径位于以下页面并标记为“已弃用”：[音频和视频参数](https://experienceleague.adobe.com/zh-hans/docs/media-analytics/using/implementation/variables/audio-video-parameters)、[广告参数](https://experienceleague.adobe.com/zh-hans/docs/media-analytics/using/implementation/variables/ad-parameters)、[章节参数](https://experienceleague.adobe.com/zh-hans/docs/media-analytics/using/implementation/variables/chapter-parameters)、[播放器状态参数](https://experienceleague.adobe.com/zh-hans/docs/media-analytics/using/implementation/variables/player-state-parameters)和[质量参数](https://experienceleague.adobe.com/zh-hans/docs/media-analytics/using/implementation/variables/quality-parameters)。 |
| 媒体收藏集：Adobe Source Connector 更新了新的媒体报告 XDM | Analytics 源连接器会自动将 Adobe Analytics 中的流媒体数据映射到 Web SDK 使用的相同字段。 以前，数据被映射到旧位置和新位置，但未来只使用新位置。 [了解详情](https://experienceleague.adobe.com/zh-hans/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| 术语更改：将“过滤器”改为“区段” | 此前，Adobe Customer Journey Analytics 将区段称为“过滤器”。 该术语现已与 Adobe Analytics 保持一致。 “过滤器”现在改称为“区段”。 （显然，搜索过滤器仍称为“过滤器”。） UI 和文档已更新。 |
| **2025 年 3 月** | |
| Quantum Metric 用例 | 添加了从 [Quantum Metric](/help/use-cases/third-party/quantum-metric/qm-overview.md) 收集数据的用例。 |
| 产品使用模板 | 新的工作区模板允许您查看 Customer Journey Analytics 产品在您的组织内如何使用。 [了解详情](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/templates/use-templates)。 |
| Customer Journey Analytics 升级指南 | 让您生成从 Adobe Analytics 升级到 Customer Journey Analytics 的分步指南。 要开始生成自定义指南，请登录 [!DNL Customer Journey Analytics]，然后在 **[!UICONTROL Workspace]** 选项卡上选择&#x200B;**[!UICONTROL 升级到 Customer Journey Analytics]**。 [了解详情](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/compare-aa-cja/upgrade-to-cja/cja-upgrade-recommendations#upgrade-process) |
| 数值维度的“无值”行项目的更新 | 对于数值维度，此更新允许您在区段中使用“无值”维度项，并在报告中对“无值”行项目进行细分。 [了解详情](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-dataviews/component-settings/no-value-options#numeric) |
| 媒体收藏集：Adobe Source Connector 针对新的媒体报告 XDM 的更新 | Analytics 源连接器会自动将 Adobe Analytics 中的流媒体数据映射到 Web SDK 使用的相同字段。 以前，数据被映射到旧位置和新位置，但未来只使用新位置。 [了解详情](https://experienceleague.adobe.com/zh-hans/docs/analytics/implementation/aep-edge/xdm-var-mapping) |
| **2025 年 2 月** |  |
| 媒体收藏集：Adobe Source Connector 针对新的媒体报告 XDM 的更新 | Analytics 源连接器会自动[将 Adobe Analytics 中的流媒体数据映射](https://experienceleague.adobe.com/zh-hans/docs/analytics/implementation/aep-edge/xdm-var-mapping?lang=en)到 Web SDK 使用的相同字段。 以前，数据被映射到旧位置和新位置，但未来只使用新位置。 |
| BI 扩展 - 扩展支持 | Customer Journey Analytics BI 扩展现在[支持 Looker、Jupyter Notebook 和 R Studio](/help/use-cases/data-views/bi-extension-usecases.md)。 |
| **2025 年 1 月** |  |
| 更新的 Connections 使用体验 | 现在，Connection 中的 [使用情况](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-connections/manage-connections?lang=en#connections-usage) 选项卡增强了以下类型可报告行的显示效果：核心数据、摄取的数据和历史数据。 您还可以按连接、数据集、沙盒或标记查看和细分使用情况数据。 |
| 使用情况量度 | 更新了有关改进的[使用情况量度](/help/connections/manage-connections.md#usage)界面的文档。 |
| 产品使用情况 | [产品使用情况](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/tools/product-usage/usage-overview)向您展示贵组织如何使用 Customer Journey Analytics。 |
| 引导式分析 | 更新了文档，其中包含来自 Guided Analysis 中的[引导式分析](/help/guided-analysis/overview.md)。 |
| 关于在 Journey Optimizer 的报告页面上使用 Customer Journey Analytics 中的自定义模板的文档 | 您现在可以在 Adobe Journey Optimizer 中自定义新的报告界面：[在 Customer Journey Analytics 中创建或编辑模板](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/templates/create-templates?lang=cn)，然后保存该模板，将其在 Journey Optimizer 的报告页面中使用。 以前，无法自定义 Adobe Journey Optimizer 中新的报告界面。 |
| Analysis Workspace 中的模板 | 现在，Customer Journey Analytics 中提供[预建模板](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/templates/use-templates)和[公司模板](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/templates/create-templates)。 |
| 智能题注 v2 | 现在支持以下可视化图表的[智能题注](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/visualizations/intelligent-captions?lang=en)：多行、条形图、水平条形图、圆环图、面积图、流量和流失图。 您可以选择在展开视图中一次显示所有智能题注，也可以在逐个视图中显示单个智能题注。 |

## 2024

| 功能 | 描述 |
| --- | --- |
| **2024 年 11 月** | |
| BI 扩展用例 | 关于 Power BI Desktop 和 Tableau Desktop 等 BI 工具的多个 [BI 扩展用例](/help/use-cases/data-views/bi-extension-usecases.md)的文档。 |
| 拼合和隐私请求 | 添加了关于[拆线过程中即将发生的变更](/help/stitching/faq.md#frequently-asked-questions)的通知，这些变更是由于隐私请求而产生的。 |
| **2024 年 10 月** | |
| 历程画布可视化 | [历程画布](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/visualizations/journey-canvas/journey-canvas?lang=cn)是 Analysis workspace 中的一项可视化功能，您使用它可以分析人们如何完成或退出所定义的历程。 |
| 资产转移 | 允许您将项目、区段和计算量度等组件的[所有权转移](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/tools/asset-transfer/transfer-assets)给其他用户，以确保具备连续性和适当的访问权限。 |
| 改进的使用情况界面 | 更新了有关改进界面的文章，以显示[所有连接中摄取和可报告的行的使用情况](/help/connections/manage-connections.md#usage) |
| 共享设备 | 添加了 [用例文章](/help/use-cases/stitching/shared-devices.md) ，提供有关共享设备的上下文、如何使用拼合处理和缓解来自共享设备的数据，以及如何使用查询服务了解数据中的共享设备曝光度。 |
| 有关 Analysis Workspace 性能中的请求因素的新信息 | [优化 Analysis Workspace 性能](/help/technotes/optimizing-performance.md)文章中新增的[请求因素](/help/technotes/optimizing-performance.md#request-factors)部分介绍了如何处理请求以及影响处理时间的各种因素。 |
| Workspace 和组件 | 刷新了有关 Analysis Workspace 项目（项目、可视化图表和面板）和组件（注释、维度、（计算）量度、区段、日期范围、警报、计划项目和受众）的文档。 |
| 引导式分析 | 更新了文档，其中包含来自 Analysis Workspace 中的[引导式分析](/help/guided-analysis/overview.md)。 |
| 更新的受众文档 | 现在，在 Analysis Workspace 中从可视化图表[创建受众](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-components/audiences/publish?lang=en)时，面板区段和列区段作为附加条件包含在内。 |
| **2024 年 9 月** | |
| 摘要数据更新 | 更新了摘要数据文章，其中包含有关在报告摘要数据时如何正确使用[查找数据](/help/data-views/summary-data.md#lookup-data)的信息。 |
| BI 扩展更新 | 在 BI 扩展文档中添加了[默认值和限制](/help/data-views/bi-extension.md#defaults-and-limitations)部分。 |
| 警报 | 添加了有关 Customer Journey Analytics 中现有[警报](/help/components/c-intelligent-alerts/intelligent-alerts.md)功能的文档。 |
| 计算量度管理器和区段管理器中“用于”列中的附加信息 | [计算量度管理器](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager?lang=en)和[区段管理器](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-components/cja-filters/manage-filters?lang=en)中的“用于”列包含以下新的报告区域：Report Builder 和临时组件 |
| **2024 年 8 月** | |
| B2B 项目示例 | 新增了一个[用例](/help/use-cases/b2b/example.md)，详细描述了如何在 Customer Journey Analytics 中使用新的[转换数据集进行 B2B 查找](/help/connections/transform-datasets-b2b-lookups.md)功能，设置、配置和报告基于轮廓（人员）级别的 B2B 数据。 |
| 更新了数据导出用例 | 向[查询服务（数据蒸馏器）和导出数据集](/help/use-cases/data-export/queryservice-export-datasets.md)添加了更详细的查询示例，以说明如何使用回顾窗口在线程之间正确地应用归因功能。 |
| 摘要数据 | 添加了有关[摘要数据](/help/data-views/summary-data.md)、[摘要数据组组件设置](/help/data-views/component-settings/summary-data-group.md)和[摘要数据用例](/help/use-cases/data-views/summary-data.md)的文档。 |
| **2024 年 7 月** | |
| 添加了有关快速计算量度的信息 | 更新了[量度](/help/components/apply-create-metrics.md)中的信息，以阐明[在计算量度构建器中创建的计算量度](/help/components/apply-create-metrics.md#create-calculated-metrics-for-all-projects)与[在单个项目内作为快速计算量度创建的计算量度之间的区别](/help/components/apply-create-metrics.md#create-calculated-metrics-for-a-single-project)。 还添加了有关如何创建快速计算量度的更多详细信息。<p>在计算量度构建器中创建的计算量度在组件列表中可用，并可应用于整个组织的项目，而作为快速计算量度创建的计算量度仅在创建它们的项目中可用。</p><p>还更新了[构建量度](/help/components/calc-metrics/cm-workflow/cm-build-metrics.md)中的信息，以做出类似的澄清。</p> |
| 派生字段重复数据删除功能 | 添加了有关派生字段[重复数据删除](/help/data-views/derived-fields/derived-fields.md#deduplicate)功能的文档。 |
| 已更新的常见错误消息 | 对[常见错误消息](/help/analysis-workspace/workspace-faq/error-messages.md)做了小更新。 |
| **2024 年 6 月** | |
| 更新了涉及流媒体功能的产品名称 | 当引用收集流媒体数据并将其显示在 Analysis Workspace 中的一组流媒体功能时，将“媒体分析”和“流媒体”的实例替换为名称“流媒体收藏集附加组件”和“流媒体收藏集”。 <p>这些更新可在 Customer Journey Analytics 文档以及[流媒体收藏集文档](https://experienceleague.adobe.com/zh-hans/docs/media-analytics/using/media-overview)中查看。</p> |
| 基于图形的拼接 | 更新并重组了[拼合文档](/help/stitching/overview.md)，引入了基于图形的拼合。 |
| AI 助手 | 添加了有关 Customer Journey Analytics 的 AI 助手的[文档](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-overview/cja-b2c-overview/ai-assistant)。 |
| 转换数据集以进行 B2B 查找 | 添加了有关如何通过转换 B2B 查找数据集来支持[基于人员的 B2B 数据查找](/help/connections//transform-datasets-b2b-lookups.md)（包括帐户、机会、营销列表和营销活动）的文档。 |
| 派生字段函数和函数模板 | 添加了有关其他派生字段函数（[Math](/help/data-views/derived-fields/derived-fields.md#math)、[Next 或 Previous](/help/data-views/derived-fields/derived-fields.md#next-or-previous) 和 [Summarize](/help/data-views/derived-fields/derived-fields.md#summarize)）和[函数模板](/help/data-views/derived-fields/derived-fields.md#function-templates)的文档。 |
| **2024 年 5 月** | |
| Target 集成 | 在 Adobe 集成部分中添加了关于如何[将 Target 与 Customer Journey Analytics 集成的文章](/help/integrations/at.md)。 |
| 使用组织策略约束将 Customer Journey Analytics 报告导出到 Google 云平台时所需的信息 | 将 Adobe 拥有的 Google 云平台组织 ID 添加到[配置云导出位置](/help/components/exports/cloud-export-locations.md)文档，以将 Customer Journey Analytics 报告导出到 Google 云平台。 <p>仅当组织在 Google Cloud Platform 中使用[组织策略约束](https://cloud.google.com/storage/docs/org-policy-constraints)时才需要此信息。</p> |
| 有关向项目添加组件的文档 | 添加了有关如何[将各种类型的组件添加到 Analysis Workspace 中的项目](/help/components/use-components-in-workspace.md)的一般信息。 |
| 数据导出用例 | 一组新文章，描述了[数据导出用例](/help/use-cases/data-export/overview.md)，以及如何使用 Experience Platform 和 Customer Journey Analytics 功能来实现这些用例 |
| 有关从 Adobe Analytics 升级到 Customer Journey Analytics 的新文档 | 对于从 Adobe Analytics 升级到 Customer Journey Analytics 的组织，基于组织当前的 Adobe Analytics 实施情况和长期目标，有多种升级选项以及许多需要牢记的注意事项。<p>现提供新的文档资产来帮助您更好地理解：</p><ul><li>现有的各种升级路径</li><li>根据组织当前的 Adobe Analytics 实施情况，有哪些升级路径可用</li><li>每种升级路径的优缺点</li><li>每种升级路径的分步指导</li><li>处理历史数据的注意事项</li><li>等等！</li></ul><p>[开始升级到 Customer Journey Analytics](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md)。</p> |
| 更新了有关自定义日期范围的文档 | 更新了与[示例日期范围](/help/components/date-ranges/custom-date-ranges.md)相关的屏幕快照和程序，以匹配当前的产品功能和设计。 |
| 有关 Dimensions 的概述信息 | 添加了有关[维度](/help/components/dimensions/overview.md)的信息。 |
| 源连接器示例 | 添加了在描述如何[使用源连接器](/help/data-ingestion/sources.md#use-a-source-connector)摄取数据时可用的源连接器示例。 |
| **2024 年 4 月** | |
| 预测统计技术 | 添加了描述[预测服务中使用的统计技术](../analysis-workspace/c-forecast/statistics-forecasting.md)的文章。 |
| 添加了相关信息，建议对高基数维度使用全表导出 | 在[高基数维度的最佳实践](/help/components/dimensions/high-cardinality.md)中添加了项目符号，建议对高基数维度使用全表导出。 |
| 添加了有关移动记分卡中智能字幕的文档 | [智能题注](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-dashboards/manage-scorecard#captions)可以帮助非分析师在没有分析师帮助的情况下更好地理解数据。 |
| Adobe Product Analytics 功能的新文档 | <ul><li>[功能矩阵](/help/guided-analysis/types/funnel.md)</li><li>增强了[留存率](/help/guided-analysis/types/retention.md)</li><li>[增强了漏斗洞察](/help/guided-analysis/types/funnel.md)</li><li>比较单个漏斗步骤内的事件</li></ul> |
| **2024 年 3 月** | |
| 有关“用于”列的使用情况信息仅从 2023 年 9 月开始提供。 | 阐明[项目登陆页面](/help/getting-started/landing.md)“**用于**”列的使用情况信息只能追溯到 2023 年 9 月。 |
| 新增了关于仅限项目的 Workspace 组件权限增强的文档 | 如果您与其他用户共享一个项目，这些用户就可以编辑[快速区段](/help/components/segments/seg-quick.md)以及此共享项目中嵌入的其他仅限项目的组件。 |
| **2024 年 2 月** | |
| 项目共享文档更新 | 添加了有关如何[查看与您共享的项目](/help/analysis-workspace/curate-share/share-projects.md#view-projects-shared-with-you)的信息。<p>还简化了有关[共享单个或多个项目](/help/analysis-workspace/curate-share/share-projects.md#share-a-specific-project-role)的信息。</p> |
| 添加了配置云导出位置时将文件上传到 Azure SAS 和 Azure RBAC 的权限要求 | 添加了在[配置云导出帐户](/help/components/exports/cloud-export-accounts.md)和[配置云导出位置](/help/components/exports/cloud-export-locations.md)时，将文件上传到 Azure SAS 和 Azure RBAC 的确切权限要求。 |
| 添加了配置云导出位置时将文件上传到 Amazon S3 Role ARN 和 GCP 存储桶的权限要求 | 添加了在[配置云导出位置](/help/components/exports/cloud-export-locations.md)时，将文件上传到 Amazon S3 Role ARN 和 Google 云平台存储桶的确切权限要求。 |
| 澄清了产品管理员始终有权导出完整表格 | 进行了以下更改，以明确分配了产品管理员角色的用户默认有权从 Analysis Workspace 导出完整表格： <ul><li>为[产品管理员默认权限](/help/technotes/access-control.md#product-admin-default-permissions)添加了新的项目符号。</li><li>在[将完整表格导出到云的最低要求](/help/analysis-workspace/export/export-cloud.md#minimum-requirements)下添加了一条注释。</li></ul> |
| 阐明了从 Adobe Analytics 迁移组件期间会重新创建区段 | 在 [Adobe Analytics 用户指南](/help/getting-started/aa-to-cja-user.md)中，澄清了在组件迁移过程中，区段会在 Adobe Analytics 中自动重新创建，无需手动重新创建。 |
| 跳过记录详情 | 添加了有关连接中跳过的记录详细信息功能的文档。 有关详细信息，请参阅[连接详细信息](../connections/manage-connections.md#connection-details)。 |
| **2024 年 1 月** | |
| 预测 | 添加了有关[预测](../analysis-workspace/c-forecast/forecasting.md)的文档，这是 Analysis Workspace 的一项新功能，用于按任何支持的时间粒度（每小时、每天、每周、每月和每年）为自由格式表和线形图预测标准量度或计算量度。 |
| 更新了有关导出完整表格时添加帐户和位置的文档 | 更新了文档，以反映在[从 Analysis Workspace 导出完整表格时](/help/analysis-workspace/export/export-cloud.md#export-full-tables-from-analysis-workspace)，配置新帐户或位置时界面的一些细微更新。<p>[!UICONTROL **帐户**]&#x200B;下拉菜单中现已提供&#x200B;[!UICONTROL **添加帐户**]&#x200B;的新选项。 之前在&#x200B;[!UICONTROL **位置名称**]&#x200B;下拉菜单旁以按钮形式存在的&#x200B;[!UICONTROL **添加位置**]&#x200B;选项，现在已移至菜单内部。 |
| 从 Adobe Analytics 迁移时的新组件迁移信息 | 在 [Adobe Analytics 的 Evolution](/help/getting-started/aa-to-cja.md) 中添加了信息，其中提到了 Adobe Analytics 管理指南中记录的新[组件迁移](https://experienceleague.adobe.com/zh-hans/docs/analytics/admin/admin-tools/component-migration/prepare-component-migration.html)功能。 |
| 阐明了某些信息仅供管理员使用 | 添加了以下信息：只有系统管理员可以使用[计算量度管理器](/help/components/calc-metrics/cm-workflow/cm-manager.md)和[区段管理器](/help/components/segments/seg-manage.md)中描述的“上次使用的”和“用在”这两列。 |
| 导出数据集所需的权限 | 添加了解释将数据集导出至云目的地[所需权限](/help/technotes/access-control.md)的信息。 |
| 管理连接 | 根据客户反馈更新了[管理连接](../connections/manage-connections.md)文章。 |
| 派生字段 | 添加了功能[限制](/help/data-views/derived-fields/derived-fields.md#limitations)摘要，以及如何确定函数中使用的[运算符](/help/data-views/derived-fields/derived-fields.md#operators)的数量。 |

{style="table-layout:auto"}


## 2023

| 功能 | 描述 |
| --- | --- |
| **2023 年 12 月** | |
| 数据中心 | 添加了有关 Customer Journey Analytics [托管地点](../technotes/data-centers.md)的文章。 |
| 护栏 | 添加了列出 Customer Journey Analytics [护栏](../technotes/guardrails.md)的文章。 |
| 货币转化更新 | 关于如何[配置货币转化](/help/data-views/component-settings/format.md)的详细说明文档。 |
| 异常检测文档更新 | 有关异常检测的文档以前位于有关 Virtual Analyst 的部分中。 进行了以下更改： <ul><li>术语 Virtual Analyst 已从文档中删除。</li><li>关于[异常检测](/help/analysis-workspace/c-anomaly-detection/anomaly-detection.md)的部分已直接移至 Analysis Workspace 部分下方。</li></ul> |
| **2023 年 10 月** | |
| 使用派生字段设定目标/指标 | 新增[用例](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md)文章，说明如何使用派生字段来设定目标/指标并对其进行报告。 |
| 将全表导出到云 | 添加了有关将包含数百万个 Workspace 行的完整表格导出到云目标的文档。 <p>导出全表可一次性或按计划传递 Workspace 中设计的数据表，支持最多五个细分、五个量度、区段和计算量度，所有这些都在一个连接的表中。 它从 Adobe Analytics 中的 Data Warehouse 报告演化而来，具有许多当今在 Data Warehouse 中不提供但经常有人要求提供的新功能。</p><p>有关详细信息，请参阅[将 Customer Journey Analytics 报告导出到云](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/export-cloud.html?lang=zh-Hans)。 |
| 报告活动管理器 | 添加了报告活动管理器的文档。 <p>通过报告活动管理器，可查看组织中每个连接的报告容量。 通过它，管理员可详细了解报告消耗情况，从而轻松地诊断和修复在报告高峰期出现的容量问题。</p> <p>添加了以下新文章：<ul><li>[报告活动管理器概述](/help/reporting-activity-manager/reporting-activity-overview.md)</li><li>[在报告活动管理器中查看报告活动](/help/reporting-activity-manager/reporting-activity.md)</li><li>[取消报告活动管理器中的请求](/help/reporting-activity-manager/reporting-activity-cancel-requests.md)</ul> |
| 管理页面新增栏目 | 记录了[计算量度管理器](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-calcmetrics/cm-workflow/cm-manager.html?lang=zh-Hans)和[区段管理器](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/cja-filters/manage-filters.html?lang=zh-Hans)现在提供的新列。 |
| 与 Adobe Analytics 进行比较 | 添加了[概述页面](../getting-started/aa-vs-cja/overview.md)，作为比较和理解 Customer Journey Analytics 和 Adobe Analytics 之间差异的介绍。 |
| 附加派生字段功能 | 更新了新的 [`Lookup`](/help/data-views/derived-fields/derived-fields.md#lookup) 功能的文档。 |
| **2023 年 9 月** | |
| 更新了“媒体播放耗时”面板的文章结构 | 删除了名为“媒体播放耗时”的文件夹，并将该文件夹的内容合并为一篇文章：[“媒体播放耗时”面板](/help/analysis-workspace/c-panels/media-playback-time-spent.md)。 <p>此更改与其他面板的文档更一致。</p> |
| 附加派生字段功能 | 更新了有关新的 [`Lowercase`](/help/data-views/derived-fields/derived-fields.md#lowercase) 和 [`Trim`](/help/data-views/derived-fields/derived-fields.md#trim) 函数以及添加到 [`Classify`](/help/data-views/derived-fields/derived-fields.md#classify) 函数的附加 CSV 功能的文档。 |
| 地区数据收集 | 通过关于在使用 Customer Journey Analytics 时进行地区数据收集的信息更新了[常见问题解答](../getting-started/cja-faq.md#12-regional-data-collection)。 |
| **2023 年 8 月** | |
| “媒体播放耗时”面板 | 更新了[“媒体播放耗时”面板](/help/analysis-workspace/c-panels/media-playback-time-spent.md)的内容以提高可读性。 |
| Report Builder 增强 | 更新了[安排工作簿](/help/report-builder/schedule-reportbuilder.md)的内容以提供下载计划任务的信息。 更新了[创建数据块](/help/report-builder/create-a-data-block.md)的内容以提供使用开始日期作为维度的信息。 |
| 移动了关于管理计划项目的内容 | 在《Analytics 组件指南》中创建了一篇名为[计划项目](/help/components/scheduled-projects-manager.md)的新文章。 此内容以前位于《Analytics 工具指南》中的[计划项目](/help/analysis-workspace/export/t-schedule-report.md)一文中。 |
| 支持 Adobe Customer Journey Analytics 功能 | 在“Customer Journey Analytics 与 Adobe Analytics 相比”中关于会话化功能的&#x200B;*以新方式支持*&#x200B;表中添加了更多信息。 [了解详情](../getting-started/aa-vs-cja/cja-aa.md#supported-in-a-new-way) |
| 从 Adobe Analytics 演变而来 | 通过引用派生字段营销渠道功能模板，更新了&#x200B;*（重新）配置营销渠道*&#x200B;部分。 [了解详情](../getting-started/aa-to-cja.md#3-reconfigure-your-marketing-channels) |
| 移动应用程序和其他平台的数据摄取快速入门指南 | 添加了额外的数据摄取快速入门指南，概述了如何在 Customer Journey Analytics 中摄取和使用来自移动应用程序或其他平台（例如桌面应用程序、控制台上的游戏、机顶盒和物联网设备上的应用程序）的数据。 [了解详情](../data-ingestion/data-ingestion.md) |
| **2023 年 7 月** | |
| 会话设置 | 为此数据视图设置添加了一个主题。 [了解详情](/help/data-views/session-settings.md) |
| Adobe Product Analytics | Adobe Product Analytics 是一种与 Customer Journey Analytics 中的跨渠道数据和洞察进行交互的新方式。 这些新功能使产品团队能够通过[引导式分析](/help/guided-analysis/overview.md)工作流程自助提供有关其产品体验的数据和洞察。 |
| 派生字段 | 通过[派生字段](/help/data-views/derived-fields/derived-fields.md)和可自定义的规则生成器，即可迅速定义（一般较为复杂的）数据操作。 |
| 轮廓和查找数据的扩展查找支持 | 提供将数据集添加为轮廓或查找数据集中的字段查找的功能。 之前，仅支持事件数据集。 [了解详情](/help/connections/create-connection.md) |
| Report Builder 增强 | <ul><li>[从单元格中筛选多个数据块](/help/report-builder/select-data-view.md)</li><li>[显示和隐藏行标题和列标题](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/create-a-data-block.html?lang=zh-Hans#build-the-data-block)</li></ul> |
| Edge Network 地理位置查询 | [数据流设置](https://experienceleague.adobe.com/docs/experience-platform/edge/datastreams/configure.html?lang=zh-Hans)中包含一个地理查找服务，该服务提供统一的地理数据。 |
| **2023 年 6 月** | |
| 跨渠道分析和拼合 | 为了预测即将进行的更改，以支持拼合并进一步阐明如何使用拼合提升跨渠道分析，我们编辑了与跨渠道分析功能相关的文档，将[跨渠道分析](../use-cases/cross-channel/cross-channel.md)称作 Customer Journey Analytics 功能和用例，并将[拼合](../stitching/overview.md)作为实现此目的的重要功能。 |
| PowerBI 和 Tableau 访问 Customer Journey Analytics 数据视图 | Customer Journey Analytics BI 扩展允许 SQL 访问您在 Customer Journey Analytics 中定义的数据视图。 [了解详情](/help/data-views/bi-extension.md) |
| Adobe Journey Optimizer 数据视图 | Customer Journey Analytics 管理员有权访问 Customer Journey Analytics 中某些名为“AJO 数据视图（沙盒名称）”的额外数据视图。 [了解详情](https://experienceleague.adobe.com/zh-hans/docs/journey-optimizer/using/reporting/channel-report/reporting-configuration)。 |
| 货币换算 | 更新了有关[货币换算](../data-views/component-settings/format.md#currency)支持的文档。 |
| 计算量度更新 | 对计算量度文档作出了以下更新，以使其与当前的 Customer Journey Analytics 功能保持一致： <ul><li>更新了 Customer Journey Analytics 中提供的[默认计算量度](/help/components/calc-metrics/default-calcmetrics.md)的列表</li><li>更新了各种计算量度文章中的屏幕截图和操作步骤 </li></ul> |
| **2023 年 5 月** | |
| 深层链接（移动应用程序）文档 | 使用户可发送记分卡的链接，而这些链接将引导用户直接进入应用程序中的记分卡项目。 [了解详情](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=zh-Hans#share-scorecards-using-a-shareable-link) |
| 关于 Report Builder 中“从单元格选择数据视图”的文档 | 通过此功能，用户可从单元格选择数据块的数据视图。 [了解详情](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/select-data-view.html?lang=zh-Hans) |
| 关于 Analytics 功能板应用程序（移动设备应用程序）更新的主屏幕的文档 | 通过新近更新的主屏幕，可在一个合并的记分卡列表中查看您的所有记分卡。 [了解详情](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/executive.html?lang=zh-Hans#use-dashboards) |
| 优化更新 | 更新了有关[优化 Customer Journey Analytics 性能](/help/technotes/optimizing-performance.md)的文章 |
| Analysis Workspace 概述 | 更新了 [Analysis Workspace 概述](/help/analysis-workspace/home.md)，包括更多的一般概述信息和相关内容的链接。 |
| 创建项目 | 创建了一篇新文章，其中详细解释了如何在 Analysis Workspace 中[创建项目](/help/analysis-workspace/build-workspace-project/create-projects.md)。 |
| 为左边栏中的组件排序 | 添加了有关对左边栏中的组件列表进行排序的信息。请参阅[组件概述](/help/components/overview.md)中的“搜索、过滤和排序组件列表”部分。 |
| 从自由格式表中删除包含动态维度的行 | 添加了有关如何使用 x 图标快速删除包含动态维度的特定行的信息。 请参阅[过滤表和为其排序](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md)中的“从表中快速排除特定行”部分。 |
| 面板中添加可视化效果的按钮 | 添加了有关 Analysis Workspace 中每个面板底部的新按钮的信息，通过该按钮，可快速地添加可视化效果。 请参阅[可视化概述](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md)中的“将可视化效果添加到面板”部分。 |
| 智能题注文档 | 通过线形图可视化效果的[自然语言概括](/help/analysis-workspace/visualizations/intelligent-captions.md)，为用户提供更丰富多彩的叙事。 |
| 派生字段 | 添加了有关[派生字段](../data-views/derived-fields/derived-fields.md)功能的文档。 |
| **2023 年 4 月** |  |
| 关于使用区段作为维度的视频 | 更新了关于使用区段作为维度的视频。 <p>此视频的链接来自[创建区段](/help/components/segments/seg-create.md)页面。</p> <p>以下是这段视频[在 Analysis Workspace 中使用区段作为维度](https://experienceleague.adobe.com/docs/customer-journey-analytics-learn/tutorials/components/filters/use-filters-as-dimensions.html?lang=zh-Hans)的直接链接。</p> |
| 区段文档 | 添加了有关使用[区段生成器](/help/components/segments/seg-builder.md)的文章。 <p>简化了[创建区段](/help/components/segments/seg-create.md)和[分段概述](/help/components/segments/seg-overview.md)中的文档。</p> |
| 更新实验面板文档 | 添加了一个有关[解释非随机维度](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/experimentation.html?lang=zh-Hans#non-randomized)的部分。 |
| 项目区段（临时区段和快速区段） | 简化了有关项目区段的文档并删除了重复的信息。 创建临时区段的步骤现在与[创建快速区段](/help/components/segments/seg-quick.md)的步骤合并在一起。 |
| **2023 年 3 月** | |
| 集成决策管理数据 | 添加了解释如何[在 Customer Journey Analytics 中集成 Adobe Journey Optimizer 决策管理数据](/help/integrations/ajo-od.md)的内容。 |
| 在移动记分卡中创建数据故事 | [数据故事](/help/mobile-app/create-scorecard.md#create-data-stories)是围绕中心主题或量度构建的辅助数据点、业务背景和相关量度的集合。 |
| 更新了功能支持 | 更新了 [Customer Journey Analytics 功能支持](/help/getting-started/aa-vs-cja/cja-aa.md)，提供一个功能表，其中是在 Customer Journey Analytics 中可用但在 AA 中不可用或不支持的功能。 |
| 默认计算量度 | 添加了解释 [Adobe 提供的默认计算量度](/help/components/calc-metrics/default-calcmetrics.md)的内容。 |
| 数据词典 | <p>添加了数据词典的新文档，包括[概述](/help/components/data-dictionary/data-dictionary-overview.md)、[查看](/help/components/data-dictionary/view-data-dictionary.md)、[编辑](/help/components/data-dictionary/edit-entries-data-dictionary.md)和[监控](/help/components/data-dictionary/monitor-data-dictionary-health.md)数据词典。</p><p>更新了[添加组件描述](/help/components/add-component-descriptions.md)中的信息以解释数据词典功能。</p> |
| 共享项目链接（无需登录） | <p>更新了现有文档以说明如何与无权访问 Analysis Workspace 的人员共享项目的只读链接。</p> <p>更新后的用户文档包括[共享项目](/help/analysis-workspace/curate-share/share-projects.md)和[创建可共享链接](/help/analysis-workspace/curate-share/shareable-links.md)。</p> <p>已将管理员的选项添加到[偏好设置](/help/analysis-workspace/user-preferences.md)。</p> |
| **2023 年 2 月** | |
| 比较 Customer Journey Analytics 和 BI 解决方案 | 新增了有关 Customer Journey Analytics 与典型 BI 解决方案的[比较](../getting-started/cja-vs-bi.md)的文档。 |
| 对 Audiences 文档的更新 | 有关[延迟注意事项](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=zh-Hans#latency)的新章节。 |
| 对 Audiences 文档的更新 | 在您创建受众后，Adobe [为每个新的 Customer Journey Analytics 受众创建一个 Experience Platform 流式区段](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/publish.html?lang=zh-hans#after-audience-created)。 |
| 工作区日历和日期范围 | 更新内容以描述相对日期范围、公式计算更新和日历 UI 更改。 请参阅[关于相对面板日期范围](/help/components/date-ranges/overview.md#custom-date-ranges)。 |
| 移动记分卡 | 新文档部分描述如何显示和隐藏比较日期范围。 请参阅 Customer Journey Analytics 中的[显示比较日期范围](/help/mobile-app/create-scorecard.md#show-comparison-dates)。 |
| **2023 年 1 月** | |
| 排序和过滤表格 | 更新了[对表格进行筛选和排序](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md)一文中的内容（包括添加过程和解释可用选项）。 本文从“对表格进行分页、筛选和排序”更名而成。 |
| 数据摄取快速入门指南 | 关于如何在 Customer Journey Analytics 中[摄取和使用数据](/help/data-ingestion/data-ingestion.md)的新文档部分。 |
| Workspace 文件夹 | [文件夹管理](/help/analysis-workspace/build-workspace-project/workspace-folders/about-folders.md)的专用页面。 |
| Workspace 用户偏好设置 | [偏好设置](/help/analysis-workspace/user-preferences.md)中现在提供了许多其他用户偏好设置。 |
| 自动保存 Workspace 项目 | 已更新内容以在[保存项目](/help/analysis-workspace/build-workspace-project/save-projects.md)中包含自动保存功能。 |
| 登陆页面 | 新的登陆页面更新[登陆页面](/help/getting-started/landing.md)。 |
| 计划工作簿 | 专用页面描述如何在 Report Builder 中[计划工作簿](/help/report-builder/schedule-reportbuilder.md)。 |
| 轮廓和查找数据集支持对象数组 | 更新了[使用对象数组](/help/use-cases/object-arrays.md)和[摄入 Adobe Experience Platform 受众](/help/use-cases/data-ingestion/ingest-aep-segments.md)以反映对轮廓和查找数据集的对象数组支持。 |

{style="table-layout:auto"}

## 2022

| 日期 | 更新描述 |
| --- | --- |
| **2022 年 12 月** |  |
| 2022 年 12 月 16 日 | 关于[管理 Customer Journey Analytics 数据使用情况](/help/technotes/estimate-usage.md)的新主题。 |
| **2022 年 10 月** | |
| 2022 年 10 月 | 关于[计划项目密码保护](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/export/t-schedule-report.html?lang=zh-Hans#password)的新主题。 此功能支持 [HIPAA 准备工作](https://www.adobe.com/cn/trust/compliance/hipaa-ready.html)。 |
| 2022 年 10 月 | 关于[客户管理的密钥](/help/privacy/cmk.md)新主题。 此功能支持 [HIPAA 准备工作](https://www.adobe.com/cn/trust/compliance/hipaa-ready.html)。 |
| 2022 年 10 月 | 关于 [Customer Journey Analytics 审核日志](/help/privacy/audit-log.md)的新主题。 |
| 2022 年 10 月 | 关于[关键量度摘要](https://experienceleague.adobe.com/docs/analytics/analyze/analysis-workspace/visualizations/key-metric.html?lang=zh-Hans)可视化的新主题。 |
| 2022 年 10 月 | 关于[数据视图中的日期和日期时间功能](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=zh-Hans#date)的新部分 |
| 2022 年 10 月 | 移动应用程序：关于[自定义详细视图](https://experienceleague.adobe.com/docs/analytics/analyze/mobapp/create-scorecard.html?lang=zh-Hans#view-detail-slides)的新主题。 |
| 2022 年 10 月 | 对 [Customer Journey Analytics 功能支持](/help/getting-started/aa-vs-cja/cja-aa.md)主题进行了更新。 |
| **2022 年 9 月** | |
| 2022 年 9 月 | 关于[将 Google Analytics 数据迁移到 Customer Journey Analytics](/help/use-cases/third-party/ga/overview.md) 的新用例。 |
| 2022 年 9 月 | Workspace 中[组合图表](/help/analysis-workspace/visualizations/combo-charts.md)的新主题。 |
| 2022 年 9 月 | 关于 Workspace 中[“试验”面板](/help/analysis-workspace/c-panels/experimentation.md)的新主题。 |
| **2022 年 8 月** | |
| 2022 年 8 月 | Adobe Experience Platform 有关 [Analytics Source Connector 跨区域支持](https://experienceleague.adobe.com/docs/experience-platform/sources/ui-tutorials/create/adobe-applications/analytics.html?lang=zh-Hans)的文章。 |
| 2022 年 8 月 | 关于 [Customer Journey Analytics 访问控制](/help/technotes/access-control.md)的大幅更新文章。 |
| 2022 年 8 月 | 关于 [Customer Journey Analytics 支持数据管理标签和策略](/help/data-views/data-governance.md)的新文章。 |
| 2022 年 8 月 | 关于[比较通过 Analytics Source Connector 传递的分析数据的术语](/help/getting-started/aa-vs-cja/terminology.md)的新文章。 |
| 2022 年 8 月 | 关于[将受众发布到实时客户轮廓](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-components/audiences/audiences-overview.html?lang=zh-hans)的新文档。 |
| **2022 年 7 月** | |
| 2022 年 7 月 | [Media Playback 耗时面板](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-playback-timespent/media-playback-time-spent.html?lang=zh-hans)文档。 |
| 2022 年 7 月 | [媒体并行查看者面板](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/panels/media-concurrent-viewers.html?lang=zh-hans)文档。 |
| 2022 年 7 月 | [首次会话](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/data-views-usecases.html?lang=zh-Hans#new-repeat)报告文档。 |
| **2022 年 6 月** | |
| 2022 年 6 月 | 关于 [AAID、ECID、AACUSTOMID 和 Analytics Source Connector](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/cja-aa-comparison/aaid-ecid-adc.html?lang=zh-hans) 的新文章。 |
| 2022 年 6 月 | 关于 [Adobe Analytics 处理规则、VISTA 和分类对比 Analytics Source Connector 的数据准备的新文章](/help/getting-started/aa-vs-cja/pr-vista-dataprep.md)。 |
| 2022 年 6 月 | 关于[虚拟报告环境和沙盒环境的新文章](/help/getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md)。 |
| 2022 年 6 月 | 关于[跨 Adobe Analytics 和 Customer Journey Analytics 报告功能比较数据处理](/help/getting-started/aa-vs-cja/data-processing-comparisons.md)的新文章。 |
| 2022 年 6 月 | 关于[将报告包与不同架构相结合](/help/use-cases/aa-data/combine-report-suites.md)的新文章。 |
| 2022 年 6 月 | 关于[在 Mobile 记分卡中共享注释的新文章](/help/components/annotations/mobile-annotations.md)。 |
| 2022 年 6 月 | 关于 [Customer Journey Analytics 分析实验室](/help/labs/labs.md)的新文章。 |
| 2022 年 6 月 | 关于[支持数字字段作为查找键和查找值](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=zh-hans#numeric)的最新部分。 |
| 2022 年 6 月 | [流量可视化工作流](/help/analysis-workspace/visualizations/c-flow/create-flow.md)的更新。 |
| **2022 年 5 月** | |
| 2022 年 5 月 | 关于在 Customer Journey Analytics 中[创建连接](/help/connections/create-connection.md)的大幅更新文章。 |
| 2022 年 5 月 | 关于如何[在 Customer Journey Analytics Report Builder 中管理数据块](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/manage-reportbuilder.html?lang=zh-hans)的新文章。 |
| 2022 年 5 月 | 关于[将 Adobe Experience Platform 受众引入 Customer Journey Analytics](/help/use-cases/data-ingestion/ingest-aep-segments.md) 的新文章。 |
| **2022 年 4 月** | |
| 2022 年 4 月 | 关于[维度子字符串](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/substring.html?lang=zh-hans)的文档。 |
| 2022 年 4 月 | 全新 [Adobe Analytics 用户的 Customer Journey Analytics 用户指南](/help/getting-started/aa-to-cja-user.md)。 |
| **2022 年 3 月** | |
| 2022 年 3 月 | 全新 [Customer Journey Analytics 注释 API 文档](https://developer.adobe.com/cja-apis/docs/endpoints/annotations/)。 |
| 2022 年 3 月 | 关于[工作区注释](/help/components/annotations/overview.md)的新文档。 |
| 2022 年 3 月 | 关于[估计连接大小](/help/getting-started/cja-faq.md)内容的大幅更新。 |
| **2022 年 2 月** | |
| 2022 年 2 月 | 面向从 Adobe Analytics 转移到 Customer Journey Analytics 的管理员的新指南：[从 Adobe Analytics 到 Customer Journey Analytics 的演化](https://experienceleague.adobe.com/docs/analytics-platform/using/compare-aa-cja/aa-to-cja.html?lang=zh-Hans) |
| **2022 年 1 月** | |
| 1 月 2022 日 | [在 Customer Journey Analytics 中使用绑定维度和量度](/help/use-cases/data-views/binding-dimensions-metrics.md)的新用例 |
| 1 月 2022 日 | 添加了有关[绑定维度和量度](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/persistence.html?lang=zh-hans#binding-dimension)以及新的[[!UICONTROL 第一个已知]和[!UICONTROL 最后一个已知]分配设置的新功能文档](/help/data-views/component-settings/persistence.md#allocation-settings) |
| 1 月 2022 日 | 关于[将 Adobe Analytics 数据与 Customer Journey Analytics 中的 Analytics 数据进行比较](https://experienceleague.adobe.com/docs/analytics-platform/using/troubleshooting/compare.html?lang=zh-hans)的新文章 |

{style="table-layout:auto"}

## 2021

| 日期 | 更新描述 |
| --- | --- |
| **2021 年 11 月** | |
| 2021 年 11 月 | 更新了有关“连接详细信息”页面上[[!UICONTROL 跳过的记录数]](/help/connections/manage-connections.md)的文档。 |
| **2021 年 10 月** | |
| 2021 年 10 月 | 有关 Customer Journey Analytics 中的 [Report Builder](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-reportbuilder/rb-overview.html?lang=zh-Hans#) 的文档。 |
| 2021 年 10 月 | Customer Journey Analytics [审核日志](https://adobe.io/cja-apis/docs/endpoints/auditlogs/) API 文档 |
| 2021 年 10 月 | 记录了 [Analytics 功能板的可视化图表](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dashboards/create-scorecard.html?lang=zh-hans#apply-visualizations) |
| 2021 年 10 月 | 有关[!UICONTROL 连接]&#x200B;[数据保留](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=zh-hans#set-rolling-window-for-connection-data-retention)滚动时段的文档 |
| **2021 年 9 月** | |
| 2021 年 9 月 | [重复量度删除](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/metric-deduplication.html?lang=zh-hans)文档 |
| 2021 年 9 月 | [报告中的夏令时支持](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=zh-hans#calendar) |
| 2021 年 9 月 | [客户日历](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=zh-hans#calendar)文档 |
| 2021 年 9 月 | [布尔字段](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/component-settings/behavior.html?lang=zh-hans)文档 |
| 2021 年 9 月 | 将数据视图中的组件设置细分为单独的文件：<ul><li>[[!UICONTROL 组件]设置概述](/help/data-views/component-settings/overview.md)</li><li>[[!UICONTROL 归因]组件设置](/help/data-views/component-settings/attribution.md)</li><li>[[!UICONTROL 行为]组件设置](/help/data-views/component-settings/behavior.md)</li><li>[[!UICONTROL 格式]组件设置](/help/data-views/component-settings/format.md)</li><li>[[!UICONTROL 包括/排除]组件设置](/help/data-views/component-settings/include-exclude-values.md)</li><li>[[!UICONTROL 重复量度删除]组件设置](/help/data-views/component-settings/metric-deduplication.md)</li><li>[[!UICONTROL 无值]组件设置](/help/data-views/component-settings/no-value-options.md)</li><li>[[!UICONTROL 持久性]组件设置](/help/data-views/component-settings/persistence.md)</li><li>[[!UICONTROL 值分段]组件设置](/help/data-views/component-settings/value-bucketing.md)</li></ul> |
| 2021 年 9 月 | 有关 Customer Journey Analytics 中[合并报告包后果](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-faq.html?lang=zh-Hans#6.-considerations-when-merging-report-suites-in-cja)的新部分。 |
| **2021 年 8 月** | |
| 2021 年 8 月 | 关于 Customer Journey Analytics 中增强的[连接](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/manage-connections.html?lang=zh-hans)的新部分。 |
| 2021 年 8 月 | 有关[数据视图维度中的区分大小写](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-dataviews/create-dataview.html?lang=zh-hans#configure-behavior-settings)的新部分。 |
| **2021 年 6 月** | |
| 2021 年 6 月 | 有关工作区中[以前的项目版本](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-workspace/build-workspace-project/save-projects.html?lang=zh-hans#previous-version)的新文档。 |
| **2021 年 4 月** | |
| 2021 年 4 月 | 有关[持久性](/help/data-views/component-settings/persistence.md)的新主题。 |
| 2021 年 4 月 | 有关工作区中对计划项目的支持的新文档。 |
| 2021 年 4 月 | 有关[增强数据视图体验](/help/data-views/data-views.md)的新主题 |
| 2021 年 4 月 | 有关[摄取 Google Analytics 数据](/help/use-cases/third-party/ga/overview.md)和[分析该数据](/help/use-cases/third-party/ga/report.md)的新主题。 |
| 2021 年 4 月 | 增加了有关工作区中[计划报告](/help/analysis-workspace/export/t-schedule-report.md)的主题。 |
| 2021 年 4 月 | 关于 [Customer Journey Analytics 中的高基数维度](/help/components/dimensions/high-cardinality.md)的新主题。 |
| **2021 年 3 月** | |
| 2021 年 3 月 | 增加了有关对 [Analytics 功能板](/help/mobile-app/home.md)（移动应用程序）支持的主题。 |
| 2021 年 3 月 | 有关工作区中[用户首选项](/help/analysis-workspace/user-preferences.md)的新主题。 |
| **2021 年 2 月** | |
| 2021 年 2 月 | 有关在 [Adobe Experience Platform 中使用营销渠道维度](/help/use-cases/aa-data/marketing-channels.md)的新主题。 |
| 2021 年 2 月 | 已发布全新的 [Customer Journey Analytics API](https://www.adobe.io/cja-apis/docs/) 文档。 |
| **2021 年 1 月** | |
| 1 月 2021 日 | 有关[向数据集添加标准查找](/help/connections/standard-lookups.md)的新主题。 |

{style="table-layout:auto"}

## 2020

| 日期 | 更新描述 |
| --- | --- |
| 2020 年 11 月 13 日 | 添加了有关[跨渠道分析](/help/stitching/overview.md)的新主题，该方案让您能够重新键入数据集的人员 ID，并实现多个数据集的无缝组合。 |
| 2020 年 11 月 13 日 | 添加了有关[导入呼叫中心和 Web 数据](/help/use-cases/cross-channel/call-center.md)的新用例。 |
| 2020 年 11 月 10 日 | 将有关删除数据组件后果的部分添加到[常见问题解答](/help/getting-started/cja-faq.md)中。 |
| 2020 年 11 月 2 日 | 对 [Customer Journey Analytics 功能支持](/help/getting-started/aa-vs-cja/cja-aa.md)页面进行了更新。 |
| 2020 年 11 月 | 添加了有关为连接[删除回填限制](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=zh-hans#backfill-historical-data)的内容。 |
| 2020 年 10 月 7 日 | 添加了有关[合并事件数据集](/help/connections/combined-dataset.md)的主题。 |
| 2020 年 9 月 15 日 | 添加了有关[数据摄取](/help/data-ingestion/data-ingestion.md)的主题。 |
| 2020 年 9 月 2 日 | 更新了有关[用户权限](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-overview/cja-overview.html?lang=zh-hans)的部分。 |
| 2020 年 7 月 | 添加了有关[人员 ID 的身份标识映射选项](https://experienceleague.adobe.com/docs/analytics-platform/using/cja-connections/create-connection.html?lang=zh-hans)的信息。 |
| 2020 年 7 月 | 添加了有关[对象数组](/help/use-cases/object-arrays.md)或“数据层次结构”的新主题。 |
| 2020 年 4 月 14 日 | 对[创建连接](/help/connections/create-connection.md)主题中的最新 UI 进行了更新。 |
| 2020 年 2 月 27 日 | 对 [Customer Journey Analytics 功能支持](/help/getting-started/aa-vs-cja/cja-aa.md)的更新 |
| 2019 年 12 月 | Customer Journey Analytics 文档初稿 |

{style="table-layout:auto"}
