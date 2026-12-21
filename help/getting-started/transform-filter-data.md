---
title: 转换和过滤Customer Journey Analytics的数据
description: 比较在Experience Platform和Customer Journey Analytics中转换和过滤数据的选项，了解哪些更改适用于历史数据。
feature: Basics
role: Admin
source-git-commit: acf1605d9a65fb7b9dde7cd890e3ebfb3acd6274
workflow-type: tm+mt
source-wordcount: '1185'
ht-degree: 8%
---
# 转换和过滤数据

在将数据收集到Adobe Experience Platform与Customer Journey Analytics中的报表查看之间，您可以多次转换和过滤数据。

**转换**&#x200B;选项更改或添加值。 **筛选**&#x200B;选项路由、删除或隐藏行。

进行更改的位置决定了以下内容：

* **受影响的数据**：更改是应用于已收集的数据（历史数据），还是只应用于新数据（前进数据）
* **受影响的应用程序**：更改是对其他Experience Platform应用程序可用，还是仅对Customer Journey Analytics可用

## 了解转换和过滤选项 {#compare}

下图显示了在Experience Platform和Customer Journey Analytics中转换和过滤数据的选项，以及每个选项的应用位置。 每个数字都对应于图中表中的一行。

![用于转换或过滤数据的12个编号选项的示意图，每个选项均适用于Experience Platform和Customer Journey Analytics。](assets/data-transform-filter-options.png){zoomable="yes"}

下表按数据流顺序列出了从收集到报告的每个选项。

| # | 选项 | 这有什么作用 | 执行 | 类型 | 应用于 |
| --- | --- | --- | --- | --- | --- |
| 1 | [数据流机器人检测](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/datastreams/bot-detection) | 为您通过Edge Network收集的每个事件添加一个机器人分数。 | Edge Network | 转换 | 仅转发数据 |
| 2 | [动态数据流配置](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/datastreams/configure-dynamic-datastream) | 根据规则删除事件，或将其路由到其他数据集或服务。 | Edge Network | 过滤器 | 仅转发数据 |
| 3 | [数据准备](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/data-prep/home) | 在将字段值写入数据集之前，对其进行映射和转换。 | Edge Network或源连接器 | 转换 | 仅转发数据 |
| 4 | [数据Distiller](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/query/data-distiller/overview) | 使用SQL将转换后的数据写入新数据集。 需要使用Data Distiller加载项。 | 数据湖 | 转换 | 写入新数据集的历史数据和前进数据 |
| 5 | 连接中的[筛选器](/help/connections/create-connection.md#enable-row-filtering) (Beta) | 在摄取之前排除与您的条件不匹配的事件行。 | 连接 | 过滤器 | 仅转发数据，除非Adobe运行回填 |
| 6 | [同意筛选](/help/connections/consent-reporting-filtering/consent-overview.md#consent-filtering) | 排除摄取数据前与适用的同意政策不匹配的人员。 需要Adobe Healthcare Shield或Privacy &amp; Security Shield。 | 连接 | 过滤器 | 仅转发数据 |
| 7 | [查找数据](/help/getting-started/cja-upgrade/cja-upgrade-dataset-lookup.md) | 通过将键字段与查找数据集匹配来将字段添加到事件。 | 连接 | 转换 | 历史数据和未来数据 |
| 8 | [派生字段](/help/data-views/derived-fields/derived-fields.md) | 使用规则重写、组合或分类字段值。 | 数据视图 | 转换 | 历史数据和未来数据 |
| 9 | [组件设置](/help/data-views/component-settings/overview.md) | 设置值格式或存储段，并设置持久性和归因。 | 数据视图 | 转换 | 历史数据和未来数据 |
| 10 | [包含/排除值](/help/data-views/component-settings/include-exclude-values.md) | 将维度或量度限制为符合您的条件的值。 | 数据视图 | 过滤器 | 历史数据和未来数据 |
| 11 | [数据视图区段](/help/data-views/create-dataview.md#segment-settings) | 在使用数据视图的每个报表中包括或排除数据。 | 数据视图 | 过滤器 | 历史数据和未来数据 |
| 12 | [区段](/help/components/segments/seg-overview.md) | 筛选面板、可视化图表或API请求。 | Workspace和API | 过滤器 | 历史数据和未来数据 |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm "Applies to" for Data Distiller, Lookup data, and Component settings. -->

## 决定何时使用每个转换和过滤选项 {#choose}

在决定使用哪些选项进行数据转换和过滤时，请考虑以下优势和限制。

>[!TIP]
>
>数据视图级别的选项在转换和筛选数据方面最为灵活，因为您在数据视图中选择或更改的任何设置都具有追溯性，且不具有破坏性。 换言之，对数据视图的更改不会永久更改您的底层数据。
>
>但是，每种选项都有其各自的优点和局限性。

| 执行 | 使用时机 | 优点 | 限制 |
| --- | --- | --- | --- |
| 数据视图<ul><li>派生字段</li><li>组件设置</li><li>包含/排除值</li><li>数据视图区段</li></ul> | 您希望将更改应用于使用该数据视图（包括历史数据）的每个报表。 | <ul><li>适用于历史数据和未来数据，无需更改现有数据集。</li><li>您可以随时更改或删除选项，而无需重新处理数据。</li></ul> | <ul><li>只有使用数据视图的报表才能看到更改。</li><li>复杂的派生字段可能会降低报表的运行速度。 如果是，则将逻辑移至数据准备或查找数据集。 有关指导，请参阅[派生字段准则](/help/use-cases/data-views/derived-fields/guidelines.md)。</li></ul> |
| 连接（过滤）<ul><li>在连接中筛选</li><li>同意筛选</li></ul> | 您希望将数据保留在Customer Journey Analytics之外。 | <ul><li>减少摄取到Customer Journey Analytics中的数据量。</li><li>帮助您满足同意要求。</li></ul> | <ul><li>仅适用于前进数据（新的行过滤器仅在Adobe运行回填时适用于历史数据）。</li><li>无法通过删除筛选器来恢复已排除的数据。</li></ul> |
| 连接（查找数据）<ul><li>查找数据</li></ul> | 要将单独数据集中的属性（如产品或促销活动详细信息）添加到事件。 | <ul><li>适用于历史数据和后续数据，而无需更改事件数据集。</li><li>可以替换会降低报表速度的复杂派生字段。</li></ul> | <ul><li>需要一个与事件数据集中的字段匹配的键字段。</li><li>查找值不基于时间。 对查找记录的更改将应用于所有历史数据。</li></ul> |
| Edge Network或源连接器<ul><li>数据流机器人检测</li><li>动态数据流配置</li><li>数据准备</li></ul> | 您希望其他Experience Platform应用程序看到更改。 | 在将数据写入数据集之前会更改数据，因此使用该数据集的每个应用程序都会看到所做的更改。 | <ul><li>仅适用于正向数据。</li><li>数据流机器人检测和动态数据流配置仅适用于通过Edge Network收集的数据。</li></ul> |
| 数据湖<ul><li>数据蒸馏器</li></ul> | 您想要在历史数据到达Customer Journey Analytics之前对其进行转换。 | 适用于历史数据和未来数据，无需更改现有数据集。 | <ul><li>将结果写入新数据集，您必须将该数据集添加到连接。</li><li>如果连接中还包含原始数据集，请将其删除，这样事件就不会计为两次。</li><li>需要使用Data Distiller加载项。</li></ul> |
| Workspace和API<ul><li>区段</li></ul> | 您希望将更改仅应用于特定的面板、可视化图表或API请求。 | <ul><li>适用于历史数据和后续数据，而无需更改现有数据集或数据视图。</li><li>仅影响应用它的报表。</li></ul> | <ul><li>您必须根据需要将区段应用于每个面板、可视化图表或请求。</li><li>使用数据视图的其他报表看不到更改。</li></ul> |

{style="table-layout:auto"}

<!-- SME CHECK: Confirm that keeping both the original dataset and the Data Distiller output dataset in a connection counts events twice. Confirm that lookup values aren't time-based, so a change to a lookup record applies to all historical data. -->

## 示例：排除机器人流量 {#bot-example}

以下选项显示了同一目标在流量中不同点的工作方式：

| 选项 | How | 结果 |
| --- | --- | --- |
| 动态数据流配置 | 创建规则以删除[数据流机器人检测](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/datastreams/bot-detection)中得分较高的事件。 | 机器人事件永远不会访问您的数据集。 没有任何Experience Platform应用程序可以使用它们。 |
| 数据视图区段 | 创建一个区段，以排除机器人得分较高的事件，然后[将其添加到您的数据视图](/help/data-views/create-dataview.md#segment-settings)。 | 机器人事件会保留在您的数据集中，但会从使用该数据视图（包括历史数据）的每个报表中排除。 |
| 派生字段 | 使用[简单机器人检测](/help/data-views/derived-fields/derived-fields.md#botdetection)函数模板标记机器人流量。 | 机器人事件会保留在您的报表中，您可以按标记进行分段或划分。 |

{style="table-layout:auto"}

有关Customer Journey Analytics数据处理与Adobe Analytics不同的方式，请参阅[比较数据处理](/help/getting-started/aa-vs-cja/data-processing-comparisons.md)。
