# 12-解剖型-Anatomical｜Pinterest案例补充（2026-12-11）

> 本文件收录本批2例。分析遵循仓库A—E五维模板；Pin原图页面未能在检索环境中展开的内容均标为待核验，原图未授权不复制。

---

## CASE-95｜地理地貌特征标注海报

### 01 示例图与元数据
- [打开Pinterest来源Pin](https://www.pinterest.com/pin/44965696272809210/)
- Pinterest指南/旁证：[来源页](https://guide.pinterest.com/design/geography-infographics/)
- 作者与发布日期：原作者、发布日期待核；Pinterest页面当前无法展开
- 图片归档/授权：未下载第三方图片；仅保留链接。公开Pin不等于允许再发布。

#### 检索候选图片（非原Pin核验）
![地理地貌术语标注图](https://chartdiagram.com/diagrams/Geography-Terms-Chart.jpg)
- 图片来源：Geography Terms Chart 地理术语图（[打开来源页](https://chartdiagram.com/geography-terms-chart/)）。
- 核验说明：该图与本案例的主题/结构描述相符，可作为视觉参照；但目前无法证明它就是该 Pinterest Pin 的原始图片，因此不替代原Pin图，也不据此推定作者或授权。
- 证据等级：中

### 五大基础类型主归属（单选）
- 主归属：**编目型**
- 判断依据：最小单位为一个地貌部位/术语；对象为地理实体及组成关系。
- 市场表现标签：12-解剖型-Anatomical

### A｜基本数据逻辑
最小单位为一个地貌部位/术语；对象为地理实体及组成关系。

- 可见描述：把山脉、山谷、河流、湖泊、海洋、火山、半岛和海湾放在同一标注系统。
- 推断/原则：标签与部位一一对应，引线交叉会损害可读性。
- 待核验：原图完整文字、作者、发布日期、数据源和授权范围。

### B｜统计图形与计算
无数值统计；位置不代表测绘比例。

### C｜视觉编码
地貌轮廓编码形态，引线/标签连接术语与部位。

### D｜数据／信息架构
feature_id、feature_name、feature_type、label、anchor_position。

CSV字段建议：case_id、field、value、unit、evidence_status、notes。当前只登记结构线索，未披露数值留空，不补造原始数据集。

### E｜视觉叙事架构
在共享场景中寻找标注，建立术语与形态对应。

### 结论与知识回写
- 可复用规律：标签与部位一一对应，引线交叉会损害可读性。
- 适用条件：仅适用于该信息任务；无数据定义的颜色、面积、字号和透视不能自动解释为数值。
- 理论回写：本批暂不修改01理论正文；待逐张核验原图与数据源后再写入可验证原则。
- 标签说明：本类仅增加案例，不改写标签定义。

### 03 基础数据与附件（结构线索预览）
| 字段 | 当前值 | 状态 |
| --- | --- | --- |
| case_id | CASE-95 | 已建立 |
| visual_structure | 把山脉、山谷、河流、湖泊、海洋、火山、半岛和海湾放在同一标注系统。 | Pinterest指南描述 |
| source_url | https://www.pinterest.com/pin/44965696272809210/ | 已记录 |
| original_data |  | 待原图复核 |
| author_and_date |  | 待核验 |
| license | 未取得再发布许可 | 已记录 |

---

## CASE-96｜拼图隐喻的构造板块结构图

### 01 示例图与元数据
- [打开Pinterest来源Pin](https://www.pinterest.com/pin/49610033390890815/)
- Pinterest指南/旁证：[来源页](https://guide.pinterest.com/design/geography-infographics/)
- 作者与发布日期：原作者、发布日期待核；Pinterest页面当前无法展开
- 图片归档/授权：未下载第三方图片；仅保留链接。公开Pin不等于允许再发布。

#### 检索候选图片（非原Pin核验）
![构造板块拼图教学图](https://imgv2-2-f.scribdassets.com/img/document/870215374/original/cf15bd96df/1?v=1)
- 图片来源：Geoscience Australia 构造板块拼图教学图（[打开来源页](https://www.scribd.com/document/870215374/TECTONICPLATESJIGSAWACTIVITY-1)）。
- 核验说明：该图与本案例的主题/结构描述相符，可作为视觉参照；但目前无法证明它就是该 Pinterest Pin 的原始图片，因此不替代原Pin图，也不据此推定作者或授权。
- 证据等级：中高

### 五大基础类型主归属（单选）
- 主归属：**地理图型**
- 判断依据：最小单位为一个构造板块；关系包括空间位置、边界和相邻。
- 市场表现标签：12-解剖型-Anatomical

### A｜基本数据逻辑
最小单位为一个构造板块；关系包括空间位置、边界和相邻。

- 可见描述：以拼图隐喻解释地壳板块结构，并配合全球分布地图和主要板块清单。
- 推断/原则：隐喻必须帮助理解而非误导比例。
- 待核验：原图完整文字、作者、发布日期、数据源和授权范围。

### B｜统计图形与计算
拼图块面积不能当作真实面积；指南提到七个主要板块。

### C｜视觉编码
拼图形状编码板块边界，地图编码位置，标签命名板块。

### D｜数据／信息架构
plate_id、plate_name、geometry、neighbor_id、area_basis。

CSV字段建议：case_id、field、value、unit、evidence_status、notes。当前只登记结构线索，未披露数值留空，不补造原始数据集。

### E｜视觉叙事架构
先理解整体结构，再在全球地图定位，最后查看板块名称。

### 结论与知识回写
- 可复用规律：隐喻必须帮助理解而非误导比例。
- 适用条件：仅适用于该信息任务；无数据定义的颜色、面积、字号和透视不能自动解释为数值。
- 理论回写：本批暂不修改01理论正文；待逐张核验原图与数据源后再写入可验证原则。
- 标签说明：本类仅增加案例，不改写标签定义。

### 03 基础数据与附件（结构线索预览）
| 字段 | 当前值 | 状态 |
| --- | --- | --- |
| case_id | CASE-96 | 已建立 |
| visual_structure | 以拼图隐喻解释地壳板块结构，并配合全球分布地图和主要板块清单。 | Pinterest指南描述 |
| source_url | https://www.pinterest.com/pin/49610033390890815/ | 已记录 |
| original_data |  | 待原图复核 |
| author_and_date |  | 待核验 |
| license | 未取得再发布许可 | 已记录 |
