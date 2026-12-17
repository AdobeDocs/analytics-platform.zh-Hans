---
user-guide-title: Customer Journey Analytics 指南
user-guide-description: 了解 Adobe Customer Journey Analytics 以及如何将 Analysis Workspace 与来自 Experience Platform 的数据配合使用。
breadcrumb-title: Customer Journey Analytics 指南
source-git-commit: d4dd3614d45f87aed10125d7119eb502ef979276
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 90%
---

# Adobe Customer Journey Analytics 指南 {#using}

+ [Adobe Customer Journey Analytics 指南](../getting-started/cja-landing.md)

+ 发行说明 {#releases}
  + [最新版本](../release-notes/latest.md)
  + {hide-from-toc}[预发行说明](../release-notes/pre-release-notes.md)
  + [2026版](../release-notes/2026.md)
  + [2025 版](../release-notes/2025.md)
  + [2024 版](../release-notes/2024.md)
  + [2023 版](../release-notes/2023.md)
  + [2022 版](../release-notes/2022.md)
  + [2021 版](../release-notes/2021.md)
  + [2020 版](../release-notes/2020.md)
  + [功能发布策略](../release-notes/releases.md)
  + [文档更新](../release-notes/doc-changes.md)

+ 快速入门 {#cja-overview}
  + Customer Journey Analytics {#cja-b2c-overview}
    + [概述](../getting-started/cja-overview.md)
    + [快速入门指南](../getting-started/cja-getting-started.md)
    + [登陆页面](../getting-started/landing.md)
    + [常见问题解答](../getting-started/cja-faq.md)
    + [与 BI 解决方案比较](../getting-started/cja-vs-bi.md)
    + {hide-from-toc}[转换和过滤数据](../getting-started/transform-filter-data.md)
    + {hide-from-toc}[Analytics产品比较](/help/getting-started/analytics-product-comparison.md)
  + Customer Journey Analytics B2B Edition {#cja-b2b}
    + [概述](/help/getting-started/cja-b2b-edition.md)
    + [B2B 概念和功能](/help/getting-started/cja-b2b-concepts-features.md)
    + [快速入门指南](/help/getting-started/cja-b2b-quick-start-guide.md)
    + [过渡指南](/help/getting-started/cja-b2b-transition.md)

+ 升级和比较 {#compare-aa-cja}
  + 升级到 Customer Journey Analytics {#upgrade-to-cja}
    + {hide-from-toc}[入门指南](/help/getting-started/cja-upgrade/cja-upgrade-getstarted.md)
    + {hide-from-toc}[选择升级路径](/help/getting-started/cja-upgrade/cja-upgrade-path.md)
    + {hide-from-toc}[将数据发送到平台](/help/getting-started/cja-upgrade/cja-upgrade-send-to-platform.md)
    + {hide-from-toc}[保留历史数据](/help/getting-started/cja-upgrade/cja-upgrade-historical-data.md)
    + [建议的升级过程](/help/getting-started/cja-upgrade/cja-upgrade-recommendations.md)
    + [准备您的组织](/help/getting-started/cja-upgrade/cja-upgrade-org-readiness.md)
    + 架构师和创建架构 {#schema}
      + [构建您的架构](/help/getting-started/cja-upgrade/cja-upgrade-schema-architect.md)
      + [创建您的架构](/help/getting-started/cja-upgrade/cja-upgrade-schema-create.md)
      + [使用现有架构](/help/getting-started/cja-upgrade/cja-upgrade-schema-existing.md)
    + 创建数据流 {#create-datastream}
      + [创建数据流](/help/getting-started/cja-upgrade/cja-upgrade-datastream.md)
      + [添加平台即服务](/help/getting-started/cja-upgrade/cja-upgrade-datastream-addplatform.md)
    + 创建数据集 {#create-datasets}
      + [创建数据集](/help/getting-started/cja-upgrade/cja-upgrade-dataset.md)
      + [创建用于分类的查找数据集](/help/getting-started/cja-upgrade/cja-upgrade-dataset-lookup.md)
      + [监测数据集引入](/help/getting-started/cja-upgrade/cja-upgrade-dataset-ingestion.md)
    + 使用标记实施 Web SDK {#create-tags}
      + [为您的属性创建标记](/help/getting-started/cja-upgrade/cja-upgrade-tag-property.md)
      + [将 Web SDK 扩展添加到您的标记中](/help/getting-started/cja-upgrade/cja-upgrade-tag-extension.md)
      + [为 Web SDK 扩展实施加载器标记](/help/getting-started/cja-upgrade/cja-upgrade-tag-loader.md)
      + [将 XDM 数据收集逻辑添加到您的标记中](/help/getting-started/cja-upgrade/cja-upgrade-tag-xdm.md)
    + [手动实施 Web SDK](/help/getting-started/cja-upgrade/cja-upgrade-manual.md)
    + [使用NPM包实施Web SDK](/help/getting-started/cja-upgrade/cja-upgrade-api.md)
    + [创建连接](/help/getting-started/cja-upgrade/cja-upgrade-connection.md)
    + [创建数据视图](/help/getting-started/cja-upgrade/cja-upgrade-dataview.md)
    + [创建营销渠道派生字段](/help/getting-started/cja-upgrade/cja-upgrade-marketing-channel.md)
    + [验证数据流](/help/getting-started/cja-upgrade/cja-upgrade-validate.md)
    + [设置流媒体收藏集](/help/getting-started/cja-upgrade/cja-upgrade-streaming-media.md)
    + 通过 Analytics 源连接器保留历史数据 {#historical-data-source-connector}
      + [为 Adobe Analytics 源连接器创建 XDM 架构](/help/getting-started/cja-upgrade/cja-upgrade-source-connector-schema.md)
      + [创建 Analytics 源连接器并映射字段](/help/getting-started/cja-upgrade/cja-upgrade-source-connector.md)
      + [将 Analytics 源连接器数据集添加到连接](/help/getting-started/cja-upgrade/cja-upgrade-source-connector-dataset.md)
    + [评估何时禁用 Adobe Analytics](/help/getting-started/cja-upgrade/cja-upgrade-fully-move.md)
    + [禁用 Adobe Analytics](/help/getting-started/cja-upgrade/cja-upgrade-disable-appmeasurement.md)
    + 替代升级方法 {#alternative-upgrade-methods}
      + [使用 AppMeasurement 数据收集](/help/getting-started/cja-upgrade/cja-upgrade-alternative-appmeasurement.md)
      + [发送数据层](/help/getting-started/cja-upgrade/cja-upgrade-alternative-data-layer.md)
      + [Analytics 源连接器](/help/getting-started/cja-upgrade/cja-upgrade-alternative-source-connector.md)
    + 其他升级场景 {#other-upgrade-scenarios}
      + [从 Analytics 源连接器移至 Web SDK](/help/getting-started/cja-upgrade/cja-upgrade-from-source-connector.md)
      + [从非 Adobe Analytics 解决方案升级](/help/getting-started/cja-upgrade/cja-upgrade-third-party-solution.md)
    + 其他信息 {#additional-information}
      + [了解 Analytics 实施](/help/getting-started/cja-upgrade/cja-upgrade-analytics-implementation.md)
      + [升级时支持 Adobe Analytics 功能](/help/getting-started/cja-upgrade/cja-upgrade-adobe-analytics-features.md)
      + [Customer Journey Analytics 功能](/help/getting-started/cja-upgrade/cja-upgrade-customer-journey-analytics-features.md)
      + [Web SDK 实施选项](/help/getting-started/cja-upgrade/cja-upgrade-websdk-implementation.md)
      + [为 Platform 配置 Adobe Analytics Web SDK](/help/getting-started/cja-upgrade/cja-upgrade-existing-adobe-analytics-websdk.md)
      + [使用 Adobe Journey Optimizer 进行个性化](/help/getting-started/cja-upgrade/cja-upgrade-personalization-journeyoptimizer.md)
  + 与 Adobe Analytics 进行比较 {#cja-aa-comparison}
    + [概述](../getting-started/aa-vs-cja/overview.md)
    + [使用 Adobe Analytics 数据](../getting-started/aa-vs-cja/aa-data-in-cja.md)
    + [跨IMS数据映射](../getting-started/aa-vs-cja/mapping-data-ims-orgs.md)
    + [功能支持](../getting-started/aa-vs-cja/cja-aa.md)
    + [比较术语](../getting-started/aa-vs-cja/terminology.md)
    + [比较数据处理](../getting-started/aa-vs-cja/data-processing-comparisons.md)
    + [环境](../getting-started/aa-vs-cja/vrs-dataview-sandbox-adc.md)
    + [分析处理与数据准备](../getting-started/aa-vs-cja/pr-vista-dataprep.md)
    + [Analytics 身份标识](../getting-started/aa-vs-cja/aaid-ecid-adc.md)
  + [Adobe Analytics 的演变](../getting-started/aa-to-cja.md)
  + [适用于 Adobe Analytics 用户的用户指南](../getting-started/aa-to-cja-user.md)
  + 从Google Analytics 4过渡 {#ga-to-cja}
    + [概述](/help/getting-started/ga-to-cja/home.md)
    + [数据模型](/help/getting-started/ga-to-cja/data-model.md)
    + [报表等效项](/help/getting-started/ga-to-cja/reports.md)
    + [数据差异](/help/getting-started/ga-to-cja/compare-data.md)

+ 数据摄取 {#cja-data-ingestion}
  + [概述](../data-ingestion/data-ingestion.md)
  + 摄取并使用快速入门指南{#ingest-use-guides}
    + [Adobe Analytics](../data-ingestion/analytics.md)
    + Experience Platform Edge Network {#edge-network}
      + [Web SDK](../data-ingestion/aepwebsdk.md)
      + [Mobile SDK](../data-ingestion/aepmobilesdk.md)
      + [服务器 API](../data-ingestion/serverapi.md)
    + [批次数据](../data-ingestion/batch.md)
    + [流式数据](../data-ingestion/streaming.md)
    + [源连接器](../data-ingestion/sources.md)
    + [临时数据](/help/data-ingestion/adhoc.md)

+ Data mirror {#cja-data-mirror}
  + [概述](/help/data-mirror/data-mirror.md)
  + 配置 {#configure}
    + [数据仓库原生解决方案](/help/data-mirror/datawarehouse.md)
    + [Experience Platform](/help/data-mirror/aep.md)
    + [Customer Journey Analytics](/help/data-mirror/cja.md)
  + [快速入门指南](/help/data-mirror/relational.md)
  + [注意事项](/help/data-mirror/considerations.md)

+ 连接 {#cja-connections}
  + [连接概述](../connections/overview.md)
  + [创建或编辑连接](../connections/create-connection.md)
  + [管理连接](../connections/manage-connections.md)
  + [合并事件数据集](../connections/combined-dataset.md)
  + [标准查找](../connections/standard-lookups.md)
  + [查找 B2B](../connections/transform-datasets-b2b-lookups.md)
  + 受众分析 {#audience-analysis}
    + [概述](/help/connections/audience-analysis/audience-analysis-overview.md)
    + [配置](/help/connections/audience-analysis/audience-analysis-configure.md)
    + [管理](/help/connections/audience-analysis/audience-analysis-manage.md)
    + [分析](/help/connections/audience-analysis/analyze-audiences.md)
    + [用例](/help/connections/audience-analysis/audience-analysis-use-cases.md)
  + 同意报告和筛选 {#consent-reporting-filtering}
    + [概述](/help/connections/consent-reporting-filtering/consent-overview.md)
    + [配置](/help/connections/consent-reporting-filtering/consent-configure.md)
    + [管理](/help/connections/consent-reporting-filtering/consent-manage.md)
    + [分析](/help/connections/consent-reporting-filtering/consent-analyze.md)
    + [用例](/help/connections/consent-reporting-filtering/consent-use-cases.md)
+ 数据视图 {#cja-dataviews}
  + [数据视图概述](../data-views/data-views.md)
  + [创建或编辑数据视图](../data-views/create-dataview.md)
  + [管理数据视图](/help/data-views/manage-dataviews.md)
  + [会话设置](../data-views/session-settings.md)
  + 组件设置 {#component-settings}
    + [组件设置概述](../data-views/component-settings/overview.md)
    + [归因](../data-views/component-settings/attribution.md)
    + [行为](../data-views/component-settings/behavior.md)
    + [格式](../data-views/component-settings/format.md)
    + [包括/排除值](../data-views/component-settings/include-exclude-values.md)
    + [重复量度删除](../data-views/component-settings/metric-deduplication.md)
    + [无值选项](../data-views/component-settings/no-value-options.md)
    + [持久性](../data-views/component-settings/persistence.md)
    + {hide-from-toc}[范围](/help/data-views/component-settings/scope.md)
    + [子字符串](../data-views/component-settings/substring.md)
    + [摘要数据组](../data-views/component-settings/summary-data-group.md)
    + [值分段](../data-views/component-settings/value-bucketing.md)
  + [标准组件参考](../data-views/component-reference.md)
  + [BI 扩展](../data-views/bi-extension.md)
  + [派生字段](../data-views/derived-fields/derived-fields.md)
  + [摘要数据](../data-views/summary-data.md)
  + [标签和政策](../data-views/data-governance.md)
  + 共享量度和维度{#shared-metrics-dimensions}
    + [概述](/help/data-views/shared-metrics-dimensions/smd-overview.md)
    + [编辑器](/help/data-views/shared-metrics-dimensions/shared-component-editor.md)
+ 工具 {#tools}
  + 资产转移 {#asset-transfer}
    + [转移资产](../tools/asset-transfer/transfer-assets.md)
  + 产品使用情况 {#product-usage}
    + [概述](../tools/product-usage/usage-overview.md)
    + [数据设置](../tools/product-usage/data-settings.md)
    + [“选择禁用”设置](../tools/product-usage/opt-out-settings.md)

+ Workspace 项目 {#cja-workspace}
  + [Analysis Workspace 概述](../analysis-workspace/home.md)
  + [执行基本分析](../analysis-workspace/perform-basic-analysis.md)
  + [执行高级分析](../analysis-workspace/perform-adv-analysis.md)
  + [Workspace中的同事](../analysis-workspace/coworker.md)
  + 项目 {#build-workspace-project}
    + [概述](../analysis-workspace/build-workspace-project/freeform-overview.md)
    + [快速启动项目](/help/analysis-workspace/build-workspace-project/starter-projects.md)
    + [创建项目](/help/analysis-workspace/build-workspace-project/create-projects.md)
    + [打开项目](/help/analysis-workspace/build-workspace-project/open-projects.md)
    + [对项目的注释](/help/analysis-workspace/build-workspace-project/comment-projects.md)
    + [保存项目](../analysis-workspace/build-workspace-project/save-projects.md)
    + [目录](../analysis-workspace/build-workspace-project/project-table-of-contents.md)
    + Workspace 中的文件夹 {#workspace-folders}
      + [概述](../analysis-workspace/build-workspace-project/workspace-folders/about-folders.md)
      + [创建文件夹](../analysis-workspace/build-workspace-project/workspace-folders/create-folders.md)
      + [管理文件夹](../analysis-workspace/build-workspace-project/workspace-folders/manage-folders.md)
      + [添加或移动项目](../analysis-workspace/build-workspace-project/workspace-folders/add-projects.md)
    + [热键](../analysis-workspace/build-workspace-project/fa-shortcut-keys.md)
    + [调色板](../analysis-workspace/build-workspace-project/color-palettes.md)
    + [视图密度](../analysis-workspace/build-workspace-project/view-density.md)
    + {hide-from-toc}[使用缓存的结果](../analysis-workspace/build-workspace-project/cached-results.md)
    + [调试程序](../analysis-workspace/build-workspace-project/debugger.md)
  + 模板 {#templates}
    + [使用模板](../analysis-workspace/templates/use-templates.md)
    + [创建和管理模板](../analysis-workspace/templates/create-templates.md)
  + 可视化图表 {#visualizations}
    + [概述](../analysis-workspace/visualizations/freeform-analysis-visualizations.md)
    + [管理数据源](../analysis-workspace/visualizations/t-sync-visualization.md)
    + [智能题注](../analysis-workspace/visualizations/intelligent-captions.md)
    + 自由格式表 {#freeform-table}
      + [概述](../analysis-workspace/visualizations/freeform-table/freeform-table.md)
      + [创建超链接](/help/analysis-workspace/visualizations/freeform-table/freeform-table-hyperlinks.md)
      + [查看趋势数据](/help/analysis-workspace/visualizations/freeform-table/freeform-table-trended-data.md)
      + [包含多个维度](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md)
      + [过滤和排序](../analysis-workspace/visualizations/freeform-table/filter-and-sort.md)
      + [总计](../analysis-workspace/visualizations/freeform-table/workspace-totals.md)
      + 列和行设置 {#column-row-settings}
        + [列设置](../analysis-workspace/visualizations/freeform-table/column-row-settings/column-settings.md)
        + [行设置](../analysis-workspace/visualizations/freeform-table/column-row-settings/table-settings.md)
        + [动态项和静态项](../analysis-workspace/visualizations/freeform-table/column-row-settings/manual-vs-dynamic-rows.md)
    + 同类群组表 {#cohort-table}
      + [概述](../analysis-workspace/visualizations/cohort-table/cohort-analysis.md)
      + [配置](../analysis-workspace/visualizations/cohort-table/t-cohort.md)
      + [用例](../analysis-workspace/visualizations/cohort-table/cohort-use-cases.md)
    + 流失 {#fallout}
      + [概述](../analysis-workspace/visualizations/fallout/fallout-flow.md)
      + [配置](../analysis-workspace/visualizations/fallout/configuring-fallout.md)
      + [维度间流失](../analysis-workspace/visualizations/fallout/configuring-interdimensional-fallout.md)
      + [应用区段](../analysis-workspace/visualizations/fallout/compare-segments-fallout.md)
    + 流量 {#flow}
      + [概述](../analysis-workspace/visualizations/c-flow/flow.md)
      + [配置](../analysis-workspace/visualizations/c-flow/create-flow.md)
      + [维度间流量](../analysis-workspace/visualizations/c-flow/multi-dimensional-flow.md)
    + 历程画布 {#journey-canvas}
      + [概述](../analysis-workspace/visualizations/journey-canvas/journey-canvas.md)
      + [配置](../analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md)
      + [疑难解答](../analysis-workspace/visualizations/journey-canvas/journey-canvas-troubleshooting.md)
    + 矩阵 {#matrix}
      + {hide-from-toc}[概述](../analysis-workspace/visualizations/matrix/matrix.md)
      + {hide-from-toc}[配置](../analysis-workspace/visualizations/matrix/configure-matrix.md)
    + [对话回顾](../analysis-workspace/visualizations/conversation-insights/conversation-review.md)
    + [对话摘要](../analysis-workspace/visualizations/conversation-insights/conversation-summaries.md)
    + [热门话题](../analysis-workspace/visualizations/conversation-insights/trending-topics.md)
    + [面积（堆叠）](../analysis-workspace/visualizations/area.md)
    + [条形图（堆叠）](../analysis-workspace/visualizations/bar.md)
    + [项目符号](../analysis-workspace/visualizations/bullet-graph.md)
    + [组合](../analysis-workspace/visualizations/combo-charts.md)
    + [圆环图](../analysis-workspace/visualizations/donut.md)
    + [直方图](../analysis-workspace/visualizations/histogram.md)
    + [水平条形图（堆叠）](../analysis-workspace/visualizations/horizontal-bar.md)
    + [关键量度摘要](../analysis-workspace/visualizations/key-metric.md)
    + [线形图](../analysis-workspace/visualizations/line.md)
    + [地图](/help/analysis-workspace/visualizations/map.md)
    + [散点图](../analysis-workspace/visualizations/scatterplot.md)
    + [节头](/help/analysis-workspace/visualizations/section-header.md)
    + [摘要数字和变化](../analysis-workspace/visualizations/summary-number-change.md)
    + [文本](../analysis-workspace/visualizations/text.md)
    + [树状图](../analysis-workspace/visualizations/treemap.md)
    + [维恩图](../analysis-workspace/visualizations/venn.md)
  + 面板 {#panels}
    + [概述](../analysis-workspace/c-panels/panels.md)
    + [空白面板](../analysis-workspace/c-panels/blank-panel.md)
    + [归因](../analysis-workspace/c-panels/attribution.md)
    + [试验](../analysis-workspace/c-panels/experimentation.md)
    + [自由格式表](../analysis-workspace/c-panels/freeform-panel.md)
    + [媒体受众平均逗留分钟数](/help/analysis-workspace/c-panels/average-minute-audience-panel.md)
    + [媒体并行查看者](../analysis-workspace/c-panels/media-concurrent-viewers.md)
    + [媒体播放耗时](../analysis-workspace/c-panels/media-playback-time-spent.md)
    + [下一项或上一项](../analysis-workspace/c-panels/next-previous.md)
    + [快速洞察](../analysis-workspace/c-panels/quickinsight.md)
  + 策划和共享 {#curate-share}
    + [概述](../analysis-workspace/curate-share/send-schedule-files.md)
    + [策划项目](../analysis-workspace/curate-share/curate.md)
    + [共享项目](../analysis-workspace/curate-share/share-projects.md)
    + [创建可共享链接](../analysis-workspace/curate-share/shareable-links.md)
    + [只读项目](../analysis-workspace/curate-share/view-only-projects.md)
    + [生成幻灯片演示](/help/analysis-workspace/curate-share/generate-slides.md)
  + 导出 {#export}
    + [概述](../analysis-workspace/export/export-project-overview.md)
    + [下载](../analysis-workspace/export/download-send.md)
    + [发送和计划](../analysis-workspace/export/t-schedule-report.md)
    + [导出到云](../analysis-workspace/export/export-cloud.md)
  + 归因 {#attribution}
    + [归因概述](../analysis-workspace/attribution/overview.md)
    + [模型、容器和回顾窗口](../analysis-workspace/attribution/models.md)
    + [算法归因](../analysis-workspace/attribution/algorithmic.md)
    + [最佳实践](../analysis-workspace/attribution/best-practices.md)
    + [常见问题解答](../analysis-workspace/attribution/faq.md)
  + 异常检测 {#anomaly-detection}
    + [概述](../analysis-workspace/c-anomaly-detection/anomaly-detection.md)
    + [查看异常](../analysis-workspace/c-anomaly-detection/view-anomalies.md)
    + [统计技术](../analysis-workspace/c-anomaly-detection/statistics-anomaly-detection.md)
  + 预测 {#forecasting}
    + [概述](../analysis-workspace/c-forecast/forecasting.md)
    + [查看预测](../analysis-workspace/c-forecast/view-forecasts.md)
    + [统计技术](../analysis-workspace/c-forecast/statistics-forecasting.md)
  + [用户偏好设置](../analysis-workspace/user-preferences.md)
  + Workspace 常见问题及更多信息 {#workspace-faq}
    + [常见问题解答](../analysis-workspace/workspace-faq/faq.md)
    + [优化性能](../analysis-workspace/workspace-faq/optimizing-performance.md)
    + [错误和故障排除](../analysis-workspace/workspace-faq/error-messages.md)
    + [限制](../analysis-workspace/workspace-faq/aw-limitations.md)
    + [要求](../analysis-workspace/workspace-faq/frequently-asked-questions-analysis-workspace.md)
    + [辅助功能](../analysis-workspace/workspace-faq/aw-accessibility.md)

+ Content Analytics {#content-analytics}
  + [概述](/help/content-analytics/content-analytics.md)
  + 报告 {#report}
    + [概述](/help/content-analytics/report/report.md)
    + [组件](/help/content-analytics/report/components.md)
  + 配置 {#configuration}
    + [概述](/help/content-analytics/config/configuration.md)
    + [引导配置](/help/content-analytics/config/guided.md)
    + [手动配置](/help/content-analytics/config/manual.md)
    + [独立配置](/help/content-analytics/config/standalone.md)
    + [付费媒体配置](/help/content-analytics/config/paid-media.md)
    + [JavaScript library](/help/content-analytics/config/tags-agnostic.md)
    + [数据收集](/help/content-analytics/config/datacollection.md)

+ 引导式分析 {#guided-analysis}
  + [概述](../guided-analysis/overview.md)
  + [积极增长](../guided-analysis/types/active-growth.md)
  + [转化趋势](../guided-analysis/types/conversion-trends.md)
  + [参与](../guided-analysis/types/engagement.md)
  + [首次使用影响](../guided-analysis/types/first-use-impact.md)
  + [频率](../guided-analysis/types/frequency.md)
  + [漏斗](../guided-analysis/types/funnel.md)
  + [净增长](../guided-analysis/types/net-growth.md)
  + [发布影响](../guided-analysis/types/release-impact.md)
  + [维系](../guided-analysis/types/retention.md)
  + [时间表](../guided-analysis/types/timeline.md)
  + [趋势](../guided-analysis/types/trends.md)
  + [行业用例](../guided-analysis/industry-use-cases.md)
  + [常见问题解答](../guided-analysis/faq.md)

+ 对话洞察 {#conversation-insights}
  + [概述](/help/conversation-insights/overview.md)
  + [配置](/help/conversation-insights/configure.md)
  + [管理](/help/conversation-insights/manage.md)
  + [实施](/help/conversation-insights/implement.md)
  + [分析](/help/conversation-insights/analyze.md)

+ Analytics 功能板 {#cja-dashboards}
  + [概述](../mobile-app/home.md)
  + [策划人任务](../mobile-app/curator.md)
  + [创建移动记分卡](../mobile-app/create-scorecard.md)
  + [管理移动记分卡](../mobile-app/manage-scorecard.md)
  + [设置执行用户以使用功能板](../mobile-app/set-up-execs.md)
  + [执行用户快速入门指南](../mobile-app/executive.md)

+ 组件 {#cja-components}
  + [概述](../components/overview.md)
  + [使用组件](../components/use-components-in-workspace.md)
  + [添加组件描述](../components/add-component-descriptions.md)
  + 注释 {#annotations}
    + [概述](../components/annotations/overview.md)
    + [创建注释](../components/annotations/create-annotations.md)
    + [管理注释](../components/annotations/manage-annotations.md)
    + [查看注释](../components/annotations/view-annotations.md)
    + [移动记分卡注释](../components/annotations/mobile-annotations.md)
  + 受众发布 {#audiences}
    + [受众发布概述](../components/audiences/audiences-overview.md)
    + [创建并发布受众](../components/audiences/publish.md)
    + [管理已发布的受众](../components/audiences/manage.md)
  + 维度 {#dimensions}
    + [概述](../components/dimensions/overview.md)
    + [预览维度](../components/dimensions/view-dimensions.md)
    + [划分维度](../components/dimensions/t-breakdown-fa.md)
    + [时间划分维度](../components/dimensions/time-parting-dimensions.md)
    + [高基数维度](../components/dimensions/high-cardinality.md)
  + [量度](../components/apply-create-metrics.md)
  + 区段 {#segments}
    + [概述](/help/components/segments/seg-overview.md)
    + [创建区段](/help/components/segments/seg-create.md)
    + [生成区段](/help/components/segments/seg-builder.md)
    + [快速区段](/help/components/segments/seg-quick.md)
    + [顺序区段](/help/components/segments/seg-sequential-build.md)
    + [共享区段](/help/components/segments/seg-share.md)
    + [标记区段](/help/components/segments/seg-tag.md)
    + [过滤区段列表](/help/components/segments/seg-filter.md)
    + [将区段标记为收藏项](/help/components/segments/seg-favorite.md)
    + [批准区段](/help/components/segments/seg-approve.md)
    + [复制区段](/help/components/segments/seg-copy.md)
    + [管理区段](/help/components/segments/seg-manage.md)
    + [运算符](/help/components/segments/seg-operators.md)
    + [使用区段](/help/components/segments/seg-use.md)
    + [子事件分析](/help/components/segments/sub-event.md)
  + 计算量度 {#cja-calcmetrics}
    + [概述](../components/calc-metrics/calc-metr-overview.md)
    + 工作流 {#cm-workflow}
      + [创建计算量度](../components/calc-metrics/cm-workflow/cm-workflow.md)
      + [查找量度](../components/calc-metrics/cm-workflow/cm-finding.md)
      + [生成计算量度](../components/calc-metrics/cm-workflow/cm-build-metrics.md)
      + [简单示例](../components/calc-metrics/cm-workflow/cm-pvv.md)
      + [一个更复杂的示例](../components/calc-metrics/cm-workflow/cm-orders-participation.md)
      + [量度类型和归因](../components/calc-metrics/cm-workflow/m-metric-type-alloc.md)
      + [参与率量度](../components/calc-metrics/cm-workflow/participation-metric.md)
      + [分段量度](../components/calc-metrics/cm-workflow/metrics-with-segments.md)
      + [堆叠和替换区段](../components/calc-metrics/cm-workflow/cm-stack-seg.md)
      + [筛选计算量度](../components/calc-metrics/cm-workflow/cm-filter.md)
      + [将计算量度标记为收藏项](../components/calc-metrics/cm-workflow/cm-favorite.md)
      + [复制计算量度](../components/calc-metrics/cm-workflow/cm-copy.md)
      + [使用函数](../components/calc-metrics/cm-workflow/cm-using-functions.md)
      + [标记计算量度](../components/calc-metrics/cm-workflow/cm-tagging.md)
      + [批准计算量度](../components/calc-metrics/cm-workflow/cm-approving.md)
      + [共享计算量度](../components/calc-metrics/cm-workflow/cm-sharing.md)
      + [管理计算量度](../components/calc-metrics/cm-workflow/cm-manager.md)
      + [示例](../components/calc-metrics/cm-workflow/cm-weighted-metric.md)
    + [计算量度模板](../components/calc-metrics/default-calcmetrics.md)
    + [基本功能](../components/calc-metrics/cm-functions.md)
    + [高级功能](../components/calc-metrics/cm-adv-functions.md)
  + 日期范围 {#cja-date-ranges}
    + [概述](../components/date-ranges/overview.md)
    + [创建日期范围](../components/date-ranges/create.md)
    + [管理日期范围](../components/date-ranges/manage.md)
    + [日期比较](../components/date-ranges/time-comparison.md)
    + [示例](../components/date-ranges/custom-date-ranges.md)
  + 警报 {#alerts}
    + [概述](/help/components/c-intelligent-alerts/intelligent-alerts.md)
    + [创建警报](/help/components/c-intelligent-alerts/alert-builder.md)
    + [管理警报](/help/components/c-intelligent-alerts/alert-manager.md)
    + [功能比较](/help/components/c-intelligent-alerts/alerts-feature-comparison.md)
    + [用例](/help/components/c-intelligent-alerts/alerts-use-cases.md)
  + 导出 {#exports}
    + [配置云导出帐户](/help/components/exports/cloud-export-accounts.md)
    + [配置云导出位置](/help/components/exports/cloud-export-locations.md)
    + [管理云导出位置](/help/components/exports/manage-export-locations.md)
    + [管理导出](/help/components/exports/manage-exports.md)
    + [管理导出日志](/help/components/exports/manage-export-logs.md)
    + [导出故障诊断](/help/components/exports/troubleshoot-exports.md)
    + 数据馈送 {#cja-data-feeds}
      + {hide-from-toc}[概述](/help/components/exports/cja-data-feeds/data-feed-overview.md)
      + {hide-from-toc}[比较Adobe Analytics数据馈送](/help/components/exports/cja-data-feeds/df-comparison.md)
      + {hide-from-toc}[比较Workspace和数据馈送](/help/components/exports/cja-data-feeds/df-comparison-workspace.md)
      + {hide-from-toc}[组件可用性](/help/components/exports/cja-data-feeds/df-components.md)
      + {hide-from-toc}[准备映射列](/help/components/exports/cja-data-feeds/df-column-mapping-prep.md)
      + {hide-from-toc}[映射列](/help/components/exports/cja-data-feeds/aa-cja-column-reference.md)
      + {hide-from-toc}[创建数据馈送](/help/components/exports/cja-data-feeds/create-feed.md)
      + {hide-from-toc}[管理数据馈送](/help/components/exports/cja-data-feeds/df-manage-feeds.md)
      + {hide-from-toc}[数据馈送中的分段](/help/components/exports/cja-data-feeds/df-segmentation.md)
      + {hide-from-toc}[应用数据转换](/help/components/exports/cja-data-feeds/df-data-transformations.md)
      + {hide-from-toc}[子事件组件](/help/components/exports/cja-data-feeds/df-sub-event.md)
      + {hide-from-toc}[使用Parquet文件](/help/components/exports/cja-data-feeds/df-parquet.md)
  + 数据词典 {#data-dictionary}
    + [概述](../components/data-dictionary/data-dictionary-overview.md)
    + [查看数据字典中的组件信息](../components/data-dictionary/view-data-dictionary.md)
    + [编辑数据字典中的组件条目](../components/data-dictionary/edit-entries-data-dictionary.md)
    + [监测数据字典健康状况](../components/data-dictionary/monitor-data-dictionary-health.md)
  + 实时报告 {#real-time-reporting}
    + [概述](/help/components/real-time/real-time.md)
    + [使用实时报告](/help/components/real-time/use-real-time.md)
  + [计划的项目](../components/scheduled-projects-manager.md)
+ Report Builder {#cja-reportbuilder}
  + [概述](../report-builder/rb-overview.md)
  + [Report Builder 设置](../report-builder/report-builder-setup.md)
  + [创建一个数据块](../report-builder/create-a-data-block.md)
  + [Report Builder 中心](../report-builder/report-builder-hub.md)
  + [选择数据视图](../report-builder/select-data-view.md)
  + [选择一个日期范围](../report-builder/select-date-range.md)
  + [使用区段工作](../report-builder/work-with-filters.md)
  + [过滤器维度](../report-builder/filter-dimensions.md)
  + [管理数据块](../report-builder/manage-reportbuilder.md)
  + [安排通过电子邮件发送工作簿](../report-builder/schedule-reportbuilder.md)
  + [安排将工作簿导出至云](../report-builder/report-builder-export.md)
  + [管理工作簿的计划任务](/help/report-builder/manage-schedules-reportbuilder.md)
  + [限制标签](../report-builder/restricted-labels.md)
  + [Report Builder 设置](../report-builder/report-builder-settings.md)

+ 报告活动管理器 {#reporting-activity-manager}
  + [概述](../reporting-activity-manager/reporting-activity-overview.md)
  + [查看报告活动](../reporting-activity-manager/reporting-activity.md)
  + [取消报告请求](../reporting-activity-manager/reporting-activity-cancel-requests.md)

+ 拼接 {#stitching}
  + [概述](/help/stitching/overview.md)
  + [基于字段的拼接](/help/stitching/fbs.md)
  + [基于图形的拼接](/help/stitching/gbs.md)
  + [请求拼接](/help/stitching/use-stitching.md)
  + [启用拼接](/help/stitching/use-stitching-ui.md)
  + [验证拼接](/help/stitching/validate.md)
  + [常见问题解答](/help/stitching/faq.md)
  + B2B {#b2b}
    + [人员到帐户的拼合](/help/stitching/b2b/b2b-person-to-account-stitching.md)

+ 总人口报表 {#tpr}
  + {hide-from-toc}[概述](/help/tpr/tpr.md)
  + {hide-from-toc}[共享查找](/help/tpr/shared-lookups.md)

+ Adobe 集成 {#integrations}
  + [概述](/help/integrations/overview.md)
  + [集成 Adobe Analytics](/help/integrations/aa.md)
  + [集成 Target](/help/integrations/at.md)
  + [集成 Journey Optimizer 数据](/help/integrations/ajo.md)
  + [集成决策管理数据](/help/integrations/ajo-od.md)
  + [集成 Customer AI](/help/integrations/customer-ai.md)
  + 集成品牌可见度 {#bv}
    + [概述](/help/integrations/bv/bv.md)
    + [配置](/help/integrations/bv/configure.md)
    + [参考](/help/integrations/bv/reference.md)
  + [集成 Adobe Advertising](/help/integrations/advertising.md)

+ 数据管理 {#cja-privacy}
  + [数据管理](../privacy/privacy-overview.md)
  + [审核日志](../privacy/audit-log.md)
  + [客户管理的密钥](../privacy/cmk.md)

+ 用例 {#cja-usecases}
  + [Customer Journey Analytics 用例](../use-cases/cja-usecases.md)
  + Adobe Analytics 数据 {#aa-data}
    + [使用“营销渠道”维度](../use-cases/aa-data/marketing-channels.md)
    + [将报告包与不同的架构相结合](../use-cases/aa-data/combine-report-suites.md)
  + B2B {#b2b}
    + [基于人员的 B2B 项目示例](../use-cases/b2b/example.md)
    + B2B Edition {#b2b-edition}
      + [用例概述](/help/use-cases/b2b/b2b-edition/use-cases-overview.md)
      + [设置](/help/use-cases/b2b/b2b-edition/setup.md)
      + [优化帐户营销](/help/use-cases/b2b/b2b-edition/optimize-account-marketing.md)
      + [拓展主要客户](/help/use-cases/b2b/b2b-edition/grow-key-accounts.md)
      + [构建产品价值](/help/use-cases/b2b/b2b-edition/build-product-value.md)
  + 复杂的数据 {#complex-data}
    + [使用对象数组](../use-cases/object-arrays.md)
    + [处理无值](../use-cases/data-views/no-value.md)
  + 跨渠道数据 {#cross-channel}
    + [跨渠道分析数据](../use-cases/cross-channel/cross-channel.md)
    + [导入呼叫中心数据和网站数据](../use-cases/cross-channel/call-center.md)
    + [将付费媒体数据与Web数据连接起来](../use-cases/cross-channel/paid-media-web.md)
  + 数据导出 {#data-export}
    + [概述](../use-cases/data-export/overview.md)
    + [BI 扩展](../use-cases/data-export/bi-extension.md)
    + [导出数据集](../use-cases/data-export/export-datasets.md)
    + [导出整个表](../use-cases/data-export/export-full-table.md)
    + [查询服务和导出数据集](../use-cases/data-export/queryservice-export-datasets.md)
    + [Workspace导出](../use-cases/data-export/workspace-export.md)
    + [Report Builder](../use-cases/data-export/report-builder.md)
    + [报表API](../use-cases/data-export/reporting-api.md)
  + 数据摄取 {#data-ingestion}
    + [收录并使用 Marketo Engage 数据](../use-cases/data-ingestion/marketo.md)
    + [摄取和使用 Experience Platform 受众](../use-cases/data-ingestion/ingest-aep-segments.md)
  + 数据视图 {#data-views}
    + [数据视图用例](/help/use-cases/data-views/data-views-usecases.md)
    + [使用绑定维度和量度](/help/use-cases/data-views/binding-dimensions-metrics.md)
    + [使用摘要数据](/help/use-cases/data-views/summary-data.md)
    + BI 扩展 {#bi-extension}
      + [用例](/help/use-cases/data-views/bi-extension-usecases.md)
      + [连接并列出数据视图](/help/use-cases/data-views/bi-extension/connect-and-validate.md)
      + [每日趋势](/help/use-cases/data-views/bi-extension/daily-trend.md)
      + [每小时趋势](/help/use-cases/data-views/bi-extension/hourly-trend.md)
      + [每月趋势](/help/use-cases/data-views/bi-extension/monthly-trend.md)
      + [单一维度排名](/help/use-cases/data-views/bi-extension/single-dimension-ranked.md)
      + [多维度排名](/help/use-cases/data-views/bi-extension/multiple-dimension-ranked.md)
      + [统计不同维度值数量](/help/use-cases/data-views/bi-extension/count-distinct-dimension-values.md)
      + [使用日期范围名称进行筛选](/help/use-cases/data-views/bi-extension/use-date-range-names-to-filter.md)
      + [使用区段名称进行区段划分](/help/use-cases/data-views/bi-extension/use-segment-names-to-segment.md)
      + [使用维度值进行区段划分](/help/use-cases/data-views/bi-extension/use-dimension-values-to-segment.md)
      + [排序](/help/use-cases/data-views/bi-extension/sort.md)
      + [限制](/help/use-cases/data-views/bi-extension/limits.md)
      + [转换](/help/use-cases/data-views/bi-extension/transformations.md)
      + [可视化图表](/help/use-cases/data-views/bi-extension/visualizations.md)
      + [注意事项](/help/use-cases/data-views/bi-extension/caveats.md)

    + 派生字段 {#derived-fields}
      + [派生字段指南](/help/use-cases/data-views/derived-fields/guidelines.md)
      + [关于 LLM 和 AI 生成流量的报告](/help/use-cases/data-views/derived-fields/ai-traffic.md)
      + [报告目标](/help/use-cases/data-views/derived-fields/goals-using-derived-fields.md)
  + 产品分析 {#product-analysis}
    + [产品分析](/help/use-cases/product-analysis.md)
  + 拼接 {#stitching}
    + [共享设备](/help/use-cases/stitching/shared-devices.md)
  + 第三方数据 {#third-party}
    + [概述](/help/use-cases/third-party/overview.md)
    + Google Analytics {#ga}
      + [从 Google Analytics 迁移数据](/help/use-cases/third-party/ga/overview.md)
      + [引入 Google Analytics 历史数据](/help/use-cases/third-party/ga/backfill.md)
      + [配置流式处理 Google Analytics 数据](/help/use-cases/third-party/ga/streaming.md)
      + [报告 Google Analytics 数据](/help/use-cases/third-party/ga/report.md)
    + Quantum Metric {#qm}
      + [概述](/help/use-cases/third-party/quantum-metric/qm-overview.md)
      + [Tie 会话重放](/help/use-cases/third-party/quantum-metric/tie-session-replays.md)
      + [使用热图](/help/use-cases/third-party/quantum-metric/heatmap.md)
      + [添加阻力事件](/help/use-cases/third-party/quantum-metric/friction-events.md)
      + {hide-from-toc}[Source连接器](/help/use-cases/third-party/quantum-metric/source-connector.md)

+ Labs {#labs}
  + [Labs 用户指南](../labs/labs.md)

+ 故障排除 {#troubleshooting}
  + [比较源连接器数据](../troubleshooting/compare.md)
  + [量度和受众的一致性](../troubleshooting/consistency-rcdp-cja.md)
  + [缺乏权限](../troubleshooting/lack-of-permissions.md)

+ 技术说明 {#technotes}
  + [访问控制](../technotes/access-control.md)
  + [无效 ID](/help/technotes/badids.md)
  + [浏览器和语言](/help/technotes/browser-language.md)
  + [数据中心](../technotes/data-centers.md)
  + [删除后果](../technotes/deletion.md)
  + [域名](../technotes/domains.md)
  + [术语表](../technotes/glossary.md)
  + [护栏](../technotes/guardrails.md)
  + [IP 地址](../technotes/ip-addresses.md)
  + [优化性能](../technotes/optimizing-performance.md)
  + [管理使用情况](../technotes/estimate-usage.md)

+ [Customer Journey Analytics API](https://developer.adobe.com/cja-apis/docs/)
+ [Customer Journey Analytics MCP服务器](https://developer.adobe.com/analytics-mcp/docs/cja/)

