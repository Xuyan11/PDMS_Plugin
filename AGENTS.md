\# PDMS 插件开发规则



\## 项目背景

\- PDMS 版本：PDMS 12.0 SP6。

\- 主要开发方向：PML 插件、PML Form、Gadget、Callback、Macro、Draft/Isodraft 批量出图。

\- 后续可能迁移到 C#/.NET，但 PML 可用版本必须保留。



\## 修改原则

\- 必须兼容 PDMS 12.0 SP6。

\- 优先最小修改，不要重构整个插件。

\- 优先保留现有变量名、对象名、Form 名、Function 名。

\- 不要随意修改已经能正常运行的 Callback。

\- 新功能先用 PML/Macro 跑通逻辑，再考虑迁移到 C#/.NET。

\- 不要使用 PDMS 12.0 SP6 不支持的语法。

\- 不确定的 PML 语法必须标注“需要手册确认”。



\## 文件规则

\- .pmlfrm 文件放在 src\_pml/forms。

\- .pmlfnc 文件放在 src\_pml/functions。

\- .mac 文件放在 src\_pml/macros。

\- C# 重写代码放在 src\_csharp。

\- 测试说明放在 test\_cases。

\- 临时输出和导出结果放在 output。



\## 已知项目规则

\- 管道类型优先使用 TUBI，不使用 TUBE。

\- 管道长度属性优先使用 LTLEN。

\- 统计管道长度时应做长度累加，不是计数。

\- Isodraft 相关宏要注意 $\_FILE 不能为空。

\- 对中文路径、空格路径要谨慎处理。

\- FILE Gadget、宏文件生成、$M 调用是重点风险点。

\- BOM 头、材料汇总、预览窗口、导出 Excel 是常见功能点。



\## 输出要求

每次完成任务后输出：

1\. 修改了哪些文件

2\. 每个文件改了什么

3\. 插入或替换位置

4\. 可复制测试命令

5\. PDMS 中的手工测试步骤

6\. 可能风险点

