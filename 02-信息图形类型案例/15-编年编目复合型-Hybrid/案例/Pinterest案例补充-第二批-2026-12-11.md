# 15-编年编目复合型-Hybrid｜Pinterest案例补充·第二批（2026-12-11）

> 本批新增1例。沿用仓库逐图模板的元数据、五大基础类型单选、A—E五维分析与知识回写结构。Pinterest检索入口为关键词搜索页，不冒充单独Pin链接；原图未获授权不复制。

## CASE-109｜The Evolution of the Geek｜极客身份演变图

### 01 示例图与元数据
- Pinterest检索入口：[在Pinterest搜索该作品](https://www.pinterest.com/search/pins/?q=The%20Evolution%20of%20the%20Geek%20Flowtown%20infographic)
- 原作/作品页面：[原始作品来源](https://www.wired.com/2011/08/the-evolution-of-the-geek/)
- 交叉来源：[报道/作品介绍](https://www.themarysue.com/geek-evolution/)
- Pinterest传播记录：3,166（2016年研究表格的历史Pin it记录，非当前数据）。来源为2016年研究论文对当时Visual.ly热门信息图的历史统计：[论文表格](https://patricklowenthal.com/publications/2016/2016--Getting-Graphic-About-Infographics.pdf#page=6)。该值不是当前Pin数据，也不等于当前点赞/保存数。
- 作者与发布日期：作者机构与演变主题由Wired及同期报道支持；Pinterest传播热度有学术研究历史记录。Pinterest单独Pin permalink、原图细节和授权未核实。
- 图片归档/授权：未下载第三方图片；仅保留来源与检索链接。公开Pin不等于允许再发布。
- 证据边界：作者机构与演变主题由Wired及同期报道支持；Pinterest传播热度有学术研究历史记录。Pinterest单独Pin permalink、原图细节和授权未核实。

### 五大基础类型主归属（必须五选一）
- 主归属：**编年型**
- 判断依据：作品以词义和文化形象的历史变化为主线，同时分出不同兴趣/身份类别；时间演进是主线，分类是辅助结构。
- 市场表现标签：15-编年编目复合型-Hybrid

### A｜基本数据逻辑
最小单位包括历史阶段和Geek子类型两种记录；时间变量与类别变量并存。历史起点、各类型边界需以原图为准。

- 可见事实：Flowtown制作的插画信息图，从早期词源与历史阶段讲到当代不同类型的Geek；画面含分支人物/类别与文字说明。
- 推断：复合信息图应明确主叙事轴和次级分类轴，避免读者误把类别分支当作时间顺序。
- 待核验：原图的完整文字、全部节点/类别、作者署名细节、原始数据与授权范围。

### B｜统计图形与计算
无可确认的统计计算；年代用于叙事定位，分支数量不代表群体规模。

### C｜视觉编码
弯曲路径/分支连接历史阶段与身份类别，人物插画辅助区分子类型；颜色是否编码年代或类别需原图复核。

### D｜数据／信息架构
建议拆成 timeline_event(event_id, period, label, description) 与 geek_type(type_id, label, parent_id, description)，再用关联字段连接阶段和类别。

建议以结构化字段重建数据；当前未从可读原图确认的字段值保持空缺，不补造数据。

### E｜视觉叙事架构
先沿历史演进主线理解词义变化，再转入当代Geek类别分支；主线与分支切换需有明确视觉提示。

### 结论与知识回写
- 可复用规律：复合信息图应明确主叙事轴和次级分类轴，避免读者误把类别分支当作时间顺序。
- 适用条件与反例：该规律仅在对应信息任务中成立；原图未确认的颜色、面积、字号、形状不得自动解释为定量编码。
- 回写理论：本批先作为案例证据，不直接修改01理论定义；待原图复核后再提炼可验证规则。
- 更新标签说明：仅增加案例索引，不改变类别定义。
- 待核验问题：作者机构与演变主题由Wired及同期报道支持；Pinterest传播热度有学术研究历史记录。Pinterest单独Pin permalink、原图细节和授权未核实。

### 03 基础数据与附件（结构线索预览）
| 字段 | 当前值 | 状态 |
| --- | --- | --- |
| case_id | CASE-109 | 已建立 |
| title | The Evolution of the Geek｜极客身份演变图 | 原作标题/转译标题 |
| pinterest_search | https://www.pinterest.com/search/pins/?q=The%20Evolution%20of%20the%20Geek%20Flowtown%20infographic | Pinterest检索入口，非单Pin permalink |
| original_source | https://www.wired.com/2011/08/the-evolution-of-the-geek/ | 已记录 |
| pinterest_pin_it_2016 | 3,166（2016年研究表格的历史Pin it记录，非当前数据） | 论文历史统计 |
| primary_logic | 编年型 | 暂定，需原图复核 |
| original_data |  | 待核验 |
| author_date_license |  | 部分待核验 |
