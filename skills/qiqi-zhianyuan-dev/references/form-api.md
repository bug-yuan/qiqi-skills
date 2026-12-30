<!-- provenance: verbatim slice of 智元平台开发说明文档.md [748-1943] sha256:49542a390d91 -->
<!-- 一次性抽取快照；本仓不含生成器，正文可直接编辑修订。 -->
<!-- 已在切片之外新增：§5.6 类型表中 AggregateParams 的缺口标注与指向 §8.6.1 的分组查询路径。 -->

# Form API 完整参考（表单前端脚本，§5）

> **原始出处**：`智元平台开发说明文档.md` 第 748–1943 行（全文共 10829 行）。
> **官方切片为逐字副本，未作改写**；切片之外新增的 📌 实测段落已脱敏（客户名与租户自定义对象/字段/脚本名换为占位）。引用其中任何契约前，请遵守文中的证据等级标注（⚠️ 文档矛盾 / 🕳️ 文档缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部文档）。
> 定位与排查入口见技能根目录 `SKILL.md`；产品定义请走 `qiqi-product-knowledge`（乐享）。

---

## 5. Form API — 表单前端脚本

> 来源：`http://front.openapi.77hub.com/client/docs/Form API/intro`（及 Form API Reference 全树）
> 本章由 `/client/docs/Form API/**` 全部页面（含 Context、Examples、Business API）整理。
> ⚠️ 标注处为官方文档**自相矛盾**或**未说明**，详见 §10。

### 5.1 概述与脚本注册模型

Client API 是**与企企管理系统集成的在线脚本语言**，采用 **JavaScript**。官方定位（来源: `Form API__intro.md`）：

> *在 脚本编写时，整个数据库层是被高度抽象的，你不需要了解数据库相关技能，只需要通过表单和字段就可以完成编程。*
> *在一个模型驱动的应用形式中，客户端脚本**不应该是**应用自定义业务流程逻辑的首选方案……在发现「自定义规则」不能满足用户业务需求的时候……客户端脚本提供了一种强大的方法来扩展应用程序的行为。*

**注册方式**：把 JavaScript 代码附加到表单事件的「响应」上，通过给全局 `thisApp` 对象**赋值**来注册入口点：

```javascript
thisApp.formOnLoad = async (ctx) => {
  qiqi.ui.dialog.alert('Hello, world!');
};
```

**Hello World 完整流程**（来源: `summary__started.md`）：
1. 在「客户」对象的前端脚本中新建脚本，**运行时机选「新增或编辑」**。
2. 敲入上面的代码。
3. **保存**（5 秒自动保存 / Ctrl+S）。
4. ⚠️ **别忘了「发布」**。
5. 进入客户列表 → 新增客户 → 进表单后会弹出 `Hello, world!`。

#### 5.1.1 一个对象下的多条脚本：**互不覆盖**（📌 已定论，不必再实测）

**结论**：同一对象（表单或列表）可以建**多条**前端脚本，**每条已发布脚本各产生一个独立的 `scriptN` 对象**（`script0`、`script1`……），平台按名收集全部已发布脚本的入口点一起执行 —— **不是「后写的覆盖先写的」**。

证据：

- 编译产物形态（`list-api.md` §2.2）：`const script0 = {}; (function(thisApp){...})(script0);`，且每个已发布脚本在产物里各自编号（`/* AddOrUpdate */` 注释分隔）。见 `list-api.md` §1.4「一个列表对象下可以编写多个脚本……所有已发布脚本的入口点会被合并到同一个编译产物中执行」。
- 📌 **租户实测（2026-11-26 生产租户，17 条已发布前端脚本逐个解析 `thisApp.xxx =`）** —— **同一对象、同一入口点被多条已发布脚本同时定义**的实例确实存在：

  | 对象 | 入口点 | 同时定义它的已发布脚本 |
  | --- | --- | --- |
  | `Project` | `formOnLoad` | 项目名称不能含中文 / 项目编码自动生成 / 新增按项目分类带出服务范围（**3 条**） |
  | `Project` | `fieldOnChanged` | 项目名称不能含中文 / 新增按项目分类带出服务范围（2 条） |
  | `<自定义单据A>` | `formOnLoad` | 申请人为当前用户 / 计算时长 |
  | `<自定义单据B>` | `formOnLoad` | 根据选择的来源单带出表头和表体 / 查看状态处理字段 |
  | `<自定义单据C>` | `fieldOnChanged` | 获得选项集对应可用值（另一条校验类脚本走 `onBeforeSave`，两入口点并存） |

  若「后发布覆盖先发布」，上述对象的 `formOnLoad` 只会剩最后一条 —— 现实中三条都在跑。

因此：**同一入口点分散写在多条脚本里是安全的**，不需要为了「避免覆盖」把逻辑硬塞进同一个脚本。唯一要守的是**同一入口点在多条脚本间的执行顺序不做保证**（上面 `Project` 的 3 条 `formOnLoad` 谁先谁后无文档依据）—— 有先后依赖的逻辑（如「先算再校验」）**必须写进同一条脚本内**，或通过 `ctx.setSharedVariable` / 幂等判断规避顺序依赖。`list-api.md` §「未闭环项」里那句「跨脚本文件的可见性文档未明确」指的是**变量作用域**（`script0`/`script1` 之间不共享局部变量），**不是入口点覆盖**。

### 5.2 入口点（entry point）

> 这是写 Form 脚本时最核心的表。**签名、触发时机、返回值语义必须准确。**

| 入口点 | 触发时机 | 上下文类型 | 返回语义 |
| --- | --- | --- | --- |
| `formOnInit` | 表单初始化 | `ExecutionContext` | 见下方 |
| `formOnLoad` | 页面完成加载**或表单重置**时 | `ExecutionContext` | 支持 `async` |
| `fieldOnChanged` | 用户或客户端调用**更改字段**时 | `FieldChangedContext` | 见 5.4 |
| `subGridOnChanged` | 子表**新增行、插入行或删除行后** | `SubGridChangedContext` | 见 5.4 |
| `subGridRowOnInit` | 子表行**第一次初始化**时 | `SubGridRowOnInitContext` | 见 5.4 |
| `subGridRowBeforeCopy` | 子表行**复制前** | `SubGridRowBeforeCopyContext` | 见 5.4 |
| `subGridRowBeforeDelete` | 子表行**删除前** | `SubGridRowBeforeDeleteContext` | 见 5.4 |
| `formBeforeSave` / **`onBeforeSave`** | 表单**保存前** | `BeforeSaveContext` | 见 5.4 |
| `onSave` | 保存记录时（按下「提交」或「保存」之后，**但在提交表单之前**） | `OnSaveContext` | 支持 `async` |
| `sourceBeforeAppend` | 选单/追加来源数据前 | — | 见 5.4 |
| `sourceBillTypeOnSelected` | 来源单据类型被选择时 | — | ⚠️ 命名有 3 套写法，见 §10 |
| `onAIEntryRecognized` | AI 录单**识别后、填充前** | — | 修正 `currentCtx.data` |
| `onAIEntryFormFilled` | AI 录单**填充后** | — | 读表单 |

> 📌 **补充（2026-11-26 生产租户实测）**：官方示例页清一色写 **`thisApp.onBeforeSave`** 而不是 `formBeforeSave`，且**已在生产租户正常运行**（一条已发布的保存前校验脚本）。本表原本只列 `formBeforeSave`，实为同一入口点的两种写法（详见 §10.1 A13）。**写新脚本用 `thisApp.onBeforeSave`**，`ctx.getEventArgs().cancel()` 可阻断保存。

**官方入口点原型**（来源: `summary__started.md`）：

```javascript
thisApp.formOnLoad = async (ctx) => { ... }
thisApp.fieldOnChanged = async(ctx) => { ... }
thisApp.subGridOnChanged = async(ctx) => { ... }
thisApp.subGridRowOnInit = async(ctx) => { ... }
thisApp.onSave = async(ctx) => { ... }
```

> 🔬 **同步/异步契约**：`formOnLoad` 与 `onSave` 是**异步（被 await）**入口点；`fieldOnChanged`、`subGridOnChanged`、`subGridRowOnInit` 官方示例虽写 `async`，但从编译产物看**不被 await**。这意味着在这些入口点里做异步取数后赋值，可能需要自己处理时序。**以实测为准。**

### 5.3 上下文对象（Context）

**`ExecutionContext`**（所有入口点通用的执行上下文，来源: `Form API__Form API Reference__Context__Execution Context.md`）：

| 成员 | 说明 |
| --- | --- |
| `getCurrentContext()` | 获取当前事件上下文 |
| `getEventArgs()` | 获取事件参数（含 `cancel()`） |
| `setSharedVariable(key, value)` | 设置共享变量 |
| `getSharedVariable(key)` | 读取共享变量 |

**`FormContext`**：表单上下文，用于访问表单节点（`getField`、表单级操作）。

**`PageContext`**（表单侧）：提供 `getActionBar()`、`getToolBar()`、`graphql`、`getPassParams()` 等页面级能力。

其余上下文：`FieldChangedContext`、`SubGridChangedContext`、`SubGridRowOnInitContext`、`SubGridRowBeforeCopyContext`、`SubGridRowBeforeDeleteContext`、`BeforeSaveContext`、`OnSaveContext`。各字段明细见对应 `Context/*.md`。

### 5.4 返回值与「取消」语义

**三种取消/阻断机制**（来源: `Form API__Form API Reference__Client-side Events/*.md`）：

1. **`ctx.getEventArgs().cancel()`** —— 用于 `formBeforeSave`、`onSave`、`subGridRowBeforeDelete` 等**前置事件**，取消后操作被中止。
2. **抛出异常** —— 直接终止执行。
3. **回写 `currentField.value`** —— 在 `fieldOnChanged` 中撤销用户的输入（把值改回去）。

**校验类返回**：`fieldIsValid` / `form.validate()` / `setIsValid(valid, [message])` 等。

> ⚠️ **文档缺口**：`form.validate()`、`addValidator`、`getEntitySerialNumber` 仅出现在示例中，**无正式签名文档**。`FieldNode.parent` 未入 API 表但示例依赖。见 §10。

### 5.5 节点模型（Form Nodes）—— 操控字段与子表

> ⚠️ **最重要的一节。** 官方 API 表与实际用法差异较大，这里给出准确结论。

**节点层次**：`Node` → `FormNode` → `FieldNode` / `SubGridNode` → `RowNode`

**字段寻址的四种路径写法**（来源: `Form API__Form API Reference__Form Nodes.md` 及 Examples）：

| 写法 | 示例 | 说明 |
| --- | --- | --- |
| 按 API 名称取表头字段 | `form.getField('字段ApiName')` | 标准方式 |
| **点分路径（子表列）** | `reimburseTransports.cost` | 子表名.列名 |
| 业务命令风格 | `stages.planStartDate` | 与 `Commands.Common_SetMaxDate` 的 `path` 参数一致 |
| 行内取字段 | `row.getField('列名')` | 在子表行上操作 |

**⚠️ 状态控制用「属性赋值」，不是 `setXxx` 方法**（这是最容易写错的地方）：

```javascript
// 正确
field.value = 'xxx';
field.visible = false;
field.disabled = true;      // 「只读」对应 disabled，没有 readOnly
field.required = true;
```

**确实存在的 `set` 方法（仅这三个）**：
- `setIsValid(valid, [message])`
- `setColumnVisible(fieldName, isVisible)`
- `setForceWriteFields(fields)`

> ⚠️ **文档矛盾**：`setColumnVisible` 存在，但某个示例页写「目前还不能通过 API 隐藏子表的列」。见 §10。
> ⚠️ **关联字段赋值必须用 `selectUnique` / `selectOne`**，不能直接赋标量。

#### 5.5.1 选项（枚举）字段的读写 📌

> 官方 API 文档**没有专节讲选项字段**（🕳️ 文档缺口）。以下为客开口径 + 租户实测（2026-11-26 生产租户）。

**选项字段是「平台枚举/选项集」字段**（`ObjectField.type` 为文本/枚举、`enumType` 指向选项集，如 `<选项集编码>`）。它与「引用字段」是两类东西，**不要混用写法**：

| 字段类型 | 写入方式 | 值形态 |
| --- | --- | --- |
| **选项（枚举）字段** | `field.value = '<选项集编码>.<选项值编码>'` | 编码字符串，如 `'<选项集编码>.001'`、`'BillStatus.effective'` |
| 引用（参照/关联）字段 | `field.selectUnique({...})` / `field.selectOne({...})` | 见 §5.5 与下文示例 |

- **写**用「`API名称.选项值编码`」字符串，**不要**用显示名（「上午」），也不要传 `{id:...}` 嵌套对象（平台不支持，见 `[PL-161]` 脚本书写规范第 4 条）。
- 🔬 **读**的返回形态**官方无记载、本技能也未实测**：`form.getField('csXxx').value` 有可能是裸编码字符串，也有可能是对象（带 `value`/`id`/`title`）。**首次接入某选项字段时，先在调试态 `console.log` 打印一次真实值再定稿**；若要一次写对，按「字符串 / `{value}` / `{id}` / `{title}`」四形态兜底（这是零成本防御，不是已知结论）。
- 选项集的取值清单用 CLI 查：`qw data query values '<ObjectType>.<apiName>' --format json`（从返回候选中取选项值编码，形如 `<选项集编码>.001`；若字段名/输出形状随版本不同，以本机实际输出为准）。
- 选项字段的筛选/查询同样用编码字符串（`criteriaStr: "csXxx='<选项集编码>.001'"`）。

### 5.6 Query Data —— 在脚本里查数据

（来源: `Form API__Form API Reference__Query Data.md`）

核心是 **`entityQuery`**，含四个方法，配合以下类型：

| 类型 | 用途 |
| --- | --- |
| `FindParams` | 查询参数 |
| `IFindWhereParams` | 过滤条件（结构化） |
| `IFindOperatorValue` | 操作符 + 值 |
| `AggregateParams` | 聚合参数（🕳️ **只有名字，官方无字段定义**。前端 `aggregate()` 示例只出现 `sum` + `where` 单值汇总；**数据库层 `group by` / `having` 不在前端 API 里**，要用 `graphql()` + `AggregateQueryList`，见 `jsf-backend.md` §8.6.1） |

**过滤的三种 `where` 写法**：
1. **结构化** —— 用 `IFindWhereParams` / `IFindOperatorValue` 组装。
2. **`criteriaStr` 字符串 + `bindVars`** —— 写条件字符串，用变量绑定。
3. **`criteria` 结构** —— ⚠️ **其类型定义在官方文档中完全缺失**（原文在「因此推出 criteria 结构的类型。」处直接截断）。见 §10。

**过滤机制**：`addFilter` / `removeFilter` —— 用于运行时按业务需要给关联对象增加条件，只显示特定记录。（这正是 `Form API__intro.md` 提到的场景：*「在企企提供的系统单据的一些关联字段条件（比如报销单中的项目）的系统过滤条件也许不满足用户的特殊要求。」*）

### 5.7 Business API（业务内置 API / Execute Command）

（来源: `Form API__Form API Reference__Business API__api.md`）

> 官方描述：*提供具体业务对象的**内置前端能力**，供客开代码能够使用到标准产品的能力，快速、高效地实现部分复杂业务逻辑，并且能够保持与标准功能的逻辑互斥。目前提供的能力都是通过 **Execute Command** 的方式来进行调用。*

**共 14 个命令**，形如 `Commands.Common_SetMaxDate`。示例（设置日期字段的最大日期）：

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `path` | String | 字段名称，子表则为 `stages.planStartDate` |
| `value` | Date | 日期值 |

```javascript
thisApp.formOnLoad = async (ctx) => {
    // 设置日期字段的最大日期
    ...
};
```

> ⚠️ **文档矛盾**：`Attachment_SetActionDisabled` 参数表写 `disabled`，但示例传 `value`；「取价控制」类命令参数表为对象但示例传裸布尔/裸函数。**全部 14 个命令的完整参数表与示例见 §5 附：Business API 命令全表**（下方 §5.9）。见 §10。

### 5.8 AI 录单入口点

（2026-05-18 新增前端脚本能力，知识库 `[PL-234] 预审方案支持脚本规则`）

| 入口点 | 时机 | 能做什么 |
| --- | --- | --- |
| `onAIEntryRecognized` | 识别后、**填充前** | 修正 `currentCtx.data`（可改识别结果，如参照生单） |
| `onAIEntryFormFilled` | **填充后** | 读表单、做后续联动 |

**分工**：想在数据落表单**之前**干预 → 用 `onAIEntryRecognized`；想基于已填充的表单**做事后处理** → 用 `onAIEntryFormFilled`。


### 5.9 附：Business API 命令全表

> 以下 14 个命令的机制说明、完整参数表、类型与示例，摘自 `Form API__Form API Reference__Business API__api.md`。


#### 7.1 机制说明

提供具体业务对象的内置前端能力，供客开代码能够使用到标准产品的能力快速、高效的实现部分复杂业务逻辑，并且能够保持与标准功能的逻辑互洽。目前提供的能力都是通过 **Execute Command** 的方式进行调用。

**调用形式**：`ctx.executeCommand(name, params)`

```javascript
thisApp.formOnLoad = async (ctx) => {
  ctx.getPageContext().getActionBar().addButton({
    key: 'clickMe',
    text: '点我',
    onClick: async () => {
      const result = await ctx.executeCommand(Commands.ProjectSchedule_Test, { keyword: '王' });
      console.log(result);
    },
  })
};
```

**命令名的两种写法**（官方示例中都有出现，等价）：

```javascript
ctx.executeCommand(Commands.Common_SetMaxDate, { path: "planStartDate", value: new Date() });
ctx.executeCommand("ProjectSchedule_ClearAllDependent", { isSilent });
ctx.executeCommand("ProjectSchedule_AutoSchedule")
```

即：既可以用编译期提供的 `Commands` 命名空间常量（`Commands.<Name>`，编辑器有类型提示），也可以直接传**字符串命令名**（`"<Name>"`，注意**不带 `Commands.` 前缀**）。

> **重要不一致**：小节标题写作 `Commands: Commands.Common_SetMaxDate`（带 `Commands.` 前缀），而示例里调用字符串形式时写作 `'FetchPrice_CanRowFetchPrice'`、`'FetchAvailQty'` 等（**不带前缀**）。文档未给出统一规则。**建议始终使用 `Commands.<Name>` 常量形式**（有类型提示、不易写错）。

(来源: Form API__Form API Reference__Business API__api.md；Form API__业务开发__api-contribute.md)

#### 7.2 命令全清单

##### 7.2.1 公共（Commands.Common_*）

###### 1. 设置日期字段的最大日期 — `Commands.Common_SetMaxDate`

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `path` | `String` | 字段名称, 子表则为: `stages.planStartDate` |
| `value` | `Date` | 日期值 |

```javascript
thisApp.formOnLoad = async (ctx) => {
  // 设置日期字段的最大日期
  ctx.executeCommand(Commands.Common_SetMaxDate, {
    path: "planStartDate",
    value: new Date(),
  });
};
```

###### 2. 设置日期字段的最小日期 — `Commands.Common_SetMinDate`

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `path` | `String` | 字段名称, 子表则为: `stages.planStartDate` |
| `value` | `Date` | 日期值 |

```javascript
thisApp.formOnLoad = async (ctx) => {
  // 设置日期字段的最小日期
  ctx.executeCommand(Commands.Common_SetMinDate, {
    path: "planStartDate",
    value: new Date(),
  });
};
```

###### 3. 设置日期组件的 minuteStep — `Commands.Common_SetMinuteStep`

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `path` | `String` | 字段名称, 子表则为: `stages.planStartDate` |
| `value` | `Number` | 分钟间隔 |

```javascript
thisApp.formOnLoad = async (ctx) => {
  // 设置日期组件的minuteStep
  ctx.executeCommand(Commands.Common_SetMinuteStep, {
    path: "csRiQi",
    value: 30,
  });
};
```

> 注意标题原文写作 `Commands: Commands.Common_SetMinuteStep`（`Commands.` 后有一个空格），应为排版笔误。

###### 4. 根据来源单据生成当前单据数据 — `Commands.Common_SelectSourceData`

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `objectType` | `String` | 来源单据 |
| `billTypeId` | `String` | 来源单据类型 id |
| `businessTypeId` | `String` | 来源业务类型 id |
| `ids` | `String` | 来源的单据 id 集合 |

```javascript
thisApp.formOnLoad = async (ctx) => {
  ctx.executeCommand(Commands.Common_SelectSourceData, {
    objectType: "ArContract",
    billTypeId: "xxxx1",
    businessTypeId: "xxxx1",
    ids: ["xxxx1"]
  })
};
```

> 文档此处类型标注为 `String`，但示例中 `ids` 传的是**数组** `["xxxx1"]`。文档内类型标注与示例不一致，照录。

##### 7.2.2 附件（Commands.Attachment_*）

###### 1. 控制附件的上传、编辑、删除按钮是否显示 — `Commands.Attachment_SetActionDisabled`

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `action` | `String` | 操作类型，可选值为：`upload`、`edit`、`delete` |
| `disabled` | `Boolean` | 是否禁用操作，`true` 为禁用，`false` 为启用 |

```javascript
thisApp.formOnLoad = async (ctx) => {
  // 禁用附件的上传功能
  ctx.executeCommand(Commands.Attachment_SetActionDisabled, {
    action: "upload",
    value: false
  })
};
```

> **参数名不一致**：参数表定义的是 `disabled`，**示例中传的是 `value`**。文档未澄清。这是一个高风险点——**实际生效的参数名需要实测确认**。

##### 7.2.3 项目管理（Commands.ProjectSchedule_*）

适用对象：**项目任务明细表**（项目计划）。

###### 1. 新增 "子级任务" — `Commands.ProjectSchedule_AddSubTask`

**概要业务逻辑**：根据当前行的任务判断是否能新增下级任务（**里程碑任务和已完成的末级任务无法新增下级**），若不符合校验逻辑将直接通过**弹窗提示错误信息**；通过前置性校验后将根据当前任务编号和属性增加下级任务，同时**清空与父级任务的约束关系**。
业务适用范围：项目任务明细表。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `rowIndex` | `Number` | 基准任务所在的行序号，将对当前基准任务新增下级任务 |

**返回值**：`Boolean`: 代表新增子任务的**成功状态**。

```javascript
thisApp.fieldOnChanged = async (ctx) => {
  const form = ctx.getFormContext().form;
  const currentCtx = ctx.getCurrentContext();
  const { subGridName, subGridLine, currentField,fieldName } = currentCtx
  // 任务子表的部门值发生变化，且部门编码是1001时执行新增 “子集任务”
  if (fieldName === "department" && subGridName === "tasks") {
    const value = currentField.value
    if (value.code === "1001") {
      const result = ctx.executeCommand(Commands.ProjectSchedule_AddSubTask, { rowIndex: subGridLine })
      if (result === true) {
        return qiqi.ui.message.showSuccess("新增下级成功")
      }
      return qiqi.ui.message.showError("新增下级任务失败")
    }
  }
};
```

> 注意：注释写的是「部门编码是 1001」，判断的是 `value.code === "1001"`。示例中 `await` 缺失（`ctx.executeCommand` 未 `await` 但直接 `=== true` 比较），文档如此，照录。

###### 2. 生成制约关系 — `Commands.ProjectSchedule_CreateDependent`

**概要业务逻辑**：在**编辑状态下**，将所有**未开始**的任务的前置任务进行清除；并重新生成任务的制约关系。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `isSilent` | `Boolean` | 是否静默执行（静默模式下不进行用户交互弹窗） |

**返回值**：`Promise<void>` 无返回值

```javascript
thisApp.fieldOnChanged = async (ctx) => {
  const form = ctx.getFormContext().form;
  const currentCtx = ctx.getCurrentContext();
  if (currentCtx.currentField.name === "businessDate") {
    onBusinessDateChanged(ctx)
    return
  }
};

/**
 * 业务日期变化后，创建制约关系或者取消关系；
 * 随机静默处理。
 */
function onBusinessDateChanged(ctx) {
  const value = ctx.getCurrentContext().currentField.value
  if (typeof value !== "object" || !(value instanceof Date)) {
    return
  }
  // 随机进行控制是否静默处理。
  const isSilent = parseInt(Math.random() * 10) % 2 === 0;
  // 如果日期是在周末，则取消制约关系；否则生成制约关系。
  const workDay = value.getDay()
  if (!workDay || workDay === 6) {
    Commands
    ctx.executeCommand("ProjectSchedule_ClearAllDependent", { isSilent})
  } else {
    ctx.executeCommand("ProjectSchedule_CreateDependent", { isSilent})
  }
  return
}
```

> 原文在 `if` 分支内有一行孤立的 `Commands`（疑似编辑残留），照录。

###### 3. 取消制约关系 — `Commands.ProjectSchedule_ClearAllDependent`

**概要业务逻辑**：在**编辑状态下**，将所有未开始的任务的前置任务进行清除；并取消任务的制约关系。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `isSilent` | `Boolean` | 是否静默执行（静默模式下不进行用户交互弹窗） |

**返回值**：`Promise<void>` 无返回值

**使用示例**：参考「生成编制关系」的使用案例（即上方 `onBusinessDateChanged`）。

###### 4. 自动编排 — `Commands.ProjectSchedule_AutoSchedule`

**概要业务逻辑**：在**编辑状态下**，开启自动编排后，任务会自动根据制约关系进行处理开始时间。
此命令是 **toggle 模式**，即关闭模式下调用是打开，打开模式下调用是关闭。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `isSilent` | `Boolean` | 是否静默执行（静默模式下不进行用户交互弹窗） |

**返回值**：`Promise<boolean>`：命令调用过后的**自动编排的设置状态**。

```javascript
thisApp.formOnInit = async (ctx) => {
  ctx.getPageContext().getActionBar().addButton({
    key: 'autoSchedule',
    text: '自动编排',
    onClick: async () => {
      const result = await ctx.executeCommand("ProjectSchedule_AutoSchedule")
      qiqi.ui.message.show("自动编排的启用状态：" + result)
    },
  })
};
```

##### 7.2.4 销售管理、采购管理 — 取价控制

> 注：**支持自定义按钮的单据可用**。

###### 1. 运行控制某行是否参与取价 — `Commands.FetchPrice_CanRowFetchPrice`

**概要业务逻辑**：某些情况下，不需要触发系统默认的取价，可以通过函数过滤某些不需要取价的行。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `Fn` | `(rowData:any) => Boolean` | 定义过滤函数，判断本条数据是否参与取价，返回 `true` 或者 `false`。**注：由于内部设计的问题，如果是整单取价（批量取价），这里的行数据是扁平化的**，比如存货字段的值就是 `rowData.productId`，而不是 `rowData.product.id`，所以还请使用**两种方式判断** |

```javascript
thisApp.formOnLoad = async (ctx) => {
  ctx.executeCommand('FetchPrice_CanRowFetchPrice', (rowData) => {
    // 这里还是可以拿到上下文（比如表单）的值进行判断
    const form = ctx.getFormContext().form
    const billTypeId = form.value.billType.id
    if (billTypeId == 'billType1') {
      // 这种单据类型的不触发取价
      return false
    }
    // 对象类型的数据需要判断两种模式
    if (rowData.productId == 'productId1' || (rowData.product && rowData.product.id == 'productId1')) {
      // 这种存货不需要触发取价
      return false
    }
    // 触发取价
    return true
  })
};
```

###### 2. 控制切换取价因素时是否弹框、是否取价 — `Commands.FetchPrice_Interpret`

**概要业务逻辑**：支持 `FetchPrice_CanRowFetchPrice` 的单据均支持此命令。切换**供应商、客户、币种**等取价因素时，可以通过回调函数控制是否显示重新取价确认框，以及是否继续执行取价。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `Fn` | `() => { confirm: boolean, fetchPrice: boolean }` | 定义取价干预函数。`confirm` 控制是否显示重新取价确认框；`fetchPrice` 控制是否继续取价。 |

**回调返回值说明**：

| `confirm` | `fetchPrice` | 处理结果 |
| --- | --- | --- |
| `true` | `true` | 保持系统默认行为：需要确认时弹框，确认后取价；无需确认时直接取价。 |
| `false` | `true` | 不弹确认框，继续后续流程，符合原取价条件时直接取价。 |
| `true` / `false` | `false` | 不弹确认框，也不取价。**`fetchPrice: false` 的优先级高于 `confirm`。** |

```javascript
thisApp.formOnLoad = async (ctx) => {
  ctx.executeCommand('FetchPrice_Interpret', () => {
    return {
      confirm: false,
      fetchPrice: false,
    }
  })
};
```

##### 7.2.5 采购订单 — 批量取价与历史价

###### 1. 批量取价 — `Commands.FetchPrice_BatchFetchPrice`

**概要业务逻辑**：执行明细批量取价功能。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `showMessage` | `boolean` | 批量取价，`showMessage` 为布尔型参数，控制是否展示错误、提示信息 |

```javascript
// 保存前触发取价
thisApp.onBeforeSave = async (ctx) => {
  const form = ctx.getFormContext().form;
  await ctx.executeCommand('FetchPrice_BatchFetchPrice', true)
};
```

> 示例中第二个参数直接传了裸布尔值 `true`（而非 `{showMessage: true}`），而不是对象。文档未说明这是否等价于 `{showMessage: true}`；按参数说明推断应为对象的 `showMessage` 字段。**文档内部不一致，照录。**

###### 2. 获取可用量 — `Commands.FetchAvailQty`

**概要业务逻辑**：执行明细获取可用量功能。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| 无 | | |

```javascript
// 保存前触发获取可用量
thisApp.onBeforeSave = async (ctx) => {
  const form = ctx.getFormContext().form;
  await ctx.executeCommand('FetchAvailQty')
};
```

###### 3. 获取历史价 — `Commands.FetchHistoryPrice`

**概要业务逻辑**：执行明细获取历史价功能。

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| 无 | | |

```javascript
// 保存前触发获取可用量
thisApp.onBeforeSave = async (ctx) => {
  const form = ctx.getFormContext().form;
  await ctx.executeCommand('FetchHistoryPrice')
};
```

> 注释原文如此（复制粘贴未改），实际功能是「获取历史价」。

#### 7.3 命令清单速查

| 命令名（`Commands.` 后的部分） | 分类 | 入参 | 返回值 |
| --- | --- | --- | --- |
| `Common_SetMaxDate` | 公共 | `{path: String, value: Date}` | 文档未说明 |
| `Common_SetMinDate` | 公共 | `{path: String, value: Date}` | 文档未说明 |
| `Common_SetMinuteStep` | 公共 | `{path: String, value: Number}` | 文档未说明 |
| `Common_SelectSourceData` | 公共 | `{objectType, billTypeId, businessTypeId, ids}` | 文档未说明 |
| `Attachment_SetActionDisabled` | 附件 | `{action: 'upload'\|'edit'\|'delete', disabled: Boolean}`（示例用 `value`） | 文档未说明 |
| `ProjectSchedule_AddSubTask` | 项目计划 | `{rowIndex: Number}` | `Boolean` 成功状态 |
| `ProjectSchedule_CreateDependent` | 项目计划 | `{isSilent: Boolean}` | `Promise<void>` |
| `ProjectSchedule_ClearAllDependent` | 项目计划 | `{isSilent: Boolean}` | `Promise<void>` |
| `ProjectSchedule_AutoSchedule` | 项目计划 | `{isSilent: Boolean}`（toggle） | `Promise<boolean>` 当前启用状态 |
| `FetchPrice_CanRowFetchPrice` | 取价控制 | `Fn: (rowData:any) => Boolean` | 文档未说明 |
| `FetchPrice_Interpret` | 取价控制 | `Fn: () => {confirm: boolean, fetchPrice: boolean}` | 文档未说明 |
| `FetchPrice_BatchFetchPrice` | 采购订单/批量取价 | `showMessage: boolean` | 文档未说明 |
| `FetchAvailQty` | 采购订单 | 无 | 文档未说明 |
| `FetchHistoryPrice` | 采购订单 | 无 | 文档未说明 |

> **注意**：以上是文档中列出的**全部**命令。另有一个**仅供演示、不属于产品能力**的命令 `ProjectSchedule_Test`（见 7.4），文档标注「测试」、「TODO 测试demo，上线删掉」。

(来源: Form API__Form API Reference__Business API__api.md)

#### 7.4 业务如何贡献一个新的 API（客开暂用不到）

> 原文首行：「业务开发文档，暂时客开用不到」。目前暂时只支持 **EntityName 级别**，领域、产品包暂不考虑。

提供新的 API 其实就是对表单的插件贡献。纯净插件示例：

**① 创建 `manifests.json`**

```json
{
  "$schema": "http://front.q7link.com:3000/json-schema/manifest.json",
  "name": "form.feature.openApi.demo",
  "publisher": "platform-tester",
  "version": "1.0.0",
  "activationEvents": [
    "Construct"
  ],
  "dependencies": {
    "form.feature.openApi": "*"
  },
  "contributes": {
    "commands": [
      {
        "name": "form.feature.openApi.demo.test"
      }
    ] ,
    "openApiRegister": [
      {
        "name": "commands",
        "values": [
          {
            "openName": "ProjectSchedule_Test",
            "commandName": "form.feature.openApi.demo.test",
            "declarationType": "declare namespace Commands{const ProjectSchedule_Test: CommandType<{keyword: string}, void>;}",
            "annotation": "测试"
          }
        ]
      }
    ]
  }
}
```

**② 插件实现**

```typescript
import { IExpansionImplement, IManifest } from '@q7/expansions';
import { IBizFormExpansionContext } from '../../../../type';
import { IFormActiveContext } from '../../../declare';
import manifest from './maifest.json';

class PluginDemoImpl implements IExpansionImplement<any> {
  constructor(private formCtx: IBizFormExpansionContext) {
  }
  activate(ctx: IFormActiveContext): any {
    //业务对api提供的方法以command方式提供
    // 业务对外提供open api的实现
    ctx.commands.registerCommand('form.feature.openApi.demo.test', async ({ keyword }) => {
      const client = this.formCtx.bizFormApi.requestClient();
      const resp = await client.query({
        query: `
          { User(criteriaStr:"name like '%${keyword}%'") { name }}
        `
      })
      return resp.data;
    })
    return {}
  }
  deactivate() {
  }
}

export function createOpenApiDemoManifest(ctx: IBizFormExpansionContext): IManifest{
  return {
    ...manifest,
    localImpl: () => {
      return new PluginDemoImpl(ctx)
    }
  }
}
```

**③ 提供编辑器的语法支持，暂时先手动添加**

`apps/link/src/main/open-platform/custom-object/scripts/apis/front/frontScriptLib.ts` 文件下，`commandsLibSource` 下，添加新的声明：

```typescript
//TODO 测试demo，上线删掉
declare namespace Commands{
  /**
   * 测试
   */
  const ProjectSchedule_Test: CommandType<{keyword: string}, void>;
}
```

**④ 客开调用**：`ctx.executeCommand(name, params)` 方法

```javascript
thisApp.formOnLoad = async (ctx) => {
  ctx.getPageContext().getActionBar().addButton({
    key: 'clickMe',
    text: '点我',
    onClick: async () => {
      const result = await ctx.executeCommand(Commands.ProjectSchedule_Test, { keyword: '王' });
      console.log(result);
    },
  })
};
```

**关键结论**：`Commands.*` 常量的声明形态为 `CommandType<入参类型, 返回类型>`。例如 `CommandType<{keyword: string}, void>` 表示入参 `{keyword: string}`、返回 `void`。这佐证了「命令通过 `ctx.executeCommand(name, params)` 调用，params 为单一对象参数」。

(来源: Form API__业务开发__api-contribute.md)

---


### 5.10 附：Form API 示例集

#### 8.1 在表单加载时设置默认值（default-values）

我们经常有在新增一个表单的时候，给一些表单的数据设置默认值的需求。在这里我们给出了一些代码片段来让我们快速了解如何通过 Client API 完成需求。

##### 8.1.1 收入确认单新增时默认业务员为登录用户

下面的脚本演示了我们如何在新增一个收入确认单时，默认当前登录用户为业务员。
注意，这里的前提是需要开启登录用户的「**允许业务引用**」属性，并且该用户授予了「收入确认单」新增的权限。

```javascript
/**
 * 表单的默认值大多数情况是在 formOnLoad 这个入口点执行的。
 */
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  /**
   * 【1】给收入确认的业务员默认设置为当前登录用户
   */
  await form.getField('ownerUser').selectUnique({
    where: {
      id: qiqi.runtime.loginUser.id, // 【2】找到 id 等于 当前登录用户 id
    }
  });
};
```

**说明（原文要点）**：
- 【1】给收入确认的业务员默认设置为当前登录用户。
  注意！给一个表单的业务对象字段赋值的时候，**不能直接给该字段设置 id**。**必须通过 `selectUnique` 或者 `selectOne` 这两个方法来完成**。这是因为在表单录入过程中，当我们改变一个表单上的某个业务对象字段的时候，表单上面的其他一些字段会引用这个业务对象字段的其他属性来完成业务逻辑。`selectUnique` 或者 `selectOne` 这两个方法会自动帮我们查询其他业务字段需要用到的属性。
- 【2】这里我们给的条件是 `id` 等于 `qiqi.runtime.loginUser.id`。在 `qiqi` 这个全局数据下面提供了诸如**登录用户、登录组织、登录用户部门**这些基本信息。

##### 8.1.2 报销单新增行默认费用和默认交通工具

下面的脚本演示了我们在新增一个差旅报销单时，我们默认选择当前登录用户上次差旅报销单的长途明细中的默认费用，默认交通工具我们设置为 "飞机"。

```javascript
let defaultTransportsCost = null; // 默认的最近一次差旅报销单中，长途子表用到的费用。
let defaultTransportType = null; // 默认的交通工具设置为（飞机）

thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  const getDefaultTransportsCost = async () => {
    // 我们查询当前用户最近一次录入的差旅报销单中，长途子表用到的费用
    const lastSubGridItem = await ctx.getFormContext().entityQuery('ReimburseTransport')
      .findOne({
        limit: 1,
        orderBy: {
          createdTime: "desc"
        },
        where: {
          createdUser: qiqi.runtime.loginUser.id,
          costId: {
            not: null
          },
        },
        select: {
          cost: true
        }
      });
    // 存在数据，再查询费用对象
    if (lastSubGridItem) {
      return form.findOne('reimburseTransports.cost', {
        where: {
          // 通过 qiqi.util.get 函数，可以安全的访问数据
          id: qiqi.util.get(lastSubGridItem, 'cost.id'),
        }
      })
    }
  }
  const getDefaultTransportType = async () => {
    // 我们默认交通工具为 “飞机”
    return form.findOne('reimburseTransports.transport', {
      limit: 1,
      where: {
        name: '飞机'
      }
    });
  }
  // 单据类型为 “差旅报销单” 的，我们才处理
  if (form.value.billType.name === '差旅报销单') {
    [defaultTransportsCost, defaultTransportType] = await Promise.all([
      getDefaultTransportsCost(),
      getDefaultTransportType(),
    ]);
    console.log('defaultTransportsCost', defaultTransportsCost, 'defaultTransportType', defaultTransportType);
  }
};

thisApp.subGridOnChanged = (ctx) => {
  const form = ctx.getFormContext().form;
  const { op, subGridName, currentField } = ctx.getCurrentContext();
  if (subGridName === 'reimburseTransports' && op === "add") {
    // 发生数据变化的子表为 reimburseTransports， 并且操作为 新增行时，我们填写默认值
    if (defaultTransportsCost) {
      currentField.getField('cost').value = defaultTransportsCost;
    }
    if (defaultTransportType) {
      currentField.getField('transport').value = defaultTransportType;
    }
  }
};
```

**讲解**：
- 默认值查询放在 `formOnLoad`（`Promise.all` 并发）；实际赋值**延迟到行被添加时**（`subGridOnChanged` 且 `op === "add"`），因为新增行的时机与表单加载时机不同。
- 用**模块级变量**（`defaultTransportsCost` / `defaultTransportType`）在两个入口点之间传递数据（另一种做法是 `ctx.setSharedVariable`）。
- 先查 `ReimburseTransport` 实体的最近一条记录拿 `cost`，再用 `form.findOne('reimburseTransports.cost', ...)` 按**字段路径**查该字段可选的费用对象——后者会带上产品内置过滤。
- 条件里用了 `costId: { not: null }`，注意实体级 where 用的是**扁平外键字段名** `costId`。
- `orderBy: { createdTime: "desc" }`。

#### 8.2 字段的状态（fiel status）

##### 8.2.1 隐藏表头的字段

下面的脚本演示将一个表头的字段（单据模版）隐藏。

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  // 隐藏单据模版
  form.getField('webEditTemplate').visible = false;
};
```

> **目前还不能通过 API 隐藏子表的列。**
> （与 `SubGridNode.setColumnVisible` 的存在相矛盾，见 5.4）

##### 8.2.2 禁止字段可录入

下面的脚本演示如果是对一个已经存在的表单进行编辑，则禁止表单单据编码可录入。

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  // 如果表单是编辑状态，则禁止手工修改单据编码。
  if (ctx.getFormContext().mode === "edit") {
    form.getField('code').disabled = true;
  }
};
```

> 注意：「可录入 / 只读」由 **`disabled`** 属性控制，不是 `readOnly`。

#### 8.3 给字段添加过滤条件（filters）

在我们的产品中，表单中参照引用字段的条件是我们系统开发预置好的。用户无法添加条件来满足更精细的需求。那么，我们可以通过 Client API 提供的能力来满足这个需求。

##### 8.3.1 给表头字段添加过滤条件

下面的脚本演示了给报销单的表头字段 **申请部门** 添加一个过滤条件。

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  form.getField('applyDepartment').addFilter({
    name: {
      like: '研发部'
    }
  })
};
```

##### 8.3.2 给子表中的字段添加过滤条件

给子表中的字段添加过滤条件和给表头的字段添加过滤条件有点不同。**需要用到 `subGridRowOnInit` 这个入口**。
下面的脚本演示了我们给报销单的长途子表中的 **费用** 添加一个条件。

```javascript
thisApp.subGridRowOnInit = (ctx) => {
  const form = ctx.getFormContext().form;
  const currentCtx = ctx.getCurrentContext();
  const { subGridName, currentField } = ctx.getCurrentContext();
  if (subGridName === 'reimburseTransports') {
    currentField.getField('cost').addFilter({
      code: {
        startsWith: '4001', // 编码以 "4001" 开头的
      }
    })
  }
};
```

#### 8.4 远程数据查询（query-data）

见 [6.7 `where` 三种写法](#67-where-三种写法结构化--字符串--criteria)，其中包含了该页的**全部**代码片段（无参默认 / select / AND / OR / not / 字符串 where / bindVars / 日期 TO_TIMESTAMP / criteria 截断）。

#### 8.5 用户响应（user interactive）

##### 8.5.1 一个值发生变化时，请用户进行确认

下面的脚本演示了在报销单中，如果选择了"代别人报销"，则会弹出一个用户确认的对话框。

```javascript
thisApp.fieldOnChanged = async (ctx) => {
  const form = ctx.getFormContext().form;
  const currentCtx = ctx.getCurrentContext();
  if (currentCtx.fieldName === 'isEntrust' && currentCtx.currentField.value) {
    // 选择了代别人报销
    // 提示用户确认一下
    if (! (await qiqi.ui.dialog.confirm('确认要代别人报销吗？'))) {
      // 选择了 取消
      // 重新设置值为 false
      currentCtx.currentField.value = false;
    } else {
      // 选择了确认
      // ...
    }
  }
};
```

**关键模式**：**用户取消时，通过回写 `currentCtx.currentField.value = false` 来「撤销」用户输入**——而不是 `return false`。

##### 8.5.2 给页面加上自定义按钮

下面的脚本演示了如何给报销单加上自定义按钮，用户可以点击这个按钮查询自己所有已经报销支付的金额合计数。

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  // 给报销单加上一个自定义按钮
  ctx.getPageContext().getActionBar().addButton({
    key: 'clickMe',
    text: '查已报销金额',
    onClick: async () => {
      // 这里我们通过 aggregate 功能汇总已经支付的金额
      const resp = await ctx.getCurrentContext()
        .entityQuery(form.name)
        .aggregate({
          sum: {
            amount: true, // 报销金额
            paymentAmount: true, // 支付金额
          },
          where: {
            applyUser: qiqi.runtime.loginUser.id,
            billStatusObject: 'effective' // 生效的单据
          }
        });
      const paymentAmount = qiqi.util.get(resp, 'sum.paymentAmount', 0);
      if (paymentAmount === 0) {
        qiqi.ui.dialog.alert('Wow！还没有已经支付的金额入账哦');
      } else {
        qiqi.ui.dialog.alert(`Wow！你已经入账了 ${qiqi.format.formatNumber(paymentAmount, 'n2')} 了哦`);
      }
    },
  })
}
```

**讲解**：
- `entityQuery(form.name)` —— 用 `FormNode.name`（= 表单 ApiName）作为实体名，即「查当前单据自身的实体」。
- `aggregate({sum: {字段: true}, where: {...}})` 返回对象的形状为 `{sum: {amount: ..., paymentAmount: ...}}`，用 `qiqi.util.get(resp, 'sum.paymentAmount', 0)` 安全取值并给默认值 `0`。
- `billStatusObject: 'effective'` 是**单据状态**过滤，枚举值 `'effective'` = 生效的单据。
- `qiqi.format.formatNumber(paymentAmount, 'n2')` 格式化数字为保留 2 位小数的展示形式。

#### 8.6 校验表单（validation）

企企的系统中的单据，我们**默认草稿保存（非提交）的时候是不做校验的**。但是有些用户可能更喜欢在保存的时候做提前的数据校验。在我们目前的产品中还没有参数可以开启保存时校验。但是我们可以通过脚本来实现。

下面的脚本演示了在保存时，调用 `form.validate()` 方法来校验数据。

```javascript
thisApp.onSave = async (ctx) => {
  const form = ctx.getFormContext().form;
  if (! await form.validate()) {
    // 我们需要调用 cancel 方法阻止保存方法的继续执行。
    ctx.getEventArgs().cancel();
    // 提示一下用户
    qiqi.ui.message.showWarning('表单数据没有通过校验，请检查');
  }
};
```

**要点（原文）**：
- `validate` 方法不仅在 `form` 中存在，在 `field` 中也存在。
- `validate` 是一个 **async** 的方法。所以记得通过 `await` 或者 `form.validate().then(...).catch(...)` 来调用。
- 校验失败需要 `ctx.getEventArgs().cancel()` 方法来阻止表单继续执行保存数据的动作。

> 注意：`form.validate()` / `field.validate()` **未出现在 Form Nodes 的 API 表中**，仅在本文档示例中出现。文档未给出其正式签名。

上面的方式满足我们没有自定义字段，或者自定义字段已经配置了业务规则的情况。有时我们需要更精细的校验控制，我们就可以**自定义校验器**。

添加校验器有两种方式：
- 通过 `field.addValidator` 方法添加校验器。
- 通过 `form.addValidator` 方法添加校验器。

> 注意：`addValidator` 与 `FormNode.addDependentValidator` **均未出现在 Form Nodes 的 API 表中**，只在此示例页出现。实际使用的形式是 `form.addValidator('<path>', (field) => string | undefined)`。

##### 8.6.1 校验报销单的联系电话

这段脚本演示了在填写报销单时，如果用户填写的联系电话长度小于 11 位则产生一个错误。

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  /**
   * 给联系电话增加一个自定义的校验器
   * 为了演示方便，这里我们假设联系电话必须是手机，并且长度必须不少于 11 位
   */
  form.addValidator('applyUserTelephone', field => {
    const value = field.value;
    if (value && value.length < 11) {
      return '长度不能低于 11 位';
    }
  });
};
```

> **校验器契约**：校验器函数接收一个 `field`（`IFieldNodeWrapper`，见 `addDependentValidator` 的类型定义），**返回一个字符串即表示校验失败并展示该错误消息；返回 `undefined`（不返回）表示通过。**

##### 8.6.2 校验报销单长途子表中的出发地和目的地不能相同

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  /**
   * 校验长途的出发地和目的地，如果不同则报错。
   */
  const validateDistrict = (line) => {
    const fromDistrict = qiqi.util.get(line, 'fromDistrict.id');
    const toDistrict = qiqi.util.get(line, 'toDistrict.id');
    if (fromDistrict && toDistrict && fromDistrict === toDistrict) {
      return '出发地和目的地不能相同';
    }
  }
  form.addValidator('reimburseTransports.fromDistrict', field => {
    return validateDistrict(field.parent.value);
  });
  form.addValidator('reimburseTransports.toDistrict', field => {
    return validateDistrict(field.parent.value);
  });
};
```

> 注意注释原文写「如果不同则报错」，实际逻辑是「如果**相同**则报错」，应为文档笔误。
> 这里用 `field.parent.value` 拿到**整行数据**，再在行数据上做跨列校验。

##### 8.6.3 关联字段校验（`addDependentValidator`）

比如子表有两列，一列文本列（字段：`csCeShiWenBen`），一列是创建人（字段：`createUser`），存在这样一个需求：
当创建人名字选的是 "智元" 时，文本列必填。
处理这个需求时我们不仅仅是要考虑到 `fieldChange` 的时机，另外一个要面对的是**编辑态**：编辑一个保存过的草稿，提交时也要对创建人是 "智元" 行的文本列进行非空校验。

实现时要考虑两点：
- **校验器**：给文本列加非空校验器
- **校验时机**：创建人变化时校验文本列，这就建立了一个依赖关系，文本列的校验时机依赖于创建人的变化

```javascript
thisApp.formOnLoad = async (ctx) => {
  const formContext = ctx.getFormContext();
  const form = formContext.form;
  /**
   * 添加具有依赖关系的校验器，
   * @param logicPath 源字段或列的logic path, 要校验的字段
   * @param validator 校验器
   * @param dependencies 依赖字段的 logic path， 依赖的字段值变化时会触发源字段的校验
   */
  form.addDependentValidator('csDetailListItems.csCeShiWenBen', (field) => {
    const rowData = field.parent.value;
    const userName = qiqi.util.get(rowData, 'createdUser.name');
    if (userName === '智元' && rowData.csCeShiWenBen === '') {
      return '创建人是智元时， 测试文本不能为空';
    }
  }, ['csDetailListItems.createdUser'])
}
```

**参数说明（来自注释）**：
- `logicPath`：源字段或列的 logic path，要校验的字段
- `validator`：校验器
- `dependencies`：依赖字段的 logic path，依赖的字段值变化时会触发源字段的校验

> 注意：本例中依赖字段写的是 `csDetailListItems.createdUser`（**createdUser**），而需求描述中字段名写作 `createUser`。文档未澄清二者是否为同一字段。

#### 8.7 项目任务：调用业务内置命令（Business API 示例）

见 7.2.3 的 `ProjectSchedule_*` 三例。核心模式：
- `fieldOnChanged` 中按 `fieldName` + `subGridName` 精确匹配触发条件；
- 用 `subGridLine` 作为 `rowIndex` 传给命令；
- 命令返回布尔值时，用 `qiqi.ui.message.showSuccess/showError` 给出反馈。

#### 8.8 前端调用后端脚本（JSF 案例）—— 自定义按钮 + 批量回填子表

> 该示例来自 JSF 案例文档，是 Examples 之外最完整的端到端 Form API 案例，涉及 `qiqi.jsf.call`、`qiqi.ui.message`、`qiqi.util.get`、`RowNode.value` 等。

**步骤 1**：新增自定义单据，明细表选择存货、仓库，然后点击左下方的「获取现存量」按钮，即可触发前端脚本。
**步骤 2**：获取现存量。

**后端脚本 `houduanapi`**（运行时机：前端触发）：

```javascript
//param 前端脚本传入的参数，包括存货id,仓库id
return async function (fName, param) {
  var methods = {
    async huoQuKuCun() {
      // 构建查询的数据
      let ck_qcl_param = `{
        data: InvCtrlObject(criteriaStr: "(product.id in (${param.pids}) and warehouse.id in (${param.warehouseIds}))", firstResult: 0, maxResult: 200) {
          onHandBaseQty: exprField(expr: "(select sum(case when availQtyTypeId='AvailQtyType.onHandQty' then baseQty * signFlag else 0 end) from InvCtrlLedgerObjectType iclot where m.id=iclot.invCtrlObjectId )")
          availBaseQty: exprField(expr: "(select sum(case when availQtyTypeId='AvailQtyType.onHandQty' then baseQty * signFlag else 0 end + case when availQtyTypeId='AvailQtyType.stageInQty' then baseQty * signFlag else 0 end - case when availQtyTypeId='AvailQtyType.stageOutQty' then baseQty * signFlag else 0 end) from InvCtrlLedgerObjectType iclot where m.id=iclot.invCtrlObjectId )")
          product {
            id
            name
          }
          warehouse {
            id
            name
          }
        }
      }`;
      //查询库存情况
      const kc = await graphql(ck_qcl_param);
      if (kc.status != 'success') {
        console.log(`查询库存出错, ${JSON.stringify(kc)} `)
        return { status: 'error', message: `查询库存出错, ${JSON.stringify(kc)} ` };
      }
      return kc.data.data;
    }
  }
  // 调用方法
  let re = await methods[fName]();
  // 返回数据
  return JSON.stringify(re);
}
```

**前端脚本 `QueryInventory`**（运行时机：新增或编辑）：

```javascript
var curform = null;
var currow = null;
var curctx = null;
var get = qiqi.util.get;
var math = qiqi.math;

thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  curform = form;
  ctx.getPageContext().getActionBar().addButton({
    key: 'clickMe',
    text: '获取现存量',
    onClick: async () => {
      qiqi.ui.message.show('已获取到现存量');
      await sheZhiKuCun();
    },
  })
};

async function sheZhiKuCun() {
  //组合存货和仓库
  let rows = curform.getSubGrid('csChuKuQianZhiMingXiItems').rows.filter(el => { return el.isInitialized });
  if (!rows.length) {
    qiqi.ui.message.showError('子表不可为空');
  }
  let pids = new Set(); //存货
  let warehouseIds = new Set();//仓库
  for (let row of rows) {
    let pid = get(row, 'value.csCunHuo.id') ;
    let warehouseId = get(row, 'value.csCangKu.id');
    if (!pid || !warehouseId) {
      qiqi.ui.message.showError('存货和仓库必填');
    }
    pids.add(`'${pid}'`);
    warehouseIds.add(`'${warehouseId}'`);
  }
  // 存货ids
  pids = [...pids];
  // 仓库ids
  warehouseIds = [...warehouseIds];
  if (!pids.length || !warehouseIds.length) {
    qiqi.ui.message.showError('子表不可为空');
    return;
  }
  //调用后端脚本houduanapi，查询库存现存量
  const re = await qiqi.jsf.call('houduanapi', ['huoQuKuCun', { pids, warehouseIds}]);
  let kuCun = re.data;
  if (!re || re.data.status != "success") {
    throw re.data.message;
  }
  // <仓库<存货，现存量>>
  let kuCunMap = new Map();
  let kc = JSON.parse(re.data.data);
  for (let item of kc) {
    let ck = item.warehouse.id; //仓库
    let ch = item.product.id;//存货
    kuCunMap.set(ck, kuCunMap.get(ck) || new Map);
    let map = kuCunMap.get(ck);
    map.set(ch, item.onHandBaseQty);
  }
  //页面赋值
  for (let row of rows) {
    let pid = get(row, 'value.csCunHuo.id'); // 存货id
    let warehouseId = get(row, 'value.csCangKu.id'); //仓库id
    row.value.csXianCunLiang = kuCunMap.get(warehouseId).get(pid);
  }
}
```

**讲解**：
- 用 `rows.filter(el => el.isInitialized)` 过滤出**已初始化**的行——未初始化的空白行不参与运算（呼应 4.5 的行初始化概念）。
- `qiqi.jsf.call('houduanapi', ['huoQuKuCun', { pids, warehouseIds }])` 的第二个参数是**位置参数数组**，与后端 `return async function (fName, param)` 的形参一一对应。
- 返回值 `re.data` 是 `{status, data, message}`；业务数据在 `re.data.data` 中（是 JSON 字符串，需 `JSON.parse`）。
- 写回子表用 `row.value.csXianCunLiang = ...`（行节点上的 `value` 直接写列）。

(来源: Form API__Form API Reference__Examples__default-values.md / fiel status.md / filters.md / query-data.md / user interactive.md / validation.md；jsf/docs__case_doc__front_call_back.md)

---
