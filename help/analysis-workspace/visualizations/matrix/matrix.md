---
title: Analysis Workspace中的矩阵可视化概述
description: 了解Customer Journey Analytics Analysis Workspace中的矩阵可视化图表，包括它显示的内容、何时使用以及与其他可视化图表进行比较的方式。
feature: Visualizations
role: User
hide: true
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
subfeature_v2:
  - id: ddf59f64-0e46-4986-a525-056acc143c70
    internal-label: Workspace visualizations
  - id: bee1d787-7e5f-52f2-a27b-db3204cbc423
    internal-label: Visualizations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: f0d52263c41937e480bca0da7f5884c49c3fec11
workflow-type: tm+mt
source-wordcount: '1816'
ht-degree: 1%
---

# 矩阵概述 {#matrix-overview}

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_button"
>title="矩阵"
>abstract="显示来自两个维度的维度项如何根据您选择的量度进行重叠或关联。"

<!-- markdownlint-enable MD034 -->

Analysis Workspace中的矩阵可视化图表允许您查看来自两个维度的维度项目如何重叠或相互关联。

一个维度的Dimension项目显示为行（沿Y轴），而另一个维度的维度项目显示为列（沿X轴）。 每个交叉单元格都会根据您选择的量度显示重叠数据或关联数据。

例如，以下矩阵可视化图表按国家/地区代码显示设备名称的事件重叠计数。

* Dimension 1（行维度）：设备名称

* Dimension 2（列维度）：国家/地区代码

* 量度：事件

![矩阵概述](assets/matrix-overview.png)

## 主要功能

* **比较两个不同的维度**：了解一个维度中的维度项如何与另一个维度中的维度项相关。

* **将维度与其自身进行比较**：了解同一维度中的维度项如何相互关联。

* **选择要比较的维度项**：默认情况下，具有最高量度值的维度项包含在矩阵中。 或者，您可以搜索要比较的特定维度项目。 有关详细信息，请参阅[生成矩阵可视化图表](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)。

* **重叠**：对于同时包含行维度项和列维度项的人员、会话或事件，查看所选量度的值。 有关详细信息，请参阅[了解重叠计数和关联强度](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)。

* **关联**：查看维度项的趋势程度，范围从–1（始终朝着相反方向移动）到+1（始终一起移动）。 有关详细信息，请参阅[了解重叠计数和关联强度](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)。

* **热图颜色**：单元格颜色显示重叠是高还是低，或者相关是正相关还是负相关以及强相关程度。 重叠和关联具有单独的调色板。 有关详细信息，请参阅[了解重叠计数和关联强度](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#understand-overlap-count-and-correlation-strength)。

## 潜在洞察

### 重叠

在构建矩阵可视化图表时选择&#x200B;[!UICONTROL **重叠计数**]，以查找维度项目在选定容器中一起出现的位置。

| 洞察 | 示例 | 矩阵配置 |
|---------|----------|---------|
| 分析一起购买或查看的产品。 | <ul><li>哪些产品在同一订单中一起购买？</li><li>同一人员可以任意组合查看、添加到购物车或购买哪些产品？</li></ul> | 例如，在[配置Matrix可视化图表](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)时，您可以使用以下组件和值来查看哪些产品是按同一顺序一起购买的：<ul><li>[!UICONTROL **矩阵类型**]： [!UICONTROL **重叠计数**]</li><li>[!UICONTROL **行维度**]：_产品名称_</li><li>[!UICONTROL **列维度**]： _产品名称_</li><li>[!UICONTROL **量度**]：_订单_</li><li>[!UICONTROL **容器**]： [!UICONTROL **事件**]</li></ul><p>每个单元格都会显示包含两个产品的订单数。</p><p>若要查看相同人员与哪些产品对进行交互，请使用&#x200B;_人员_&#x200B;作为量度，[!UICONTROL **人员**]&#x200B;作为容器。 每个单元格显示了在其任何活动（例如，查看一种产品并购买另一种产品）中同时拥有这两种产品的人数。</p> |
| 分析跨渠道行为。 | <ul><li>每种营销渠道组合有多少人？</li><li>在同一会话中，有多少人同时使用每种设备或数据源（例如手机和平板电脑）？</li></ul> | 例如，在[配置“矩阵”可视化图表](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)时，您可以使用以下组件和值来查看每个营销渠道组合有多少用户：<ul><li>[!UICONTROL **矩阵类型**]： [!UICONTROL **重叠计数**]</li><li>[!UICONTROL **行维度**]：_营销渠道_</li><li>[!UICONTROL **列维度**]： _营销渠道_</li><li>[!UICONTROL **量度**]：_人员_</li><li>[!UICONTROL **容器**]：[!UICONTROL **人员**]</li></ul><p>每个单元格会显示来自两个营销渠道的人数。</p><p>您可以使用以下组件和值查看有多少人在同一会话中使用每种设备或数据源（例如手机和平板电脑）的组合：</p> <ul><li>[!UICONTROL **矩阵类型**]： [!UICONTROL **重叠计数**]</li><li>[!UICONTROL **行维度**]：_设备_</li><li>[!UICONTROL **列维度**]： _设备_</li><li>[!UICONTROL **量度**]：_人员_</li><li>[!UICONTROL **容器**]： [!UICONTROL **会话**]</li></ul> <p>每个单元格显示了在同一会话中使用了两个设备的人员数量。</p> |
| 跨两个维度查找阵列和间隙。 | <ul><li>哪些营销活动在某些地区效果不错，但在其他地区则否？</li><li>哪些内容类型在每种设备类型上表现最佳？</li></ul> | 例如，在[配置矩阵可视化图表](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)时，您可以使用以下组件和值来查看哪些营销活动在某些区域表现良好，但在其他区域则表现不佳：<ul><li>[!UICONTROL **矩阵类型**]： [!UICONTROL **重叠计数**]</li><li>[!UICONTROL **行维度**]：_营销活动_</li><li>[!UICONTROL **列维度**]：_区域_</li><li>[!UICONTROL **量度**]：_订单_</li><li>[!UICONTROL **容器**]： [!UICONTROL **会话**]</li></ul><p>每个单元格都会显示同时包含营销活动和区域的会话中的订单。 比较营销活动行中的单元格以查看营销活动表现良好或缺佳的地区。</p> |

{style="table-layout:auto"}

### 关联

在构建矩阵可视化图表时选择&#x200B;[!UICONTROL **关联强度**]，以查找趋势线一起移动或方向相反的维度项目。 您可以右键单击可视化图表中的任何单元格以[查看趋势数据](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#view-trend-data)。

| 洞察 | 示例 | 矩阵配置 |
|---------|----------|---------|
| 按渠道比较营销支出，例如您在[Adobe Marketing Campaign Analytics](https://experienceleague.adobe.com/zh-hans/docs/marketing-campaign-analytics/using/overview)中使用的支出数据。 | <ul><li>哪些营销渠道将趋势金额一起支出？ 这有助于您了解以下问题：在假日营销活动中，电视和付费社交支出是否都会增加？</li><li>哪些渠道的支出独立于其他渠道，或流向相反？ 这可以帮助你理解一些问题，比如，当你把预算从电视转移到付费社交时，电视支出会随着付费社交支出的增加而下降吗？</li></ul> | 例如，在[配置“矩阵”可视化图表](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)时，您可以使用以下组件和值来查看哪些营销渠道的支出金额呈共同趋势：<ul><li>[!UICONTROL **矩阵类型**]：[!UICONTROL **关联强度**]</li><li>[!UICONTROL **行维度**]：_营销渠道_</li><li>[!UICONTROL **列维度**]： _营销渠道_</li><li>[!UICONTROL **量度**]：_支出_</li></ul><p>每个单元格都会显示这两个营销渠道趋势的紧密程度，从–1到+1。</p> |
| 比较页面或产品的趋势。 | <ul><li>哪些页面的页面查看次数共同呈现这种趋势？ 这可以帮助您了解以下问题：当新产品页面的页面查看次数在发布后增加时，该产品常见问题页面的页面查看次数是否也会增加？</li><li>哪些产品的销售趋势是同时出现的，哪些产品的销售趋势是相反的？ 这有助于您了解以下问题：当新款手机的销量上升时，旧款手机的销量会下降吗？</li></ul> | 例如，在[配置矩阵可视化图表](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)时，您可以使用以下组件和值来查看哪些页面的页面查看呈共同趋势：<ul><li>[!UICONTROL **矩阵类型**]：[!UICONTROL **关联强度**]</li><li>[!UICONTROL **行维度**]：_页面_</li><li>[!UICONTROL **列维度**]： _页_</li><li>[!UICONTROL **量度**]：_页面查看次数_</li></ul><p>每个单元格都会显示这两个页面的页面查看趋势之间的紧密程度，从–1到+1。</p> |
| 找到共同的外部影响，例如季节性或营销策划。 Dimension项目可能会同时呈趋势，即使它们很少同时出现。 | <ul><li>哪些产品的销售额会同时上升和下降，即使它们很少一起购买？ 这可以帮助你理解这样的问题，比如防晒霜和泳衣的销量在夏天都上升了吗？</li></ul> | 例如，在[配置矩阵可视化图表](/help/analysis-workspace/visualizations/matrix/configure-matrix.md#build-a-matrix-visualization)时，您可以使用以下组件和值来查看哪些产品的销售额同时上升和下降：<ul><li>[!UICONTROL **矩阵类型**]：[!UICONTROL **关联强度**]</li><li>[!UICONTROL **行维度**]：_产品名称_</li><li>[!UICONTROL **列维度**]： _产品名称_</li><li>[!UICONTROL **量度**]：_收入_</li></ul><p>每个单元格显示了这两种产品的收入在–1到+1之间的趋势程度。 很少一起购买的产品之间的强烈相关性，可能表明它们有着共同的外部影响，例如季节性。</p> |

{style="table-layout:auto"}

<!-- SME CHECK: The SME said that marketing spend by channel (for Marketing Campaign Analytics) is one of the main use cases. Where does the spend data come from (such as summary data), and which metric and dimension do users typically choose (the table uses Marketing Channel and Spend as placeholders)? Is there a reason to call out, such as channels whose spend moves together being hard to separate in a mix model? Marketing Campaign Analytics spend data is often weekly. Should the doc tell users to select Week or a coarser Correlation granularity for spend data to correlate meaningfully? -->

## 在矩阵、自由格式表、维恩图或散点图可视化图表之间进行选择

矩阵可视化图表与使用自由格式表[&#128279;](/help/analysis-workspace/visualizations/freeform-table/freeform-table-multidimensions.md)中的多个维度列的、[维恩可视化图表](/help/analysis-workspace/visualizations/venn.md)和[散点可视化图表](/help/analysis-workspace/visualizations/scatterplot.md)具有相似之处。 所有这些可视化图表都显示了组件彼此的关系，但它们使用的组件以及显示结果的方式有所不同。

### 何时使用每个可视化图表

选择最适合您的分析的可视化图表：

| 可视化图表 | 使用时间 |
| --- | --- |
| **矩阵** | 对于给定的量度，查看一个维度中的每个维度项与另一个维度中的每个维度项的关系，包括差距和一起呈现趋势的维度项。<p>![显示来自2个维度的维度项网格的矩阵可视化图表](assets/matrix-overview.png){width="600"}</p> |
| **具有多个维度列的自由格式表** | 最多可以将5个维度作为单独的列添加到自由格式表中。 在表的同一行中显示的Dimension项目是连接在一起的。 向表中添加任意数量的量度，以查看每个连接的维度项目的量度数据。 对连接的维度项目进行筛选、排序和添加划分。<p>![具有多个维度列的自由格式表，其中每一行合并每个维度中的一个维度项](../freeform-table/assets/multi-dim-example.png){width="600"}</p> |
| **维恩图** | 对于单个量度，查看最多3个区段之间的重叠。<p>显示3个区段重叠的![维恩图可视化图表](../assets/venn.png){width="600"}</p> |
| **散点图** | 比较两个或三个量度中的维度项目以查找模式和离群值。<p>![按2个量度绘制维度项的散点图可视化图表](../assets/scatter.png){width="600"}</p> |

{style="table-layout:auto"}

### 了解这些差异

<!-- SME CHECK: Confirm the Matrix cells: segments can't be used as rows or columns. Container row: confirm that freeform combinations are based on the dimension items that apply to each event. -->

| 功能 | 矩阵 | 自由格式表中的多个维度列 | 维恩图 | 散点图 |
| --- | --- | --- | --- | --- |
| **组件已使用** | 2个维度；1个量度<p>比较来自2个维度的维度项目，或比较来自1个维度的维度项目。</p> | 最多5个维度；任意数量的量度<p>同一行中显示的Dimension项目是连接在一起的，其行为与单个维度项目类似。 连接的行按其量度值进行比较。</p> | 最多3个区段；1个量度<p>比较区段之间的重叠。</p> | 1个维度；最多3个量度<p>跨量度比较维度项目。</p> |
| **容器** | 在可视化图表中设置：“人员”（默认）、“会话”或“事件”<p>仅当同一人员、同一会话或同一事件中同时存在这两个项目时，Dimension项目才会重叠。 对于人员和会话，维度项目可以按任意顺序出现。 每个单元格的工作方式类似于包含容器中两个维度项目的区段。</p><p>仅适用于重叠计数。</p> | 无容器设置<p>每一行将组合应用于同一事件的维度项目。 您选择的量度（如人员或会话）决定了计算的具体内容。</p> | 在每个区段中设置<p>每个区段都使用自己的[容器](/help/components/segments/seg-overview.md#containers)（人员、会话或事件）。 该量度可确定每个重叠中计入的内容。</p> | 无容器设置<p>您选择的量度将决定计算哪些内容。</p> |
| **布局** | 网格，类似于透视表<p>一个维度中的Dimension项目是行，而另一个维度中的维度项目是列。</p> | 列表<p>每行合并每个维度列中的一个维度项。</p> | 重叠的圆圈 | X轴和Y轴上的点 |
| **显示重叠** | 是<p>显示行中的每个维度项与列中每个维度项之间的重叠。</p><p>在生成矩阵时选择&#x200B;**[!UICONTROL 重叠计数]**。</p> | 是<p>显示每个维度项目组合（每行一个组合）的量度。</p> | 是<p>显示区段之间的重叠。</p> | 否 |
| **显示关联** | 是，在维度项目之间<p>显示维度项目在一段时间内的趋势程度，范围从–1（相反方向）到+1（总在一起）。</p><p>在生成矩阵时选择&#x200B;**[!UICONTROL 关联强度]**。</p> | 否 | 否 | 是，在量度之间<p>显示量度如何相互关联。 每个点是一个维度项目，由最多3个量度绘制。</p> |

{style="table-layout:auto"}

