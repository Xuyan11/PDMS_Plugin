# PML Source Overview

本文档基于当前 `src_pml` 目录下的真实 PML 源码整理。分析范围仅包括当前已发现的源码文件，不包含未来可能新增的 PML、Macro 或 C# 文件。

## 1. 插件文件清单

当前 `src_pml` 下发现的实际源码文件：

| 类型 | 文件 | 说明 |
| --- | --- | --- |
| `.pmlfrm` | `src_pml/forms/nakimaterialexport.pmlfrm` | 主材料导出窗口，包含对象列表、导出设置、明细预览、综合材料预览和文件写出逻辑。 |
| `.pmlfrm` | `src_pml/forms/nakimaterialpreview.pmlfrm` | 明细材料预览窗口。 |
| `.pmlfrm` | `src_pml/forms/nakimaterialmtopreview.pmlfrm` | 综合材料 MTO 预览窗口。 |

当前仅发现占位文件：

| 目录 | 文件 | 说明 |
| --- | --- | --- |
| `src_pml/functions` | `.gitkeep` | 未发现实际 `.pmlfnc` 源码。 |
| `src_pml/macros` | `.gitkeep` | 未发现实际 `.mac` 宏文件。 |

## 2. `.pmlfrm` 文件作用

### `src_pml/forms/nakimaterialexport.pmlfrm`

主 Form：`!!nakimaterialexport`。

主要职责：

- 初始化材料导出主界面。
- 维护待导出的 BRAN 列表。
- 支持从当前 CE 收集 BRAN。
- 支持列表刷新、删除、清空、定位占位、拾取占位、路径选择占位。
- 生成明细材料预览数据。
- 生成综合材料 MTO 汇总数据。
- 将预览后的 `exportRows` 写出到文件。

### `src_pml/forms/nakimaterialpreview.pmlfrm`

明细材料预览 Form：`!!nakimaterialpreview`。

主要职责：

- 显示 `SITE`、`PIPELINE`、`NAME`、`SIZE1`、`SIZE2`、`SCH1`、`SCH2`、`DESCRIPTION`、`GTYPE` 等明细列。
- 通过 `.matList` 显示明细材料行。
- 通过 `.pCount` 显示行数。
- 提供关闭按钮。

### `src_pml/forms/nakimaterialmtopreview.pmlfrm`

综合材料预览 Form：`!!nakimaterialmtopreview`。

主要职责：

- 显示 `DESCRIPTION`、`SIZE1`、`MTXX`、`NUM`、`GTYPE` 等汇总列。
- 通过 `.mtoList` 显示综合材料行。
- 通过 `.pCount` 显示行数。
- 提供关闭按钮。

## 3. `.pmlfnc` 文件作用

当前未发现实际 `.pmlfnc` 文件。

`src_pml/functions` 目录目前只有 `.gitkeep`，因此当前函数逻辑都写在 `.pmlfrm` 的 `define method` 内。

## 4. `.mac` 文件作用

当前未发现实际 `.mac` 文件。

`src_pml/macros` 目录目前只有 `.gitkeep`。当前材料预览和导出逻辑没有通过独立 Macro 文件承载。

## 5. 识别到的 Form、Gadget、Callback、Function

### Forms

| Form | 来源文件 | 作用 |
| --- | --- | --- |
| `!!nakimaterialexport` | `nakimaterialexport.pmlfrm` | 材料导出主窗口。 |
| `!!nakimaterialpreview` | `nakimaterialpreview.pmlfrm` | 明细材料预览窗口。 |
| `!!nakimaterialmtopreview` | `nakimaterialmtopreview.pmlfrm` | 综合材料 MTO 预览窗口。 |

### 主窗口成员变量

| Member | 类型 | 作用 |
| --- | --- | --- |
| `.branNames` | `ARRAY` | 保存待导出的 BRAN 名称。 |
| `.branZones` | `ARRAY` | 保存 BRAN 所属 ZONE 名称。 |
| `.branStatus` | `ARRAY` | 保存列表状态文本。 |
| `.exportRows` | `ARRAY` | 保存预览后待导出的 CSV 文本行。 |
| `.exportKind` | `STRING` | 标记当前导出数据类型，例如 `DETAIL` 或 `MTO`。 |

### 主窗口 Gadgets

| Gadget | 类型 | 作用 |
| --- | --- | --- |
| `.mFile` / `.mFunc` / `.mLog` / `.mOption` / `.mHelp` | `paragraph` | 顶部菜单文本，占位显示。 |
| `.bAdd` | `button` | 添加当前对象下 BRAN。 |
| `.bDelete` | `button` | 删除列表选中项。 |
| `.bClear` | `button` | 清空列表。 |
| `.bLocate` | `button` | 定位列表选中项，目前主要输出选择文本。 |
| `.bPick` | `button` | 拾取功能占位。 |
| `.bGetCE` | `button` | 获取当前 CE，对应添加当前对象下 BRAN。 |
| `.fObjects` | `frame` | 出料对象区域。 |
| `.hPipe` / `.hZone` / `.hStatus` | `paragraph` | 列表表头。 |
| `.pipeList` | `list` | 显示待导出 BRAN 列表。 |
| `.fSetting` | `frame` | 材料导出设置区域。 |
| `.oTpl` | `option` | 报表模板选项，当前只初始化，未见实际参与导出。 |
| `.oLevel` | `option` | 材料等级选项，当前只初始化，未见实际参与导出。 |
| `.oRange` | `option` | 导出范围选项，当前只初始化，未见实际参与导出。 |
| `.tPath` | `text` | 输出路径。 |
| `.bPath` | `button` | 路径选择按钮，目前为占位逻辑。 |
| `.tFile` | `text` | 输出文件名。 |
| `.bPreview` | `button` | 生成明细材料预览。 |
| `.bmto` | `button` | 生成综合材料预览。 |
| `.bExport` | `button` | 导出当前预览数据。 |
| `.bClose` | `button` | 关闭主窗口。 |

### 预览窗口 Gadgets

| Form | Gadget | 类型 | 作用 |
| --- | --- | --- | --- |
| `!!nakimaterialpreview` | `.matList` | `list` | 显示明细材料预览行。 |
| `!!nakimaterialpreview` | `.pCount` | `paragraph` | 显示明细行数。 |
| `!!nakimaterialpreview` | `.bClose` | `button` | 隐藏预览窗口。 |
| `!!nakimaterialmtopreview` | `.mtoList` | `list` | 显示综合材料汇总行。 |
| `!!nakimaterialmtopreview` | `.pCount` | `paragraph` | 显示汇总行数。 |
| `!!nakimaterialmtopreview` | `.bClose` | `button` | 隐藏预览窗口。 |

### Callbacks

| Gadget | Callback | 作用 |
| --- | --- | --- |
| `.bAdd` | `!this.addCurrentPipe()` | 添加当前对象下 BRAN。 |
| `.bGetCE` | `!this.addCurrentPipe()` | 添加当前对象下 BRAN。 |
| `.bDelete` | `!this.deletePipe()` | 删除选中项。 |
| `.bClear` | `!this.clearPipe()` | 清空列表。 |
| `.bLocate` | `!this.locatePipe()` | 定位或输出当前选择。 |
| `.bPick` | `!this.pickPipe()` | 拾取功能占位。 |
| `.bPreview` | `!this.previewReport()` | 生成明细预览。 |
| `.bmto` | `!this.previewMTO()` | 生成综合材料预览。 |
| `.bExport` | `!this.exportReport()` | 导出当前预览数据。 |
| `.bPath` | `!this.selectPath()` | 路径选择占位。 |
| `.bClose` | `!this.closeForm()` | 关闭主窗口。 |
| 预览窗口 `.bClose` | `!this.hide()` | 隐藏预览窗口。 |

### Functions / Methods

| Method | 来源文件 | 作用 |
| --- | --- | --- |
| `.nakimaterialexport()` | `nakimaterialexport.pmlfrm` | 初始化主窗口、回调、选项和默认路径。 |
| `.addCurrentPipe()` | `nakimaterialexport.pmlfrm` | 从当前 CE 收集 BRAN，并加入内部数组。 |
| `.refreshPipeList()` | `nakimaterialexport.pmlfrm` | 将内部 BRAN 数组刷新到 `.pipeList`。 |
| `.deletePipe()` | `nakimaterialexport.pmlfrm` | 删除界面列表选中项。 |
| `.clearPipe()` | `nakimaterialexport.pmlfrm` | 清空内部 BRAN 数组和列表显示。 |
| `.locatePipe()` | `nakimaterialexport.pmlfrm` | 读取当前列表选择并输出。 |
| `.pickPipe()` | `nakimaterialexport.pmlfrm` | 拾取功能占位。 |
| `.selectPath()` | `nakimaterialexport.pmlfrm` | 路径选择功能占位。 |
| `.previewReport()` | `nakimaterialexport.pmlfrm` | 收集明细材料，打开明细预览窗口，保存明细导出行。 |
| `.previewMTO()` | `nakimaterialexport.pmlfrm` | 收集并合并综合材料，打开 MTO 预览窗口，保存汇总导出行。 |
| `.closeForm()` | `nakimaterialexport.pmlfrm` | 隐藏主窗口。 |
| `.exportReport()` | `nakimaterialexport.pmlfrm` | 将当前 `exportRows` 写出到目标文件。 |
| `.nakimaterialpreview()` | `nakimaterialpreview.pmlfrm` | 初始化明细预览窗口。 |
| `.nakimaterialmtopreview()` | `nakimaterialmtopreview.pmlfrm` | 初始化综合材料预览窗口。 |

## 6. 材料导出、预览、Excel/CSV 导出相关函数

### `.previewReport()`

明细材料预览函数。

当前逻辑：

- 检查 `.branNames` 是否为空。
- 遍历 `.branNames` 中的每个 BRAN。
- 对每个 BRAN 收集以下类型：
  - `TUBI`
  - `ELBO`
  - `BEND`
  - `TEE`
  - `REDU`
  - `VALV`
  - `FLAN`
  - `GASK`
  - `OLET`
  - `INST`
  - `ATTA`
  - `PCOM`
- 读取材料属性：
  - `TYPE`
  - `NAME`
  - `PARA1`
  - `DTXR`
  - `MTXX`
  - `TAG`
  - `LTLEN`
- `TUBI` 使用 `LTLEN` 作为数量。
- 非 `TUBI` 默认数量为 `1`。
- 写入明细预览行 `.matList.Dtext`。
- 保存 CSV 文本行到 `!this.exportRows`。
- 设置 `!this.exportKind = 'DETAIL'`。

### `.previewMTO()`

综合材料 MTO 预览函数。

当前逻辑：

- 检查 `.branNames` 是否为空。
- 遍历 `.branNames` 中的每个 BRAN。
- 对每个 BRAN 收集同一组材料类型。
- 读取 `TYPE`、`NAME`、`PARA1`、`DTXR`、`MTXX`。
- 使用描述字段作为合并 KEY；描述为空时尝试使用类型和名称组合。
- `TUBI` 读取 `LTLEN` 并通过 `.Real()` 转换后累加。
- 非 `TUBI` 默认按 `1.0` 累加。
- 生成 MTO 预览行 `.mtoList.Dtext`。
- 保存 CSV 文本行到 `!this.exportRows`。
- 设置 `!this.exportKind = 'MTO'`。

### `.exportReport()`

导出函数。

当前逻辑：

- 检查 `!this.exportRows` 是否已有预览数据。
- 读取 `.tPath.val` 作为输出目录。
- 读取 `.tFile.val` 作为输出文件名。
- 拼接完整文件名。
- 使用 `object FILE(!fullName)` 创建文件对象。
- 使用 `WriteFile('OVERWRITE', !this.exportRows)` 写出当前预览行。

注意：当前默认文件名为 `Material_List.xlsx`，但写出内容是逗号分隔文本行，不是真正的 Excel `.xlsx` 文件结构。更准确地说，目前实现更接近 CSV 导出。

## 7. 当前数据流

### 主窗口初始化

1. 加载 `!!nakimaterialexport`。
2. 执行 `.nakimaterialexport()`。
3. 初始化按钮 Callback。
4. 初始化 `.exportRows`、`.exportKind`。
5. 初始化模板、材料等级、导出范围选项。
6. 设置默认输出路径和文件名。
7. 初始化 BRAN 内部数组和 `.pipeList`。

### 添加导出对象

1. 用户点击“添加”或“获取当前”。
2. 触发 `.addCurrentPipe()`。
3. 保存当前 CE。
4. 读取当前对象 `NAME` 和 `TYPE`。
5. 尝试 `coll all bran for 当前对象`。
6. 如果当前对象本身是 `BRAN`，则手动加入。
7. 如果当前对象是 BRAN 下的组件，则尝试通过 `bran` 切换到所属 BRAN。
8. 对收集到的 BRAN 去重。
9. 将 BRAN 名称、ZONE 名称、状态写入 `.branNames`、`.branZones`、`.branStatus`。
10. 调用 `.refreshPipeList()` 更新 `.pipeList`。
11. 恢复原 CE。

### 明细材料预览

1. 用户点击“预览”。
2. 触发 `.previewReport()`。
3. 检查 BRAN 列表是否为空。
4. 遍历每个 BRAN。
5. 遍历材料对象类型。
6. 对每个类型执行 `coll all 类型 for BRAN`。
7. 进入每个材料对象，读取属性和层级信息。
8. `TUBI` 按 `LTLEN` 取数量，其他材料按 `1`。
9. 生成界面显示行。
10. 生成 CSV 导出行。
11. 显示 `!!nakimaterialpreview`。
12. 写入 `!!nakimaterialpreview.matList.Dtext`。
13. 更新 `!!nakimaterialpreview.pCount.val`。
14. 保存 `!this.exportRows`。
15. 设置 `!this.exportKind = 'DETAIL'`。
16. 恢复原 CE。

### 综合材料预览

1. 用户点击“综合材料”。
2. 触发 `.previewMTO()`。
3. 检查 BRAN 列表是否为空。
4. 遍历每个 BRAN。
5. 遍历材料对象类型。
6. 对每个类型执行 `coll all 类型 for BRAN`。
7. 读取材料属性。
8. 生成合并 KEY。
9. `TUBI` 读取 `LTLEN` 并转换为 REAL 后累加。
10. 非 `TUBI` 按 `1.0` 累加。
11. 将相同 KEY 的材料数量合并。
12. 生成 MTO 显示行。
13. 生成 MTO CSV 导出行。
14. 显示 `!!nakimaterialmtopreview`。
15. 写入 `!!nakimaterialmtopreview.mtoList.Dtext`。
16. 更新 `!!nakimaterialmtopreview.pCount.val`。
17. 保存 `!this.exportRows`。
18. 设置 `!this.exportKind = 'MTO'`。
19. 恢复原 CE。

### 文件导出

1. 用户点击“一键导出”。
2. 触发 `.exportReport()`。
3. 检查是否已有 `!this.exportRows`。
4. 读取输出路径 `.tPath.val`。
5. 读取输出文件名 `.tFile.val`。
6. 如果文件名为空，则根据 `exportKind` 选择默认文件名。
7. 拼接完整路径。
8. 创建 `FILE` 对象。
9. 调用 `WriteFile('OVERWRITE', !this.exportRows)` 写出。
10. 输出导出成功或失败日志。

## 8. 潜在风险点

### 语法和结构风险

- `nakimaterialexport.pmlfrm` 中 `.clearPipe()` 后疑似出现额外 `endmethod`，可能导致 Form 加载或后续 method 定义异常。需要在 PDMS 12.0 SP6 中实机确认。
- `.pickPipe()` 和 `.selectPath()` 使用 `!this.pLog.val`，但当前 Form 没有定义 `.pLog` Gadget。点击相关按钮可能报错。
- 多处 `handle ANY` 的包围范围需要实机确认是否符合 PDMS 12.0 SP6 的 PML 语法行为。

### 逻辑风险

- `.deletePipe()` 当前只删除 `.pipeList.Dtext`，没有同步删除 `.branNames`、`.branZones`、`.branStatus` 和 `.pipeList.Rtext`。界面删除后，后续预览和导出可能仍使用旧后台数据。
- `.exportReport()` 中多个空值判断方向看起来可疑，例如 `if (!this.exportRows.Size() eq 0)`、`if (!outPath eq '')`、`if (!outFile eq '')`。需要结合 PML 语法确认实际判断含义。
- `.previewMTO()` 中生成 CSV 行时使用 `!mto2ShowQtyText2`，但前面定义的是 `!mto2ShowQtyText`，可能导致导出数量为空或运行报错。
- `.previewMTO()` 注释写“DTXR 为空时，用 类型+名称”，但当前条件 `if (!mto2Key eq '') then` 看起来像在非空时替换 KEY。需要确认是否与预期相反。
- `.previewReport()` 和 `.previewMTO()` 都包含 `PCOM`，源码注释也提示可能重复统计，需要用真实模型核对。

### 数据和导出风险

- 默认文件名是 `.xlsx`，但实际使用 `WriteFile` 写出 CSV 文本行，不是真正 Excel 文件。
- CSV 字段没有转义。`DESCRIPTION`、`MTXX`、`TAG`、`NAME` 等字段如果包含逗号、双引号、换行，Excel/CSV 打开时可能错列。
- 输出目录没有看到创建逻辑。如果 `C:\PDMS_Export\Material` 不存在，导出可能失败。
- 中文路径、空格路径、权限受限路径没有专门处理。
- `WriteFile('OVERWRITE', ...)` 会覆盖同名文件，当前没有备份或确认机制。

### PDMS 兼容风险

- `object FILE(!fullName)`、`WriteFile('OVERWRITE', array)`、`.Real()`、`.Unset()`、`coll all $!etype for $!branName` 在 PDMS 12.0 SP6 下需要手册或实机确认。
- 当前使用 `TUBI` 和 `LTLEN`，符合项目规则方向，但仍需确认不同等级、不同管段对象的 `LTLEN` 是否稳定可读。

## 9. 后续建议检查点

建议优先检查以下内容：

1. 在 PDMS 12.0 SP6 中加载三个 `.pmlfrm`，确认是否存在语法错误，重点检查 `endmethod` 数量和 `handle ANY` 范围。
2. 点击“拾取”和路径按钮，验证 `.pLog` 未定义是否会报错。
3. 对 `.deletePipe()` 做手工验证：删除列表项后再预览，确认后台数组是否仍包含已删除 BRAN。
4. 点击“预览”，使用包含 `TUBI`、弯头、阀门、法兰、垫片的真实 BRAN 核对明细行数和字段。
5. 点击“综合材料”，核对 `TUBI` 是否按 `LTLEN` 累加，而不是按数量计数。
6. 对 MTO 导出检查 `NUM` 列是否为空，重点验证 `!mto2ShowQtyText2` 变量问题。
7. 用包含逗号、中文、空格、特殊字符的 `DTXR` 或 `MTXX` 测试 CSV 是否错列。
8. 将默认输出文件名改为 `.csv` 或实现真正 `.xlsx` 前，先明确当前导出格式需求。
9. 测试输出路径不存在、中文路径、空格路径、无权限路径时的错误提示。
10. 核对 `PCOM` 是否会与其他材料对象重复统计。
11. 明确 `.oTpl`、`.oLevel`、`.oRange` 是否需要真正参与导出逻辑；目前它们主要是界面选项初始化。
12. 如果后续要迁移到 C#/.NET，应先保留当前 PML 可运行版本，并用测试用例固定明细导出和 MTO 汇总结果。
