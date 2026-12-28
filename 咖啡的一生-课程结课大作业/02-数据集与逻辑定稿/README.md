# 02｜数据集、数据字典与基础逻辑（v1.0）

本阶段已建立第一版可追溯数据文件。请先阅读：
1. [数据字典.md](数据字典.md)
2. [基础逻辑定稿.md](基础逻辑定稿.md)
3. [资料来源与核验记录.md](资料来源与核验记录.md)

## CSV数据文件
- [global_coffee_production.csv](global_coffee_production.csv)：ICO全球产量，按年份与类别的长表。
- [coffee_lifecycle_process.csv](coffee_lifecycle_process.csv)：从果实到杯中的流程节点。
- [coffee_processing_methods.csv](coffee_processing_methods.csv)：自然、水洗、蜜处理路径对照。
- [coffee_history_nodes.csv](coffee_history_nodes.csv)：阿拉比卡起源与传播节点。

## 数据状态
- ICO产量：已从2026年1月报告Table 3抄录并按千袋单位整理；年份为coffee year commencing。ICO说明其全球平衡表使用成员数据及补充估算/预测，且将各国产季换算为统一coffee year。该表产量数字标注为初步估计。使用时必须显示来源与统计口径。
- 流程/处理法/历史：属于来源支持的定性事实与过程节点，不是统计抽样数据；CSV中的描述应与对应来源一起阅读。
- 不在CSV中写入缺乏来源的杯量换算、普遍化干燥天数或统一烘焙温度。

## 版本说明
v1.0为第一轮研究稿。正式制图前需再次核对视觉稿中的每个数字、单位和文字，并在修订时更新来源记录。
