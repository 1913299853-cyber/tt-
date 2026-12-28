# 02｜数据集与逻辑定稿

本阶段目标：收集可追溯真实资料，建立原始资料目录、基础数据集CSV、派生统计表CSV、数据字典与逻辑定稿。

## 计划文件
- 原始资料与摘录/
- global_coffee_production.csv
- coffee_lifecycle_process.csv
- coffee_processing_methods.csv
- coffee_history_nodes.csv
- 数据字典.md
- 基础逻辑定稿.md
- 资料来源与核验记录.md

## 当前状态
目前只有候选来源清单与数据口径注意事项，尚未完成逐表逐年核对。因此本阶段不将未经复核的产量数值写成正式数据集。

## 核验规则
每条数据需记录来源机构、文档/页面名称、发布日期或版本、表号/章节/页码、原始单位、年份口径、状态（实际/估计/初步/修订）、访问日期。转换单位时保留原始值与转换公式。

## 分类维度警告
Arabica/Robusta属于物种/商业种类维度；washed/natural/honey属于采后处理维度；light/medium/dark属于烘焙程度；espresso/americano/latte属于饮品/制备类别。不得混成同一层级。
