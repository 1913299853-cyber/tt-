# 14-手稿型-Hand-drawn｜Pinterest案例补充（2026-12-11）

> 本文件收录本批2例。分析遵循仓库A—E五维模板；Pin原图页面未能在检索环境中展开的内容均标为待核验，原图未授权不复制。

---

## CASE-99｜地理术语插画地图

### 01 示例图与元数据
- [打开Pinterest来源Pin](https://www.pinterest.com/pin/413557178307759134/)
- Pinterest指南/旁证：[来源页](https://guide.pinterest.com/design/geography-infographics/)
- 作者与发布日期：原作者、发布日期待核；Pinterest页面当前无法展开
- 图片归档/授权：未下载第三方图片；仅保留链接。公开Pin不等于允许再发布。
- 证据等级：中

### 五大基础类型主归属（单选）
- 主归属：**地理图型**
- 判断依据：最小单位为一个地理术语/地貌对象；变量含名称、类别和图示位置。
- 市场表现标签：14-手稿型-Hand-drawn

### A｜基本数据逻辑
最小单位为一个地理术语/地貌对象；变量含名称、类别和图示位置。

- 可见描述：插画地图组织群岛、环礁、潟湖、三角洲、台地等术语。
- 推断/原则：插画术语地图把抽象名词与可见形态绑定；手绘媒介需原图确认。
- 待核验：原图完整文字、作者、发布日期、数据源和授权范围。

### B｜统计图形与计算
无数值统计；图示大小不代表真实尺度。

### C｜视觉编码
插画轮廓编码形态，文字标签编码术语。

### D｜数据／信息架构
term_id、term_name、feature_type、definition、illustration_ref。

CSV字段建议：case_id、field、value、unit、evidence_status、notes。当前只登记结构线索，未披露数值留空，不补造原始数据集。

### E｜视觉叙事架构
读者从整体进入，在术语之间自由跳读。

### 结论与知识回写
- 可复用规律：插画术语地图把抽象名词与可见形态绑定；手绘媒介需原图确认。
- 适用条件：仅适用于该信息任务；无数据定义的颜色、面积、字号和透视不能自动解释为数值。
- 理论回写：本批暂不修改01理论正文；待逐张核验原图与数据源后再写入可验证原则。
- 标签说明：本类仅增加案例，不改写标签定义。

### 03 基础数据与附件（结构线索预览）
| 字段 | 当前值 | 状态 |
| --- | --- | --- |
| case_id | CASE-99 | 已建立 |
| visual_structure | 插画地图组织群岛、环礁、潟湖、三角洲、台地等术语。 | Pinterest指南描述 |
| source_url | https://www.pinterest.com/pin/413557178307759134/ | 已记录 |
| original_data |  | 待原图复核 |
| author_and_date |  | 待核验 |
| license | 未取得再发布许可 | 已记录 |

---

## CASE-100｜七大洲名称标注地图

### 01 示例图与元数据
- [打开Pinterest来源Pin](https://www.pinterest.com/pin/2885187254153643/)
- Pinterest指南/旁证：[来源页](https://guide.pinterest.com/design/geography-infographics/)
- 作者与发布日期：原作者、发布日期待核；Pinterest页面当前无法展开
- 图片归档/授权：未下载第三方图片；仅保留链接。公开Pin不等于允许再发布。

#### 检索候选图片（非原Pin核验）
![七大洲名称标注地图](https://clipart-library.com/2023/seven-continents-of-the-world-geography-clipart-19837.jpg)
- 图片来源：Clipart Library 七大洲标注地图（[打开来源页](https://clipart-library.com/clipart/continents-cliparts-1.htm)）。
- 核验说明：该图与本案例的主题/结构描述相符，可作为视觉参照；但目前无法证明它就是该 Pinterest Pin 的原始图片，因此不替代原Pin图，也不据此推定作者或授权。
- 证据等级：中高

### 五大基础类型主归属（单选）
- 主归属：**地理图型**
- 判断依据：最小单位为一个大洲；变量为名称与轮廓位置。
- 市场表现标签：14-手稿型-Hand-drawn

### A｜基本数据逻辑
最小单位为一个大洲；变量为名称与轮廓位置。

- 可见描述：在七大洲剪影基础上增加名称标签，以较少文字帮助建立空间记忆。
- 推断/原则：清晰轮廓与名称即可完成基础定位任务。
- 待核验：原图完整文字、作者、发布日期、数据源和授权范围。

### B｜统计图形与计算
无数值统计；目标是空间识别而非面积比较。

### C｜视觉编码
轮廓编码地理对象，文字标签编码名称。

### D｜数据／信息架构
continent_id、continent_name、geometry、label_position。

CSV字段建议：case_id、field、value、unit、evidence_status、notes。当前只登记结构线索，未披露数值留空，不补造原始数据集。

### E｜视觉叙事架构
先看整体轮廓，再通过标签逐一命名。

### 结论与知识回写
- 可复用规律：清晰轮廓与名称即可完成基础定位任务。
- 适用条件：仅适用于该信息任务；无数据定义的颜色、面积、字号和透视不能自动解释为数值。
- 理论回写：本批暂不修改01理论正文；待逐张核验原图与数据源后再写入可验证原则。
- 标签说明：本类仅增加案例，不改写标签定义。

### 03 基础数据与附件（结构线索预览）
| 字段 | 当前值 | 状态 |
| --- | --- | --- |
| case_id | CASE-100 | 已建立 |
| visual_structure | 在七大洲剪影基础上增加名称标签，以较少文字帮助建立空间记忆。 | Pinterest指南描述 |
| source_url | https://www.pinterest.com/pin/2885187254153643/ | 已记录 |
| original_data |  | 待原图复核 |
| author_and_date |  | 待核验 |
| license | 未取得再发布许可 | 已记录 |



#### 检索候选图片（非原Pin核验）｜CASE-99

![七大洲彩色标注地图候选图](https://2.bp.blogspot.com/-a1v_9zZnjfk/W7JEwb0TYtI/AAAAAAAAJu4/DJcCFApKhP0d0oKkE4swQHpzo-R9d2SqwCLcBGAs/s1600/7%2Bcontinents.png)

- 图片来源：[Seven Continents Map](https://criscrossing.blogspot.com/)
- 匹配说明：图中直接标注七大洲名称并以不同颜色区分，主题与 CASE-99 地理术语插画地图接近；并非原始 CASE-99 Pin。
