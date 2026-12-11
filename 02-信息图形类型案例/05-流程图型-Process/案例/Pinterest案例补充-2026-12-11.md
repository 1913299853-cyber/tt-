# 05-流程图型-Process｜Pinterest案例补充（2026-12-11）

> 本文件收录本批2例。分析遵循仓库A—E五维模板；Pin原图页面未能在检索环境中展开的内容均标为待核验，原图未授权不复制。

---

## CASE-81｜五个编号对话气泡流程

### 01 示例图与元数据
- [打开Pinterest来源Pin](https://www.pinterest.com/pin/11259067810745473/)
- Pinterest指南/旁证：[来源页](https://guide.pinterest.com/design/infographic-example/)
- 作者与发布日期：原作者、发布日期待核；Pinterest页面当前无法展开
- 图片归档/授权：未下载第三方图片；仅保留链接。公开Pin不等于允许再发布。
- 证据等级：中高

### 五大基础类型主归属（单选）
- 主归属：**编年型**
- 判断依据：最小单位为一个步骤节点；每个气泡承载动作或阶段。
- 市场表现标签：05-流程图型-Process

### A｜基本数据逻辑
最小单位为一个步骤节点；每个气泡承载动作或阶段。

- 可见描述：五个编号气泡用大数字和重复形状明确步骤顺序。
- 推断/原则：编号顺序必须与连接方向一致。
- 待核验：原图完整文字、作者、发布日期、数据源和授权范围。

### B｜统计图形与计算
数字用于序号而非数量值；无统计计算。

### C｜视觉编码
气泡是节点容器，大数字编码顺序，连接关系待核。

### D｜数据／信息架构
流程表：step_no、label、description、next_step_id。

CSV字段建议：case_id、field、value、unit、evidence_status、notes。当前只登记结构线索，未披露数值留空，不补造原始数据集。

### E｜视觉叙事架构
从编号1开始依序浏览。

### 结论与知识回写
- 可复用规律：编号顺序必须与连接方向一致。
- 适用条件：仅适用于该信息任务；无数据定义的颜色、面积、字号和透视不能自动解释为数值。
- 理论回写：本批暂不修改01理论正文；待逐张核验原图与数据源后再写入可验证原则。
- 标签说明：本类仅增加案例，不改写标签定义。

### 03 基础数据与附件（结构线索预览）
| 字段 | 当前值 | 状态 |
| --- | --- | --- |
| case_id | CASE-81 | 已建立 |
| visual_structure | 五个编号气泡用大数字和重复形状明确步骤顺序。 | Pinterest指南描述 |
| source_url | https://www.pinterest.com/pin/11259067810745473/ | 已记录 |
| original_data |  | 待原图复核 |
| author_and_date |  | 待核验 |
| license | 未取得再发布许可 | 已记录 |

---

## CASE-82｜发送者—接收者反馈循环图

### 01 示例图与元数据
- [打开Pinterest来源Pin](https://www.pinterest.com/pin/298574650274539618/)
- Pinterest指南/旁证：[来源页](https://guide.pinterest.com/design/infographic-about-the-impact-of-globalization-on-communication/)
- 作者与发布日期：原作者、发布日期待核；Pinterest页面当前无法展开
- 图片归档/授权：未下载第三方图片；仅保留链接。公开Pin不等于允许再发布。

#### 检索候选图片（非原Pin核验）
![发送者接收者反馈循环图](https://image.slidesharecdn.com/ch1groupcommunicationbeebe-180223170422/75/Ch-1-group-communication-beebe-4-2048.jpg)
- 图片来源：SlideShare 沟通过程反馈循环图（[打开来源页](https://www.slideshare.net/slideshow/ch-1-group-communication-beebe/88738721)）。
- 核验说明：该图与本案例的主题/结构描述相符，可作为视觉参照；但目前无法证明它就是该 Pinterest Pin 的原始图片，因此不替代原Pin图，也不据此推定作者或授权。
- 证据等级：中

### 五大基础类型主归属（单选）
- 主归属：**编目型**
- 判断依据：最小单位为一个沟通角色或传递环节；节点间存在反馈关系。
- 市场表现标签：05-流程图型-Process

### A｜基本数据逻辑
最小单位为一个沟通角色或传递环节；节点间存在反馈关系。

- 可见描述：以发送者、信息、媒介、接收者和反馈构成沟通循环。
- 推断/原则：应明确反馈回到哪个节点。
- 待核验：原图完整文字、作者、发布日期、数据源和授权范围。

### B｜统计图形与计算
关系模型而非数值统计图；箭头不代表速度或数量。

### C｜视觉编码
箭头编码传递方向，节点标签编码角色，回路表达反馈。

### D｜数据／信息架构
节点表与关系表：node_id、label、from_node、to_node、relation_type。

CSV字段建议：case_id、field、value、unit、evidence_status、notes。当前只登记结构线索，未披露数值留空，不补造原始数据集。

### E｜视觉叙事架构
从发送端经媒介到接收端，再沿反馈路径返回。

### 结论与知识回写
- 可复用规律：应明确反馈回到哪个节点。
- 适用条件：仅适用于该信息任务；无数据定义的颜色、面积、字号和透视不能自动解释为数值。
- 理论回写：本批暂不修改01理论正文；待逐张核验原图与数据源后再写入可验证原则。
- 标签说明：本类仅增加案例，不改写标签定义。

### 03 基础数据与附件（结构线索预览）
| 字段 | 当前值 | 状态 |
| --- | --- | --- |
| case_id | CASE-82 | 已建立 |
| visual_structure | 以发送者、信息、媒介、接收者和反馈构成沟通循环。 | Pinterest指南描述 |
| source_url | https://www.pinterest.com/pin/298574650274539618/ | 已记录 |
| original_data |  | 待原图复核 |
| author_and_date |  | 待核验 |
| license | 未取得再发布许可 | 已记录 |
