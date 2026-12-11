# 09-层级表现型-Hierarchical｜Pinterest案例补充·第二批（2026-12-11）

> 本批新增1例。沿用仓库逐图模板的元数据、五大基础类型单选、A—E五维分析与知识回写结构。Pinterest检索入口为关键词搜索页，不冒充单独Pin链接；原图未获授权不复制。

## CASE-110｜The World of Beer｜啤酒类型知识分类图

### 01 示例图与元数据
- Pinterest检索入口：[在Pinterest搜索该作品](https://www.pinterest.com/search/pins/?q=The%20World%20of%20Beer%20infographic%20Visual.ly)
- 原作/作品页面：[原始作品来源](https://cooldailyinfographic.wordpress.com/2012/04/04/the-world-of-beer-daily-infographic/)
- 交叉来源：[报道/作品介绍](https://www.creativebloq.com/infographic/almost-every-type-beer-10134744)
- Pinterest传播记录：3,249（2016年研究表格的历史Pin it记录，非当前数据）。来源为2016年研究论文对当时Visual.ly热门信息图的历史统计：[论文表格](https://patricklowenthal.com/publications/2016/2016--Getting-Graphic-About-Infographics.pdf#page=6)。该值不是当前Pin数据，也不等于当前点赞/保存数。
- 作者与发布日期：作品主题与发布页面日期可确认；该作品是否与研究论文统计的Visual.ly同名条目为同一版本，仍需原图比对。Pinterest单独Pin permalink和授权未核实。
- 图片归档/授权：未下载第三方图片；仅保留来源与检索链接。公开Pin不等于允许再发布。
- 证据边界：作品主题与发布页面日期可确认；该作品是否与研究论文统计的Visual.ly同名条目为同一版本，仍需原图比对。Pinterest单独Pin permalink和授权未核实。

### 五大基础类型主归属（必须五选一）
- 主归属：**层级型**
- 判断依据：作品目标是梳理啤酒品类与类型差异，核心是类别组织和从属关系；具体分类层级需原图核对。
- 市场表现标签：09-层级表现型-Hierarchical

### A｜基本数据逻辑
最小记录单位为一种啤酒类型；可能包含上位类别、风格名称和地域/发酵相关属性。具体字段和层级不从标题臆测。

- 可见事实：2012年4月的作品介绍称该图用于拆解多种啤酒品类，帮助读者识别不同啤酒类型。更细的分类树与标签尚需原图核验。
- 推断：分类图需要让父类、子类和并列项的关系可辨；分类维度应避免混用且应有图例。
- 待核验：原图的完整文字、全部节点/类别、作者署名细节、原始数据与授权范围。

### B｜统计图形与计算
不是数值统计图；分类节点数量不能解释为市场份额或受欢迎程度。

### C｜视觉编码
图形节点、连接、色彩和文字标签可能用于区分类型层级；具体视觉编码待原图复核。

### D｜数据／信息架构
建议字段 beer_type_id、parent_type_id、style_name、region、fermentation、description、source；未见原图字段值保持空缺。

建议以结构化字段重建数据；当前未从可读原图确认的字段值保持空缺，不补造数据。

### E｜视觉叙事架构
从总体主题进入分类层级，再逐层定位具体风格；若原图无明确父子关系，应改判编目型而非层级型。

### 结论与知识回写
- 可复用规律：分类图需要让父类、子类和并列项的关系可辨；分类维度应避免混用且应有图例。
- 适用条件与反例：该规律仅在对应信息任务中成立；原图未确认的颜色、面积、字号、形状不得自动解释为定量编码。
- 回写理论：本批先作为案例证据，不直接修改01理论定义；待原图复核后再提炼可验证规则。
- 更新标签说明：仅增加案例索引，不改变类别定义。
- 待核验问题：作品主题与发布页面日期可确认；该作品是否与研究论文统计的Visual.ly同名条目为同一版本，仍需原图比对。Pinterest单独Pin permalink和授权未核实。

### 03 基础数据与附件（结构线索预览）
| 字段 | 当前值 | 状态 |
| --- | --- | --- |
| case_id | CASE-110 | 已建立 |
| title | The World of Beer｜啤酒类型知识分类图 | 原作标题/转译标题 |
| pinterest_search | https://www.pinterest.com/search/pins/?q=The%20World%20of%20Beer%20infographic%20Visual.ly | Pinterest检索入口，非单Pin permalink |
| original_source | https://cooldailyinfographic.wordpress.com/2012/04/04/the-world-of-beer-daily-infographic/ | 已记录 |
| pinterest_pin_it_2016 | 3,249（2016年研究表格的历史Pin it记录，非当前数据） | 论文历史统计 |
| primary_logic | 层级型 | 暂定，需原图复核 |
| original_data |  | 待核验 |
| author_date_license |  | 部分待核验 |
