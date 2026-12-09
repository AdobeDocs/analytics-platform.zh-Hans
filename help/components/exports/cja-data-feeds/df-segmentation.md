---
title: 数据馈送中的分段
description: 了解如何将区段应用于Customer Journey Analytics数据馈送，以及日期范围和30天处理窗口如何影响区段资格。
keywords: 点击流；数据馈送；数据馈送；分段；区段；日期范围
feature: Components
hide: true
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 3ac48685b2139425c9954b4edc4b911296ee7cb9
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---

# 数据馈送中的分段

{{release-limited-testing}}

Customer Journey Analytics中的数据馈送支持分段，以便您过滤每个馈送交付中包含的行。 您可以在数据视图级别、馈送级别应用区段，或同时应用两者。

## 应用区段的地方

您可以将区段应用到数据馈送中的两个位置：

- **数据视图**：在数据视图中配置的区段，适用于使用该数据视图的所有馈送。
- **数据馈送**：除了任何数据视图区段之外，还直接应用于单个馈送的区段。

配置这两个区段后，Customer Journey Analytics会将其合并 — 只有满足这两个区段的行才会包含在信息源输出中。

## 包含日期范围的区段

您可以在数据馈送中使用包含日期范围的区段。 但是，每次投放都始终包含信息源频率窗口（一个小时或一天）中的事件。 如果区段包含日期范围，则它过滤频率窗口中的行，而不移动或扩展窗口本身。

这与Analysis Workspace不同，在后一种情况下，应用包含日期范围的区段会更改活动报表窗口以匹配区段的日期范围。

## 区段资格和处理窗口

对于使用人员或会话容器的区段，资格由处理窗口中的事件决定，而不只是频率窗口。 处理窗口是一个滚动的30天周期，其周期接近并包括频率窗口。 无法更改。 不考虑处理窗口之前的事件。

容器设置确定范围：

- **事件容器**：仅包含与频率窗口中的区段条件匹配的事件。
- **会话容器**：包括频率窗口内符合条件会话的所有事件，这些事件通过处理窗口评估会话资格。
- **人员容器**：频率窗口内的所有事件都包括在处理窗口内符合条件的任何人员。

有关处理窗口及其对区段鉴别影响的详细信息，请参阅[了解处理窗口](/help/components/exports/cja-data-feeds/create-feed.md#data-feed-processing-window)。

