<!-- provenance: verbatim slice of 智元平台开发说明文档.md [10650-10740] sha256:00a5954a65aa -->
<!-- 一次性抽取快照；本仓不含生成器，正文可直接编辑修订。 -->
<!-- 已在切片之外新增：§10.2 B20（聚合查询参数与语义缺口）、§10.4「脚本类」中的 AggregateQueryList 检查项与「明细对象经主对象更新」检查项（乐享 [PL-306]，2026-11-22）、§10.4「脚本类」的「写法尺度」检查项（2026-11-30）。新增段不属上述源文档行区间。 -->

# 风险控制：A 级冲突／B 级缺口／C 级不一致／交付前检查清单（§10）

> **原始出处**：`智元平台开发说明文档.md` 第 10650–10740 行（全文共 10829 行）。
> **内容取自上述来源，已作脱敏改写**（客户名称、租户 ID、租户实测的自定义字段/脚本名与记录 ID 均替换为占位或通用名；契约与证据等级未改）。引用其中任何契约前，请遵守文中的证据等级标注（⚠️ 文档矛盾 / 🕳️ 文档缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部文档）。
> 定位与排查入口见技能根目录 `SKILL.md`；产品定义请走 `qiqi-product-knowledge`（乐享）。

---

## 10. 风险控制：文档缺口、矛盾清单与检查清单

> **本章的目的是让后续 agent 不踩「官方文档自相矛盾」的坑。** 所有条目均为官方文档中实际存在的冲突/缺失，**未经实测不得自行选定一种写法**。

### 10.1 A 级：会直接导致代码运行错误（写代码前必须实测）

| # | 冲突 | 详情 | 建议 |
| --- | --- | --- | --- |
| A1 | **`qiqi.ui.message` 方法名** | 模块文档：`show` / `showWarning` / `showSuccess` / `showError` / `clearMessage`；示例：`.warning()` / `.success()` / `.error()` | 🔬 **两种都试**，或改用 `qiqi.ui.dialog.alert` 规避 |
| A2 | **`qiqi.ui.dialog.confirm` 参数名** | 模块文档：`message`；示例：`content` | 🔬 实测 |
| A3 | **`addToolbarButton` 是否存在** | 知识库 2023-07-15 条目提到；List API 文档**完全没有**该 API，只有 `getToolbar().addButton(opts)` | 🔬 用 `getToolbar().addButton()` |
| A4 | **`qiqi.builder` 入口函数名** | 三种：`createFormDialogBuilder` / `createDialogBuilder` / `createDialogFormBuilder` | 🔬 逐个试；`options` 内容也未文档化 |
| A5 | **`PageInitContext` 取页面上下文** | 接口无 `getPageContext()`，但 3 个示例在用；另有 `ctx.getCurrentContext()` | 🔬 实测 |
| A6 | **`IDetailToolBar.addButton` 签名** | 单参数返回对象 vs 可变参数返回 void，**同一文档内两套** | 🔬 实测 |
| A7 | **`sourceBillTypeOnSelected` 命名** | 三套：`sourceBillTypeOnSelected` / `onSourceBillTypeOnSelected` / 旧名 `onSourceBillTypeSelected` | 🔬 实测 |
| A8 | **`RowActionBar.getButton` 参数个数** | API 表 `getButton(key)` 一个参数 vs `getRowButton(key, rowIndex)` vs 示例 `getButton(key, rowIndex)` | 🔬 实测 |
| A9 | **`listOnSelectedRowsChanged` 命名** | 示例页误写 `listOnRowSelectedChanged` | 用**正式名** `listOnSelectedRowsChanged` |
| A10 | **`Attachment_SetActionDisabled` 参数名** | 参数表 `disabled` vs 示例 `value` | 🔬 实测 |
| A11 | **「取价控制」类命令参数形态** | 参数表为对象 vs 示例传裸布尔/裸函数 | 🔬 实测 |
| A12 | **`isCombinedMode`（JSF 邮件）** | 知识库 2025-10-13 明确记载；**在线 JSF 文档全文检索零命中**（含 `combinedMode`、`合并模式`），`emailTo` 的 `data` 只有 13 个已文档化字段 | 🔬 **知识库说存在，文档未列**。以实际系统为准 |
| A13 | **表单「保存前」入口点名字** | 入口点表（配套的 `form-api.md` §5.2）写 `formBeforeSave`，`global-api.md` 的编译态位置表并列 `formBeforeSave` / `formOnBeforeSave`，而**官方示例页清一色写 `thisApp.onBeforeSave`**；`onBeforeSave` 原不在入口点表内 | 📌 **实测以 `thisApp.onBeforeSave` 为准**（2026-11-26 生产租户：`isRelease=true` 的一条校验脚本即写作 `thisApp.onBeforeSave = async (ctx) => {...}`，已发布生效）。同一脚本内两种写法只保留一个；`ctx.getEventArgs().cancel()` 在该入口点可阻断保存 |

### 10.2 B 级：文档缺口（官方未说明，禁止臆造）

| # | 缺口 | 说明 |
| --- | --- | --- |
| B1 | **`where` 的 `criteria` 结构类型** | Form API 原文在「因此推出 criteria 结构的类型。」处**直接截断** |
| B2 | **`RowNode.editFlag` 枚举值** | 被截断为 `'add' |` |
| B3 | **`SubGridChangedContext.op` 第三种取值** | 声称有三种类型，只列出 `add` / `remove` |
| B4 | **`DialogOnConfirmContext` / `DialogOnCancelContext` 字段** | **无任何字段表**，仅一句 `getEventArgs.cancel()` |
| B5 | **`form.validate()` / `addValidator` / `getEntitySerialNumber`** | 仅在示例出现，**无正式签名** |
| B6 | **`FieldNode.parent`** | 未入 API 表但示例依赖 |
| B7 | **`BillStatus` 枚举完整清单** | 全文档只出现 `BillStatus.approving` 一个值 |
| B8 | **`FieldType` 缺 `TextArea`** | 表中无，但多处示例在用；且**大小写不一致**（`*Amount` vs `"Amount"`、`*Select` vs `'select'`） |
| B9 | **`addField` 的 `source` 参数** | 参数表只有 `id`/`title`/`type`，示例广泛用 `readonly`/`hidden`/`width`/`placeholder`/`options`/`style` |
| B10 | **`addSubGrid` 的 `id` vs `fieldName`** | 参数表写 `id`，示例写 `fieldName` |
| B11 | **UI 侧「自定义页面」创建/发布流程** | **完全未覆盖**，仅有 `qiqi.page.openVPage` 打开入口 |
| B12 | **`ButtonOptions.icon`** | 定义表无此项，示例在用 |
| B13 | **`clickCtx.getCurrent()`** | 未定义方法，示例在用 |
| B14 | **`row.masterRowNode.id` / `row.billFullStatusObject.id`** | `id` 不在属性表中 |
| B15 | **`builder.load(options)` 与 `open(options)` 的关系** | 高度重叠但**未说明** —— 最高优先核实项 |
| B16 | **「仅支持流程调用」的边界** | 主页面称 backend 仅支持流程调用，但案例文档出现「前端触发」「定时触发」，且函数形态不同 |
| B17 | **`@backend/` 引用公共后端脚本的规则** | **在线文档通篇未记载**（jsf-dev / backend-sdk / http / util / date-math 零命中）；**客开内部飞书文档有**（《后端脚本import引用（11月班车上线）》，2025-11-04），语法为 `import xxx from '@backend/脚本名称'`，并明确**行末必须加分号**（§8.5.1）。**实测已解答**：支持连续多条 `import`、编译期按名内联、别名可自取。**仍未说明**：是否支持具名导入、相对/绝对路径、大小写敏感性、多级引用（A→B→C）、迁移（§2.16）时引用关系是否自动携带、被引用脚本改名/停用后的报错形态 |
| B18 | **`unapprove`（未声明的第 10 个后端函数）** | 官方 §8.6 明确列「支持以下函数」共 **9 个**，**不含** `unapprove`；但实测编译产物（测试租户 `TestJsfD` 调试态）的解构列表中出现 `unapprove`。**签名、参数、返回值、语义、适用场景、注入范围全部未知** —— 不得按函数名臆测为「弃审」（§14.4、§8.5.1） |
| B19 | **「行末必须加分号」的确切触发条件** | 飞书文档明确要求加分号；但实测编译产物中 `return 222`（无分号）通过了编译，说明 **ASI 仍生效**。**「何时会因缺分号报错」未被解释**。稳妥做法：一律加分号（§8.5.1） |
| B20 | **聚合查询（group by）的参数与语义官方零记载** | `AggregateQueryList` / `AggregateQueryOne` / `havingStr` / `isGroup` 在 `jsf-dev`、`backend-sdk` 及乐享 `[PL-306]` 中**均无数值级记载**（`[PL-306]` 只有一句「`AggregateQueryList` 聚合查询（分组汇总）」）。唯一来源是客开内部 wiki《浏览器Gql查询》（2026-10-20），但**该文示例存在语法错误**（`sorts` 被误写进 `criteriaStr` 字符串内部，原样执行报 `Invalid Syntax`）。**实测已解答**：参数集、`aggr(expr, isGroup)` 写法、`havingStr` 基本运算符、分页语义（**不传 `maxResult` 返回全部分组**）、NULL 分组、`isDeleted` 口径、别名限制、BigDecimal 零值，见 §8.6.1。**仍未说明**：`maxResult` 是否存在硬上限、`havingStr` 支持的运算符全集（`in`/`like`/`between`/子查询）、聚合是否走数据权限、聚合内可否用子查询、多度量间 NULL 的聚合语义 |

### 10.3 C 级：官方文档内部不一致（不影响可运行性，但影响理解）

| # | 问题 |
| --- | --- |
| C1 | 子表列能否隐藏：`setColumnVisible` 存在 vs 示例页写「目前还不能通过 API 隐藏子表的列」 |
| C2 | `List Context` 示例标题写「添加行按钮」却调 `getToolbar()` |
| C3 | `Page Context` 示例用 `ctx.getListContext().getActionBar()`，但 `getActionBar` 不是 `ListContext` 的方法 |
| C4 | 示例自身语法错误（缺逗号、未声明变量、`row.getField('price') = 100`、`wdith` 拼写、重复 `id: "businessDate"`、`direction: "row"` 不在合法枚举内） |
| C5 | 原文笔误：`sorts.isDesending`、`update`/`remove` 参数表把 objectType 说明写成「新增对象名」、`emailTo.messageTmplId` 类型写作 `boolean`、`qiqi.dayjs.isBetween` 签名只有两个日期参数、`qiqi.util.floor(4.006, 2)` 示例结果写作 `4`、`qiqi.util.sum` 类型列写作 `Number`、`qiqi.format` 的 `"g"`/`"G"` 示例误写为 `"F"`、`qiqi.math.abs` 注释 `//5` 应为 `//1` |

### 10.4 交付前检查清单

**环境类**
- [ ] 租户已购买「企企智元」，「租户权益」可见
- [ ] 操作用户已授权「开发者」角色
- [ ] 已切换到开发者环境

**配置类**
- [ ] 已走完 §4.1 决策树，确认**配置项确实无法满足**才写脚本
- [ ] 目标对象/数据项用 **API 名称**（非显示名）；选项值用 `API名称.选项值编码`
- [ ] 多组织下已设置主组织职能（单据）/ 使用与创建组织职能（档案）
- [ ] 自定义档案的场景**没有用到后端脚本**（不支持）

**脚本类**
- [ ] 运行时机（新增或编辑 / 新增 / 编辑 / 查看）与需求匹配
- [ ] 入口点名称正确（尤其是 §10.1 列出的命名冲突项）
- [ ] 字段状态控制用**属性赋值**（`field.disabled = true`），不是 `setReadOnly`
- [ ] 关联字段赋值用 `selectUnique` / `selectOne`
- [ ] **复用逻辑走「公共后端脚本 + `import x from '@backend/<脚本名称>'`」**；被引用脚本**已 `return`**（值或函数均可，**无 `return` 则不可用**）、已发布（§8.5.1）
- [ ] **用了 `@backend/` 引用的脚本，行末已加分号**（官方格式要求，§8.5.1）
- [ ] **首次在新租户使用 `@backend/` 引用前，已用最小样例验证该租户支持**（§8.5.1 落地建议）
- [ ] 用到 `AggregateQueryList` 时已显式写 `maxResult`（**不写会返回全部分组**），且每个分组列都带 `isGroup: true`（§8.6.1）
- [ ] **明细（子表）行的增删改经主对象 `update` ＋ 子表行 `editFlag`（`add`/`update`/`delete`）；脚本中无以明细对象为 `objectType` 的 `create`/`update`/`remove` 或批量调用**（乐享 `[PL-306]`，§8.4）
- [ ] 用到了 §10.1 中 A 级冲突项 → **已实测确认**
- [ ] **写法尺度已自查**（`SKILL.md` §脚本写法尺度）：无「单调用且 ≤10 行」的函数、无「只 `return` 一个配置值」的纯转发函数；配置区无平台固定契约（`editFlag` 取值、端点方法与路径、日期格式开关），每个键都能回答「谁会改它」
- [ ] **脚本已「发布」** ⚠️ 最高频失败原因

**安全类**
- [ ] 不能绕过的业务约束放在**后端脚本**或**后端校验规则**（唯一性检查/约束条件/有效性检查）
- [ ] 前端脚本未承担安全边界

**验证类**
- [ ] 新增态、编辑态、查看态**分别**验证（按运行时机）
- [ ] 子表场景（增行/删行/复制行/行初始化）已覆盖
- [ ] 驳回/阻断路径已验证（`cancel()` / `status:'error'`）
- [ ] 移动端场景已确认（若涉及，注意前端脚本/富文本/明细参照的移动端限制）

---
