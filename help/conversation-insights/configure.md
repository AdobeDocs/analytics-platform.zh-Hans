---
title: 创建或编辑对话分析配置
description: 了解如何配置对话分析配置。
solution: Customer Journey Analytics
feature: AI Tools
role: Admin, User
autotag-review: '2026-10-02T07:00:50.074Z'
TQID: 'https://experienceleague.adobe.com/yw5FGvOYbxxpcm3CfDyKed1-T7sGFTIRkvRz3Q4xj4I'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ae3aff40-b2f6-4df1-8c01-0b0720d1510f
    internal-label: AI Tools
  - id: d7a261eb-f9ac-4dd6-bd60-1637efcd3d36
    internal-label: Conversation Insights (CJA)
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 113a215e26092c65d6eaf2c321f60d3f3a5015b8
workflow-type: tm+mt
source-wordcount: '1187'
ht-degree: 17%
---
# 创建或编辑配置

{{release-limited-testing}}

对话分析允许您从提供给客户的座席体验分析对话。 这些代理体验可以基于大型语言模型(LLM)或基于人类对话。 例如，与客户或呼叫中心进行交互的聊天机器人成绩单。
通过对话分析，您可以了解座席对实际用户结果的影响。

通过对话见解配置界面，您可以快速创建或编辑配置和相关工件（连接、数据视图等）。

创建或编辑“对话分析”配置时，请指定沙盒以及包含提示、响应和反馈数据的事件数据集。 您还可以选择要将这些数据集添加到的Customer Journey Analytics连接。 以及要将对话分析量度和维度添加到其中的数据视图。

只有系统管理员才能创建或编辑对话分析配置。

您可以从[对话见解配置界面](./manage.md)创建或编辑配置。

## 恢复缺少的混合数据集

如果编辑配置并且为该配置生成的混合数据集不再存在，请选择&#x200B;**[!UICONTROL 恢复]**&#x200B;以重新生成混合数据集。


## 配置步骤

对于每个配置：

1. 在&#x200B;**[!UICONTROL 详细信息]**&#x200B;部分中，指定以下信息：

   ![对话分析详细信息](assets/conversation-insights-configuration-details.png)

   | 字段 | 描述 |
   |---------|----------|
   | **[!UICONTROL 名称]** | 指定配置的名称。 |
   | **[!UICONTROL 沙盒]** | Select Experience Platform沙盒，其中包含您要添加到连接的提示、响应和反馈事件数据集。 如果所选沙盒没有兼容的数据集可用，您会收到通知。 |

1. 在&#x200B;**[!UICONTROL 数据集]**&#x200B;部分中，指定以下信息：

   ![对话分析数据集](assets/conversation-insights-configuration-datasets.png)

   | 字段 | 描述 |
   |---------|----------|
   | **[!UICONTROL 提示事件数据集]** | Select包含提示事件数据的数据集。 |
   | **[!UICONTROL 响应事件数据集]** | Select包含响应事件数据的数据集。 |
   | **[!UICONTROL 反馈事件数据集]** | Select包含反馈事件数据的数据集。 |

   当某个数据集同时包含提示和响应时，请为&#x200B;**[!UICONTROL 提示事件数据集]**&#x200B;和&#x200B;**[!UICONTROL 响应事件数据集]**&#x200B;选择相同的数据集。

   [通过&#x200B;**[[!UICONTROL 指定混合会话]](#blend-specification)的选项“配置混合规范”]**&#x200B;仅可用一次：
   * 此配置已完成。
   * 所有数据集都可用。
   * 您有Customer Journey Analytics [权限编辑连接](/help/technotes/access-control.md)。

1. 在&#x200B;**[!UICONTROL 连接]**&#x200B;部分中，如果尚未配置任何连接，请使用&#x200B;**[!UICONTROL Select连接]**&#x200B;选择连接。

   ![对话分析连接](assets/conversation-insights-configuration-connection.png)

   如果已配置连接，请选择![编辑](/help/assets/icons/Edit.svg) **[!UICONTROL 编辑]**&#x200B;以选择其他连接。

   ![对话分析编辑连接](assets/conversation-insights-configuration-edit-connection.png)

   在&#x200B;**[!UICONTROL Select]**&#x200B;对话框中：

   ![对话分析Select连接](assets/conversation-insights-configuration-select-connection.png)

   1. Select要向其中添加提示、响应和反馈事件数据集的连接旁边的复选框。
   1. Select **[!UICONTROL 使用连接]**。

   * 若要在要从中进行选择的连接列表中搜索，请使用![搜索](/help/assets/icons/Search.svg)字段。
   * 要配置要在表中显示的列，请选择![ColumnSetting](/help/assets/icons/ColumnSetting.svg)。 在&#x200B;**[!UICONTROL 自定义表]**&#x200B;对话框中，选择要显示的列。 然后选择&#x200B;**[!UICONTROL 应用]**。

1. 在&#x200B;**[!UICONTROL 数据视图]**&#x200B;部分中，如果尚未配置任何数据视图，请选择&#x200B;**[!UICONTROL Select数据视图]**&#x200B;以选择数据视图。

   如果数据视图已配置，请选择![编辑](/help/assets/icons/Edit.svg) **[!UICONTROL 编辑数据视图选择]**&#x200B;以重新配置数据视图选择。

   在&#x200B;**[!UICONTROL Select多个数据视图]**&#x200B;对话框中：

   ![对话分析Select数据视图](assets/conversation-insights-configuration-select-data-views.png)

   1. 您要用于“对话分析”配置的Select一个或多个数据视图。

   1. Select **[!UICONTROL 使用数据视图]**&#x200B;以使用数据视图。 选择“取消”即可取消。

   * 若要在要从中进行选择的数据视图列表中搜索，请使用![搜索](/help/assets/icons/Search.svg)字段。
   * 要配置要在表中显示的列，请选择![ColumnSetting](/help/assets/icons/ColumnSetting.svg)。 在&#x200B;**[!UICONTROL 自定义表]**&#x200B;对话框中，选择要显示的列。 然后选择&#x200B;**[!UICONTROL 应用]**。

1. 要完成配置，请执行以下操作：

   * 对于未创建的新配置，Select **[!UICONTROL 放弃]**。

   * Select **[!UICONTROL 保存以供以后使用]**&#x200B;用于要保存的新配置，但不想为其创建项目（例如数据视图的更新）。 您可以稍后重新访问配置，并完成配置的实际创建。

   * Select **[!UICONTROL 创建]**&#x200B;以创建新配置。

   * Select **[!UICONTROL 保存]**&#x200B;以保存修改的配置。

   * Select **[!UICONTROL 恢复]**&#x200B;以恢复配置以重新生成配置的新混合数据集。

   * Select **[!UICONTROL 退出]**&#x200B;以忽略对配置的任何更改。

## 混合规范


>[!CONTEXTUALHELP]
>id="conversationinsights_blend_specification"
>title="配置混合规范"
>abstract="您必须先完成这个对话洞察配置，并且所有数据集均可用，以及您拥有可以编辑连接的 Customer Journey Analytics 权限，这样您才能编辑混合规范。"
>additional-url="https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/technotes/access-control" text="访问控制"


>[!CONTEXTUALHELP]
>id="conversationinsights_dataset_winner"
>title="优胜数据集"
>abstract="选择数据集，以确定混合对话数据集中的相应命名的字段（若为容器，则多个字段）的值。"

创建配置后，即可配置[如何混合来自提示、响应、反馈和信号数据集的对话](/help/conversation-insights/overview.md#how-it-works)。

此规范允许您选择数据集，以确定混合对话数据集中的相应命名字段或字段（如果为容器）的值。

例如：如果您希望从反馈数据集中的该类似命名字段中定义混合会话数据集中的&#x200B;**[!UICONTROL 生成者]**&#x200B;字段名称，请从此字段的&#x200B;**[!UICONTROL 数据集获胜者]**&#x200B;下拉菜单中选择&#x200B;**[!UICONTROL 反馈数据集]**。

要指定混合对话：

1. Select **[!UICONTROL 配置混合规范]**。

1. 在&#x200B;**[!UICONTROL Blend规范]**&#x200B;对话框中，对于每个&#x200B;**[!UICONTROL 字段名称]**，查看建议的&#x200B;**[!UICONTROL 数据集入选者]**，并选择性地选择其他数据集。

   * 对于每个启用的字段，可以选择其他&#x200B;**[!UICONTROL 数据集入选者]**。 您可以在&#x200B;**[!UICONTROL 提示数据集]**、**[!UICONTROL 响应数据集]**&#x200B;和&#x200B;**[!UICONTROL 反馈数据集]**&#x200B;之间进行选择。
   * 对于每个容器字段，可以选择选择其他&#x200B;**[!UICONTROL 数据集赢家]**&#x200B;以更新属于该容器的所有字段。 您可以在&#x200B;**[!UICONTROL 提示数据集]**、**[!UICONTROL 响应数据集]**&#x200B;和&#x200B;**[!UICONTROL 反馈数据集]**&#x200B;之间进行选择。
   * 无法为对话数据集（提示、响应、反馈和信号）之间共享的字段选择&#x200B;**[!UICONTROL 数据集入选者]**。 这些字段是以下字段组的一部分：

     | 字段名称 | 字段组 | 优胜数据集 |
     |---|---|---|
     | **[!UICONTROL 提示]** | `conversation.prompt.*` | **[!UICONTROL 提示数据集]** |
     | **[!UICONTROL 响应]** | `conversation.response.*` | **[!UICONTROL 响应数据集]** |
     | **[!UICONTROL 反馈]** | `conversation.feedback.*` | **[!UICONTROL 反馈数据集]** |
     | **[!UICONTROL agentExperience]** | `agentExperience.*` | **[!UICONTROL 响应数据集]** |
     | **[!UICONTROL 信号]** | `conversation.signals.*` | **[!UICONTROL 信号数据集]** |

   * 特定标识字段（如&#x200B;**[!UICONTROL 对话ID]**&#x200B;或&#x200B;**[!UICONTROL 转换ID]**）没有可用的&#x200B;**[!UICONTROL 数据集获胜者]**&#x200B;选择。

1. Select **[!UICONTROL 保存]**&#x200B;以保存规范。 Select **[!UICONTROL 取消]**&#x200B;以取消规范。

## 数据视图验证

您在[配置步骤](#configuration-steps)中配置的数据视图具有&#x200B;**[!UICONTROL 对话见解]**，作为[数据视图](/help/data-views/manage-dataviews.md)中&#x200B;**[!UICONTROL 集成]**&#x200B;的值。

对于每个配置的数据视图：

* **容器**： [容器选项卡](/help/data-views/create-dataview.md#containers)包含一个新的&#x200B;**[!UICONTROL 容器名称]**： **[!UICONTROL 对话]**，其中具有&#x200B;**[!UICONTROL 显示名称]**： **[!UICONTROL 容器]**&#x200B;作为附加的&#x200B;**[!UICONTROL 系统]** **[!UICONTROL 容器类型]**。
* **组件**：您看到其他架构字段文件夹。 例如：agentExperience和conversation。 此外，还会自动添加以下组件：

  | 量度 | 架构数据类型 | 架构路径 |
  |---|---|---|
  | 客户反馈 | 字符串 | 事件类型 |
  | 正面情绪 | 字符串 | 派生字段 |
  | 建议 | 字符串 | 事件类型 |
  | 转弯 | 字符串 | 事件类型 |

  | 维度 | 架构数据类型 | 架构路径 |
  |---|---|---|
  | 代理 ID | 字符串 | `agenticExperience.agents.agentID` |
  | 代理商名称 | 字符串 | `agenticExperience.agents.name` |
  | 调度器名称 | 字符串 | `agenticExperience.name` |
  | 调度器的版本 | 字符串 | `agenticExperience.version` |
  | 对话 ID | 字符串 | `conversation.conversationID` |
  | 对话名称 | 字符串 | `conversation.conversationName` |
  | 对话信号名称 | 字符串 | `conversation.signals.name` |
  | 对话摘要布尔值 | 布尔值 | `conversation.signals.values.booleanValue` |
  | 对话摘要置信度 | 双精度型 | `conversation.signals.values.confidence` |
  | 对话摘要元数据键 | 字符串 | `conversation.signals.values.metadata.key` |
  | 对话摘要数值 | 双精度型 | `conversation.signals.values.numberValue` |
  | 对话摘要限定符 | 字符串 | `conversation.signals.values.qualifiers` |
  | 对话语气信号 | 字符串 | `conversation.signals.attributes.tones.values` |
  | 环境 | 字符串 | `agenticExperience.environment` |
  | 反馈分类 | 字符串 | 派生字段 |
  | 反馈评分分类 | 字符串 | `conversation.feedback.rating.classification` |
  | 反馈分区的用途 | 字符串 | `conversation.feedback.raw.purpose` |
  | 反馈的来源 | 字符串 | `conversation.feedback.source` |
  | 字句 | 字符串 | `conversation.signals.attributes.subjects.values.phrase` |
  | 回答的原始文本 | 字符串 | `conversation.response.raw.text` |
  | 回答的来源 | 字符串 | `conversation.response.source` |
  | 情绪分类 | 字符串 | 派生字段 |
  | 技能名称 | 字符串 | `agenticExperience.agents.skills.name` |
  | 技能版本 | 字符串 | `agenticExperience.agents.skills.version` |
  | 数值 | 字符串 | `agenticExperience.agents.skills.parameters.value` |


<!--

1. In the Data views dialog, select the checkbox next to one or more data views that you want to use when analyzing Experience Platform audience data within Analysis Workspace. These data views are automatically configured with Experience Platform audience data for reporting.

1. Select **[!UICONTROL Use data views]**.

1. Select **[!UICONTROL Create]** to create the configuration.

   >[!IMPORTANT]
   >
   >Because the profile dataset is updated once per day, audiences are available in Customer Journey Analytics data views on the day after you create the audience analysis configuration.


1. After 24 hours, [view audience dimensions in the data view](#view-audience-dimensions-in-the-data-view) to verify that the audience dimensions are available in the data views that you selected. 


## View audience dimensions in the data view

After you [create an audience analysis configuration](#create-an-audience-analysis-configuration), you can verify that audience dimensions were added to the data views that you selected during the configuration.

To view audience dimensions in the data view, you must be a product profile administrator for the product profile that the data view is assigned to. For more information, see [Access control](/help/technotes/access-control.md).

To view the audience analysis dimensions in the data view:

1. In Customer Journey Analytics, select **[!UICONTROL Data Management]** > **[!UICONTROL Data views]**.

1. In the **[!UICONTROL Dimensions]** section, the following dimensions should now be available:

   * **[!UICONTROL Audience Name]**

   * **[!UICONTROL Audience Origin]**

   * **[!UICONTROL Exited Audience Origin]**

   * **[!UICONTROL Exited Audience Name]**

   Note that each of these dimensions was added to the profile dataset that is associated with the merge policy that you selected during the audience analysis configuration, and each was added to the new lookup dataset that was created.

   ![Audience dimensions available in the data view](assets/audience-analysis-dataview-dataset.png)

1. Use the audience analysis dimensions in Analysis Workspace. 

   Users who have access to use the data view in Analysis Workspace can now see the new dimensions and use them in their analyses. For information about how to use the audience analysis dimensions in Analysis Workspace, see [Analyze Experience Platform audiences in Customer Journey Analytics](/help/connections/audience-analysis/analyze-audiences.md).

-->