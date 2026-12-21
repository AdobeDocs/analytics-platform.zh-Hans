---
title: 在Customer Journey Analytics中管理数据馈送
description: 了解如何在Customer Journey Analytics中筛选、编辑、复制、停止、暂停、激活、标记和存档数据馈送，以及查看其作业历史记录。
hide: true
feature: Components
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
subfeature_v2:
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 4b9c0d74867a21ec8a77e007030b15b1325b0fcd
workflow-type: tm+mt
source-wordcount: '1780'
ht-degree: 2%
---
# 管理数据馈送

{{release-limited-testing}}

在您[创建数据馈送](create-feed.md)后，您可以查找、编辑、复制、停止、暂停、激活、标记和存档数据馈送，还可以查看其作业历史记录。

管理员可以查看组织中的所有用户创建的数据馈送。<!-- SME CHECK: Do non-admins see only the data feeds they create? Unlike the Full-table exports and Logs tabs, the Data feeds tab has no "View ... for all users" option. Is the Created by filter available to non-admins? -->

<!-- FOLLOW-UP: Add a screenshot of the Data feeds tab. -->

## 筛选和搜索数据馈送

要查找所需的信息，您可以筛选数据馈送列表或搜索数据馈送。

### 筛选数据馈送列表

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. Select [!UICONTROL **数据馈送**]&#x200B;选项卡。

1. Select **筛选器**&#x200B;图标![筛选器图标](/help/assets/icons/Filter.svg)。

   您可以按以下条件进行筛选：

   | 过滤器 | 描述 |
   | --- | --- |
   | [!UICONTROL **状态**] | 数据馈送的状态。 可以使用以下状态： <ul><li>[!UICONTROL **活动**]：数据馈送正在运行，并且作业已计划。</li><li>[!UICONTROL **已停止**]：已停止的实时馈送。 当您[激活](#activate-a-data-feed)已停止的数据馈送时，它不会发送其停止时间的数据。 要获取该数据，请为缺失日期创建回填馈送。</li><li>[!UICONTROL **已暂停**]：已暂停的回填馈送。 当您[激活](#activate-a-data-feed)已暂停的数据馈送时，它将从之前停止的位置继续。</li><li>[!UICONTROL **错误**]：数据馈送的最后5个作业一行失败。 在您[激活](#activate-a-data-feed)数据馈送之前，不会计划其他作业。 将发送一封电子邮件，通知您数据馈送已停用。</li><li>[!UICONTROL **已完成**]：数据馈送的计划已结束。 回填馈送发送了其所有日期的数据，或者实时馈送已达到其到期日期。</li><li>[!UICONTROL **已存档**]：数据馈送为[已存档](#archive-a-data-feed)。 已存档的数据馈送无法更改或恢复。</li></ul> <!-- SME CHECK (Error): Who receives the "feed deactivated" email: the users in the Notify field, the creator, or both? FOLLOW-UP: Planned statuses not yet in the UI: Error complete (shows as an error but behaves like Completed), Draft (save as draft), and Pending. Add them when they ship. --> |
   | [!UICONTROL **帐户类型**] | 数据馈送将数据发送到的云帐户的类型。 可以使用以下帐户类型： <ul><li>[!UICONTROL **AEP Data Landing Zone**]</li><li>[!UICONTROL **Amazon S3 Role ARN**]</li><li>[!UICONTROL **Google云存储**]</li><li>[!UICONTROL **Azure RBAC**]</li><li>[!UICONTROL **Azure SAS**]</li><li>[!UICONTROL **Snowflake**]</li></ul><p>有关如何配置帐户及其中的位置的信息，请参阅[配置云导出帐户](/help/components/exports/cloud-export-accounts.md)和[配置云导出位置](/help/components/exports/cloud-export-locations.md)。</p> |
   | [!UICONTROL **Type**] | 数据馈送的类型。 可以使用以下类型： <ul><li>[!UICONTROL **回填**]：回填馈送，用于发送历史数据。</li><li>[!UICONTROL **每日**]：每天发送数据的实时馈送。</li><li>[!UICONTROL **小时**]：每小时发送数据的实时馈送。</li></ul><p>有关详细信息，请参阅[创建和配置数据馈送](create-feed.md#create-and-configure-data-feed)中的&#x200B;[!UICONTROL **馈送类型**]&#x200B;和&#x200B;[!UICONTROL **频率**]&#x200B;字段。</p> |
   | [!UICONTROL **创建者**] | 创建数据馈送的用户。 |

   {style="table-layout:auto"}

### 搜索数据馈送

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. Select [!UICONTROL **数据馈送**]&#x200B;选项卡。

1. 在右上角的搜索字段中，开始键入要搜索的数据馈送的名称。 搜索仅匹配数据馈送名称。

## 查看数据馈送详细信息

您可以查看有关数据馈送的详细信息，而无需将其打开。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. Select [!UICONTROL **数据馈送**]&#x200B;选项卡。

1. Select数据馈送名称旁边的&#x200B;**信息**&#x200B;图标![信息](/help/assets/icons/InfoOutline.svg)。

   将显示以下详细信息：

   * [!UICONTROL **描述**]：数据馈送的描述。
   * [!UICONTROL **ID**]：创建数据馈送时分配给它的ID。
   * [!UICONTROL **创建者**]：创建数据馈送的用户。
   * [!UICONTROL **帐户**]：数据馈送向其发送数据的云帐户。
   * [!UICONTROL **上次发送时间**]：数据馈送上次发送数据的日期和时间。

## 编辑数据馈送

您可以编辑数据馈送的详细信息、数据结构和投放设置。 在创建数据馈送后，您无法更改数据视图、馈送类型或开始日期。 若要使用其他数据视图、馈送类型或开始日期，[请创建新的数据馈送](create-feed.md)。

此选项适用于除&#x200B;[!UICONTROL **已存档**]&#x200B;之外的所有[状态](#filter-the-list-of-data-feeds)。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选中要编辑的数据馈送旁边的复选框。

   选择多个数据馈送时，此选项不可用。

1. 选择&#x200B;[!UICONTROL **编辑**]。

   此时将显示编辑页面，该页面包含以下选项卡：[!UICONTROL **详细信息**]、[!UICONTROL **数据结构**]&#x200B;和&#x200B;[!UICONTROL **投放**]。

1. 更新任何可用选项。 有关每个选项的信息，请参阅[创建数据馈送](create-feed.md)中的[创建并配置数据馈送](create-feed.md#create-and-configure-data-feed)。

1. Select [!UICONTROL **下一步**]&#x200B;移至下一个选项卡，然后在&#x200B;[!UICONTROL **投放**]&#x200B;选项卡上选择&#x200B;[!UICONTROL **保存**]。

<!--
SME CHECK:
- Is the final button on the Delivery tab Save, as when you create a data feed?
- Do changes apply starting with the next job? What happens to jobs that are in progress?
- For a Completed backfill feed, does changing the End date restart the data feed?
- Can you change the start date of a live feed that hasn't started yet?
- Does selecting the data feed name in the Feed name column also open the edit page?
-->

## 复制数据馈送

您可以复制现有的数据馈送。 此选项适用于所有状态。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选中要复制的数据馈送旁边的复选框。

   选择多个数据馈送时，此选项不可用。

1. 选择&#x200B;[!UICONTROL **复制**]。

   将创建数据馈送的副本。 新数据馈送的名称与原始数据馈送的名称匹配，其中将&#x200B;_[!UICONTROL 副本]_&#x200B;添加到开头。

1. （可选）[编辑新数据馈送](#edit-a-data-feed)，包括名称以及任何其他要更改的设置。

<!--
SME CHECK:
- What is the status of a new duplicate? The test data feed "Copy of test" shows Completed with a Last send date, so duplicates might start sending data right away.
- create-feed.md says that data feeds that use the same data view must have different column definitions. A duplicate has the same columns as the original. Does that rule still apply? If so, add a note here.
- The "Copy of" prefix appears translated in some test data feeds (for example, "Copie de" or "のコピー"). Is the prefix based on the language of the user who duplicates the data feed?
-->

## 停止或暂停数据馈送

您可以停止实时馈送或暂停回填馈送：

* **停止实时馈送：**&#x200B;数据馈送停止发送数据。 当您[再次激活](#activate-a-data-feed)数据馈送时，它不会发送其停止时间的数据。 要获取该数据，请为缺失日期创建回填馈送。

* **暂停回填馈送：**&#x200B;数据馈送停止发送数据。 当您[再次激活](#activate-a-data-feed)数据馈送时，它将从之前停止的位置继续。

此选项仅适用于具有&#x200B;[!UICONTROL **活动**]&#x200B;或&#x200B;[!UICONTROL **错误**]&#x200B;的[状态](#filter-the-list-of-data-feeds)的数据馈送。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选中要停止或暂停的数据馈送旁边的复选框。

   选择多个数据馈送时，此选项不可用。

1. Select [!UICONTROL **停止**]（对于实时源）或&#x200B;[!UICONTROL **暂停**]（对于回填源）。

   数据馈送的状态更改为&#x200B;[!UICONTROL **已停止**]&#x200B;或&#x200B;[!UICONTROL **已暂停**]。

<!--
SME CHECK:
- Is there a confirmation dialog?
- What happens to a job that's in progress when you stop or pause the data feed? (The PRD mentions jobs stuck in Pending after a feed was stopped.)
-->

## 激活数据馈送

您可以激活因错误而停止、暂停或停用的数据馈送。 激活数据馈送会将其状态更改为&#x200B;[!UICONTROL **活动**]，并且作业将重新计划：

* **已停止实时馈送：**&#x200B;数据馈送恢复发送数据，但在停止时不会发送数据。 要获取该数据，请为缺失日期创建回填馈送。

* **已暂停回填馈送：**&#x200B;数据馈送将从之前停止的位置继续。

* **包含错误的数据馈送：**&#x200B;在激活数据馈送之前，请查找并修复作业失败的原因。 要查看哪些作业失败，[查看作业历史记录](#view-job-history-for-a-data-feed)。

  <!-- SME CHECK: When you activate a live feed that has a status of Error, does it send the data for the time that it was in Error, or does it skip that time, like a stopped feed? -->

此选项仅适用于具有&#x200B;[!UICONTROL **已停止**]、[!UICONTROL **已暂停**]&#x200B;或&#x200B;[!UICONTROL **错误**]&#x200B;的[状态](#filter-the-list-of-data-feeds)的数据馈送。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选中要激活的数据馈送旁边的复选框。

   选择多个数据馈送时，此选项不可用。

1. Select [!UICONTROL **激活**]。

## 查看数据馈送的作业历史记录

每个数据馈送都会创建将数据发送到云目标的作业。 您可以查看数据馈送的作业，包括其状态。

此选项适用于所有状态。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选中要查看其作业历史记录的数据馈送旁边的复选框。

   选择多个数据馈送时，此选项不可用。

1. Select [!UICONTROL **作业历史记录**]。

   [!UICONTROL **日志**]&#x200B;选项卡显示数据馈送的作业。 有关&#x200B;[!UICONTROL **日志**]&#x200B;选项卡的详细信息，请参阅[管理导出日志](/help/components/exports/manage-export-logs.md)。

<!-- SME CHECK: Does the Logs tab open filtered to the selected data feed (for example, with the Export ID filter filled in)? Is each log one job (one delivery)? -->

## 标记数据馈送

将标记应用于数据馈送时，您可以在&#x200B;[!UICONTROL **标记**]&#x200B;列中查看这些标记。 您还可以在您[创建数据馈送](create-feed.md)时添加标记。

此选项适用于除&#x200B;[!UICONTROL **已存档**]&#x200B;之外的所有[状态](#filter-the-list-of-data-feeds)。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选中一个或多个要标记的数据馈送旁边的复选框。

1. Select [!UICONTROL **编辑标记**]。

1. 在&#x200B;[!UICONTROL **标记馈送**]&#x200B;对话框中，键入标记名称以创建新标记，或从下拉菜单中选择现有标记。

1. Select [!UICONTROL **应用标记**]。

<!-- SME CHECK: When you select multiple data feeds, does the dialog show the tags that the data feeds have in common (as it does for full table exports)? Do the new tags replace or add to existing tags? -->

## 存档数据馈送

存档数据馈送时，它会停止发送数据，并且无法更改。 无法撤消此操作。 已存档的数据馈送停留在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，状态为&#x200B;[!UICONTROL **已存档**]。 您仍可以[复制](#duplicate-a-data-feed)已存档的数据馈送或[查看其作业历史记录](#view-job-history-for-a-data-feed)。

此选项仅适用于具有&#x200B;[!UICONTROL **已停止**]、[!UICONTROL **已暂停**]、[!UICONTROL **错误**]&#x200B;或&#x200B;[!UICONTROL **已完成**]&#x200B;的[状态](#filter-the-list-of-data-feeds)的数据馈送。 若要存档活动数据馈送，请先[停止或暂停](#stop-or-pause-a-data-feed)。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选中要存档的数据馈送旁边的复选框。

   选择多个数据馈送时，此选项不可用。

1. Select [!UICONTROL **存档**]，然后在看到确认消息时选择&#x200B;[!UICONTROL **存档**]。

<!--
SME CHECK:
- The PRD says that archived data feeds are hidden by default and shown through the filter, but the Data feeds tab currently shows archived data feeds by default. Which is correct?
- Does archiving affect files that were already delivered?
-->

## 在[!UICONTROL 数据馈送]选项卡上配置列

可以添加或删除列以配置显示的信息。

Select列标题，用于按该列对数据馈送进行排序。 默认情况下，数据馈送按上次修改的日期和时间排序。

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选择表上方的&#x200B;**自定义表**&#x200B;图标![自定义表图标](/help/assets/icons/ColumnSetting.svg)。

1. 在&#x200B;[!UICONTROL **自定义表**]&#x200B;对话框中，选择要显示的列。 始终显示&#x200B;[!UICONTROL **馈送名称**]&#x200B;列。

   以下列可供使用：

   | 列 | 描述 |
   | --- | --- |
   | [!UICONTROL **ID**] | 创建数据馈送时分配给它的ID。 |
   | [!UICONTROL **状态**] | 数据馈送的状态。 有关每种状态的说明，请参阅[筛选数据馈送列表](#filter-the-list-of-data-feeds)中的&#x200B;[!UICONTROL **状态**]&#x200B;筛选器。 |
   | [!UICONTROL **标记**] | 应用于数据馈送的任何标记。 有关如何将标记应用于数据馈送的信息，请参阅[标记数据馈送](#tag-a-data-feed)。 |
   | [!UICONTROL **Type**] | 数据馈送的类型： [!UICONTROL **回填**]、[!UICONTROL **每日**]&#x200B;或&#x200B;[!UICONTROL **每小时**]。 |
   | [!UICONTROL **帐户类型**] | 数据馈送将数据发送到的云帐户的类型。 |
   | [!UICONTROL **帐户**] | 数据馈送将数据发送到的云帐户。 |
   | [!UICONTROL **位置**] | 数据馈送发送数据的帐户上的位置。 |
   | [!UICONTROL **创建者**] | 创建数据馈送的用户。 |
   | [!UICONTROL **创建日期**] | 创建数据馈送的日期和时间。 |
   | [!UICONTROL **上次修改时间**] | 上次修改数据馈送的日期和时间。 默认情况下，数据馈送将按此列排序。 |
   | [!UICONTROL **上次发送日期**] | 数据馈送上次发送数据的日期和时间。 |
   | [!UICONTROL **开始日期**] | 数据馈送开始的日期。 |
   | [!UICONTROL **结束/到期日期**] | 回填馈送的结束日期，或实时馈送的到期日期。 |

   {style="table-layout:auto"}

   默认显示以下列：[!UICONTROL **状态**]、[!UICONTROL **标记**]、[!UICONTROL **类型**]、[!UICONTROL **帐户类型**]、[!UICONTROL **上次修改时间**]&#x200B;和&#x200B;[!UICONTROL **上次发送日期**]。

1. 选择&#x200B;[!UICONTROL **应用**]。

## 从导出页面创建数据馈送

1. 在Customer Journey Analytics中，选择&#x200B;[!UICONTROL **组件**] > [!UICONTROL **导出**]。

1. 在&#x200B;[!UICONTROL **数据馈送**]&#x200B;选项卡上，选择&#x200B;[!UICONTROL **创建**]。

1. 填写可用字段以创建您的数据馈送。 有关每个字段的信息，请参阅[创建数据馈送](create-feed.md)。
