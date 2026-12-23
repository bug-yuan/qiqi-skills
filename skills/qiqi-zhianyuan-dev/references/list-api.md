<!-- provenance: verbatim slice of 智元平台开发说明文档.md [1944-3254] sha256:37f4cda19e04 -->
<!-- 一次性抽取快照；本仓不含生成器，正文可直接编辑修订。 -->
<!-- 已在切片之外新增：§5.4 `graphql(gql)` 示例下方关于 AggregateQueryOne（单值计数）与 AggregateQueryList（分组）区别的指向说明。 -->

# List API 完整参考（列表前端脚本，§6）

> **原始出处**：`智元平台开发说明文档.md` 第 1944–3254 行（全文共 10829 行）。
> **官方切片为逐字副本，未作改写**；切片之外新增的 📌 实测段落已脱敏（客户名与租户自定义对象/字段/脚本名换为占位）。引用其中任何契约前，请遵守文中的证据等级标注（⚠️ 文档矛盾 / 🕳️ 文档缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部文档）。
> 定位与排查入口见技能根目录 `SKILL.md`；产品定义请走 `qiqi-product-knowledge`（乐享）。

---

## 6. List API — 列表前端脚本

> 来源：`http://front.openapi.77hub.com/client/docs/List API/intro`（及 List API Reference 全树）

### 6.1 概述与创建方式

（来源: `List API__intro.md`）与 Form API 同源，采用 **JavaScript**。官方定位：

> *在发现**通用的标准列表特性**不能满足用户业务需求的时候……使用 List API 对象模型的客户端脚本提供了一种强大的方法来扩展应用程序的行为。*

**创建路径**：开发者环境 → 「对象和字段」→ 目标对象「配置」→ **「前端脚本」→「列表」子页签** → 新增 → 输入名称 → 创建脚本 → 编写 → **发布**。

⚠️ 与 Form API 完全一致：**默认不发布，不发布不生效**；5 秒自动保存 / Ctrl+S。

### 6.2 列表入口点

| 入口点 | 触发时机 |
| --- | --- |
| `listOnTableLoaded` | 列表数据加载完成后 |
| `listOnTableDataChanged` | 列表数据发生变化时 |
| `listOnSelectedRowsChanged` | 选中行发生变化时 |
| （行按钮点击） | 通过 `RowActionBar` 添加的按钮被点击 |
| （工具栏点击） | 通过 `Toolbar` 添加的按钮被点击 |

> ⚠️ **入口点名冲突**：某示例页写作 `listOnRowSelectedChanged`，**正确名是 `listOnSelectedRowsChanged`**（编译产物可证实）。见 §10。

### 6.3 列表节点模型

| 节点 | 说明 |
| --- | --- |
| `ListNode` | 列表根节点 |
| `ListRowNode` | 列表行 |
| `Toolbar` | 工具栏 —— **加工具栏按钮用 `list.getToolbar().addButton(opts)`** |
| `RowActionBar` | 行操作栏 —— **加行按钮用 `list.getRowActionBar().addButton(opts)`** |
| `Button` / `ButtonOptions` / `MenuItem` | 按钮与菜单项模型 |

> ⚠️ **重要澄清**：**`addToolbarButton` 这个 API 名不存在**（尽管知识库 2023-07-15 条目提到过它）。增加按钮的唯一文档化方式是 `list.getToolbar().addButton(opts)` 与 `list.getRowActionBar().addButton(opts)`。见 §10。
>
> ⚠️ **`RowActionBar` API 冲突**：API 表是 `getRowButton(key, rowIndex)`，示例用 `getButton(key, rowIndex)`（两参数），而表中 `getButton(key)` 只有一个参数。

**按钮可选属性（`ButtonOptions`）**：`key`、`title`、`onClick` 等；⚠️ 示例中出现的 `icon` **未在定义表中**。

### 6.4 上下文与身份信息

> ⚠️ **关键澄清（会直接影响代码正确性）**：

**`tenantId` / `userId` / `currentOrgId` 不在任何 List 上下文对象中。** 全 List 文档检索：`tenantId` **0 次**、`currentOrgId` **0 次**。

**正确途径**：
```javascript
qiqi.runtime.loginUser.tenantId   // 租户 ID
qiqi.runtime.loginOrg.id          // 当前组织 ID
```

**其他上下文**：`ExecutionContext`、`ListContext`（含 `runInAction`）、`PageContext`（含 `graphql`）、`OnRowActionClick Context`、`OnToolbarActionClick Context`。

⚠️ **`ListContext` 与 `PageContext` 的官方示例有错**：`Page Context` 示例用 `ctx.getListContext().getActionBar()`，但 `getActionBar` 不是 `ListContext` 的方法；`List Context` 示例标题写「添加行按钮」却调 `getToolbar()`。见 §10。

### 6.5 调试

- 调试开关：**`window.__debug_jsf__`**
- 编写用 **ES7**，发布编译为 **ES5**
- 编译产物命名：**`_js_client_api_list_<对象>`**，其形态：
  ```javascript
  return { listOnTableLoaded, listOnTableDataChanged, listOnSelectedRowsChanged };
  ```

### 6.6 附：List API 完整参考

(来源: `List API__intro.md`、`summary__intro.md`、`summary__started.md`、`summary__change-log.md`)

#### 1.1 什么是 List API

在企企系统中，为了满足用户个性化业务需求，低代码平台需要提供可编程能力。List API 是**前端列表脚本编程指南**。

> List API 是和企企管理系统集成的在线脚本语言。它使我们的用户能够逐步向列表添加逻辑，使其更加强大和健壮。List API 是采用 Javascript 语言提供的。

#### 1.2 为什么要使用 List API

> 在一个模型驱动的应用形式中，客户端脚本不应该是应用自定义业务流程逻辑的首选方案。在我们对象和字段管理功能的自定义规则中为不了解 JavaScript 且不是开发人员的人提供了一种更好使用的方法方法以应用业务流程逻辑。
>
> 然而，在发现通用的标准列表特性不能满足用户业务需求的时候，您会发现使用 List API 对象模型的客户端脚本提供了一种强大的方法来扩展应用程序的行为并在客户端中启用自动化。

**推荐的优先顺序**：优先使用「对象和字段」中的**自定义规则**（无代码）；仅当自定义规则无法满足时，才使用 List API 客户端脚本。

#### 1.3 如何创建一个前端列表脚本（前端脚本 → 列表 子页签）

官方步骤（`List API__intro.md`）：

1. 登录企企应用。前提条件：**企业已开通开发者权益**，且当前用户已被授予 **企企智元平台** 权限。
2. 在系统中**切换到开发者环境**。
3. 进入 **对象和字段** 功能，找到希望创建脚本的业务对象。
4. 点击操作列中的 **配置**，进入**对象配置页面**。
5. 在对象配置页面中，找到 **前端脚本** 页签下的 **列表** 子页签。
6. 点击列表右上角的 **新增** 按钮，开始创建脚本。
7. 输入**脚本名称**后，点击 **创建脚本**。创建成功后会自动进入脚本代码编写界面。

**发布流程**：

> 创建脚本的时候，脚本默认是**没有发布**的。只有**发布了的脚本才会在表单中生效**。要发布脚本，需要进入前端脚本页签，执行脚本列表操作列中的 **发布**，或者在脚本编辑器中点击「**发布**」按钮。

**自动保存**：

> 脚本编写的时候，每隔 **5 秒钟**会自动保存编写的代码，避免丢失。你也可以在编写代码过程中通过热键：**Ctrl/Cmd + S** 保存。

#### 1.4 注册模型：`thisApp` 对象

列表脚本通过给 `thisApp` 对象挂载函数来注册事件处理器：

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  // ...
};
```

一个列表对象下可以编写**多个脚本**（脚本列表可新增多条），所有已发布脚本的入口点会被合并到同一个编译产物中执行。

#### 1.5 可用的脚本入口点（List API）

List API 只有 **三个** 入口点。这一点在编译产物的 `return` 语句中得到直接印证（详见 [2.2 节](#22-编译产物的结构)）：

| 入口点 | 说明 |
| --- | --- |
| `listOnTableLoaded` | 列表页面初次加载，或切换栏目方案并查询数据后触发 |
| `listOnTableDataChanged` | 数据查询/刷新完成后触发 |
| `listOnSelectedRowsChanged` | 行选中项改变后触发 |

> **注意命名不一致**：`List API__Examples__button.md` 中有一处示例使用了 `thisApp.listOnRowSelectedChanged`（见 [6.5 节](#65-根据选中行设置按钮状态)），而正式入口点名称是 `listOnSelectedRowsChanged`。原始示例的双引号包裹代码块中也写的是 `listOnRowSelectedChanged`。**建议以 `listOnSelectedRowsChanged` 为准**，该文档疑似笔误（文档未说明两者是否为别名）。

#### 1.6 版本沿革

(来源: `summary__change-log.md`)

```
### 2024

#### 2024-04-15
- 提供列表开放能力，支持客开自定义列表toolbar、行按钮
- 提供 qiqi.builder支持自定义渲染表单
```

**列表开放能力（自定义列表 toolbar / 行按钮）于 2024-04-15 上线**，这是 List API 的起点。

其它与 List API 相关的共享能力变更：

| 日期 | 变更 |
| --- | --- |
| 2023-12-18 | `qiqi.util` 下支持获取地理位置 api（即 `getGeocoder`） |
| 2023-03-16 | pageContext 下提供 `graphql(gql: string)` 方法 |
| 2023-03-09 | 提供后端脚本函数调用功能（即 `qiqi.jsf.call`） |
| 2022-06-09 | 提供 math 函数（`qiqi.math`） |

---

### 2. 调试与运行机制

(来源: `List API__List API Reference__Howto.md`)

#### 2.1 ES7 编写 / ES5 发布

> 我们在编写脚本函数的时候，是可以使用 **ES7** 的语法来编写代码的。这样可以让我们使用 `async` 和 `await` 语法。但是，在运行时候，为了兼容不同的浏览器，我们在**发布脚本函数的时候，会将代码编译为 ES5 的语法**。然而，我们编译后的 ES5 的代码是比较难进行问题定位的。

**调试模式开关**：在浏览器开发者工具的控制台输入：

```javascript
window.__debug_jsf__ = true
```

开启后，再次加载页面，浏览器中加载的就是**未编译的 ES7 源码**，便于断点调试。

#### 2.2 编译产物的结构

脚本文件命名格式：

```
_js_client_api_list_<对象名称>
```

例如报销单（`Reimburse`）的列表脚本文件为 `_js_client_api_list_Reimburse.js`。

编译产物骨架（**列表脚本**，ES5 形式）：

```javascript
(function anonymous(qiqi,__debug__,console
) {
/*
AddOrUpdate
*/
const script0 = {};
(function(thisApp) {
// ---- BEGIN ----
// ... 用户编写的代码（发布时被编译为 ES5） ...
thisApp.listOnTableLoaded = async (ctx) => {
  ctx.getCurrentContext().list.getRowActionBar().addButton({
    key: 'editApproval',
    text: '修改审批人',
    icon: 'iconbianji',
    onClick: (clickCtx) => {
      batchUpdate(['x'], 'x')
    }
  })
};
// ---- END ----
})(script0);

const listOnTableLoaded = function(context) {
  if (script0.listOnTableLoaded) {
    script0.listOnTableLoaded(context)
  }
}
const listOnTableDataChanged = function(context) {
  if (script0.listOnTableDataChanged) {
    script0.listOnTableDataChanged(context)
  }
}
const listOnSelectedRowsChanged = function(context) {
  if (script0.listOnSelectedRowsChanged) {
    script0.listOnSelectedRowsChanged(context)
  }
}
return {
  listOnTableLoaded,
  listOnTableDataChanged,
  listOnSelectedRowsChanged,
};
//# sourceURL=_js_client_api_list_Reimburse.js
})
```

**关键观察点**：

1. 脚本函数注入到沙箱参数 `qiqi`、`__debug__`、`console` 中执行（即 `qiqi.*` 是注入的全局对象，非 `window` 属性）。
2. `thisApp` 实际就是内部的 `script0` 对象；平台只读取三个固定名称的入口点。
3. 每个已发布脚本产生一个编号对象（`script0`、`script1`……），编译产物中可以看到注释 `/* AddOrUpdate */`。

#### 2.3 调试示例完整代码

用户在编辑器中编写的源码（原文）：

```javascript
const batchUpdate = async (ids, userId) => {
  try {
    qiqi.ui.spinner.show()
    await qiqi.jsf.call('BackendScriptA', ids.map(id => ({
      id,
      csFieldA: userId,
      editFlag: 'update',
    })))
  } finally {
    qiqi.ui.spinner.hide()
  }
}

thisApp.listOnTableLoaded = async (ctx) => {
  ctx.getCurrentContext().list.getRowActionBar().addButton({
    key: 'editApproval',
    text: '修改审批人',
    icon: 'iconbianji',
    onClick: (clickCtx) => {
      batchUpdate(['x'], 'x')
    }
  })
};
```

同一段代码经过 ES5 编译后的形式（原文节选）：

```javascript
(function anonymous(qiqi,__debug__,console
) {
/*
AddOrUpdate
*/
const script0 = {};
(function(thisApp) {
// ---- BEGIN ----
function asyncGeneratorStep(gen, resolve, reject, _next, _throw, key, arg) { try { var info = gen[key](arg); var value = info.value; } catch (error) { reject(error); return; } if (info.done) { resolve(value); } else { Promise.resolve(value).then(_next, _throw); } }
function _asyncToGenerator(fn) { return function () { var self = this, args = arguments; return new Promise(function (resolve, reject) { var gen = fn.apply(self, args); function _next(value) { asyncGeneratorStep(gen, resolve, reject, _next, _throw, "next", value); } function _throw(err) { asyncGeneratorStep(gen, resolve, reject, _next, _throw, "throw", err); } _next(undefined); }); }; }
var batchUpdate = /*#__PURE__*/function () {
  var _ref = _asyncToGenerator( /*#__PURE__*/regeneratorRuntime.mark(function _callee2(ids, userId) {
    return regeneratorRuntime.wrap(function _callee2$(_context2) {
      while (1) {
        switch (_context2.prev = _context2.next) {
        case 0:
          _context2.prev = 0;
          qiqi.ui.spinner.show();
          _context2.next = 4;
          return qiqi.jsf.call('BackendScriptA', ids.map(function (id) {
            return {
              id: id,
              csFieldA: userId,
              editFlag: 'update'
            };
          }));
        case 4:
          _context2.prev = 4;
          qiqi.ui.spinner.hide();
          return _context2.finish(4);
        case 7:
        case "end":
          return _context2.stop();
        }
      }
    }, _callee2, null, [[0,, 4, 7]]);
  }));
  return function batchUpdate(_x2, _x3) {
    return _ref.apply(this, arguments);
  };
}();
thisApp.listOnTableLoaded = async (ctx) => {
  ctx.getCurrentContext().list.getRowActionBar().addButton({
    key: 'editApproval',
    text: '修改审批人',
    icon: 'iconbianji',
    onClick: function onClick(clickCtx) {
      batchUpdate(['x'], 'x')
    }
  })
};
// ---- END ----
})(script0);
// ... listOnTableLoaded / listOnTableDataChanged / listOnSelectedRowsChanged 包装 ...
//# sourceURL=_js_client_api_list_Reimburse.js
})
```

#### 2.4 注意：Howto 示例中与 API 文档的冲突

`List API__Howto.md` 中的示例使用了两个**在正式 API 文档中查不到**的成员：

| 示例中的用法 | 状态 |
| --- | --- |
| `ctx.getCurrentContext().list` | `Execution Context` 文档的 `getCurrentContext` 返回值表中，`listOnTableLoaded` 返回的是 **`TableLoadedContext`**（而非带 `.list` 的对象）；`TableLoadedContext` **没有独立文档页**。原文 `List Context` 中展示的是 `ctx.getListContext().list`。**文档未说明** `TableLoadedContext` 是否也有 `list` 属性。 |
| `ButtonOptions.icon` | `Models__Button.md` 的 `ButtonOptions` 定义中**没有** `icon` 属性；但 `Howto` 与 `button` 示例中都写了 `icon: 'iconbianji'`。**文档未说明** `icon` 的取值规范，疑似受支持但未文档化。 |

**结论**：编写脚本时以 `ctx.getListContext().list`（见 [5.3 节](#53-list-context)）和 `getRowActionBar()`（见 [4.5 节](#45-rowactionbar)）为准；`getCurrentContext().list` 出现在官方 Howto 中，可能同样有效，但无文档保证。`icon` 属性同理。

---

### 3. 列表事件（Client-side Events）

(来源: `List API__List API Reference__Client-side Events__List OnTableLoaded.md`、`...List OnTableDataChanged.md`、`...List OnSelectedRowsChanged.md`、`List API__List API Reference__Context__Execution Context.md`)

#### 3.1 事件总览

| 入口点 | 触发时机 | `getCurrentContext()` 返回 | `getEventArgs()` 返回 |
| --- | --- | --- | --- |
| `listOnTableLoaded` | 列表页面初次加载，或切换栏目方案并且查询数据后 | `TableLoadedContext` | `Object` |
| `listOnSelectedRowsChanged` | 行选中项改变后 | `SelectedRowsChangedContext` | `Object` |
| `listOnTableDataChanged` | 数据查询/刷新完成后 | `TableDataChangedContext` | `Object` |

> **注意**：上表中的 `TableLoadedContext` / `SelectedRowsChangedContext` / `TableDataChangedContext` 是 `Execution Context` 页给出的类型名。但 `List API Reference → Context` 下的独立页面标题分别名为 **`OnSelectedRowsChanged Context`** 与 **`OnTableDataChanged Context`**。文档未给出 `TableLoadedContext` 的独立页面。类型名与页面名不完全一致，属于文档内部不一致，无更权威说明。

**通用签名**：三个入口点接收单个参数 `ctx`（`ExecutionContext`），支持 `async` 异步函数：

```javascript
thisApp.listOnTableLoaded = async (ctx) => { /* ... */ }
thisApp.listOnTableDataChanged = (ctx) => { /* ... */ }
thisApp.listOnSelectedRowsChanged = (ctx) => { /* ... */ }
```

**返回值语义**：文档**未说明**任何列表事件的返回值具有特殊含义（不像表单的 `FormBeforeSave` 可以通过返回值阻止保存）。事件处理函数的返回值**未被文档描述为生效**，请勿依赖返回值控制流程；如需中止操作请使用 `qiqi.ui.message` / `qiqi.ui.dialog` 提示 + 提前 `return`。

---

#### 3.2 `listOnTableLoaded`

(来源: `List API__List API Reference__Client-side Events__List OnTableLoaded.md`)

> `listOnTableLoaded` 事件在**列表页面初次加载**或者**切换栏目方案并且查询数据后**触发。

**可以做些什么**：

> 此生命周期在列表初次显示或者切换栏目方案并且查询数据后触发，此时通过 **listNode（列表引用）** 可以获取当前列表的上下文信息（当前业务对象、显示模式）、**按钮添加**等等功能。

**典型用途**：

- 添加自定义 toolbar 按钮 / 行按钮（`addButton`）。
- 为智元平台中配置的按钮注册点击事件（`registerOnClick`）。
- 根据 `isSubGridMode`、`entityName`、`masterEntityName` 决定添加哪些按钮。
- 调用 `ctx.getPageContext().graphql(...)` 预取数据。
- 用 `ctx.setSharedVariable(...)` 向后续生命周期传递函数/变量。

**上下文对象**：见 [`OnTableDataChanged` 无独立 loaded 页；`Execution Context` 表]。文档没有为 `listOnTableLoaded` 提供独立的 Context 页面。**文档未说明** `TableLoadedContext` 自身有哪些字段/方法；实践中通过 `ctx.getListContext().list` 获取列表引用（`List Context` 页明确说明「列表上下文 (listContext) 提供对列表的引用, **在 onTableLoaded 事件调用时创建**」）。

---

#### 3.3 `listOnTableDataChanged`

(来源: `List API__List API Reference__Client-side Events__List OnTableDataChanged.md`、`...Context__OnTableDataChanged Context.md`)

> `listOnTableDataChanged` 事件在**数据查询/刷新完成后**触发。

**可以做些什么**：

> 通过该事件可以：
> - 通过变更后的数据控制行按钮、批量按钮的状态（`visible`、`disabled`）
> - 根据数据组织逻辑执行一些提示信息

**上下文对象 — `OnTableDataChanged Context`**：

> 列表数据改变事件上下文，在此事件中可以获取变更后所有行以及是否刷新触发

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `rows` readonly | `ListRowNode[]` | 数据行节点集合 |
| `isRefresh` readonly | `boolean` | 是否刷新（`refresh`）调用 |

**要点**：

- 这是**设置行按钮状态（`visible`/`disabled`）的唯一正确事件**（依赖行数据）。见 [6.5 节](#65-根据行数据控制行按钮状态)。
- 通过 `isRefresh` 区分「首次查询/翻页」与「主动调用 `list.refresh()` 导致的重新查询」。
- 设置按钮状态时建议包在 `ctx.getListContext().runInAction(() => {...})` 中以提升性能（见 [5.3 节](#53-list-context)）。

---

#### 3.4 `listOnSelectedRowsChanged`

(来源: `List API__List API Reference__Client-side Events__List OnSelectedRowsChanged.md`、`...Context__OnSelectedRowsChanged Context.md`)

> `listOnSelectedRowsChanged` 事件在**行选中项改变后**触发。

**可以做些什么**：

> 通过该事件可以：
> - 控制与已选行相关的批量按钮的状态（`visible`、`disabled`）

**上下文对象 — `OnSelectedRowsChanged Context`**：

> 已选行改变事件上下文

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `selectedRows` readonly | `ListRowNode[]` | 当前选中项集合 |

**要点**：

- 这是**设置「与选中行相关」的批量按钮状态的唯一正确事件**（见 [6.5 节](#65-根据选中行设置按钮状态)）。
- 也可以通过 `ctx.getListContext().list.selectedRows` 获取同样的集合（两者语义一致）。

---

#### 3.5 行按钮 / 工具栏按钮点击事件

(来源: `List API__List API Reference__Context__OnRowActionClick Context.md`、`...OnToolbarActionClick Context.md`)

列表 API **没有独立的 `listOnRowActionClick` / `listOnToolbarActionClick` 入口点**。按钮点击通过以下两种方式之一响应：

1. 在 `addButton({ ..., onClick: (clickCtx) => {...} })` 中直接定义 —— 此时 `clickCtx` 是 `ExecutionContext`。
2. 通过 `registerOnClick(onClick)` 在已存在的按钮实例上注册（脚本添加的按钮与智元平台配置的按钮都支持）。

**`OnRowActionClick Context`**（行按钮点击上下文）：

> 行按钮点击上下文，可以获取点击行的行节点

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `row` readonly | `ListRowNode` | 点击行的行节点 |
| `toggleValue` readonly | `boolean` | 开关按钮状态 |

**`OnToolbarActionClick Context`**（toolbar 按钮点击上下文）：

> toolbar按钮点击上下文

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `toggleValue` readonly | `boolean` | 开关按钮状态 |

**关于 `toggleValue`**：文档仅说明「开关按钮状态」，**未说明**它是如何被触发的、是否为 boolean 开关型按钮的当前值，也**未在 `ButtonOptions`/`Button` 模型中列出**对应的开关型按钮声明方式。**文档未说明**。请勿臆测。

**`OnRowActionClick Context` 的获取方式**：文档把它定义为行按钮点击的上下文，但在示例中点击回调里出现的是 `clickCtx.getCurrentContext().row`（见 [6.7 节](#67-行按钮使用-registeronclick)），另有旧示例写作 `clickCtx.getCurrent().row`（见 [6.2 节](#62-添加行按钮)）。**注意**：`getCurrent()` 与 `getCurrentContext()` 是**两个不同的方法名**，两者中只有 `getCurrentContext()` 在 `Execution Context` 文档中有定义。`getCurrent()` **未在任何 API 文档中定义**，疑似笔误，建议统一使用 `clickCtx.getCurrentContext().row`。

---


### 4. 列表节点模型（Models）

#### 4.1 模型关系图

```
ExecutionContext
 ├─ getListContext() ──► ListContext
 │                        ├─ .list ──────────► ListNode
 │                        │                     ├─ .rows ──────────► ListRowNode[]
 │                        │                     ├─ .selectedRows ──► ListRowNode[]
 │                        │                     ├─ .data
 │                        │                     ├─ getRowAt(rowIndex) ──► ListRowNode
 │                        │                     ├─ refresh() ──► Promise<void>
 │                        │                     ├─ getToolbar() ──────► Toolbar
 │                        │                     └─ getRowActionBar() ─► RowActionBar
 │                        └─ runInAction(action)
 └─ getPageContext() ───► PageContext (graphql, getActionBar, getToolBar, getPassParams)
```

---

#### 4.2 `ListNode`

(来源: `List API__List API Reference__Models__ListNode.md`)

> 列表节点 (ListNode) 提供对列表的引用。

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `isSubGridMode` readonly | `boolean` | 是否为明细模式 |
| `entityName` readonly | `string` | 当前列表使用的业务对象（查询实体） |
| `masterEntityName` readonly | `string` | 当前列表使用的业务对象的表头业务对象，如果 `isSubGridMode = false` 时与 `entityName` 一致 |
| `data` readonly | `Record<string, Record<string, any>>[]` | 列表当前页数据，如无分页则是全部数据，否则为页码对应页数据 |
| `rows` readonly | `Array<ListRowNode>` | 列表行节点集合 |
| `total` readonly | `number` | 列表数据总数，注意：**非当前页数据总数** |
| `pageNumber` readonly | `number` | 当前页码 |
| `pageSize` readonly | `number` | 当前页容 |
| `selectedRows` readonly | `Array<ListRowNode>` | 列表当前选中行节点集合 |
| `getRowAt(rowIndex)` | 参数：`rowIndex: number` 行索引<br>返回：`ListRowNode<void>` | 获取行引用 |
| `refresh()` | 参数：无<br>返回：`Promise<void>` | 刷新列表数据 |
| `getToolbar()` | 参数：无<br>返回：`Toolbar` | 获取列表头部按钮区域，通过 toolbar 可以定制列表头部按钮区域的按钮 |
| `getRowActionBar()` | 参数：无<br>返回：`RowActionBar` | 获取列表行按钮区域，通过 rowActionBar 可以定制列表行按钮区域的按钮 |

> **原文排版说明**：原文中 `isSubGridMode readonly`、`entityName readonly` 等处的「readonly」与属性名之间在 HTML 中本有加粗/单元格分隔，清洗后粘连。本文已按语义拆分。
>
> **`ListRowNode<void>`** 是原文写法，泛型参数 `<void>` 在文档中未作解释。
>
> **`total` 语义警告**：文档特别提醒这是**数据总数**而非**当前页数据总数**（即符合条件记录的总条数）。

---

#### 4.3 `ListRowNode`

(来源: `List API__List API Reference__Models__ListRowNode.md`)

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `value` readonly | `Record<string, any>` | 行数据 |
| `rowIndex` readonly | `number` | 行索引 |
| `isSubGridRow` readonly | `boolean` | 是否为明细行 |
| `masterRowNode` readonly | `ListRowNode` | 行的表头节点，如果 `isSubGridRow = false`，则返回**当前节点** |
| `selected` | `boolean` | 行选中状态 |

**要点**：

- `selected` 是**唯一可写**的属性（其余为 `readonly`），用于程序化控制行选中。写入选区时建议包在 `runInAction` 中。
- `masterRowNode` 的「向上归一」语义是明细模式下去重的关键：在明细模式下多行可能对应同一表头，因此官方示例用
  `Array.from(new Set(rows.map(row => row.masterRowNode.id)))` 去重得到表头 ID 集合。
- **`masterRowNode.id` 未在 `ListRowNode` 属性表中列出**：属性表只有 `value`、`rowIndex`、`isSubGridRow`、`masterRowNode`、`selected`，**没有 `id`**。但全部官方示例（`List Context`、`Examples__button`、`Howto`）都使用 `row.masterRowNode.id` / `row.id`。**文档未说明** `id` 的正式来源——推测 `ListRowNode` 继承自某个带 `id` 的基类节点（文档未提供该基类页面）。这是文档与示例的明确不一致，需注意。
- 行数据本身应通过 `row.value.<字段名>` 访问（`value` 是行数据 `Record<string, any>`）。但注意 [6.6 节](#66-根据行数据控制行按钮状态) 的官方示例直接使用了 `row.billFullStatusObject.id`（**绕过了 `.value`**），同样属于文档未说明的用法。

---

#### 4.4 `Toolbar`

(来源: `List API__List API Reference__Models__Toolbar.md`)

> Toolbar 是列表页面自定义按钮管理类，提供自定义按钮的添加、显示控制等等...

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `addButton(button)` | 参数：`button: ButtonOptions`<br>返回：`Button` | 添加自定义按钮 |
| `removeButton(key)` | 参数：`key: string` 按钮标识<br>返回：无 | 根据按钮标识 `key` 设置对应按钮的可见状态 |
| `getButton(key)` | 参数：`key: string` 按钮标识<br>返回：`Button` | 根据按钮标识 `key` 获取 `Button` |

> **文档内部矛盾**：`removeButton(key)` 的描述写的是「根据按钮标识 key **设置对应按钮的可见状态**」，这看起来是从别处复制粘贴的错误描述——按方法名它应当是**移除按钮**。对照 `Form API` 的 `actionBar.removeButton(key)`：「在增加的自定义按钮中，找到 key 对应的按钮并且**删除**」。因此 `removeButton` 的**实际语义应为移除按钮**，但 List 文档的描述文字有误。**文档未给出权威澄清。**
>
> **`removeButton` 返回类型**：原文写「返回：无」，即 `void`。
>
> **`getButton(key)` 返回值**：`Button`（原文如此；如果 key 不存在时的行为**文档未说明**）。

---

#### 4.5 `RowActionBar`

(来源: `List API__List API Reference__Models__RowActionBar.md`)

> Toolbar 是列表页面自定义按钮管理类，提供自定义按钮的添加、显示控制等等...
> （原文如此——`RowActionBar` 页面的引言文字误复制了 `Toolbar` 的描述。）

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `addButton(button)` | 参数：`button: Omit<ButtonOptions, 'menuItems'>`<br>返回：无 | 添加自定义按钮，**行按钮现阶段无法添加菜单按钮（`menuItems` 属性无效）** |
| `removeButton(key)` | 参数：`key: string` 按钮标识<br>返回：无 | 根据按钮标识 `key` 设置对应按钮的可见状态 |
| `getButton(key)` | 参数：`key: string` 按钮标识<br>返回：`Button` | 获取**列按钮**引用 |
| `getRowButton(key, rowIndex)` | 参数：`key: string` 按钮标识，`rowIndex: number` 行索引<br>返回：`Button` | 获取**行按钮**引用 |

**注意（原文）**：

> 注意：`registerOnClick` 在**行按钮**中无效，需要使用同级的 `getButton` 获取**列按钮**注册点击事件

**关键点归纳**：

- **行按钮不支持 `menuItems`**（行上无法加菜单按钮），因此参数类型是 `Omit<ButtonOptions, 'menuItems'>`。
- **行按钮不支持 `registerOnClick`**：需要在 `getRowActionBar().getButton(key)` 得到的**列按钮**实例上注册，而不是 `getRowButton(...)` 得到的行按钮实例。
- `getButton(key)` 在 `RowActionBar` 上返回的是「列按钮」（即整列共享的按钮模板），`getRowButton(key, rowIndex)` 返回的是某一行的具体按钮实例。**状态控制（`visible`/`disabled`）应作用于 `getRowButton` 的返回值**（见 [6.6 节](#66-根据行数据控制行按钮状态)），但官方示例也出现过 `rowActionBar.getButton('approval', row.rowIndex)` 的**两参数**写法（见 [6.6 节](#66-根据行数据控制行按钮状态)），与这里的 `getRowButton(key, rowIndex)` 单参数表签名**冲突**。**文档未说明** `getButton` 是否也接受 `rowIndex` 第二参数。
- 与 `Toolbar` 类似，`removeButton` 的描述文字疑似复制错误（应为移除按钮）。

---

#### 4.6 `Button`

(来源: `List API__List API Reference__Models__Button.md`)

##### `Button`（按钮实例）

> 按钮实例

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `disabled` | `boolean` | 按钮禁用状态 |
| `visible` | `boolean` | 按钮可见状态 |
| `registerOnClick(onClick: (ctx) => any)` | `ctx: ExecutionContext<CurrentContext>` | 注册按钮点击事件，`CurrentContext` 由具体按钮调用方确定 |

##### `ButtonOptions`（按钮定义）

> 按钮定义

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `text` | `string` | 按钮的标签文本 |
| `key` | `string` | 按钮的识别标识 |
| `onClick(ctx)` | 参数：`ctx: ExecutionContext<CurrentContext>`<br>返回：`any` | 点击按钮的执行程序，`CurrentContext` 由具体按钮调用方确定 |
| `menuItems` | `MenuItem[]` | 按钮的菜单项 |

##### `MenuItem`（菜单项定义）

> 菜单项定义

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `text` | `string` | 菜单项的标签文本 |
| `disabled` | `boolean` | 菜单项可用状态 |
| `onClick(ctx)` | 参数：`ctx: ExecutionContext<CurrentContext>`<br>返回：`any` | 点击菜单项的执行程序，`CurrentContext` 由具体按钮调用方确定 |

**要点**：

- `Button` 的两个状态属性 `disabled` / `visible` 是**可写**的（示例中直接赋值），用于 UI 状态控制。
- `ButtonOptions` **未文档化** `disabled` / `visible` / `icon` 三个属性；但 `icon` 在 `Howto` 和 `button` 示例中被使用（如 `icon: 'iconbianji'`），且 `Form API` 的 `ButtonOptions` 表格里**有** `disabled` / `visible`。因此 List 的 `ButtonOptions` 很可能也支持这些属性，但**List API 文档未列出**。构造 `ButtonOptions` 时的参数类型问题参见 [6.3 节](#63-根据-listnode-上下文信息添加按钮) 中 `addButton` 的形参命名歧义。

---

#### 4.7 `addToolbarButton` 类 API 的名称澄清

**重要**：任务描述中提到的 `addToolbarButton` 风格 API **在官方文档中不存在**。

List API 中新增按钮的**唯一**文档化入口是：

```javascript
ctx.getListContext().list.getToolbar().addButton(options)        // 头部（批量）按钮
ctx.getListContext().list.getRowActionBar().addButton(options)   // 行按钮
```

两个 `addButton` 的返回值不同：

- `Toolbar.addButton(button)` 返回 **`Button`**（文档明确）。
- `RowActionBar.addButton(button)` 返回 **无**（文档写「返回：无」）。因此拿到行按钮实例必须再用 `getRowButton(key, rowIndex)`。

---


### 5. 上下文对象（Context）

(来源: `List API__List API Reference__Context__*.md`、`Form API__Form API Reference__Context__Execution Context.md`、`Form API__Form API Reference__Context__Page Context.md`)

#### 5.1 `ExecutionContext`（执行上下文）

(来源: `List API__List API Reference__Context__Execution Context.md`)

> 执行上下文定义了代码执行的事件上下文。

| 方法 | 返回值 | 描述 |
| --- | --- | --- |
| `getListContext` | `ListContext` | 返回列表的引用 |
| `getPageContext` | `PageContext` | 返回页面的引用 |
| `getCurrentContext` | `CurrentContext` | 根据调用方法的位置返回对表单或表单项的引用。 |
| `getEventArgs` | `Object` | 返回触发事件程序方法的对象。 |
| `getSharedVariable` | `any` | 返回通过 `setSharedVariable` 方法设置的变量。 |
| `setSharedVariable` | （原文空） | 设置一个可以在多个事件处理程序中可以共享的变量 |

> **补充**：表单版 `Execution Context` 文档中 `setSharedVariable` 的返回值写作 `any`；列表版写作空白。按表单版推断其返回值为 `any`（通常返回被设置的值），但**列表文档未说明**。
>
> **`getCurrentContext` 描述中的「表单或表单项」**是从表单文档复制过来的措辞——在**列表上下文**中，它应为「列表或列表项」之意。**文档未对本页措辞做适配**。
>
> **`getCurrentContext` 不在 `Execution Context` 的方法表中单独成节**（列表版没有 `## getCurrentContext` 章节），但它出现在方法表中，且下文有一节标题为 `## getCurrentContext`——该节的返回值表见 [5.2 节](#52-getcurrentcontext-的返回值)。

**共享变量 / 函数**示例（原文）：

> 脚本1：

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  const fn1 = () => {
    alert('fn1');
  }
  // 把fn1设置成可共享的函数， 后面（文件后面的顺序，并且 listOnTableLoaded 后执行的生命周期函数）脚本也可以使用
  ctx.setSharedVariable('fn1', fn1);
};
```

> 脚本2：

```javascript
thisApp.listOnTableDataChanged = (ctx) => {
  const fn1 = ctx.getSharedVariable('fn1');
  fn1();
};
```

**共享变量的作用域规则（重要）**：

- 共享变量**只在同一个编译单元内的、在设置之后（文件后面的顺序）执行的生命周期函数**之间可见。
- 因此：`listOnTableLoaded` 中设置的变量，可以被 **`listOnTableDataChanged`** 和 **`listOnSelectedRowsChanged`** 读取（因为它们在生命周期上后执行）。
- **反向不可行**：`listOnTableDataChanged` 中设置的变量，**不能在 `listOnTableLoaded` 中读取**。
- 同一个对象下**多个脚本**共享同一个 `script0`-级别的上下文吗？——从「文件后面的顺序」这一措辞看，共享是按**同一个脚本文件（`_js_client_api_list_<对象>`）内的顺序**生效的。**文档未明确说明跨脚本文件的可见性。**

**`getEventArgs` 返回值**（原文表）：

| 事件 | 返回对象 |
| --- | --- |
| `listOnTableLoaded` | `Object` |
| `listOnSelectedRowsChanged` | `Object` |
| `listOnTableDataChanged` | `Object` |

**`getEventArgs` 的具体内容**：列表文档只说返回 `Object`，**未列任何字段**（对比表单版 `onSave` 会返回带 `disableAsyncTimeout()` / `cancel()` 的对象）。**列表事件没有文档化的 `disableAsyncTimeout` / `cancel` 能力**，也**没有异步超时控制**说明。

---

#### 5.2 `getCurrentContext` 的返回值

(来源: `List API__List API Reference__Context__Execution Context.md`)

> 返回触发事件程序方法对应的上下文对象。
> 根据触发的不同事件，`getCurrentContext` 返回的值类型是不相同的。

| 事件 | 返回对象 |
| --- | --- |
| `listOnTableLoaded` | `TableLoadedContext` |
| `listOnSelectedRowsChanged` | `SelectedRowsChangedContext` |
| `listOnTableDataChanged` | `TableDataChangedContext` |

在**按钮点击回调**中，`getCurrentContext()` 返回点击上下文（行按钮点击时为 `OnRowActionClick Context`，见 [3.5 节](#35-行按钮--工具栏按钮点击事件)）。

---

#### 5.3 `List Context`

(来源: `List API__List API Reference__Context__List Context.md`)

> 列表上下文 (listContext) 提供对列表的引用, **在 `onTableLoaded` 事件调用时创建**。

##### `list`

> 返回：`ListNode` 列表对象。

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  const list = ctx.getListContext().list;

  // 整单模式时
  if (!list.isSubGridMode) {
    // 添加批量按钮
    list.getToolbar().addButton({
      key: 'batchDelete',
      text: '批量删除',
      onClick: (clickCtx) => {
        const masterIds = Array.from(new Set(clickCtx.getListContext().list.selectedRows.map(row => row.masterRowNode.id)));
        // do batch delete
        await batchDelete(masterIds);
        // 删除后刷新列表数据
        clickCtx.getListContext().list.refresh();
      }
    })
  }

  // 添加行按钮
  list.getToolbar().addButton({
    key: 'delete',
    text: '删除',
    onClick: (clickCtx) => {
      // 当前行的表头 ID
      const masterId = clickCtx.getCurrent().row.masterRowNode.id;
      // do batch delete
      await batchDelete([masterId]);
      // 删除后刷新列表数据
      clickCtx.getListContext().list.refresh();
    }
  })
}
```

> **原文示例问题**：这段官方示例中，第二个 `addButton` 注释写的是「添加行按钮」，但调用的是 `list.getToolbar().addButton(...)`（**依旧是 toolbar**），而不是 `list.getRowActionBar().addButton(...)`；且 `onClick` 中使用了 `clickCtx.getCurrent()`（未文档化的方法名）。**该示例疑似有误**，正确写法应参考 [6.2 节](#62-添加行按钮) 的 `Examples__button.md` 版本。
>
> 另外此示例的两个 `onClick` 都使用了 `await`，但回调**未声明为 `async`**。这也是原文现状。

##### `runInAction(action: () => void): void;`

> 列表(可观察数据)批量操作（如行数据的选中状态）， 可以提升处理性能

```javascript
thisApp.listOnTableDataChanged = async (ctx) => {
  const runInAction = ctx.getListContext().runInAction;
  // 当数据刷新后设置偶数行全部选中,奇数行非选中
  runInAction(() => {
    list.rows.forEach((row, idx) => {
      row.selected = idx % 2 === 1
    })
  });
}
```

> **原文示例问题**：该示例中 `list` 未在本函数作用域内定义（它来自上一个示例片段，或应当写成 `ctx.getListContext().list.rows`）。**示例本身不完整**。
>
> 注意示例中从 `getListContext()` 解构出了 `runInAction` 方法并存为局部变量再调用。`qiqi.math` 文档明确警告过解构导致 `this` 指针丢失的问题（见 [7.3 节](#73-qiqimath)）；`runInAction` 是否也有该问题**文档未说明**。为稳妥起见建议直接链式调用：`ctx.getListContext().runInAction(() => {...})`。

**`runInAction` 的作用**：包裹对可观察数据（observable，如 `row.selected`、`button.visible`、`button.disabled`）的**批量修改**，避免每次赋值都触发一次 UI 重算，从而提升性能。官方在按钮状态控制示例中大量成对使用它。

---

#### 5.4 `Page Context`（列表页面上下文）

(来源: `List API__List API Reference__Context__Page Context.md`)

> 当前列表页面的上下文引用。

##### `graphql(gql)`

> 通过这个方法直接将 gql 字符串传递给后端执行。
> 参数：只有一个 gql 查询字符串
> 返回：`Promise<ResponseData>`

示例（原文）：

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  ctx.getListContext().getActionBar().addButton({
    key: 'clickMe',
    text: '点我',
    onClick: async () => {
      const resp = await ctx.getPageContext().graphql(
        `
          {
            data: Department(criteriaStr: "((isLeaf=true) AND (exists(select orgDept.id from OrgDepartmentView orgDept where orgDept.legalEntityOrgId in (select ownerLegalEntityOrgId from Organization where id in ('K4WUXS50JUD0011')) and orgDept.departmentId = m.id) ) AND ((disabledTime IS NULL OR TO_TIMESTAMP(1678291200) < disabledTime)) AND ((disabledTime IS NULL OR TO_TIMESTAMP(1678291200) < disabledTime)))", firstResult: 0, maxResult: 200, sorts: [{name: "code", isDesending: false}], actionId: "add", contextField: "department", contextDataScopeOrgIds: ["K4WUXS50JUD0011"], contextObject: "RevenueConfirmation", contextOrgIds: ["K4WUXS50JUD0011"], isDisabledOrgScope: true) {
              id
              name
              code
              idPath
              parents {
                id
                name
              }
              parent {
                code
                name
                id
                idPath
              }
              isLeaf
              disabledTime
              character {
                id
                title
              }
              manager {
                id
                name
              }
              executive {
                id
                name
              }
              annualNumber
              description
              _ctrlViewMethod
              _ctrlViewFields
            }
            count: AggregateQueryOne(entity: "Department", criteriaStr: "((isLeaf=true) AND (exists(select orgDept.id from OrgDepartmentView orgDept where orgDept.legalEntityOrgId in (select ownerLegalEntityOrgId from Organization where id in ('K4WUXS50JUD0011')) and orgDept.departmentId = m.id) ) AND ((disabledTime IS NULL OR TO_TIMESTAMP(1678291200) < disabledTime)) AND ((disabledTime IS NULL OR TO_TIMESTAMP(1678291200) < disabledTime)))", actionId: "add", contextField: "department", contextDataScopeOrgIds: ["K4WUXS50JUD0011"], contextObject: "RevenueConfirmation", contextOrgIds: ["K4WUXS50JUD0011"], isDisabledOrgScope: true) {
              count: aggr(expr: "count(*)")
            }
          }
        `
      );
      console.log('api: ',resp.data);
    },
  })
};
```

> **原文示例问题**：该示例调用 `ctx.getListContext().getActionBar().addButton(...)`。但 `ListContext` 的 API 文档**只有 `list` 和 `runInAction` 两个成员**，`getActionBar()` **不是 `ListContext` 的方法**。`getActionBar()` 是 **`Form API` 的 `PageContext`** 上的方法（见 [8.2 节](#82-pagecontext-的方法对比)）。**该示例疑似是从表单文档复制而来未修正**，在列表脚本中 `getListContext().getActionBar()` 应当不可用；应改用 `ctx.getListContext().list.getToolbar()`。
>
> `isDesending` 是原文拼写（正确拼写应为 `isDescending`），GraphQL 参数名按原文保留。**文档未说明**正式参数名。

**列表 `PageContext` 的方法清单**：`List API__List API Reference__Context__Page Context.md` 页面**仅文档化了 `graphql(gql)` 一个方法**。`getActionBar()`、`getToolBar()`、`getPassParams()` **未在列表 Page Context 页出现**（它们出现在表单版 Page Context 页）。列表页的 `PageContext` 是否也支持这些方法，**文档未说明**。

> 📌 上例里的 `AggregateQueryOne` 只做**单值计数**（`aggr(expr:"count(*)")`，不带 `isGroup`）。要在这条 `graphql()` 里做**分组统计 / `having` 过滤**，改用 `AggregateQueryList` + `aggr(expr, isGroup: true)`，写法与坑见 `jsf-backend.md` §8.6.1（⚠️ 尤其：**不写 `maxResult` 会返回全部分组**）。

---

#### 5.5 关于 `tenantId` / `userId` / `currentOrgId`

**重要澄清**：任务描述中列举的 `tenantId`、`userId`、`currentOrgId` **并不存在于 List API 的上下文对象中**。在全部 List API 文档（intro / Howto / Client-side Events / Context / Models / Examples）的检索中：

- `tenantId` **零出现**。
- `currentOrgId` **零出现**。
- `userId` **仅作为 Howto 示例中用户自定义函数 `batchUpdate(ids, userId)` 的形参名出现**，与平台上下文无关。

**获取当前登录用户与企业/组织的正确途径**是全局模块 **`qiqi.runtime`**（来源: `summary__Global API__qiqi.runtime.md`）：

| 属性 | 返回 | 说明 |
| --- | --- | --- |
| `qiqi.runtime.loginUser` | `Object` | 当前登录用户对象，字段见下 |
| `qiqi.runtime.loginOrg` | `Object` | 当前登录组织对象，字段见下 |
| `qiqi.runtime.businessDate` | `Date` | 用户登录日期 |
| `qiqi.runtime.device` | `string` | 当前脚本运行的设备环境 |

`loginUser` 字段：

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `id` | `string` | 用户 id |
| `code` | `string` | 用户编码 |
| `name` | `string` | 用户名称 |
| `department.id` | `string` | 用户所在部门 id |
| `department.code` | `string` | 用户所在部门编码 |
| `department.name` | `string` | 用户所在部门名称 |
| `email` | `string` | 用户邮箱 |
| `mobile` | `string` | 用户手机 |
| `tenantId` | `string` | **用户登录企业 id** |
| `tenantName` | `string` | 用户登录企业名称 |

`loginOrg` 字段：

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `id` | `string` | 用户登录组织 id |
| `code` | `string` | 用户登录组织编码 |
| `name` | `string` | 用户登录组织名称 |

`qiqi.runtime.device` 取值：

- `web` — 桌面浏览器端
- `mobile` — 移动设备端（微信、企业微信、钉钉、飞书）

> **`currentOrgId` 不在任何已读文档中出现**。若脚本中需要「当前使用组织」，可用 `qiqi.runtime.loginOrg.id`（登录组织）。**「当前使用组织」与「登录组织」是否为同一概念，文档未说明。**
>
> 若需要在 `runInAction(() => {})` 内直接引用变量，改用 `qiqi.math` 的注意事项同样适用于 `runInAction`；见 [5.3 节](#53-list-context) 的注记。

---


### 6. 按钮与状态管理实战（Examples）

(来源: `List API__List API Reference__Examples__button.md`)

#### 6.1 添加 Toolbar 按钮

> ### 添加 Toolbar 按钮

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  const list = ctx.getListContext().list;

  // 添加批量按钮
  list.getToolbar().addButton({
    key: 'batchDelete',
    text: '批量删除',
    onClick: (clickCtx) => {
      const masterIds = Array.from(new Set(clickCtx.getListContext().list.selectedRows.map(row => row.masterRowNode.id)));
      // do batch delete
      await batchDelete(masterIds);
      // 删除后刷新列表数据
      clickCtx.getListContext().list.refresh();
    }
  })
}
```

> 说明：`onClick` 回调内使用了 `await` 但未声明 `async`（原文如此）。批量删除后调用 `list.refresh()` 刷新数据。

#### 6.2 添加行按钮

> ### 添加行按钮

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  const list = ctx.getListContext().list;

  // 添加行按钮
  list.getToolbar().addButton({
    key: 'delete',
    text: '删除',
    onClick: (clickCtx) => {
      // 当前行的表头 ID
      const masterId = clickCtx.getCurrent().row.masterRowNode.id;
      // do batch delete
      await batchDelete([masterId]);
      // 删除后刷新列表数据
      clickCtx.getListContext().list.refresh();
    }
  })
}
```

> **原文问题（重要）**：该示例标题为「添加行按钮」，但代码调用的是 **`list.getToolbar().addButton(...)`**。对照同文档 [6.3 节](#63-根据-listnode-上下文信息添加按钮) 中确实使用 `list.getRowActionBar().addButton(...)` 的写法，可判断此处 `getToolbar()` 应为 **`getRowActionBar()`**，属官方文档笔误。**文档未作澄清。**
>
> 另外 `clickCtx.getCurrent()` 不是文档化的方法名（`Execution Context` 中只有 `getCurrentContext()`）。见 [3.5 节](#35-行按钮--工具栏按钮点击事件)。

#### 6.3 根据 listNode 上下文信息添加按钮

> ### 根据 listNode 上下文信息添加按钮

**（1）按展示模式（整单、明细）**

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  const list = ctx.getListContext().list;

  // isSubGridMode 代表是否是明细模式
  if (list.isSubGridMode) {
    // 明细模式时添加行按钮
    list.getRowActionBar().addButton({
      key: 'detailDelete',
      text: '明细删除',
      onClick: (clickCtx) => {
      }
    }) 
  }

  if (!list.isSubGridMode) {
    // 整单模式时添加整单删除按钮
    list.getRowActionBar().addButton({
      key: 'masterDelete',
      text: '整单删除',
      onClick: (clickCtx) => {
      }
    }) 
  }
}
```

**（2）按列表实体对象**

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  const list = ctx.getListContext().list;

  // entityName 当前列表实体，栏目、查询数据时的实体
  if (list.entityName === 'ReimburseItem') {
    // 实体为报销单明细时添加明细删除按钮
    list.getRowActionBar().addButton({
      key: 'detailDelete',
      text: '明细删除',
      onClick: (clickCtx) => {
      }
    }) 
  }

  if (list.entityName === 'Reimburse') {
    // 实体为报销单时添加整单删除按钮
    list.getRowActionBar().addButton({
      key: 'masterDelete',
      text: '整单删除',
      onClick: (clickCtx) => {
      }
    }) 
  }
}
```

**要点**：`isSubGridMode` 区分整单/明细展示模式；`entityName` 是**栏目/查询数据所用的实体**（明细模式下为明细实体，整单模式下为表头实体）。用这两个条件**决定是否添加按钮**（而非添加后再改状态）是官方推荐做法，见 [6.7 节](#67-根据整单明细模式实体控制按钮状态)。

#### 6.4 按钮状态管理：基本规则

> 按钮实例的状态有两个属性：
> - `visible`，控制按钮显示/隐藏（UI 不可见）
> - `disabled`，控制按钮的禁用/启用状态（UI 可见，决定是否能点击）

> 按钮状态可以通过对应位置的按钮 API 获取到按钮实例直接进行赋值操作。

##### toolbar 按钮状态控制

```javascript
// 添加批量删除按钮
thisApp.listOnTableLoaded = (ctx) => {
  // 1.添加 toolbar 区域批量删除按钮
  ctx.getListContext().list.getToolbar().addButton({
    key: 'batch-delete',
    text: '批量删除',
    onClick: (clickCtx) => {
      // execute delete
    }
  })

  // 2.获取按钮实例设置状态
  const batchDeleteBtn = ctx.getListContext().list.getToolbar().getButton('batch-delete');

  ctx.getListContext().runInAction(() => {
    // 设置禁用状态
    batchDeleteBtn.disabled = true;
    // 设置显示状态
    batchDeleteBtn.visible = false;
  })
}
```

##### 行按钮状态控制（骨架）

```javascript
// 添加批量删除按钮
thisApp.listOnTableLoaded = (ctx) => {
  // 1.添加行删除按钮
  ctx.getListContext().list.getToolbar().addButton({
    key: 'batch-delete',
    text: '批量删除',
    onClick: (clickCtx) => {
      // execute delete
    }
  })
}

// 行按钮比较特殊，依赖于行数据所以需在 listOnTableDataChanged 中处理状态
thisApp.listOnTableDataChanged = (ctx) => {
  const rowActionBar = ctx.getListContext().list.getRowActionBar();

  // 2.当数据加载完毕后获取行按钮实例设置状态
  ctx.getListContext().list.rows.forEach((row) => {
    const deleteBtn = rowActionBar.getRowButton('delete', row.rowIndex);
    ctx.getListContext().runInAction(() => {
      // 设置禁用状态
      deleteBtn.disabled = true;
      // 设置显示状态
      deleteBtn.visible = false;
    })
  })
}
```

> **原文问题**：第 1 步标题写「添加行删除按钮」，代码里却用 `getToolbar().addButton(...)`，且 `key` 是 `'batch-delete'`；第 2 步用的是 `rowActionBar.getRowButton('delete', ...)`。**key 不一致（`batch-delete` vs `delete`），示例无法直接运行。** 应以 [6.6 节](#66-根据行数据控制行按钮状态) 的完整示例为准。

#### 6.5 根据选中行设置按钮状态

> 下面的例子根据是否有选中行设置按钮的禁用状态

> ##### caution
> 如果按钮的状态**与选中行有关**，只能在 `listOnRowSelectedChanged` 事件中设置按钮的状态

```javascript
// 添加批量删除按钮
thisApp.listOnTableLoaded = (ctx) => {
  ctx.getListContext().list.getToolbar().addButton({
    key: 'batch-delete',
    text: '批量删除',
    onClick: (clickCtx) => {
      // execute delete
    }
  })
}

// 监听选中行变化
thisApp.listOnRowSelectedChanged = (ctx) => {
  const list = ctx.getListContext().list;
  // 设置禁用状态
  list.getToolbar().getButton('batch-delete').disabled = list.selectedRows.length === 0;
}
```

> **原文问题**：caution 块中写的事件名是 `listOnRowSelectedChanged`，代码中注册的也是 `thisApp.listOnRowSelectedChanged`。但正式入口点名是 **`listOnSelectedRowsChanged`**（见 [1.5 节](#15-可用的脚本入口点list-api)）。此为该页面的疑似笔误，**建议使用 `listOnSelectedRowsChanged`**。

#### 6.6 根据行数据控制行按钮状态

> 下面的例子根据行的单据完全状态是否是审批中设置按钮的 `visible`

> ##### caution
> 如果按钮的状态**与数据有关**，只能在 `listOnTableDataChanged` 事件中设置按钮的状态

```javascript
// 添加行审批按钮
thisApp.listOnTableLoaded = (ctx) => {
  ctx.getListContext().list.getRowActionBar().addButton({
    key: 'approval',
    text: '审批',
    onClick: (clickCtx) => {
      // execute approval
    }
  })
}

// 监听选中行变化
thisApp.listOnTableDataChanged = (ctx) => {
  const list = ctx.getListContext().list;
  const rowActionBar = list.getRowActionBar();

  list.rows.forEach(row => {
    // 根据行是否处理待审批控制审批按钮是否显示
    rowActionBar.getButton('approval', row.rowIndex).visible = row.billFullStatusObject.id === 'BillStatus.approving';
  })
}
```

**要点与疑点**：

- 使用 `row.billFullStatusObject.id === 'BillStatus.approving'` 判断单据状态。`billFullStatusObject` **未在 `ListRowNode` 属性表中列出**（属性表只有 `value`、`rowIndex`、`isSubGridRow`、`masterRowNode`、`selected`），也未通过 `.value` 访问。**文档未说明**该字段是行节点的直接属性还是应从 `row.value.billFullStatusObject` 获取。
- `BillStatus.approving` 是**文档中唯一出现的单据状态枚举值**（全文档检索仅此一处）。**完整枚举清单未提供。**
- 此处调用的是 **`rowActionBar.getButton('approval', row.rowIndex)`（两个参数）**，而 `RowActionBar` 的 API 表定义的是 **`getRowButton(key, rowIndex)`**（两个参数）与 **`getButton(key)`**（一个参数）。**两种写法在文档中并存**，`getButton` 是否接受第二个参数**文档未说明**。

#### 6.7 根据整单明细模式/实体控制按钮状态

> ##### caution
> **不推荐**使用展示模式/实体对象控制按钮状态。
> 推荐**根据不同模式/实体有效添加按钮**。下面例子根据模式添加按钮。

```javascript
// 添加行审批按钮
thisApp.listOnTableLoaded = (ctx) => {
  const list = ctx.getListContext().list;

  if (list.isSubGridMode) {
    // 如果是明细模式则添加行审批
    list.getRowActionBar().addButton({
      key: 'detail-approval',
      text: '明细审批',
      onClick: (clickCtx) => {
        // execute approval
      }
    })
  } else {
    // 否则整单模式添加批量审批
    list.getToolbar().addButton({
      key: 'master-approval',
      text: '整单审批',
      onClick: (clickCtx) => {
        // execute approval
      }
    })
  }
}
```

**官方推荐模式**：用 `if/else` **在 `listOnTableLoaded` 中按模式/实体决定添加哪些按钮**，而不是先都添加、再在数据事件里改 `visible`。

#### 6.8 使用 `registerOnClick` 注册按钮点击事件

> 除了在添加按钮时直接定义 `onClick` 回调函数外，还可以使用 `registerOnClick` 方法来注册按钮点击事件（**脚本添加的按钮和智元平台配置的按钮都支持**）。这种方式提供了更灵活的事件管理能力。

##### Toolbar 按钮使用 `registerOnClick`

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  const list = ctx.getListContext().list;

  // 使用 registerOnClick 注册点击事件
  list.getToolbar().getButton('apiName').registerOnClick(async (clickCtx) => {
    const list = clickCtx.getListContext().list;
    const masterIds = Array.from(new Set(list.selectedRows.map(row => row.masterRowNode.id)));

    if (masterIds.length === 0) {
      qiqi.ui.message.warning('请先选择要删除的数据');
      return;
    }

    // 确认删除
    const confirmed = await qiqi.ui.dialog.confirm({
      title: '确认删除',
      content: `确定要删除选中的 ${masterIds.length} 条数据吗？`
    });

    if (confirmed) {
      try {
        await batchDelete(masterIds);
        qiqi.ui.message.success('删除成功');
        // 刷新列表数据
        list.refresh();
      } catch (error) {
        qiqi.ui.message.error('删除失败：' + error.message);
      }
    }
  });
}
```

> **注意**：`getButton('apiName')` 中的 `'apiName'` 是一个**占位符**，代表智元平台中配置的按钮的 API 名称（`key`）。
>
> **`qiqi.ui.dialog.confirm` 的参数用法与文档不符**：此处用了 `{ title, content }`，但 `summary__Global API__qiqi.ui__dialog.md` 定义的 `confirm` options 属性是 **`title` / `message` / `confirmText` / `cancelText`**（**没有 `content`**）。见 [7.10 节](#710-qiqiuidialog)。**文档未说明** `content` 是否为受支持的别名。
>
> **`qiqi.ui.message.warning` / `.success` / `.error` 的方法名与文档不符**：`summary__Global API__qiqi.ui__message.md` 定义的是 **`show` / `showWarning` / `showSuccess` / `showError` / `clearMessage`**（**没有 `warning` / `success` / `error`**）。见 [7.11 节](#711-qiqiuimessage)。这是文档内部的重要不一致，使用时需以实际运行环境为准。

##### 行按钮使用 `registerOnClick`

```javascript
thisApp.listOnTableLoaded = async (ctx) => {
  const list = ctx.getListContext().list;

  // 为编辑按钮注册点击事件
  ctx.getListContext().list.getRowActionBar().getButton('list_editRow').registerOnClick(async (clickCtx) => {
    const row = clickCtx.getCurrentContext().row;
    const masterId = row.masterRowNode.id;

    // execute delete
    try {
      await doDelete(masterId);
      qiqi.ui.message.success('删除成功');
      // 刷新列表数据
      list.refresh();
    } catch (error) {
      qiqi.ui.message.error('删除失败：' + error.message);
    }
  });
}
```

**要点**：

- 行按钮通过 `getRowActionBar().getButton(key)`（**列按钮**）的 `registerOnClick` 注册，而不是 `getRowButton(...)`（见 [4.5 节](#45-rowactionbar) 的原文注意事项）。
- 点击上下文用 `clickCtx.getCurrentContext().row` 获取行节点——这是**文档化**的写法（对照 [6.2 节](#62-添加行按钮) 中未文档化的 `clickCtx.getCurrent()`）。
- 示例中的 `'list_editRow'` 是智元平台内置行按钮的 key（`list_` 前缀），说明**平台内置按钮也支持 `registerOnClick` 覆写/追加点击行为**。

---
