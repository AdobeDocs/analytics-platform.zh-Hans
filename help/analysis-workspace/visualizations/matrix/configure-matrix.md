---
title: 在Analysis Workspace中配置矩阵可视化
description: 了解如何在Customer Journey Analytics Analysis Workspace中配置矩阵可视化图表，包括其组件、显示选项和设置。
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
source-wordcount: '2077'
ht-degree: 11%
---

# 配置矩阵可视化

矩阵可视化图表是一个值网格，它显示两个维度中的维度项如何重叠或相互关联。 每个单元格都显示行维度项和列维度项的交集。

![矩阵可视化图表](assets/matrix-overview.png)

## 矩阵概述

请参阅[矩阵概述](/help/analysis-workspace/visualizations/matrix/matrix.md)，了解有关矩阵可视化图表的更多信息，包括：

* 主要功能

* 潜在洞察

* 矩阵、自由格式表、维恩图和散点图可视化图表之间的差异

## 构建矩阵可视化

1. 在项目中添加一个空白面板，选择左边栏中的&#x200B;[!UICONTROL **可视化**]&#x200B;图标，然后将&#x200B;[!UICONTROL **矩阵**]&#x200B;可视化拖动到面板中。<!-- FOLLOW-UP: add the Matrix icon before the name when it's available in help/assets/icons. -->

   或

   使用[可视化概述](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md)中的[将可视化添加到面板](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#add-visualizations-to-a-panel)部分中所述的任何方式添加矩阵可视化。

   <!-- add screenshot of the Matrix configuration fields -->

1. 指定以下信息以配置矩阵可视化图表。 有关配置示例，请参阅[矩阵概述](/help/analysis-workspace/visualizations/matrix/matrix.md)中的[潜在见解](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights)。

   | 字段 | 功能 |
   |---------|----------|
   | [!UICONTROL **矩阵类型**] | 矩阵可视化图表显示重叠计数还是相关强度。 某些设置仅适用于一种类型。<ul><li>[!UICONTROL **重叠计数**]：每个单元格显示行维度项和列维度项重叠的程度，作为所选量度的值。</li><li>[!UICONTROL **关联强度**]：每个单元格都显示了所选量度的行维度项和列维度项在一段时间内的趋势趋势。</li></ul><p>有关详细信息，请参阅[了解重叠计数和关联强度](#understand-overlap-count-and-correlation-strength)。</p><!-- FOLLOW-UP: Placeholder. The field name, its options, its position in the build settings, and the default type are TBD. --> |
   | [!UICONTROL **行维度**] | 其项在Matrix中显示为行的维度。 |
   | [!UICONTROL **列维度**] | 其项在Matrix中显示为列的维度。 <p>如果为行维度和列维度选择相同的维度，则矩阵可视化图表会将维度项目相互进行比较。 例如，如果两个维度都是&#x200B;_设备类型_，则每个单元格会显示两种设备类型（如&#x200B;_移动电话_&#x200B;和&#x200B;_平板电脑_）之间的重叠或关联。 对角线上方和下方的值彼此镜像。</p> |
   | [!UICONTROL **量度**] | 每个单元格为其行维度项和列维度项的组合显示的指标。<ul><li>**重叠计数：**&#x200B;针对同时具有行维度项和列维度项的人员、会话或事件（取决于容器）计算指标。 对于人员或会话容器，这包括来自这些人员或会话的所有事件，包括具有其他维度项的事件。 若要计算人员或会话本身，请选择&#x200B;_人员_&#x200B;或&#x200B;_会话_。</li><li>**关联强度：**&#x200B;每个维度项的量度随时间呈趋势。</li></ul><p>有关详细信息，请参阅[了解重叠计数和关联强度](#understand-overlap-count-and-correlation-strength)。</p> |
   | [!UICONTROL **容器**]<p>仅适用于重叠计数</p> | 确定行维度项目和列维度项目之间重叠范围的容器。 每个单元格的工作方式与同时具有维度项目的人员、会话或事件的区段类似，并显示该区段的选定量度的值。 （如果您的容器名称与下面显示的默认名称不同，说明它们已在您的数据视图中自定义过。）<ul><li>**人员：**（默认）当同一人员以任意顺序跨任意数量的会话同时具有行维度项和列维度项时，这两个维度项会重叠。 例如，同一人查看或购买的产品。</li><li>**会话：**&#x200B;当行维度项和列维度项以任意顺序在同一会话中发生时，它们会重叠。 例如，在同一会话中查看的产品。</li><li>**事件：**&#x200B;当行维度项和列维度项在同一事件中发生时，它们会重叠。 例如，按相同顺序购买的产品。</li></ul><!-- SME CHECK: Person container behavior was confirmed in the UI (Dec 7, 2026). Confirm Session and Event container behavior. --> |

1. （可选）选择哪些维度项显示为行或列。 默认情况下，矩阵可视化图表显示具有选定量度最高值的维度项目。 要改为显示特定维度项目，或仅显示与搜索匹配的维度项目，请执行以下操作：

   1. Select [!UICONTROL **行维度**]&#x200B;字段或&#x200B;[!UICONTROL **列维度**]&#x200B;字段旁边的&#x200B;**筛选器**&#x200B;图标![筛选器](/help/assets/icons/Filter.svg)。 选择维度后，将显示图标。 它不适用于时间维度，如&#x200B;_天_&#x200B;或&#x200B;_周_。

   1. 在&#x200B;[!UICONTROL **搜索**]&#x200B;对话框中，在&#x200B;[!UICONTROL **搜索单词或短语**]&#x200B;中输入单词或短语。

      要按多个条件进行搜索或始终排除特定维度项，请选择&#x200B;[!UICONTROL **显示高级**]。 高级选项与筛选自由格式表时的选项相同。 有关详细信息，请参阅[对表应用简单或高级筛选](/help/analysis-workspace/visualizations/freeform-table/filter-and-sort.md#apply-simple-or-advanced-filtering-to-a-table)。

      要显示特定的维度项，请为每个维度项添加一个&#x200B;[!UICONTROL **等于**]&#x200B;条件，然后选择&#x200B;[!UICONTROL **如果符合[!UICONTROL **&#x200B;匹配&#x200B;**]的任何条件**]。

   1. 选择&#x200B;[!UICONTROL **应用**]。

   <!-- SME CHECK: Does Row limit still apply to the dimension items that match the search (for example, 15 matches show only the top 10)? Is there a column limit (a built Matrix showed 10 rows but 9 columns)? The Include unspecified (none) check box appeared unavailable in the Search dialog; when is it available? Does the Filter icon change to show that a search is applied? -->

1. （可选）更改以下任意设置：

   | 字段 | 功能 |
   |---------|----------|
   | [!UICONTROL **行限制**] | 矩阵可视化图表显示的最大行数。 默认值为10，最大值为25。 |
   | [!UICONTROL **重叠调色板**]<p>仅适用于重叠计数</p> | 显示[重叠计数](#understand-overlap-count-and-correlation-strength)的单元格的颜色比例。 |
   | [!UICONTROL **相关调色板**]<p>仅适用于关联强度</p> | 显示[关联强度](#understand-overlap-count-and-correlation-strength)的单元格的颜色比例。 负关联和正关联使用不同的颜色。 |
   | [!UICONTROL **关联粒度**]<p>仅适用于关联强度</p> | 用于计算[关联强度](#understand-overlap-count-and-correlation-strength)的时间粒度。 默认情况下，将选择与面板日期范围最匹配的粒度。 您可以选择其他粒度。 <p>可以使用以下粒度：</p><ul><li>[!UICONTROL **小时**]：日期范围的默认时间为7天或更短</li><li>[!UICONTROL **天**]：日期范围默认为7天以上，最多3个月</li><li>[!UICONTROL **周**]：日期范围的默认值超过3个月，最长为1年</li><li>[!UICONTROL **Month**]：日期范围默认为1年以上</li></ul><p>有关粒度如何影响关联的更多信息，请参阅[了解重叠计数和关联强度](#understand-overlap-count-and-correlation-strength)。</p><!-- SME CHECK: The SME said on Dec 4, 2026 that this setting will be a drop-down list where users choose the granularity, with a default based on the panel date range (the prototype set it automatically). The SME is confirming which granularity options will be available. Also confirm the default for each date range (the thresholds in this list are a best guess; a 14-day panel date range used Day in the prototype), and whether a granularity that you select changes if you later change the panel date range. --> |
   | [!UICONTROL **对角线单元格值**] | 矩阵可视化图表如何显示维度项目与其自身相交的单元格。 仅当行维与列维相同时，此设置才可用。<ul><li>**[!UICONTROL 显示]：**&#x200B;显示值。</li><li>**[!UICONTROL 短划线]：**&#x200B;显示短划线而不是值。</li><li>**[!UICONTROL 空白]：**&#x200B;将单元格留空。</li></ul> |

1. 选择&#x200B;[!UICONTROL **生成**]。

   <!-- add screenshot -->

1. 继续下面的部分，[了解重叠计数和关联强度](#understand-overlap-count-and-correlation-strength)。

## 了解重叠计数和关联强度

<!-- FOLLOW-UP: This popover was written for the info icon on the overlap/correlation toggle, which was removed. Confirm where the info icon appears now (for example, next to the Matrix type field in the build settings). -->

<!-- markdownlint-disable MD034 -->

>[!CONTEXTUALHELP]
>id="cja_matrix_overlap_correlation"
>title="重叠计数与关联强度"
>abstract="<p>**重叠计数**&#x200B;是所选量度在同时具有行维度项和列维度项的人员、会话或事件（取决于容器）中的值。 对于人员和会话，这包括其所有事件，而不仅仅是具有这两个维度项的事件。</p><p>**关联强度**&#x200B;是从–1到+1的线性关联，表示两个维度项目在量度中随着时间一起移动的紧密程度。 值为 +1 表示它们一起上升和下降，值为 0 表示两者没有关系，值为 -1 表示两者变化方向相反。 关联强度是与重叠分开计算的，因此即使维度项的重叠很少，它们仍可能具有很强的关联。</p>"

<!-- markdownlint-enable MD034 -->

当您[构建矩阵可视化图表](#build-a-matrix-visualization)时，您可以选择它在&#x200B;[!UICONTROL **矩阵类型**]&#x200B;字段中显示重叠计数还是关联强度。

* [!UICONTROL **重叠计数**]：显示所选容器中每个行维度项与每个列维度项的重叠程度。 每个单元格都会显示同时具有行维度项和列维度项的人员、会话或事件（取决于容器）的选定指标值。 对于人员或会话容器，这包括来自这些人员或会话的所有事件，包括具有其他维度项的事件。 若要更改哪些人员、会话或事件计为重叠，请更改&#x200B;[!UICONTROL **容器**]&#x200B;设置。 有关详细信息，请参阅[生成矩阵可视化图表](#build-a-matrix-visualization)。

* [!UICONTROL **关联强度**]：显示所选量度的每个行维度项和每个列维度项在面板日期范围内移动得多接近，以线性关联形式表示为–1到+1。 值为+1表示两个维度项始终一起上升和下降，值为0表示没有关系，值为–1表示它们始终以相反的方向移动。 相关性强度是分开计算的，因此很少重叠的维度项仍然可以具有强相关性。<!-- SME CHECK: Confirm that the linear correlation is Pearson. -->

  使用在&#x200B;[!UICONTROL **关联粒度**]&#x200B;设置中选择的时间粒度来计算关联，这会影响结果。 例如，每日数据的波动幅度通常大于每月数据，因此相同的两个维度项目可能会与日期粒度显示更弱的相关性，而与月份粒度的相关性更强。 默认情况下，粒度基于面板日期范围，因此更改日期范围也可以更改关联强度。 要在不同的粒度查看关联，请更改&#x200B;[!UICONTROL **关联粒度**]&#x200B;设置。 有关详细信息，请参阅[编辑矩阵设置](#edit-the-matrix-settings)。

矩阵可视化右上角的图例显示颜色范围：重叠计数为低到高，或相关强度为负(-1)到正(+1)。

有关配置示例，请参阅[矩阵概述](/help/analysis-workspace/visualizations/matrix/matrix.md)中的[潜在见解](/help/analysis-workspace/visualizations/matrix/matrix.md#potential-insights)。

## 查看见解

<!-- FOLLOW-UP: Draft based on a prototype screenshot. Add a screenshot of the insight card. -->

Matrix可视化图表底部的insight信息卡描述了Matrix数据中的显着模式。

<!-- SME CHECK: How are insights generated (AI)? What does the label on the card (such as ABSOLUTE) mean, and what other labels are there? Do the insights differ between the Overlap count and Correlation strength views? Are they updated when you change the settings or the panel date range? Can you hide the card? Are any permissions, entitlements, or AI settings required? -->

要查看分析，请执行以下操作：

1. 在矩阵可视化中，查看可视化底部的insight卡。

1. 使用insight卡上的箭头可翻阅可用的见解。

## 编辑矩阵设置

构建矩阵可视化图表后，您可以更改其设置，例如矩阵类型、维度、量度或容器。

要编辑矩阵设置，请执行以下操作：

1. 在矩阵可视化中，选择可视化顶部子标题旁边的&#x200B;**编辑**&#x200B;图标![编辑](/help/assets/icons/Edit.svg)。 子标题总结了当前设置，如量度和维度。

1. 更改[生成矩阵可视化图表](#build-a-matrix-visualization)中描述的任何设置。

1. 选择&#x200B;[!UICONTROL **生成**]。

<!-- SME CHECK: Confirm that the Edit icon reopens the build settings. Can you change the Matrix type when you edit the settings (the writer assumes yes), or do you need to build a new Matrix visualization? -->

## 查看趋势数据

您可以在[折线图可视化图表](/help/analysis-workspace/visualizations/line.md)中查看单元格的趋势数据。 折线图可视化图表显示所选量度在面板日期范围内的变化情况。 显示的行取决于Matrix显示[重叠计数还是相关强度](#understand-overlap-count-and-correlation-strength)。

要查看趋势数据：

1. 在矩阵可视化中，右键单击要查看其趋势数据的单元格。

1. 选择&#x200B;[!UICONTROL **趋势**]。

   折线图可视化图表会添加到面板的“矩阵”可视化图表上方：

   * [!UICONTROL **重叠计数**]：单行显示选定的量度，该量度按行维度项和列维度项过滤。

   * [!UICONTROL **关联强度**]：两行显示所选量度，一行用于行维度项，另一行用于列维度项。 比较这两条线以了解两个维度项目的趋势结合程度。

   <!-- SME CHECK: Does the overlap count filter use the Matrix container? Is the time granularity the panel default or the Correlation granularity? Can you select multiple cells? Is the option available for diagonal cells? -->

## 在维恩图可视化图表中查看重叠

您可以在[维恩图可视化图表](/help/analysis-workspace/visualizations/venn.md)中查看单元格行维度项和列维度项之间的重叠。

有关何时使用矩阵可视化或维恩图可视化的详细信息，请参阅[矩阵概述](/help/analysis-workspace/visualizations/matrix/matrix.md)中的[在矩阵、自由格式表、维恩图或散点图可视化之间选择](/help/analysis-workspace/visualizations/matrix/matrix.md#choose-between-matrix-freeform-table-venn-or-scatter-visualizations)。

要在维恩图可视化图表中查看重叠，请执行以下操作：

1. 在矩阵可视化中，右键单击要查看其重叠的单元格。

1. Select [!UICONTROL **在维恩图表中显示**]。

   随后将向面板中添加维恩图可视化图表。 一个圆表示行维度项，另一个圆表示列维度项。 维恩图可视化图表使用与矩阵可视化图表相同的量度。<!-- SME CHECK: Where is the Venn visualization added? Are segments created for each dimension item, and do they use the Matrix container? Is the option available for diagonal cells and in the Correlation strength view? -->

## 应用细分

您可以按其他维度划分单元格的数据，以查看哪些维度项对单元格值有贡献。

要应用细分，请执行以下操作：

1. 在矩阵可视化中，右键单击要应用划分的单元格。

1. 选择&#x200B;[!UICONTROL **细分**]。

1. 选择要用于细分的维度。

   划分维度的排名最前的维度项目会显示在新的自由格式表中。<!-- SME CHECK: Where is the table added? Does the breakdown use the Matrix metric and container? Can you select multiple cells? Is the option available for diagonal cells and in the Correlation strength view? -->

## 创建区段

您可以创建基于单元格行维度项和列维度项的区段。 创建区段后，您可以在 Analysis Workspace 中的任意位置使用该区段。

<!-- SME CHECK: Is the segment definition the row dimension item AND the column dimension item? Does it use the Matrix container (Person, Session, or Event)? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Confirm the exact menu label. -->

要创建区段：

1. 在矩阵可视化中，右键单击要用于创建区段的单元格。

1. Select [!UICONTROL **创建区段**]。

   随后将打开区段生成器。 在&#x200B;[!UICONTROL **Definition**]&#x200B;部分中，区段定义基于所选单元格的行维度项和列维度项而创建。

1. 指定区段的标题，进行任何其他更改。 关于区段创建的更多信息请参阅[区段生成器](/help/components/segments/seg-builder.md)。

1. 选择&#x200B;[!UICONTROL **保存**]，保存区段。

## 创建受众

您可以根据单元格中的行维度项和列维度项，创建单元格中包含人员的受众。

<!-- SME CHECK: Does the audience definition use the row dimension item AND the column dimension item, and the Matrix container? Can you select multiple cells (joined with OR?)? Is the option available for diagonal cells and in the Correlation strength view? Does the Journey canvas note about calculated metrics and summary dataset metrics apply here? Confirm the exact menu label. -->

要创建受众：

1. 在矩阵可视化中，右键单击要为其创建受众的单元格。

1. Select [!UICONTROL **创建受众**]。

1. 按照[创建和发布受众](/help/components/audiences/publish.md)中的说明继续创建和发布受众。


