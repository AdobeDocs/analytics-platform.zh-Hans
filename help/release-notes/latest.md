---
title: 当前的Customer Journey Analytics发行说明
description: 查看最新的Customer Journey Analytics发行说明，包括当前时期的新增功能、修复的问题和延迟的版本。
exl-id: e8eab856-34e0-4875-b441-b1e680b9e111
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/EQKhna8E33DddZQGWe3ASBKMY9r-UsfuUcJg7DMwH0w'
product_v2:
  - id: e98b7246-966c-4318-9e95-cad2f7a17dc7
    internal-label: Customer Journey Analytics
feature_v2:
  - id: c73c4213-d623-4126-81f4-80b42e5e2656
    internal-label: Analysis Workspace
  - id: ce577701-5b9e-4fe4-8fa3-4eedea976da4
    internal-label: Components
  - id: d76b9e53-27fb-4597-933f-419cc0dd46db
    internal-label: Administration
subfeature_v2:
  - id: ad333ea6-e90d-4c8f-8d61-9f8690784d6f
    internal-label: Templates
  - id: ad5685a0-8296-4a0c-814c-658c10b4af12
    internal-label: Content Analytics
  - id: b1f5d324-a668-4e51-a59b-6fc0862d7310
    internal-label: Metrics
  - id: bc7a5a86-1a70-451f-985c-037b65f091d1
    internal-label: Segments
  - id: bcaa1b08-8269-4ff3-a0c2-f599783b6107
    internal-label: Filters
  - id: cc092ab1-90ba-4bbc-b4c6-6249d87daf5c
    internal-label: Audiences
  - id: d1d3b429-e0a8-4e2f-af0a-a48d23e366b7
    internal-label: Connections
  - id: d3c978ee-1ff0-4475-968a-721e2dd99ef1
    internal-label: Freeform tables
  - id: df7fb1db-aa1b-4314-98ac-59dbfcc3044f
    internal-label: Dimensions
  - id: ef46ac31-f951-48d6-bae5-51c52ab47fb8
    internal-label: Exports
  - id: a8e39571-4463-4aa3-8b3f-4e2341ecf3b3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ee41180fa5d78c0f18c0e8b5025c2cb5e9c83c6c
workflow-type: tm+mt
source-wordcount: '1535'
ht-degree: 14%
---
# 当前Customer Journey Analytics发行说明（2026年10月至12月）

**上次更新时间**：2026年12月11日

这些发行说明涵盖2026年10月至12月发行期。 Adobe Customer Journey Analytics 版本在[持续投放模型](releases.md)上运行，通过该模型可采用更具可扩展性、分阶段的方法部署功能。 因此，这些发行说明每月更新几次。 请定期检查。

## 新增功能或更新后的功能

| 功能和描述 | [开始推出](releases.md) | [正式发布](releases.md) |
| -----------|-----------|-----------|
| **Customer Journey Analytics MCP服务器的只读权限**<br/>&#x200B;管理员现在可以授予用户对Customer Journey Analytics MCP服务器的只读访问权限。 新的[!UICONTROL MCP只读访问]权限项允许用户访问所有只读工具，而不允许用户创建项目、区段或计算量度。<p>现有的[!UICONTROL MCP访问]权限项已重命名为[!UICONTROL MCP完全访问]。 具有此权限的用户可保留对所有工具的访问权限，包括创建、更改或删除组件的工具。</p><p>有关详细信息，请参阅Customer Journey Analytics MCP服务器文档中的[设置权限](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)。</p> | | 2026年10月6日 |
| **在Analysis Workspace中使用对话见解分析LLM客户体验**<br/> Customer Journey Analytics现在将非结构化聊天数据引入Analysis Workspace，允许您报告资产中利用LLM进行的浏览和购买体验。<p>利用此功能，您可以：</p><ul><li>通过Web SDK从对话代理（贵组织的自定义代理或Adobe Brand Concierge）收集提示、响应和代理元数据。</li><li>分析意图、语气和情绪，以便您了解客户提出的问题、您的座席如何回应以及客户对其交互的感受。</li><li>使用现有架构、数据集和数据视图进行大规模分析，然后在Analysis Workspace中显示见解。</li><li>通过将代理互动与更广泛的客户历程联系起来，将对话与成果联系起来，以便您衡量对转化、参与度等工作的实际影响。</li></ul><p>以前，由LLM提供支持的体验难以测量，并且几乎无法连接到您现有的客户历程。</p><p>有关详细信息，请参阅[对话分析](/help/conversation-insights/overview.md)。</p> | 2026年10月29日<p>（原计划于2026年9月22日）</p> | 待定 |
| **Adobe Brand Visibility集成**<br/>&#x200B;将Adobe Brand Visibility与贵组织的Customer Journey Analytics数据连接起来，以便您可以衡量AI驱动的发现如何转化为真正的网站参与度和业务成果。<p>有关详细信息，请参阅[Adobe Brand Visibility集成](/help/integrations/bv/bv.md)。</p> | | 2026年10月8 |
| **历程画布：比较百分比**<br/>&#x200B;将历程与前期进行比较时，现在可启用新的[!UICONTROL 比较百分比]选项，以显示每个节点、箭头和流失的百分比变化。 在比较比率（例如节点之间的维系率或流失率）时，这项功能非常有用，因为即使旅程中的人数在日期范围之间不同，比较仍会保持准确。<p>有关详细信息，请参阅[配置历程画布可视化图表](/help/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)中的“比较百分比”。</p> | | 2026年10月19 |
| **可视化中的简洁图例标签**<br/>&#x200B;您现在可以缩短可视化图例标签，以便一目了然地区分它们。 [!UICONTROL 简洁标签]设置通过删除每个标签共享的量度、区段、维度项或日期范围名称，智能地关注区分不同标签的信息。<p>如果没有简洁的标签，则每个图例标签都会重复共享名称，这可能会导致标签变长，其差异仅在悬停时可见。</p><p>默认情况下，简洁的标签处于关闭状态，并且可用于区域、条形图、组合图、圆环图、直方图、水平条形图、折线图和维恩图（包括栈叠版本）可视化图表。</p><p>有关详细信息，请参阅[简洁的标签](/help/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels)。</p> | | 2026年10月29日 |
| **自动为组件和项目生成描述** <br/>您现在可以自动生成维度、量度、计算量度、区段和日期范围的描述。 这使得Workspace用户能够了解要使用的组件，尤其是在具有大型组件库的组织中。 <p>您可以为单个组件生成描述，或同时为多个组件生成描述。 有关详细信息，请参阅[自动生成描述](/help/components/add-component-descriptions.md#automatically-generate-descriptions)。</p><p>在[保存项目](/help/analysis-workspace/build-workspace-project/save-projects.md)或从[项目信息和设置](/help/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings)中为Workspace项目生成描述。</p> | 2026年10月29日 | 2026年11月18日 |
| **CX Enterprise Coworker：询问有关您内容的问题** <br/>您现在可以使用同事聊天从Content Analytics获取有关您内容的准确答案。 提出特定问题，例如“哪些图像带来的上一季度收入最多？”，或者提出一般问题，例如“我应该优先考虑哪种内容？” 同事了解Content Analytics数据的结构并应用经验丰富的分析师所制定的报表规则，因此营销人员和其他业务用户无需深入了解Content Analytics专业知识即可获得可靠的结果。<p>有关详细信息，请参阅[通过同事聊天询问有关您内容的问题](https://experienceleague.adobe.com/zh-hans/docs/coworker/content/chat/use-cases/data-insights/content-performance/ask-content-questions)。</p> | 2026年10月14 | 2026年11月3日 |
| 在Analysis Workspace的聊天面板中现在提供了&#x200B;**同事的产品内体验**<br/>&#x200B;同事。 同事使用您已打开的项目作为上下文，因此您可以询问有关分析的问题，而无需解释项目包含的内容。<p>使用同事的产品内体验，您可以：</p><ul><li>汇总打开的项目、查找见解并运行根本原因分析。</li><li>使用自然语言提示构建和编辑项目。 例如，您可以添加面板和表格、划分数据、更改可视化图表类型和日期范围以及创建区段。</li></ul><p>有关详细信息，请参阅[使用同事的产品内体验](/help/analysis-workspace/coworker.md)。</p> | 2026年10月29日 | 2026年12月7日 |
| **Customer Journey Analytics API：高级日期趋势报表**<br/>&#x200B;新指南介绍了日期趋势报表的高级功能，包括日期范围比较和添加区段。<p>有关详细信息，请参阅Customer Journey Analytics API文档中的[高级日期趋势报表](https://developer.adobe.com/cja-apis/docs/endpoints/reporting/advanced)。</p> | | 2026年11月1日 |



### Customer Journey Analytics 中的修复

<!--The following list is up to Dec 11 @3:25pm-->

**Analysis Workspace**： AN-512027、AN-506723、AN-509075、AN-509084、AN-506166、AN-503554、AN-504059、AN-504714、AN-503131、AN-503120、AN-497754、AN-496202、AN-496176、AN-499785、AN-492837、AN-493675、AN-514215、AN-514246、AN-514354、AN-468343、AN-454991、AN-468242、AN-467910 510057
**组件**：
**连接**： AN-511812、AN-510612
**Content Analytics**： AN-497715
**引导式分析**： AN-504083、AN-504730
**导出**：AN-508165、AN-505906、AN-501209、AN-509041、AN-502746、AN-495079、AN-493500、AN-498685、AN-513644、AN-497063
**数据视图**：AN-511664、AN-506759、AN-505157、AN-501126、AN-503546、AN-504076、AN-504527、AN-497685、AN-497088、AN-496558、AN-460972、AN-442279、AN-517985
**数据摄取**： AN-506709、AN-504179、AN-503622、AN-504626、AN-504563、AN-502231、AN-500536、AN-498557、AN-496372、AN-499561、AN-499778、AN-490474、AN-494240、AN-492237、AN-494263、AN-498784、AN-512235、AN-512119、AN-499061、AN-491239、AN-513388、AN-509825
**实施**：
**Report Builder**： AN-507040、AN-503623、AN-498671、AN-496203、AN-495591、AN-499565、AN-499494、AN-502100、AN-513348、AN-452887、AN-441864、AN-377504
**报告**： AN-507802、AN-506816、AN-508473、AN-508011、AN-502941、AN-501642、AN-501548、AN-505577、AN-501963、AN-501894、AN-501767、AN-497724、AN-499212、AN-495639、AN-499369、AN-496254、AN-501809、AN-494375、AN-512476、AN-498854、AN-496975、AN-462471、AN-463210 511755
**分段**： AN-501768、AN-504667、AN-510436、AN-510285、AN-513289、AN-458284、AN-463078、AN-465305
**计划报告**： AN-512029、AN-509009、AN-498635、AN-494373、AN-493900
**共享量度和维度**： AN-503177、AN-496649、AN-512578
**受众分析**： AN-503070、AN-502214、AN-498642、AN-430065
**其他**： AN-458463

## 延迟的功能

| 功能和描述 | [开始推出](releases.md) | [正式发布](releases.md) |
| -----------|-----------|-----------|
| **总人口报告**<br/>&#x200B;您现在可以分析和报告在Customer Journey Analytics连接中存在的配置文件和查找数据集中定义的实体。 这种分析和报告不仅仅是来自事件数据集的基于时间的事件系列。 <p>此功能支持新类别的查询、量度和受众定义，它们反映了企业客户群的整个范围。</p><p>（文档链接将随后提供。）</p> | | 待定<p>（原计划于2026年9月22日）</p> |
| **流媒体服务：支持计划数据** <br/>您现在可以上传过去直播流媒体服务内容的计划数据，以便更轻松、更准确地跟踪观看人数。<p>以下是计划数据上传支持的实时内容示例：</p><ul><li>FAST（免费广告支持电视）平台</li><li>本地流</li><li>直播体育赛事</li></ul><p>上传计划数据允许您跟踪在上传文件中指定的时间内运行的各个节目的观看人数数据。 您甚至可以收集特定主题或节目片段的观看人数数据。</p><p>无论您如何实现流媒体收集，这些功能都是可用的。</p><p>以前，在分析直播内容时很难准确地将特定场次与特定节目联系起来，也不可能将特定场次与单个主题或节目片段联系起来。</p><p>有关详细信息，请参阅[上传计划数据以跟踪实时内容](https://experienceleague.adobe.com/zh-hans/docs/media-analytics/using/media-use-cases/track-schedule-data)。</p> | 2025 年 10 月 29 日 | 待定<p>（原计划于2025年10月29日）</p> |

>[!MORELIKETHIS]
>
>* [以前的2026年Customer Journey Analytics发行说明](/help/release-notes/2026.md)
>* [Adobe Analytics 发行说明](https://experienceleague.adobe.com/docs/analytics/release-notes/latest.html?lang=zh-hans)
>* [流媒体收藏集发行说明](https://experienceleague.adobe.com/docs/media-analytics/using/additional-resources/release-notes.html?lang=zh-hans)
>* [CX Enterprise发行说明](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=zh-hans)
>* [Customer Journey Analytics文档更新](/help/release-notes/doc-changes.md)
