<!-- provenance: verbatim slice of 智元平台开发说明文档.md [7843-10649] sha256:2a148e947a50 -->
<!-- 一次性抽取快照；本仓不含生成器，正文可直接编辑修订。 -->

# VPage API 与 `qiqi.builder` 完整参考（§9）

> **原始出处**：`智元平台开发说明文档.md` 第 7843–10649 行（全文共 10829 行）。
> **内容为逐字副本，未作改写。** 引用其中任何契约前，请遵守文中的证据等级标注（⚠️ 文档矛盾 / 🕳️ 文档缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部文档）。
> 定位与排查入口见技能根目录 `SKILL.md`；产品定义请走 `qiqi-product-knowledge`（乐享）。

---

## 9. VPage API 与 `qiqi.builder` — 自定义页面与动态表单

> 来源：`http://front.openapi.77hub.com/client/docs/VPage API/intro` 及其 Reference 全树 + `summary/Global API/qiqi.builder/**`
> 对应知识库能力：**自定义页面**（2025-08-11 新增，`[PL-209] 自定义页面`）—— 支持前后端脚本配置、多表单、树形子表、表格行自定义按钮、表格数据联动，**仅 Web 端**。

### 9.1 VPage 是什么

> 官方原文：*「VPage API 提供了对**页面生命周期**和**页面级功能**的完整控制能力。通过 VPage API，您可以监听页面的初始化、激活、取消激活等事件，并获取页面上下文进行操作。」*

**核心功能**：页面生命周期管理、页面上下文操作、表单构建、操作栏管理。

**使用场景**：① 页面初始化时执行初始化逻辑 ② 监听页面切换事件执行业务逻辑 ③ 根据业务需求**动态创建和管理表单** ④ 添加自定义的页面操作按钮。

### 9.2 页面生命周期事件

| 事件 | 触发时机 |
| --- | --- |
| `pageOnInit` | 页面初始化 |
| `pageOnActive` | 页面激活（切入） |
| `pageOnDeActive` | 页面取消激活（切出） |

**打开自定义页面的入口**：
```javascript
qiqi.page.openVPage({ pageId, params })
```

### 9.3 页面上下文

| 上下文 | 成员 |
| --- | --- |
| `PageContext` | `graphql`、`changeTitle`、`getTitle`、`closeTab`、`getQueryParams` |
| `PageInitContext` | `addForm`、`getActionBar` |

> ⚠️ **`PageInitContext` 类型冲突**：接口只定义 `addForm()` / `getActionBar()`，但 `pageOnActive.md`、`PageContext.md`、`basic-usage.md` 的示例都在 `context` 上调用 `getPageContext()`；`basic-usage` 又在 `pageOnInit` 里用 `ctx.getCurrentContext()` 取页面上下文。**三种写法并存，权威签名未澄清。** 见 §10。

### 9.4 `qiqi.builder` —— 动态表单构建

用于在脚本里**动态构建一个表单弹窗**（`FormDialogBuilder`）。

> ⚠️ **入口函数名有三种写法并存**：`createFormDialogBuilder(options)`（intro）、`createDialogBuilder()`（FormDialogBuilder 全部示例）、`createDialogFormBuilder()`（basic-usage 示例）。**`options` 的内容完全未文档化。** 见 §10。

**`FormDialogBuilder` 主要方法**（8 个）：建字段（`addField`）、建子表（`addSubGrid`）、建页签（`Tabs`）、建块（`StackBlock`）、`open(options)`、`load()`、`getFormNode()` 等。

**`FieldType` 枚举 23 项**；`Field` 支持 `readonly` / `hidden` / `width` / `placeholder` / `options` / `style`（⚠️ 后 6 项**均未文档化**，仅见于示例）。

**builder 事件（7 个）**：`Dialog OnConfirm`、`Dialog OnCancel`、`Field OnChanged`、`Form OnLoad`、`SubGrid OnChanged`、`SubGridRow OnCreated`、`SubGridRow OnInit`。

**builder 上下文（6 个）**：`Field Changed Context`、`Form Context`、`Form Nodes`、`SubGrid Changed Context`、`SubGridRow OnCreated Context`、`SubGridRow OnInit Context`、`Dialog OnConfirm/Cancel Context`（⚠️ 这两个**无字段表**）。

> ⚠️ **`qiqi.builder` 有一套与 Form API「同名不同义」的节点模型** —— 例如 builder 里 `name` 是 **id** 而非 **ApiName**。**不要把两者的节点 API 混用。** 见 §10。
>
> ⚠️ **`IDetailToolBar.addButton` 同一文档内两套不兼容签名**：`DetailToolBarButton`（单个，返回 `DetailToolBarButton`）vs `FormDialogButton[]`（可变参数，返回 `void`）。见 §10。

### 9.5 示例中暴露但 API 表没有的成员

综合示例（`basic-usage.md`）用到了大量**正式 API 表中不存在**的成员，已单列成表以便实测核实：

`builder.load()`、`builder.getFormNode()`、`formNode.getSubTreeGrid()`、`formNode.getSubTreeGridView()`、`appendChild(parentId, node)`、`setFilter(predicate)`、`actions.disable`、`actions.customActions[{key,title,onClick}]`、`onRowSelectionChanged`。

> 🔬 写自定义页面时，**优先按示例写，然后实测**；不要因为 API 表里没有就认定不可用（示例通常是更接近真实的用法）。

### 9.6 附：VPage 与 builder 完整参考

> 本文档面向开发者，系统整理 **企企智元 PaaS 平台** 的 **VPage API**（自定义页面生命周期与动态表单/页面构建）以及 **`qiqi.builder`** 全局模块（动态表单对话框构建）。所有 API 名称、方法签名、参数名、类型与枚举值均按官方文档原文保留（英文标识符原样保留）。
>
> **来源文件**（在线文档抽取件）：
>
> | 章节 | 来源文件 |
> | --- | --- |
> | VPage 介绍 | `VPage API__intro.md` |
> | 使用指南 | `VPage API__VPage API Reference__Howto.md` |
> | `pageOnInit` | `VPage API__VPage API Reference__Client-side Events__pageOnInit.md` |
> | `pageOnActive` | `VPage API__VPage API Reference__Client-side Events__pageOnActive.md` |
> | `pageOnDeActive` | `VPage API__VPage API Reference__Client-side Events__pageOnDeActive.md` |
> | `PageContext` | `VPage API__VPage API Reference__Context__PageContext.md` |
> | `PageInitContext` | `VPage API__VPage API Reference__Context__PageInitContext.md` |
> | VPage 示例 | `VPage API__VPage API Reference__Examples__basic-usage.md` |
> | builder 概览 | `summary__Global API__qiqi.builder__intro.md` |
> | `FormDialogBuilder` | `summary__Global API__qiqi.builder__Builder__FormDialogBuilder.md` |
> | builder 事件 | `summary__Global API__qiqi.builder__Events__*.md` |
> | builder 上下文 | `summary__Global API__qiqi.builder__Context__*.md` |
> | 交叉引用（Form API） | `Form API__Form API Reference__Form Nodes.md`、`Form API__Form API Reference__Context__Form Context.md`、`Form API__Form API Reference__Context__Execution Context.md`、`Form API__Form API Reference__Context__Page Context.md`、`summary__Global API__qiqi.page.md` |

---

### 1. VPage 是什么，什么时候用

**VPage API 提供了对页面生命周期和页面级功能的完整控制能力。** 通过 VPage API，您可以监听页面的初始化、激活、取消激活等事件，并获取页面上下文进行操作。

#### 1.1 核心功能

- **页面生命周期管理**：监听页面的初始化、激活、取消激活等事件
- **页面上下文操作**：获取和操作页面级的上下文信息
- **表单构建**：通过页面上下文创建和管理表单
- **操作栏管理**：添加和管理页面操作按钮

*(来源: VPage API__intro.md)*

#### 1.2 使用场景

VPage API 适用于以下场景：

- **页面初始化**：在页面加载时执行初始化逻辑
- **页面切换**：监听页面切换事件，执行相应的业务逻辑
- **动态表单**：根据业务需求动态创建和管理表单
- **页面操作**：添加自定义的页面操作按钮

*(来源: VPage API__intro.md)*

#### 1.3 VPage 与普通表单脚本（Form API）的区别

官方文档**没有**给出一张显式的对比表。依据两份文档的模型描述，可以确定以下事实性差异（凡属推断，均已标注）：

| 维度 | 普通表单脚本（Form API） | VPage 脚本（VPage API） |
| --- | --- | --- |
| 宿主 | 平台中**已配置的**业务对象表单（客户、报销单等） | **自定义页面**（页面路径 / 页面 id 指向的页面） |
| 事件入口 | `thisApp.formOnLoad`、`thisApp.fieldOnChanged`、`thisApp.subGridOnChanged`、`thisApp.subGridRowOnInit`、`thisApp.onSave` 等 | `thisApp.pageOnInit`、`thisApp.pageOnActive`、`thisApp.pageOnDeActive` |
| 上下文 | `getFormContext()` → `FormContext`（含 `form`、`mode`、`entityQuery` 等） | `getPageContext()` → `PageContext`（含 `graphql`、`changeTitle`、`getTitle`、`closeTab`、`getQueryParams`） |
| 表单来源 | 平台模型已定义，脚本通过 `form.getField(...)` / `form.getSubGrid(...)` 操作 | **脚本自己构建**：`context.addForm()` 拿到 `FormBuilder`，再通过 `addField` / `addSubGrid` / … 定义字段与布局 |
| 数据模型归属 | 与智元平台配置的模型强绑定 | 「**这里的表单完全是通过脚本创建的，和智元平台中配置的模型完全无关**」（原文，见 `summary__Global API__qiqi.builder__Context__Form Nodes.md`） |
| 打开方式 | 由平台导航打开 | `qiqi.page.openVPage({ pageId, params })` |

**关于何时选用 VPage：** 文档只列出了上面「使用场景」四条。当需求属于「自定义页面 + 生命周期钩子 + 脚本自行拼装表单/布局」时用 VPage API；当需求是在**已有业务单据表单**上加逻辑时用 Form API。文档未给出更细的选型准则。

#### 1.4 与 `qiqi.builder` 的关系

- VPage 的 `PageInitContext.addForm()` 返回的是 `qiqiLibs.qiqiBuilderLibs.FormBuilder`（**注意：这是文档中唯一一次出现的 `FormBuilder` 名称**）。
- `PageInitContext` 文档在同一处直接写明：「**详细表单API请参考 FormDialogBuilder**」，并给出「相关链接： 参考FormDialogBuilder」。
- `qiqi.builder` 的 `FormDialogBuilder` 提供的是同一套「字段 / FieldSet / SubGrid / 布局 / 事件」模型，只是最终形态是**对话框**；VPage 中则是**整页**。

> ⚠️ 文档在这两处使用的构造器名称并不一致：`PageInitContext` 写 `FormBuilder`，`qiqi.builder__intro.md` 写 `createFormDialogBuilder(options)`，而 `FormDialogBuilder.md` 的**全部代码示例**使用的都是 `qiqi.builder.createDialogBuilder()` 或 `qiqi.builder.createDialogFormBuilder()`（见 `basic-usage.md:800`）。三者是同一族 API 的不同写法/不同版本，文档未做统一。**不要臆造**，编码前以下游实际暴露的全局函数为准。

---

### 2. 脚本的创建、注册与发布

#### 2.1 通用脚本创建流程（来自快速入门）

> 下面让我们通过一段代码，快速的开启我们的学习之旅。让我们在 **客户** 对象的前端脚本中**新建一个脚本**。选择这个脚本的**运行时机**为 **新增或编辑**。进入到**脚本代码编辑器**，让我们敲入下面的代码：
>
> ```javascript
> thisApp.formOnLoad = async(ctx) => {
>   qiqi.ui.dialog.alert('Hello, world!');
> }
> ```
>
> 保存代码，别忘了 **发布** 这个脚本哦 ^_^。

*(来源: summary__started.md)*

由此可提炼出的**脚本注册模型**（三条）：

1. **新建脚本**：在某个对象/页面下新建一个前端脚本。
2. **选择运行时机**：脚本有一个「运行时机」属性（例：`新增或编辑`）。VPage 脚本的时机即「自定义页面」的场景。
3. **发布**：脚本必须**发布**后才生效（原文强调「别忘了 发布 这个脚本」）。

#### 2.2 `thisApp.*` 注册模型

脚本通过给全局对象 `thisApp` **赋值属性**来注册事件处理函数。这是 Form API 与 VPage API **共用**的注册方式：

```javascript
// 表单脚本（Form API）
thisApp.formOnLoad = async (ctx) => { ... }
thisApp.fieldOnChanged = async (ctx) => { ... }
thisApp.subGridOnChanged = async (ctx) => { ... }
thisApp.subGridRowOnInit = async (ctx) => { ... }
thisApp.onSave = async (ctx) => { ... }

// 页面脚本（VPage API）
thisApp.pageOnInit = async (context) => { ... }
thisApp.pageOnActive = async (context) => { ... }
thisApp.pageOnDeActive = (context) => { ... }
```

*(来源: summary__started.md、VPage API__VPage API Reference__Client-side Events__*.md)*

**可以确认的点：**

- 处理函数统一接收**一个**上下文参数；VPage 文档中的形参名为 `context`（部分示例写作 `ctx`，见 `basic-usage.md:358`、`:370`）。
- 处理函数**可以是 async**：`pageOnInit`、`pageOnActive` 的示例均标为 `async`；`pageOnDeActive` 的示例为同步函数。
- 事件处理函数的**返回值语义在文档中未定义**（见 §8）。

#### 2.3 VPage 页面路径 / 自定义页面

文档**没有**描述「如何在平台 UI 中创建自定义页面」「页面路径（route）」或「页面 id 从哪来」。唯一可确证的是**打开方式**——通过 `qiqi.page.openVPage(options)` 以 `pageId` 打开：

```javascript
// 打开VPage页面
qiqi.page.openVPage({
  pageId: 'custom_page_001',
  params: {
    userId: '12345',
    mode: 'edit'
  }
});
```

**`openVPage(options)` 说明**（原文）：

- `openVPage(options): void` 打开VPage界面
- `pageId` | 页面ID | string | 默认值 `-`
- `params` | 页面参数对象 | `Record<string, any>` | 默认值 `-`

*(来源: summary__Global API__qiqi.page.md)*

**⚠️ 参数如何回流到页面：** `params` 由调用方传入；页面侧通过 `PageContext.getQueryParams()` 读取（`pageOnActive` 示例中即读取 `params.userId` / `params.orderId` / `params.mode` / `params.department`）。文档未明说 `params` 与 `getQueryParams()` 返回对象**是同一个对象**，但从示例命名一致性看是同一份数据；此处按「同一份数据」理解，并在此标注为**文档未显式确认**。

**平台 UI 侧的创建/注册/发布流程（自定义页面的具体菜单路径）文档未覆盖。** 参见 §8。

---

### 3. 页面生命周期事件

VPage 暴露三个生命周期事件，均通过 `thisApp.*` 注册。

#### 3.1 `pageOnInit`

> **监听页面被初始化的事件。**

| 项 | 内容 |
| --- | --- |
| **事件描述** | 当页面被初始化时触发此事件。这是执行页面级初始化逻辑的最佳时机。 |
| **签名** | `thisApp.pageOnInit = async (context) => { ... }` |
| **上下文参数** | `context` **`PageInitContext`** — 页面初始化上下文 |
| **触发时机** | 页面创建后**立即**触发；此时 **DOM 可能还未完全渲染** |
| **返回语义** | 文档未定义（示例为 `async`，但未说明返回值是否被等待） |

**使用示例**（原文）：

```javascript
thisApp.pageOnInit = async (context) => {
  // 页面初始化逻辑
  console.log('页面已初始化');

  // 创建表单
  const formBuilder = context.addForm();

  // 获取操作栏
  const actionBar = context.getActionBar();

  // 添加保存按钮
  actionBar.addButton({
    id: 'save',
    text: '保存',
    title: '保存当前表单数据',
    type: 'raised',
    onClick: (formExecutionContext) => {
      console.log('保存按钮被点击');
    }
  });
};
```

**注意事项**（原文）：

- 此事件在页面创建后立即触发，此时DOM可能还未完全渲染
- 适合执行不依赖DOM的初始化操作
- 如果需要操作DOM元素，建议在 `pageOnActive` 事件中处理

*(来源: VPage API__VPage API Reference__Client-side Events__pageOnInit.md)*

**用途总结：** 页面初始化阶段应完成**结构与组件搭建**——`context.addForm()` 建表单、`context.getActionBar()` 加操作按钮。

---

#### 3.2 `pageOnActive`

> **监听页签被激活的事件。**

| 项 | 内容 |
| --- | --- |
| **事件描述** | 当用户切换到当前页签时触发此事件。此时页面已经可见，可以安全地操作 DOM 元素。 |
| **签名** | `thisApp.pageOnActive = async (context) => { ... }` |
| **上下文参数** | `context` **`PageContext`** — 页面上下文 |
| **触发时机** | 页签被激活时；页面已经可见 |
| **返回语义** | 文档未定义 |

**使用示例**（原文）：

```javascript
thisApp.pageOnActive = async (context) => {
  // 页签激活逻辑
  console.log('页签已激活');

  // 获取页面上下文
  const pageContext = context.getPageContext();

  // 更新页面标题
  pageContext.changeTitle('新的页面标题');

  // 获取查询参数
  const params = pageContext.getQueryParams();

  if (params.userId) {
    // 根据用户ID加载数据
    const result = await pageContext.graphql(`
      query {
        user:User(criteriaStr: "id = ${params.userId}") {
          id
          name
          email
        }
      }
    `);
    console.log('用户数据:', result.user?.[0]);
  }
};
```

**注意事项**（原文）：

- 此事件在页签被激活时触发，页面已经可见
- 适合执行需要DOM操作或页面刷新的操作
- 可以在此事件中获取最新的查询参数

*(来源: VPage API__VPage API Reference__Client-side Events__pageOnActive.md)*

> **注意一个签名上的不一致：** 本页文档把 `context` 标为 `PageContext`，但示例里仍然写 `context.getPageContext()`。而 `PageInitContext` 的接口定义中**并没有** `getPageContext()`。`basic-usage.md:372` 的「测试脚本」示例提供了另一种写法：`ctx.getCurrentContext()` 直接返回页面上下文对象（`pageCtx.addForm()` / `pageCtx.getActionBar()` 可用）。**两处文档存在冲突，见 §8。**

---

#### 3.3 `pageOnDeActive`

> **监听切换到其他页签，当前页签取消激活状态的事件。**

| 项 | 内容 |
| --- | --- |
| **事件描述** | 当用户从当前页签切换到其他页签时触发此事件。此时当前页签即将失去焦点，可以执行清理操作。 |
| **签名** | `thisApp.pageOnDeActive = (context) => { ... }` |
| **上下文参数** | `context` **`PageContext`** — 页面上下文 |
| **触发时机** | 页签失去焦点时 |
| **返回语义** | 文档未定义 |

**使用示例**（原文）：

```javascript
thisApp.pageOnDeActive = (context) => {
  // 页签取消激活逻辑
  console.log('页签即将取消激活');

  // 保存当前状态
  // 清理定时器等资源
  // 示例：保存表单草稿
};
```

**注意事项**（原文）：

- 此事件在页签失去焦点时触发
- 适合执行状态保存、资源清理等操作

*(来源: VPage API__VPage API Reference__Client-side Events__pageOnDeActive.md)*

---

#### 3.4 三个事件的时序关系（据文档描述）

```
页面创建 ──► pageOnInit（DOM 可能未渲染，搭结构/建表单）
                  │
                  ▼
          用户切到该页签 ──► pageOnActive（页面可见，可操作 DOM / 拉数据）
                  │
                  ▼
          用户切走 ──► pageOnDeActive（保存状态、清理资源）
                  │
                  ▼
          （再次切回则 pageOnActive 再次触发）
```

文档**没有**给出 `pageOnInit` 与 `pageOnActive` 的先后保证（是否「先 init 后 active」）的显式文字说明，但 `pageOnInit` 的注意事项写明「如果需要操作DOM元素，建议在 `pageOnActive` 事件中处理」，隐含了两者的先后顺序。

---

### 4. `PageContext` 与 `PageInitContext`

#### 4.1 `PageContext`

> 页面上下文接口，提供页面级的操作功能。

**接口定义**（原文）：

```typescript
interface PageContext {
  /**
   * 执行GraphQL查询
   */
  graphql(gql: string): Promise<any>;

  /**
   * 修改页面标题
   */
  changeTitle: (title: string) => void;

  /**
   * 获取当前页面标题
   */
  getTitle: () => string;

  /**
   * 关闭当前页签
   */
  closeTab: () => void;

  /**
   * 获取当前页面的查询参数
   */
  getQueryParams: () => any;
}
```

##### 方法说明

###### `graphql(gql)`

- **说明：** 执行 GraphQL 查询。
- **参数：** `gql` `string` — GraphQL 查询语句
- **返回值：** `Promise<any>` — 查询结果

```javascript
thisApp.pageOnActive = async (context) => {
  // 获取页面上下文
  const pageContext = context.getPageContext();

  const result = await pageContext.graphql(`
    query {
      users: User {
        id
        name
        email
      }
    }
  `);

  console.log('查询结果:', result);
});
```

###### `changeTitle(title)`

- **说明：** 修改页面标题。
- **参数：** `title` `string` — 新的页面标题
- **返回值：** 文档未标注（接口定义中为 `void`）

```javascript
thisApp.pageOnActive = (context) => {
  // 获取页面上下文
  const pageContext = context.getPageContext();

  pageContext.changeTitle('用户管理页面');
};
```

###### `getTitle()`

- **说明：** 获取当前页面标题。
- **返回值：** `string` — 当前页面标题

```javascript
thisApp.pageOnActive = (context) => {
  // 获取页面上下文
  const pageContext = context.getPageContext();

  const currentTitle = pageContext.getTitle();

  console.log('当前页面标题:', currentTitle);
};
```

###### `closeTab()`

- **说明：** 关闭当前页签。
- **参数：** 无
- **返回值：** 文档未标注（接口定义中为 `void`）

```javascript
thisApp.pageOnActive = (context) => {
  // 添加关闭按钮
  const actionBar = context.getActionBar();

  actionBar.addButton({
    id: 'close',
    text: '关闭',
    title: '关闭当前页面',
    type: 'flat',
    onClick: (formExecutionContext) => {
      // 获取页面上下文
      const pageContext = context.getPageContext();
      pageContext.closeTab();
    }
  });
};
```

> ⚠️ 上面这个示例本身疑似有误：`closeTab` 一节的示例写在 `pageOnActive` 中，却调用 `context.getActionBar()`；而 `getActionBar()` 属于 `PageInitContext`，不属于 `PageContext`。文档未做说明。

###### `getQueryParams()`

- **说明：** 获取当前页面的查询参数。
- **返回值：** `any` — 查询参数对象

```javascript
thisApp.pageOnActive = (context) => {
  // 获取页面上下文
  const pageContext = context.getPageContext();

  const params = pageContext.getQueryParams();

  console.log('查询参数:', params);

  // 根据参数执行不同的逻辑
  if (params.userId) {
    // 加载特定用户的信息
  }
};
```

*(来源: VPage API__VPage API Reference__Context__PageContext.md)*

---

#### 4.2 `PageInitContext`

> 页面初始化上下文接口，提供页面初始化时的相关功能。

**接口定义**（原文）：

```typescript
interface PageInitContext {
  /**
   * 获取表单构建器，用于构建表单
   */
  addForm: () => qiqiLibs.qiqiBuilderLibs.FormBuilder;

  /**
   * 获取操作栏，用于添加操作按钮
   */
  getActionBar: () => ActionBar;
}
```

##### `addForm()`

- **说明：** 获取表单构建器，用于构建表单。
- **参数：** 无
- **返回值：** `qiqiLibs.qiqiBuilderLibs.FormBuilder` — 表单构建器实例

```javascript
qiqi.events.on('pageOnInit', (context) => {
  const formBuilder = context.addForm();

  // 使用表单构建器创建表单
  const fieldSet = formBuilder.addFieldSet({
    title: '基本信息',
    fieldsPerLine: 2
  });

  fieldSet
    .addField({
      id: 'name',
      type: 'Text',
      title: '名称'
    })
    .addField({
      id: 'description',
      type: 'MultiText',
      title: '描述'
    });

  // 详细表单API请参考 FormDialogBuilder
});
```

> ⚠️ 该示例使用的是 `qiqi.events.on('pageOnInit', ...)` 的**事件订阅**写法，与其他文档中的 `thisApp.pageOnInit = ...` **赋值**写法不同。两种写法在文档中并存，未说明是否为等价形式。

**相关链接：** 参考 `FormDialogBuilder`。

##### `getActionBar()`

- **说明：** 获取操作栏，用于添加操作按钮。
- **参数：** 无
- **返回值：** `ActionBar` — 操作栏实例

```javascript
qiqi.events.on('pageOnInit', (context) => {
  const actionBar = context.getActionBar();

  actionBar.addButton({
    id: 'save',
    text: '保存',
    title: '保存当前表单数据',
    type: 'raised',
    onClick: (formExecutionContext) => {
      console.log('保存按钮被点击');
    }
  });
});
```

*(来源: VPage API__VPage API Reference__Context__PageInitContext.md)*

##### `pageOnInit` 中同时拿到 `PageContext` 的写法

`basic-usage.md` 的「测试脚本」示例显示：在 `pageOnInit` 里先用 `ctx.getCurrentContext()` 取到页面上下文（可用 `addForm()` / `getActionBar()`），并可用 `ctx.getPageContext()` 读写标题：

```javascript
thisApp.pageOnInit = async (ctx) => {
  const pageCtx = ctx.getCurrentContext();
  const pageTitle = ctx.getPageContext().getTitle()
  ctx.getPageContext().changeTitle("新增" + pageTitle)

  const builder2 = pageCtx.addForm();
  // ...
  const actionBar = pageCtx.getActionBar()
  // ...
}
```

*(来源: VPage API__VPage API Reference__Examples__basic-usage.md)*

---

#### 4.3 `ActionBar`（操作栏）

**文档状态：VPage API 文档未给出 `ActionBar` 的接口定义文件。** 从各示例可以确证的是 `actionBar.addButton({...})`，取值为：

| 名称 | 类型 | 说明 | 出处 |
| --- | --- | --- | --- |
| `id` | string | 按钮唯一标识（部分示例使用） | `pageOnInit.md`、`basic-usage.md` |
| `text` | string | 按钮文本 | 全部示例 |
| `title` | string | 提示信息（tooltip） | 全部示例 |
| `type` | string | 按钮类型，示例中出现 `'raised'`、`'outline'`、`'flat'` | `Howto.md`、`basic-usage.md` |
| `onClick` | Function | 点击回调，形参名为 `formExecutionContext` | 全部示例 |

> **对照（仅作参考，非 VPage API 文档）：** Form API 的 Page Context 文档中，`actionBar.addButton(...buttons)` 的参数类型为 `ButtonOptions[]`，字段为 `text` / `key` / `disabled` / `visible` / `onClick` / `menuItems`，并有 `removeButton(key)`、`disableButton(key, disabled)`。**VPage 文档没有说 `ActionBar` 就是这一套**；两者字段名（`id` vs `key`）并不一致。编码时请勿假设等价。(来源: Form API__Form API Reference__Context__Page Context.md)

*(来源: VPage API__VPage API Reference__Context__PageInitContext.md、VPage API__VPage API Reference__Howto.md、VPage API__VPage API Reference__Examples__basic-usage.md)*

---


### 5. `qiqi.builder` 模块完整参考

> **qiqi.builder 以编程的方式创建界面。**

#### 5.1 模块入口

| 类型 | 名称 | 返回类型 | 说明 |
| --- | --- | --- | --- |
| 方法 | `createFormDialogBuilder(options)` | `FormDialogBuilder` | 创建对话框形式的表单构造器。 |

*(来源: summary__Global API__qiqi.builder__intro.md)*

> ⚠️ **命名冲突提示（原文并存，勿臆造）：**
> - `qiqi.builder__intro.md` 写作 `qiqi.builder.createFormDialogBuilder()`
> - `FormDialogBuilder.md` 的**所有**示例写作 `qiqi.builder.createDialogBuilder()`
> - `basic-usage.md:800` 写作 `qiqi.builder.createDialogFormBuilder()`
>
> 三者在文档中并存，无语义差异说明。请以运行环境实际暴露的全局方法为准。

#### 5.2 `FormDialogBuilder`

> 使用 API 自定义渲染一个表单，并以对话框的形式打开。
>
> FormDialogBuilder 是通过代码创建表单对话框的 API 对象，你可以通过 FormDialogBuilder 来组织表单项和布局，并且像开发一个表单一样，基于表单的相关事件编写个性化的逻辑。

##### 5.2.1 方法总览

| 类型 | 名称 | 参数类型 | 返回类型 | 说明 |
| --- | --- | --- | --- | --- |
| 方法 | `addFieldSet(options)` | `AddFieldSetOptions` | `FieldSet` | 在表单默认布局中添加一个字段集合，一个字段集合会渲染成一个带有标题的区域。 |
| 方法 | `addSubGrid(options)` | `AddSubGridOptions` | `SubGrid` | 在表单默认布局中添加一个明细表。 |
| 方法 | `addSubTreeGrid(options)` | `AddSubTreeGridOptions` | `SubTreeGrid` | 在表单默认布局中添加一个子树表。 |
| 方法 | `addSubGridView(options)` | `AddSubGridViewOptions` | `SubGrid` | 在表单默认布局中添加一个子表格视图。 |
| 方法 | `addSubTreeGridView(options)` | `AddSubTreeGridOptions & {refFieldName: string}` | `SubTreeGrid` | 在表单默认布局中添加一个子树表视图。 |
| 方法 | `addTabs()` | `void` | `Tabs` | 添加一个页签布局容器，可以在页签布局下添加子页签。 |
| 方法 | `addStackBlock(options)` | `AddStackBlockOptions` | `StackBlock` | 添加一个流式布局容器，支持灵活的布局方式。 |
| 方法 | `open(options)` | `OpenOptions` | `void` | 初始化表单对话框 |

> 另据 `basic-usage.md` 实测用法，`FormDialogBuilder` 还有：`load(options)`（承载 `formOnLoad` 等事件与 `value` 初值）、`getFormNode()`（取根节点）。**这两个方法未出现在 `FormDialogBuilder.md` 的方法总览表中**，仅见于示例代码。详见 §5.2.9。

---

##### 5.2.2 `addFieldSet(options)` 添加字段集合

`addFieldSet` 用于添加一个基于**流式布局**实现的字段集合组件。组件由两部分组成：**标题区** 和 **字段内容区**。

- 标题区会在左侧显示标题文字。
- 字段内容区中，字段按照**从左到右、从上到下**的顺序依次排列。通过 `fieldsPerLine` 属性可以设置每一行显示的字段个数。
- 单据中常见的表头字段的区块就是 FieldSet。

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `title` | string | 字段标题 | | `""` |
| `fieldsPerLine` | number | 每行显示字段个数 | | `4` |

**返回值：** `FieldSet` 字段集合

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个标题为 "基本信息" 的区域
const baseFieldSet = formDialogBuilder.addFieldSet({
  title: '基本信息',
  fieldsPerLine: 2
});

// 添加一个标题为"名称"的文本类型字段
baseFieldSet.addField({
  id: "name",
  title: "名称",
  type: 'Text'
});
```

> **注意：** 如果不设置 `title` 属性或设置为空字符串 `""`，那么对应渲染的字段集合区域就**不会显示标题区域**。

---

##### 5.2.3 `addSubGrid(options)` 添加明细表

`addSubGrid` 用于添加一个以表格展示的明细表组件。组件由两部分构成：**标题区** 和 **表格区**。

- 标题区会在左侧显示标题文字。
- 表格区中，表头按照字段顺序从左到右依次构建。明细表中的每一行数据会作为表格中的一行记录进行展示。
- 单据中常见的明细表就是 SubGrid。

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 明细表字段名 | ☑️ | - |
| `title` | string | 明细表标题 | | `""` |

> ⚠️ **文档内部不一致：** 上表列出的必填参数名是 `id`，但本节**代码示例**用的是 `fieldName`（`fieldName: 'users'`）。`addSubGridTab` 的参数表用的也是 `fieldName`。文档未澄清，两处都在此原样保留。

**返回值：** `SubGrid` 明细表

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个标题为"人员明细"的明细表区域
const userGrid = formDialogBuilder.addSubGrid({
  fieldName: 'users',
  title: "人员明细"
});

// 在明细表中，添加一个标题为"人员"的外键字段，外键指向 User 表，并设置列宽为 200.
const user = userGrid.addField({
  id: "user",
  title: "人员",
  type: "EntityRef",
  source: 'User',
  width: 200
});

// 在明细表中，添加一个标题为"天数"的数字字段，该字段会显示在"人员"右侧。
userGrid.addField({
  id: "days",
  title: "天数",
  type: "Number"
});
```

> **注意：** 如果不设置 `title` 属性或设置为空字符串 `""`，那么对应渲染的字段集合区域就不会显示标题区域。

---

##### 5.2.4 `addTabs(options)` 添加页签容器

`addTabs` 用于添加一个页签模式的容器组件。如果我们创建的表单中，信息可以以某种明确的维度进行分组，那么我们可以使用页签布局来显示地表达这个分组，提高用户的体验。

**单纯添加页签容器是无法工作的**，页签容器（`Tabs`）需要页签（`Tab`）一起配合，才能完成一个完整的页签定义。

**返回值：** `Tabs` 页签容器

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个页签分组
const tabs = formDialogBuilder.addTabs();

// 在页签分组下添加一个标题为"销售属性"的页签
const salesTab = tabs.addFieldSetTab({
  title: "销售属性"
});

// 在"销售属性"页签中，添加"售价"字段
salesTab.addField({
  id: "price",
  title: "售价",
  type: "Amount"
});

// 在 "销售属性" 右侧，添加一个标题为"库存属性"的页签，这个页签里显示一个明细表
const inventoryGrid = tabs.addSubGridTab({
  title: "库存属性"
  fieldName: "inventories"
});
```

> **注意：**
> - 如果页签容器下没有通过 `addTab` 或 `addSubGridTab` 来添加页签，那么最终这个页签容器**不会进行渲染**。
> - 和 FieldSet 不同，**页签的 `title` 属性必填**。

---

##### 5.2.5 `addSubTreeGrid(options)` 添加子树表

`addSubTreeGrid` 用于在表单默认布局中添加一个子树表，支持树形数据的展示和操作。

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 子树表字段名 | ☑️ | - |
| `title` | string | 子树表显示名称 | ☑️ | - |
| `parentIdFieldName` | string | 父节点ID字段名 | ☑️ | - |
| `idFieldName` | string | 节点ID字段名 | ☑️ | - |
| `hasChildrenFieldName` | string | 是否包含子节点字段名 | ☑️ | - |
| `visible` | boolean | 是否可见 | | `true` |
| `style` | `React.CSSProperties` | 样式配置 | | - |

**返回值：** `SubTreeGrid` 子树表

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加子树表
const treeGrid = formDialogBuilder.addSubTreeGrid({
  id: 'orgTree',
  title: '组织架构',
  parentIdFieldName: 'parentId',
  idFieldName: 'id',
  hasChildrenFieldName: 'hasChildren'
});

// 添加字段到子树表
treeGrid.addField({
  id: 'name',
  title: '名称',
  type: 'Text',
  width: 200
});
```

---

##### 5.2.6 `addSubGridView(options)` 添加子表格视图

`addSubGridView` 用于在表单默认布局中添加一个子表格视图，通常用于显示关联的实体数据。

**options 参数：** `AddSubGridViewOptions` 继承自 `AddSubGridOptions`，并增加了以下额外属性：

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `refFieldName` | string | 关联字段名 | ☑️ | - |

**返回值：** `SubGrid` 明细表

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加子表格视图
const subGridView = formDialogBuilder.addSubGridView({
  fieldName: 'orderItems',
  title: '订单明细',
  refFieldName: 'orderId'
});

// 添加字段到子表格视图
subGridView.addField({
  id: 'productName',
  title: '产品名称',
  type: 'Text'
});
```

---

##### 5.2.7 `addSubTreeGridView(options)` 添加子树表视图

`addSubTreeGridView` 用于在表单默认布局中添加一个子树表视图，通常用于显示关联的树形实体数据。

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 子树表字段名 | ☑️ | - |
| `title` | string | 子树表显示名称 | ☑️ | - |
| `refFieldName` | string | 关联字段名 | ☑️ | - |
| `parentIdFieldName` | string | 父节点ID字段名 | ☑️ | - |
| `idFieldName` | string | 节点ID字段名 | ☑️ | - |
| `hasChildrenFieldName` | string | 是否包含子节点字段名 | ☑️ | - |
| `visible` | boolean | 是否可见 | | `true` |
| `style` | `React.CSSProperties` | 样式配置 | | - |

**返回值：** `SubTreeGrid` 子树表

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加子树表视图
const treeGridView = formDialogBuilder.addSubTreeGridView({
  id: 'categoryTree',
  title: '产品分类',
  refFieldName: 'productId',
  parentIdFieldName: 'parentId',
  idFieldName: 'id',
  hasChildrenFieldName: 'hasChildren'
});

// 在子树表视图中添加字段
treeGridView.addField({
  id: 'categoryName',
  title: '分类名称',
  type: 'Text',
  width: 150
});
```

---

##### 5.2.8 `addStackBlock(options)` 添加流式布局容器

`addStackBlock` 用于在表单默认布局中添加一个流式布局容器，支持水平和垂直方向的灵活布局。

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `direction` | `'horizontal' \| 'vertical'` | 布局方向，水平或垂直 | | `'vertical'` |
| `spacing` | number | 子元素之间的间距 | | - |
| `style` | `React.CSSProperties` | 自定义样式 | | - |

**返回值：** `StackBlock` 流式布局

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加水平流式布局
const horizontalStack = formDialogBuilder.addStackBlock({
  direction: 'horizontal',
  spacing: 16
});

// 在流式布局中添加字段集
const fieldSet1 = horizontalStack.addFieldSet({
  title: '基本信息',
  fieldsPerLine: 2
});

const fieldSet2 = horizontalStack.addFieldSet({
  title: '扩展信息',
  fieldsPerLine: 2
});

// 添加字段到字段集
fieldSet1.addField({
  id: 'name',
  title: '名称',
  type: 'Text'
});

fieldSet2.addField({
  id: 'description',
  title: '描述',
  type: 'TextArea'
});
```

---

##### 5.2.9 `open(options)` 初始化表单对话框

在完成表单数据和布局定义后，可以通过 `open` 打开表单对话框。**这会同步创建一个全新的表单实例**，该表单拥有**独立的运行空间、独立的生命周期及相关表单上下文**。如果要在这个表单上使用 Client API，则需要通过 `options` 来传递相关的表单事件监听处理函数。

**options 参数：**

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `title` | String | 对话框标题 |
| `size` | String | 对话框大小，可选值：`small`、`middle`、`large`、`largest`， 默认值：`largest` |
| `value` | Object | 表单初始值 |
| `formOnLoad` | Function | 表单初始化后触发，详细介绍 |
| `fieldOnChanged` | Function | 表单中任一字段值发生改变时被触发，详细介绍 |
| `subGridOnChanged` | Function | 明细表数据发生变化时，对明细表的 **添加、复制、删除** 会触发，详细介绍 |
| `subGridRowOnCreated` | Function | 在明细行创建之后触发，详细介绍 |
| `subGridRowOnInit` | Function | 在明细行初始化之后触发，详细介绍 |
| `dialogOnCancel` | Function | 在用户点击 **对话框右上角** 或 **底部取消按钮** 时触发，详细介绍 |
| `dialogOnConfirm` | Function | 在用户点击 **底部确认按钮** 时触发，详细介绍 |
| `extraButtons` | `FormDialogButton[]` | 额外的按钮，添加在取消和确定中间 |
| `suppressCancelButton` | Boolean | 隐藏取消按钮，默认为 `false` |
| `suppressConfirmButton` | Boolean | 隐藏确认按钮，默认为 `false` |

**`FormDialogButton` 类型：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 按钮的唯一标识符 | ☑️ | - |
| `text` | string | 按钮显示的文本 | | - |
| `title` | string | 按钮的提示信息（tooltip） | | - |
| `type` | string | 按钮类型，可选值：`flat`、`raised`、`outline`、`icon` | | - |
| `icon` | string | 按钮图标 | | - |
| `iconSize` | number | 图标大小 | | - |
| `onClick` | Function | 按钮点击事件的处理函数，接收 `FormExecutionCtx` 作为参数 | ☑️ | - |

**关于 `load(options)`（仅见于示例，正文方法表未列）：**

`basic-usage.md` 的示例使用 `builder2.load({ formOnLoad, value })` 来注册表单事件并传入初始值：

```javascript
builder2.load({
  formOnLoad: function formOnLoad(ctx) {
    console.log("表单加载完成", ctx.getCurrentContext().form);

    builder2.getFormNode().getSubTreeGridView("category").setFilter((item) => {
      return isFirstTwoLevel(item)
    })
  },
  value: {
    code: "20250111",
    department: departmentData
  }
});
```

> 观察：`open(options)` 与 `load(options)` 接受的 options 高度重叠（`formOnLoad`、`value`）。文档**未说明**二者关系（是否 `load` 为旧名、`open` 为新名，或 `load` 用于 VPage 整页场景）。此处仅记录事实。

---

#### 5.3 `FieldSet` 字段集合

`FieldSet` 是一个基于流式布局实现的字段集合，集合中的字段按照从左到右、从上到下的顺序依次排列。你可以通过 `addField` 给相应集合中添加字段。

| 类型 | 名称 | 参数类型 | 返回类型/类型 | 说明 |
| --- | --- | --- | --- | --- |
| 方法 | `addField(options)` | `AddFieldOptions` | `Field` | 在字段集合中添加一个字段 |

##### `addField(options)` 添加字段

在字段集合 `FieldSet` 中添加一个字段。添加的多个字段会按照 `addField` 的**调用顺序**决定 FieldSet 中的展示顺序。

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 字段名称 | ☑️ | - |
| `title` | string | 字段标题 | ☑️ | - |
| `type` | `FieldType` | 字段类型 | ☑️ | - |

**各类型特定参数说明：**

- **`Number`**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `decimal` | number | 小数位精度 | | `2` |

- **`Percent`**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `decimal` | number | 小数位精度 | | `2` |

- **`EntityRef`, `EnumRef`**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `source` | string | 指定引用对象 | ☑️ | - |

- **`MultiEntityRef`, `MultiEnumRef`**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `source` | string | 指定引用对象 | ☑️ | - |

- **`Attachment`**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `disableUpload` | boolean | 是否禁用上传 | | `false` |
| `disableDelete` | boolean | 是否禁用删除 | | `false` |
| `disableEdit` | boolean | 是否禁用编辑 | | `false` |
| `enableIncremental` | boolean | 是否启用增量处理 | | `false` |
| `compact` | boolean | 是否紧凑模式 | | `false` |
| `resourceId` | string | 资源ID | | - |
| `attachmentProps` | object | 附件组件透传的额外Props | | - |

- **`Image`**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `maxUploadCount` | number | 最大上传图片数量 | | - |
| `maxUploadSize` | number | 最大上传图片大小(单位:MB) | | - |
| `disabledSetDefault` | boolean | 是否禁用设置默认展示图片功能 | | `false` |
| `hideDefaultTag` | boolean | 是否隐藏默认图片标签 | | `false` |

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个标题为 "基本信息" 的区域
const baseFieldSet = formDialogBuilder.addFieldSet({
  title: '基本信息',
  fieldsPerLine: 2
});

// 添加一个标题为"名称"的文本类型字段
baseFieldSet.addField({
  id: "name",
  title: "名称",
  type: 'Text'
});

// 添加一个标题为"业务日期"的日期类型字段
baseFieldSet.addField({
  id: "businessDate",
  title: "业务日期",
  type: "Date"
});

// 添加一个标题为"业务员"的外键类型字段，外键指向人员
const userField = baseFieldSet.addField({
  id: "businessDate",
  title: "业务员",
  type: "EntityRef",
  source: "User"
});
```

> ⚠️ 上面第三个字段的 `id` 在原文中重复使用了 `"businessDate"`（与第二个字段相同），疑似原文笔误。原样保留。

---

#### 5.4 `Field` 字段对象

`Field` 是单个字段的 API 对象。你可以通过 `Field` 给字段设置相关选项及参数。

| 类型 | 名称 | 返回类型/类型 | 说明 |
| --- | --- | --- | --- |
| 属性 | `id` | `string`(read-only) | 字段名，在调用 `addField` 时指定。在获取表单数据时，该字段的值会以 `id` 作为父对象（表单或明细表行）的 key。 |
| 属性 | `type` | `string`(read-only) | 字段类型，在调用 `addField` 时指定。不同字段类型的交互组件不同。具体可以参考 `FieldType` 类型集合 |

*(来源: summary__Global API__qiqi.builder__Builder__FormDialogBuilder.md)*

> 关于 `Field` 的**方法**（如 `addSelectOption`，见下）文档只在 `FieldType` 表里提及「选项需要通过 `addSelectOption` 来提供」，**未给出 `Field` 的方法清单**。见 §8。

---

#### 5.5 `FieldType` 字段类型集合

| 类型 | 值类型 | 说明 |
| --- | --- | --- |
| `Text` | String | 文本，普通单行文本组件。 |
| `MultiText` | String | 多行文本。 |
| `Number` | Number | 数字类型组件。 |
| `Percent` | Number | 百分比数值组件。 |
| `*Amount` | Number | 金额类组件。 |
| `Year` | Date | 日期，以 "年" 形式展示的日期组件 |
| `YearMonth` | Date | 日期，以 "年-月" 形式展示的日期组件 |
| `Date` | Date | 日期，以 "年-月-日" 形式展示的日期组件 |
| `DateTime` | Date | 日期 + 时间，以 "年-月-日 时:分" 形式展示的日期组件 |
| `DateTimeSecond` | Date | 日期 + 时间（秒），以 "年-月-日 时:分:秒" 形式展示的日期组件 |
| `Time` | Date | 时间（秒），以 "时:分:秒" 形式展示的日期组件 |
| `Checkbox` | Boolean | 布尔，以勾选框形式展示的组件 |
| `*Select` | Object | 下拉选择组件，选项需要通过 `addSelectOption` 来提供。 |
| `EntityRef` | Object | 档案、单据引用，以参照为展现形式的组件 |
| `EnumRef` | Object | 枚举引用，以枚举为展现形式的组件 |
| `MultiEntityRef` | Array | 多选档案、单据引用，以参照为展现形式的组件 |
| `MultiEnumRef` | Array | 多选枚举引用，以枚举为展现形式的组件 |
| `Image` | Object | 支持上传本地图片 |
| `Color` | Object | 颜色选择器组件 |
| `Geolocation` | Object | 地理定位组件 |
| `Attachment` | Object | 附件上传组件 |
| `ForeignKeyLink` | Object | 外键链接组件 |
| `RadioGroup` | Object | 单选按钮组组件 |

> ⚠️ 表中 `*Amount` 与 `*Select` 前的星号在原文中原样存在，含义未说明（推测为标记「有额外参数要求」的类型）。原样保留。
>
> ⚠️ **示例中出现的类型与上表存在出入：** `Howto.md` / `basic-usage.md` 的 VPage 示例使用了小写的 `'text'`、`'select'`，以及上表**未列出**的 `'TextArea'`。详见 §8。

*(来源: summary__Global API__qiqi.builder__Builder__FormDialogBuilder.md)*

---

#### 5.6 `Tabs` 页签容器

`Tabs` 是页签容器的 API 对象。你可以通过 `Tabs` 添加页签 Tab。**Tabs 的页签展示顺序保持和 `addFieldSetTab`、`addSubGridTab` 的调用顺序一致。**

| 类型 | 名称 | 参数类型 | 返回类型/类型 | 说明 |
| --- | --- | --- | --- | --- |
| 方法 | `addFieldSetTab(options)` | `AddFieldSetTabOptions` | `FieldSet` | 添加一个字段集合的子页签 |
| 方法 | `addSubGridTab(options)` | `AddSubGridTabOptions` | `SubGrid` | 添加一个明细表的子页签 |
| 方法 | `addSubTreeGridTab(options)` | `AddSubTreeGridOptions` | `SubTreeGrid` | 添加一个子树表的子页签 |
| 方法 | `addSubTreeGridViewTab(options)` | `AddSubTreeGridOptions & {refFieldName: string}` | `SubTreeGrid` | 添加一个子树表视图的子页签 |

> **注意：** 如果页签容器下没有通过 `addFieldSetTab` 或 `addSubGridTab` 来添加页签，那么最终这个页签容器不会进行渲染。

##### `addFieldSetTab(options)` 添加字段集合页签

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `title` | string | 字段标题 | ☑️ | `""` |
| `fieldsPerLine` | number | 每行显示字段个数 | | `4` |

> **注意：** `addFieldSetTab` 中，`title` 属性**必填**。

**返回值：** `FieldSet` 字段集合

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个页签分组
const tabs = formDialogBuilder.addTabs();

// 在页签分组下添加一个标题为"销售属性"的页签
const salesTab = tabs.addFieldSetTab({
  title: "销售属性"
});

// 在"销售属性"页签中，添加"售价"字段
salesTab.addField({
  id: "price",
  title: "售价",
  type: "Amount"
});
```

##### `addSubGridTab(options)` 添加明细表页签

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `fieldName` | string | 明细表字段名 | ☑️ | - |
| `title` | string | 明细表标题 | ☑️ | - |

> **注意：** `addSubGridTab` 中，`title` 属性**必填**。

**返回值：** `SubGrid` 明细表

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个页签分组
const tabs = formDialogBuilder.addTabs();

// 在 "销售属性" 右侧，添加一个标题为"库存属性"的页签，这个页签里显示一个明细表
const inventoryGrid = tabs.addSubGridTab({
  title: "库存属性"
  fieldName: "inventories"
});

// 库存属性明细表中，添加一个标题为"存货"的列
inventoryGrid.addField({
  id: 'product',
  title: '存货',
  type: 'EntityRef',
  source: 'Product'
})
```

> ⚠️ 原文示例中 `title: "库存属性"` 后**缺少逗号**，属原文错误，原样保留。

##### `addSubTreeGridTab(options)` 添加子树表页签

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 子树表字段名 | ☑️ | - |
| `title` | string | 子树表显示名称 | ☑️ | - |
| `parentIdFieldName` | string | 父节点ID字段名 | ☑️ | - |
| `idFieldName` | string | 节点ID字段名 | ☑️ | - |
| `hasChildrenFieldName` | string | 是否包含子节点字段名 | ☑️ | - |
| `visible` | boolean | 是否可见 | | `true` |
| `style` | `React.CSSProperties` | 样式配置 | | - |

> **注意：** `addSubTreeGridTab` 中，`title` 属性**必填**。

**返回值：** `SubTreeGrid` 子树表

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个页签分组
const tabs = formDialogBuilder.addTabs();

// 添加一个组织架构的子树表页签
const orgTreeTab = tabs.addSubTreeGridTab({
  title: "组织架构",
  id: "orgTree",
  parentIdFieldName: "parentId",
  idFieldName: "id",
  hasChildrenFieldName: "hasChildren"
});

// 在子树表中添加字段
orgTreeTab.addField({
  id: 'name',
  title: '名称',
  type: 'Text',
  width: 200
});
```

##### `addSubTreeGridViewTab(options)` 添加子树表视图页签

`addSubTreeGridViewTab` 用于在页签容器中添加一个子树表视图页签，通常用于显示关联的实体数据。

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 子树表字段名 | ☑️ | - |
| `title` | string | 子树表显示名称 | ☑️ | - |
| `refFieldName` | string | 关联字段名 | ☑️ | - |
| `parentIdFieldName` | string | 父节点ID字段名 | ☑️ | - |
| `idFieldName` | string | 节点ID字段名 | ☑️ | - |
| `hasChildrenFieldName` | string | 是否包含子节点字段名 | ☑️ | - |
| `visible` | boolean | 是否可见 | | `true` |
| `style` | `React.CSSProperties` | 样式配置 | | - |

> **注意：** `addSubTreeGridViewTab` 中，`title` 属性**必填**。

**返回值：** `SubTreeGrid` 子树表

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个页签分组
const tabs = formDialogBuilder.addTabs();

// 添加一个关联实体的子树表视图页签
const categoryTreeTab = tabs.addSubTreeGridViewTab({
  title: "产品分类",
  id: "categoryTree",
  refFieldName: "productId",
  parentIdFieldName: "parentId",
  idFieldName: "id",
  hasChildrenFieldName: "hasChildren"
});

// 在子树表视图中添加字段
categoryTreeTab.addField({
  id: 'categoryName',
  title: '分类名称',
  type: 'Text',
  width: 150
});
```

---

#### 5.7 `StackBlock` 流式布局

`StackBlock` 是流式布局容器的 API 对象，提供灵活的布局方式。你可以通过 `StackBlock` 添加字段集、明细表、页签等组件，支持水平或垂直方向的布局。

| 类型 | 名称 | 参数类型 | 返回类型/类型 | 说明 |
| --- | --- | --- | --- | --- |
| 方法 | `addFieldSet(options)` | `AddFieldSetOptions` | `FieldSet` | 添加一个字段集合 |
| 方法 | `addSubGrid(options)` | `AddSubGridOptions` | `SubGrid` | 添加一个明细表 |
| 方法 | `addSubTreeGrid(options)` | `AddSubTreeGridOptions` | `SubTreeGrid` | 添加一个子树表 |
| 方法 | `addSubGridView(options)` | `AddSubGridViewOptions` | `SubGrid` | 添加一个子表格视图 |
| 方法 | `addSubTreeGridView(options)` | `AddSubTreeGridOptions & {refFieldName: string}` | `SubTreeGrid` | 添加一个子树表视图 |
| 方法 | `addTabs(options)` | `AddTabsOptions` | `Tabs` | 添加一个页签容器 |
| 方法 | `addStackItem(options)` | `{style?: React.CSSProperties}` | `StackBlock` | 添加一个子流式布局区域 |
| 方法 | `addStackBlock(options)` | `AddStackBlockOptions` | `StackBlock` | 添加一个嵌套的流式布局区域 |

##### `AddStackBlockOptions` 流式布局配置选项

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `direction` | `'horizontal' \| 'vertical'` | 布局方向，水平或垂直 | | `'vertical'` |
| `spacing` | number | 子元素之间的间距 | | - |
| `style` | `React.CSSProperties` | 自定义样式 | | - |

##### 语法

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个水平流式布局
const stackBlock = formDialogBuilder.addStackBlock({
  direction: 'horizontal',
  spacing: 16
});

// 在流式布局中添加字段集
const fieldSet = stackBlock.addFieldSet({
  title: '基本信息',
  fieldsPerLine: 2
});

// 添加字段到字段集
fieldSet.addField({
  id: 'name',
  title: '名称',
  type: 'Text'
});

// 添加另一个流式布局作为子项
const subStack = stackBlock.addStackItem({
  style: { padding: 16 }
});
```

> ⚠️ 原文中最后一次 `addStackItem` 返回的对象名为 `subStack`，注释写「添加另一个流式布局作为子项」。`addStackItem` 返回类型标注为 `StackBlock`，是一致的。

---

#### 5.8 `SubTreeGrid` 子树表

`SubTreeGrid` 是子树表的 API 对象，支持树形数据的展示和操作。子树表以树形表格形式展示，支持树形数据的展开和折叠。

| 类型 | 名称 | 参数类型 | 返回类型/类型 | 说明 |
| --- | --- | --- | --- | --- |
| 方法 | `addField(options)` | `AddSubgridFieldOptions` | `Field` | 在子树表中添加一个字段 |
| 方法 | `changeRowSelection(mode)` | `'single' \| 'multiple' \| 'none'` | `void` | 修改行选择模式 |
| 方法 | `getToolBar()` | `void` | `IDetailToolBar` | 获取工具栏对象 |

##### `AddSubTreeGridOptions` 子树表配置选项

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 子树表字段名 | ☑️ | - |
| `title` | string | 子树表显示名称 | ☑️ | - |
| `parentIdFieldName` | string | 父节点ID字段名 | ☑️ | - |
| `idFieldName` | string | 节点ID字段名 | ☑️ | - |
| `hasChildrenFieldName` | string | 是否包含子节点字段名 | ☑️ | - |
| `visible` | boolean | 是否可见 | | `true` |
| `style` | `React.CSSProperties` | 样式配置 | | - |

##### 语法

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加子树表
const treeGrid = formDialogBuilder.addSubTreeGrid({
  id: 'orgTree',
  title: '组织架构',
  parentIdFieldName: 'parentId',
  idFieldName: 'id',
  hasChildrenFieldName: 'hasChildren'
});

// 添加字段到子树表
treeGrid.addField({
  id: 'name',
  title: '名称',
  type: 'Text',
  width: 200
});

// 获取工具栏并添加按钮
const toolBar = treeGrid.getToolBar();
toolBar.addButton({
  id: 'expandAll',
  text: '展开全部',
  onClick: () => {
    console.log('展开全部');
  }
});
```

> 另据 `basic-usage.md`，`SubTreeGrid` 还可用 `changeRowSelection("single")`，如 `subGrid1.changeRowSelection("single")`。

---

#### 5.9 `SubGrid` 明细表

`SubGrid` 是明细表的 API 对象。你可以通过 `SubGrid` 给明细表定义其数据结构和前端渲染组件。

| 类型 | 名称 | 返回类型/类型 | 说明 |
| --- | --- | --- | --- |
| 方法 | `addField(options)` | `Field` | 在明细表中添加一个字段。 |
| 方法 | `changeRowSelection(mode)` | `'single' \| 'multiple' \| 'none'` | （原文该行「返回类型」列写为 `void`） |
| 方法 | `getToolBar()` | `IDetailToolBar` | （原文该行「返回类型」列写为 `void`） |

> **注意：** 如果 `SubGrid` 没有通过 `addField` 添加过字段，那么最终该明细表**不会渲染**，并且在表单中，**也不会创建该明细表的数据模型对象**。

##### `addField(options)` 添加字段

在明细表中添加一个字段。添加的多个字段会按照 `addField` 的**调用顺序从左到右**进行排列。

**options 参数：**

| 名称 | 类型 | 说明 | 必填 | 默认值 |
| --- | --- | --- | --- | --- |
| `id` | string | 字段名称 | ☑️ | - |
| `title` | string | 字段标题 | ☑️ | - |
| `type` | `FieldType` | 字段类型 | ☑️ | - |
| `source` | string | 当 `type = "EntityRef"` 或 `"EnumRef"` 时，通过 `source` 指定引用对象。 | | - |

**返回值：** `Field` 字段

**语法：**

```javascript
// 创建 builder
const formDialogBuilder = qiqi.builder.createDialogBuilder();

// 添加一个标题为"人员明细"的明细表区域
const userGrid = formDialogBuilder.addSubGrid({
  fieldName: 'users',
  title: "人员明细"
});

// 在明细表中，添加一个标题为"人员"的外键字段，外键指向 User 表，并设置列宽为 200.
const user = userGrid.addField({
  id: "user",
  title: "人员",
  type: "EntityRef",
  source: "User"
  width: 200
});

// 在明细表中，添加一个标题为"天数"的数字字段，该字段会显示在"人员"右侧。
userGrid.addField({
  id: "days",
  title: "天数",
  type: "Number"
});
```

> ⚠️ 原文示例中 `source: "User"` 后**缺少逗号**，属原文错误，原样保留。
>
> ⚠️ `addField` 的 options 表**未列出** `width`、`hidden`、`readonly`、`placeholder`、`options`、`style` 等字段，但**示例中大量使用**（`width`、`readonly`、`hidden`、`placeholder`、`options`、`style`）。文档参数表不完整，见 §8。

---

#### 5.10 `IDetailToolBar` 明细工具栏

`IDetailToolBar` 是明细表和子树表的工具栏 API 对象，用于添加和管理工具栏按钮。

**（第一处定义，行 985–999）**

| 类型 | 名称 | 参数类型 | 返回类型/类型 | 说明 |
| --- | --- | --- | --- | --- |
| 方法 | `addButton(options)` | `DetailToolBarButton` | `DetailToolBarButton` | 添加一个工具栏按钮 |
| 方法 | `getButtons()` | `void` | `DetailToolBarButton[]` | 获取所有工具栏按钮 |

**`DetailToolBarButton` 工具栏按钮：**

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `id` | string | 按钮唯一标识 |
| `text` | string | 按钮显示文本 |
| `onClick` | Function | 点击事件处理函数 |
| `style` | `React.CSSProperties` | 按钮样式 |
| `className` | string | 按钮CSS类名 |

```javascript
// 获取工具栏对象
const toolBar = subGrid.getToolBar();

// 添加工具栏按钮
const addButton = toolBar.addButton({
  id: 'addRow',
  text: '添加行',
  onClick: () => {
    console.log('添加新行');
  }
});

// 获取所有按钮
const buttons = toolBar.getButtons();
```

**（第二处定义，行 1036–1078——同一份文档中重复出现且签名不同）**

> `IDetailToolBar` 是明细表工具栏的API对象，用于在明细表或子树表的右上角添加自定义按钮。

| **类型** | **名称** | 参数类型 | **返回类型/类型** | **说明** |
| -------- | --------------- | --------------------------------- | ----------------- | ---------------- |
| 方法 | `addButton(...)` | `FormDialogButton[]` | `void` | 添加一个或多个按钮 |
| 方法 | `getButtons()` | `void` | `FormDialogButton[]` | 获取所有按钮 |

```typescript
// 获取子表格的工具栏
const toolBar = subGrid.getToolBar();

// 添加自定义按钮
toolBar.addButton({
  id: 'customAction',
  text: '自定义操作',
  icon: 'edit',
  onClick: (formExecutionContext) => {
    // 按钮点击处理逻辑
    const ctx = formExecutionContext.getFormContext();
    console.log('当前表单数据:', ctx.form.value);
  }
});
```

> ⚠️ **同一文档内 `IDetailToolBar.addButton` 有两套互不兼容的签名**（`DetailToolBarButton` 单个 vs `FormDialogButton[]` 可变参数）。文档未澄清是版本演进还是重复条目。**两处均原样保留，勿臆造。**

---

#### 5.11 builder 事件

builder 表单对话框通过 `open(options)`（或示例中的 `load(options)`）传入事件处理函数。共 **7 个**事件。

##### 5.11.1 `formOnLoad`

> `formOnLoad` 事件会在加载表单数据时发生，特别是：
> - 在初始页面加载时。
> - 当在保存记录的页面上刷新数据时。

**支持异步事件处理**

`formOnLoad` 事件处理程序有能力支持以异步的方式处理程序逻辑。当事件处理程序返回一个 `Promise` 时，`formOnLoad` 事件变为异步。注意，`formOnLoad` 脚本处理逻辑**是有超时限制的，每一个 formOnLoad 事件处理时间不能超过 10 秒**。

`formOnLoad` 事件只会等待处理程序返回一个 Promise。如果需要在处理程序中处理多个 Promise，建议将所有 Promise 包装在 `Promise.all()` 方法中并返回单个结果 Promise。这可以尽量减少超时导致的等待时间。

**异步事件处理超时**

使用异步处理程序时，表单加载将等待承诺被履行。为确保加载按时完成，处理程序会在 **10 秒后引发超时异常**，以便让您知道并且去调整异步 OnLoad 事件以获得更好的性能。

在某些情况下，您可能希望挂起 OnLoad 执行，这时候如果发生超时将产生超时错误。一个例子是在异步 OnLoad 中打开一个对话框并会等待用户进行确认。此时要确保 OnLoad 异步操作一直等待，您可以通过调用 OnLoad 事件参数中 `ctx.getEventArgs().disableAsyncTimeout()`。设置 `disableAsyncTimeout` 时，将不会应用该处理程序的超时。它将继续等待该处理程序执行完成。

> ⚠️ **`disableAsyncTimeout` 要谨慎使用，因为它可能会影响表单加载的性能。**

*(来源: summary__Global API__qiqi.builder__Events__Form OnLoad.md)*

##### 5.11.2 `fieldOnChanged`

> `fieldOnChanged` 事件会在表单中的一个字段值发生改变时被触发。
>
> `fieldOnChanged` 事件是**同步的**。您不应在 `fieldOnChanged` 事件处理程序中使用异步代码，该事件处理程序需要对异步代码的解析采取或处理。如果解析处理程序希望应用程序上 Query Data 下文与启动异步代码时保持相同，这会导致问题。您也不应该在 `fieldOnChanged` 事件处理程序中发出同步网络请求。这可能会导致应用程序无响应。

*(来源: summary__Global API__qiqi.builder__Events__Field OnChanged.md)*

##### 5.11.3 `subGridOnChanged`

> `subGridOnChanged` 会发生在子表数据发生变化时，对子表的 **添加、复制、删除** 会触发该事件。**子表行内的字段变化，不会触发这个事件。**
>
> `subGridOnChanged` 事件是**同步的**。您不应在 `subGridOnChanged` 事件处理程序中使用异步代码……您也不应该在 `subGridOnChanged` 事件处理程序中发出同步网络请求。这可能会导致应用程序无响应。

*(来源: summary__Global API__qiqi.builder__Events__SubGrid OnChanged.md)*

##### 5.11.4 `subGridRowOnCreated`

> `subGridRowOnCreated` 事件，发生在明细表**新增行之后**。

**新增行**——以下操作会在明细表中新增一个明细行：

- 用户通过明细行操作中的复制；
- 用户点击插入按钮；
- 用户在明细表最后一个空行进行编辑；
- 在 Client API 中，通过脚本调用 `SubGridNode` 的 `appendRow`、`appendRows`、`insertRow`、`insertRows` 接口；
- 在 Client API 中，通过脚本对最后一个空白行进行赋值操作；

**可以做些什么**

行创建并不意味着明细行会被使用，关于明细行中的业务逻辑处理，应该尽量在 `subGridRowOnInit` 中执行。如果行创建时，就要生效的相关逻辑，可以在 `subGridRowOnCreated` 中处理。这里列出一些常见的需求：

- 设置明细表中单元格的只读、禁用状态
- 设置明细表中单元格的警告或错误提示信息

*(来源: summary__Global API__qiqi.builder__Events__SubGridRow OnCreated.md)*

##### 5.11.5 `subGridRowOnInit`

> `subGridRowOnInit` 事件，发生在**行初始化之后**。

**行初始化**——初始化是子表行数据的一个状态，用来区分子表行是否真正投入到单据数据的使用。以下操作会让明细行进入初始化状态：

- 用户通过复制创建的新行；
- 用户通过复制、粘贴插入的新行；
- 用户点击插入按钮并编辑过的新行；

**可以做些什么**

行初始化意味着这一行数据真正投入使用，这个时候一般会建立行数据的逻辑监听，按照我们的开发经验，你可以在这个阶段做以下处理：

- 给明细行赋默认值
- 监听明细行中字段值的变化，并进行相应的逻辑处理

*(来源: summary__Global API__qiqi.builder__Events__SubGridRow OnInit.md)*

##### 5.11.6 `dialogOnConfirm`

> `dialogOnConfirm` 会在用户点击对话框**右下角的确认按钮**时触发。您可以在 `dialogOnConfirm` 事件中，对数据进行处理，并进行业务逻辑的后续操作。当您的自定义逻辑处理完成后，对话框会关闭，如果您不希望关闭对话框，可以进行取消。

**支持异步事件处理**：`dialogOnConfirm` 事件处理程序有能力支持以异步的方式处理程序逻辑。当事件处理程序返回一个 `Promise` 时，`dialogOnConfirm` 事件变为异步。`dialogOnConfirm` 事件只会等待处理程序返回一个 Promise。如果需要在处理程序中处理多个 Promise，建议将所有 Promise 包装在 `Promise.all()` 方法中并返回单个结果 Promise。这可以尽量减少超时导致的等待时间。

**支持取消**：您可以通过 `ctx.getEventArgs().cancel()` 来取消后续的对话框关闭行为。

**可以做些什么**——常见的处理场景：

- 对数据进行校验；
- 执行后续业务逻辑处理；

*(来源: summary__Global API__qiqi.builder__Events__Dialog OnConfirm.md)*

##### 5.11.7 `dialogOnCancel`

> `dialogOnCancel` 会在用户点击对话框**右下角的取消按钮** 或 **点击右上角关闭按钮**时触发。当您的自定义逻辑处理完成后，对话框会关闭，如果您不希望关闭对话框，可以进行取消。

**支持异步事件处理**：同上句式（返回 Promise 即异步；建议包装 `Promise.all()`）。

**支持取消**：您可以通过 `ctx.getEventArgs().cancel()` 来取消后续的对话框关闭行为。

**可以做些什么**——`dialogOnCancel` 事件触发，说明用户想要关闭当前对话框，常见的场景有以下几种：

- 弹出二次确认，以防用户误操作；
- 提示用户业务流程可能会中断；

*(来源: summary__Global API__qiqi.builder__Events__Dialog OnCancel.md)*

---

#### 5.12 builder 执行上下文（Execution Context）

> 执行上下文定义了代码执行的事件上下文。

| 方法 | 返回值 | 描述 |
| --- | --- | --- |
| `getFormContext` | `FormContext` | 返回表单的引用。 |
| `getCurrentContext` | `CurrentContext` | 根据调用方法的位置返回对表单或表单项的引用。 |
| `getEventArgs` | `Object` | 返回触发事件程序方法的对象。 |
| `getSharedVariable` | `any` | 返回通过 `setSharedVariable` 方法设置的变量。 |
| `setSharedVariable` | `any` | 设置一个可以在多个事件处理程序中可以共享的变量。 |

**共享变量/函数**

脚本1：

```javascript
thisApp.formOnLoad = async (ctx) => {
  const fn1 = () => {
    alert('fn1');
  }

  // 把fn1设置成可共享的函数， 后面（文件后面的顺序，并且formOnLoad后执行的生命周期函数）脚本也可以使用
  ctx.setSharedVariable('fn1', fn1);
};
```

脚本2：

```javascript
thisApp.subGridRowOnInit = (ctx) => {
  const fn1 = ctx.getSharedVariable('fn1');
  fn1();
};
```

##### `getCurrentContext`

> 返回触发事件程序方法对应的上下文对象。

根据触发的不同事件，`getCurrentContext` 返回的值类型是不相同的。

| 事件 | 返回对象 |
| --- | --- |
| `formOnLoad` | `FormContext` |
| `fieldOnChanged` | `FieldChangedContext` |
| `subGridOnChanged` | `SubGridChangedContext` |
| `subGridRowOnCreated` | `SubGridRowOnCreatedContext` |
| `subGridRowOnInit` | `SubGridRowOnInitContext` |
| `DialogOnConfirm` | `DialogOnConfirmContext` |
| `DialogOnCancel` | `DialogOnCancelContext` |

##### `getEventArgs`

> 返回触发事件程序方法的对象。

| 事件 | 返回对象 |
| --- | --- |
| `formOnLoad` | Object 包括方法和属性：`disableAsyncTimeout()` |
| `fieldOnChanged` | 空对象 |
| `subGridOnChanged` | 空对象 |
| `subGridRowOnCreated` | 空对象 |
| `subGridRowOnInit` | 空对象 |
| `DialogOnConfirm` | Object 包括方法：`cancel()` |
| `DialogOnCancel` | Object 包括方法：`cancel()` |

*(来源: summary__Global API__qiqi.builder__Context__Execution Context.md)*

> **对照 Form API 版本**（非 builder）：Form API 的 Execution Context 额外有 `getPageContext()`，`getCurrentContext` 返回表不包含 `subGridRowOnCreated` / `DialogOnConfirm` / `DialogOnCancel`，而是含 `subGridRowOnFocused`、`onSave` 等。**两套上下文表不能互推。**
> (来源: Form API__Form API Reference__Context__Execution Context.md)

---

#### 5.13 builder 上下文对象详解

##### 5.13.1 `FormContext`（Form Context）

> 表单上下文 (`formContext`) 提供对表单的引用。

###### `form`

**返回：** `FormNode` 表单的表单数据对象。

```javascript
const formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;

  // 给 businessDate 字段设置初始值
  const businessDate = form.getField('businessDate');
  businessDate.value = new Date();
}
```

###### `runInAction(action: () => void): void;`

表单（可观察数据）批量操作（如表单字段赋值时），可以提升处理性能。

```javascript
thisApp.formOnLoad = async (ctx) => {
  const runInAction = ctx.getFormContext().runInAction;

  runInAction(() => {
    form.getSubGrid('detail').rows.forEach((row) => {
      row.getField('price') = 100;
    })
  });
}
```

*(来源: summary__Global API__qiqi.builder__Context__Form Context.md)*

> ⚠️ **builder 版 `FormContext` 文档只列出 `form` 与 `runInAction`。** Form API 版另有 `mode`（`create` / `copy` / `edit` / `view`）与 `entityQuery(entityName)`，builder 文档**未列出**，不能推定其存在。
> (对照来源: Form API__Form API Reference__Context__Form Context.md)
>
> ⚠️ 示例中的 `row.getField('price') = 100;` 是原文写法（对函数调用结果赋值），与 `businessDate.value = ...` 的正确写法不一致，属原文错误。原样保留。

##### 5.13.2 `FieldChangedContext`（Field Changed Context）

> 表单字段值变化上下文 (`fieldChangedContext`) 提供对表单字段值变化的引用。

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `fieldName` | string | 发生值改变的字段名称。 |
| `subGridName` | string | 发生值改变的字段如果归属于一个子表行，则 `subGridName` 就是子表的名称。 |
| `subGridLine` | number | 发生值改变的字段如果归属于一个子表行，则 `subGridLine` 就是子表行的索引。该值是从 0 开始。 |
| `currentField` | `FieldNode` | 返回发生值改变的字段引用。 |

```javascript
thisApp.fieldOnChanged = function(ctx) {
  const currentCtx = ctx.getCurrentContext();
  console.log('field changed', currentCtx)
}
```

*(来源: summary__Global API__qiqi.builder__Context__Field Changed Context.md)*

##### 5.13.3 `SubGridChangedContext`（SubGrid Changed Context）

> 表单子表变化上下文 (`subGridChangedContext`) 提供对表单子表变化的引用。当一个子表的行发生新增、插入，删除时候会发生 `subGridOnChanged` 事件。

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `subGridName` | string | 发生子表变化子表名称。 |
| `subGridLine` | number | 发生值改变的字段如果归属于一个子表行，则 `subGridLine` 就是子表行的索引。该值是从 0 开始。 |
| `currentField` | `FieldNode` | 返回发生值改变的字段引用。 |
| `op` | string | 子表行发生变化的操作类型。有以下三种类型：<br>- `add`<br>- `remove` |

> ⚠️ 原文说「有以下**三种**类型」，但只列出 **两个**（`add`、`remove`）。文档自身不完整，疑缺 `insert` 或 `copy`。**不要臆造第三个值。**

*(来源: summary__Global API__qiqi.builder__Context__SubGrid Changed Context.md)*

##### 5.13.4 `SubGridRowOnCreatedContext`（SubGridRow OnCreated Context）

> 当表单明细表的行被创建时的上下文 (`subGridRowOnCreatedContext`) 提供对表单子表变化的引用。当一个子表的行被创建时时候会发生 `subGridRowOnCreated` 事件。

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `subGridName` | string | 子表行初始化的子表名称。 |
| `subGridLine` | number | 子表行初始化时候行的索引。该值是从 0 开始。 |
| `currentField` | `RowNode` | 返回子表行初始化时候的子表行字段引用。 |

*(来源: summary__Global API__qiqi.builder__Context__SubGridRow OnCreated Context.md)*

##### 5.13.5 `SubGridRowOnInitContext`（SubGridRow OnInit Context）

> 当表单明细表的行第一次被初始化时的上下文 (`subGridRowOnInitContext`) 提供对表单子表变化的引用。当一个子表的行第一次被初始化时候会发生 `subGridRowOnInit` 事件。

| 属性 | 类型 | 描述 |
| --- | --- | --- |
| `subGridName` | string | 子表行初始化的子表名称。 |
| `subGridLine` | number | 子表行初始化时候行的索引。该值是从 0 开始。 |
| `currentField` | `RowNode` | 返回子表行初始化时候的子表行字段引用。 |

*(来源: summary__Global API__qiqi.builder__Context__SubGridRow OnInit Context.md)*

> 注意：OnCreated 与 OnInit 两个上下文的字段表**完全相同**（原文如此）。

##### 5.13.6 `DialogOnConfirmContext`（Dialog OnConfirm Context）

> 用户点击 **确认** 按钮时的上下文（`dialogOnConfirmContext`）。
>
> 可以通过 `getEventArgs.cancel()` 来取消默认行为。

*(来源: summary__Global API__qiqi.builder__Context__Dialog OnConfirm Context.md)*

> ⚠️ 该上下文文档**只有两句话，没有字段表**。已知可用的是执行上下文上的 `getEventArgs().cancel()`（见 §5.12 与 §5.11.6）。

##### 5.13.7 `DialogOnCancelContext`（Dialog OnCancel Context）

> 用户点击 **取消** 或 **右上角关闭** 按钮时的上下文（`dialogOnCancelContext`）。
>
> 可以通过 `getEventArgs.cancel()` 来取消默认行为。

*(来源: summary__Global API__qiqi.builder__Context__Dialog OnCancel Context.md)*

> ⚠️ 同样**没有字段表**。

---

### 6. builder 的节点模型（Form Nodes 等价物）

`qiqi.builder` 使用与 Form API **同名的节点层级**来访问表单数据：`Node` → `FormNode` → `FieldNode` → `SubGridNode` → `RowNode`。

#### 6.1 `Node`（所有表单 Node 的基类）

> 所有实际的表单 Node 都继承于 `Node`。

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `nodePath` readonly | string | Node 的路径。 |
| `value` | any | 返回或者设置节点的值。如果字段是系统保护字段，则设置该值将会引发错误。 |

> ⚠️ **caution（原文）**
>
> Builder API 创建的 node 节点取值应该**直接使用通过 FormDialogBuilder 创建表单时指定的 `id` 值**，这里的表单完全是通过脚本创建的，和智元平台中配置的模型完全无关。

*(来源: summary__Global API__qiqi.builder__Context__Form Nodes.md)*

**这是 builder 节点模型与 Form API 节点模型最本质的区别：** Form API 中节点寻址用的是平台字段的 ApiName；builder 中用的是 `addField({ id })` 时自己写的 `id`。

#### 6.2 `FormNode`（表单根节点引用对象）

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `getField(path)` | 参数：`path: string`；返回：`FieldNode` | 在父节点中返回 `path` 对应的节点引用。 |
| `getSubGrid(path)` | 参数：`path: string`；返回：`SunGriddNode` | 在父节点中返回 `path` 对应的子表引用。 |

> 原文中 `SunGriddNode` 为笔误（应为 `SubGridNode`）。原样保留。

**builder 版 `FormNode` 文档只列出这两个方法。** 对照 Form API 版，`FormNode` 另有 `id`、`name`、`title`、`isSupportChangeBill`、`isChangeBill`、`findUnique(path, params)`、`findOne(path, params)`、`findMany(path, params)`、`addDependentValidator(path, validator, dependencies)`、`setForceWriteFields(fields)`。**builder 文档未列出这些，勿直接套用。**

但从 `basic-usage.md` 示例中还可确证 builder 的 `FormNode` 上有：`getSubTreeGrid(id)`、`getSubTreeGridView(id)`、`value`。详见 §7.3。

#### 6.3 `FieldNode`（表单字段节点引用对象）

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `name` readonly | string | 返回字段的名称，也就是字段的 `id`。 |
| `label` | string | 返回或者设置字段的显示标签文本。 |
| `disabled` | boolean | 返回或者设置字段的可用状态。如果字段是系统保护字段并且处于不可用状态，则设置该值为 `false` 将会引发错误。 |
| `visible` | boolean | 返回或者设置字段的可见状态。 |
| `required` | boolean | 返回或者设置字段的必填状态。 |
| `isValid` readonly | boolean | 返回字段的校验正确性。 |
| `setIsValid(valid, [message])` | 参数：`valid: boolean`、`message: string`；返回：无 | 设置字段的校验正确性。`field.setIsValid(false, 'Error！')` |
| `findUnique(params)` | 参数：`params: FindParams`；返回：`Object` | 根据 `params` 的参数，再结合产品对该字段内置的查询参数进行数据查询。如果查询结果只有唯一的一条记录，则返回查询结果。否则返回空。 |
| `findOne(params)` | 参数：`params: FindParams`；返回：`Object` | 根据 `params` 的参数，再结合产品对该字段内置的查询参数进行数据查询。如果查询结果中有记录，则返回查询结果的第一行数据。否则返回空。 |
| `findMany(params)` | 参数：`params: FindParams`；返回：`Object[]` | 根据 `params` 的参数，再结合产品对该字段内置的查询参数进行数据查询。 |
| `selectUnique(params)` | 参数：`params: FindParams`；返回：`Object` | 该方法和 `findUnique` 类似，但是不同之处，如果查询结果有唯一的数据，则会同时给当前字段的 `value` 赋值。 |
| `selectOne(params)` | 参数：`params: FindParams`；返回：`Object` | 该方法和 `findOne` 类似，但是不同之处，如果查询结果有数据，则会使用查询结果中的第一个值给当前字段的 `value` 赋值。 |
| `addFilter(where)` | 参数：`where: FindWhereParams`；返回：无 | 给字段增加额外的过滤条件。增加的条件会和产品对该字段内置的查询条件以 AND 关系组合成新的查询条件。 |
| `removeFilter()` | | 去掉通过 `addFilter` 的过滤条件。 |

> **非常重要！**
>
> 如果 `FieldNode` 是一个引用关联字段，比如客户、供应商、人员、部门等这种类型的字段。那么我们要给这种字段通过 Client API 赋值的时候，**不能直接给字段的 `value` 设置一个 id**。而**必须**要通过 `selectUnique` 或者 `selectOne` 来查找数据并且赋值。

> ⚠️ 在 builder 的语义下，「产品对该字段内置的查询参数」这一表述的适用性存疑：builder 创建的表单与平台模型无关（§6.1 的 caution）。文档直接复用了 Form API 的字段说明，未做 builder 场景的澄清。

#### 6.4 `SubGridNode`（继承自 `FieldNode`）

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `rowCount` readonly | number | 返回子表的行数量。 |
| `rows` readonly | `RowNode[]` | 返回子表所有行节点。 |
| `appendRow(initialize: bool)` | 参数：`initialize : bool`，可选；返回：`RowNode` | 给子表添加一个空白行，并且返回新增的行引用。`initialize` 为 `true` 的话，加行时同时初始化；web 端因为默认有空白行，追加行为是在最后一行前追加，h5 直接在最后追加行 |
| `appendRows(rows: Array<any>)` | 参数：`rows : Array<any>`，行数据集合 | 给子表添加一批行 |
| `insertRow(index)` | 参数：`index: number`；返回：`RowNode` | 给子表在 `index` 位置插入一个空白行，并且返回新增的行引用。 |
| `insertRows(index:number, rows: Array<any>)` | 参数：`index: number`、`rows : Array<any>` 行数据集合 | 给子表在 `index` 位置插入一批数据行。 |
| `removeRowAt(index)` | 参数：`index: number` | 删除子表中 `index` 位置的行。 |
| `removeAllRows()` | | 清空子表的所有行。 |
| `getRowAt(index)` | 参数：`index: number`；返回：`RowNode` | 返回子表中 `index` 位置的行。 |

> ⚠️ builder 版**未列出** Form API 版中的 `setColumnVisible(fieldName, isVisible)` 与 `isSupportChangeBill`。不能推定其在 builder 中可用。

#### 6.5 `RowNode`（继承自 `FieldNode`）

| 属性/方法 | 类型 | 描述 |
| --- | --- | --- |
| `getField(path)` | 参数：`path: string`；返回：`FieldNode` | 在父节点中返回 `path` 对应的节点引用。 |
| `rowIndex` readonly | number | 返回子表行位置（从 0 开始）。 |
| `gridName` readonly | string | 返回子表名称。 |
| `isInitialized` readonly | bool | 行是否初始化。 |
| `initialize()` | | 初始化行，添加的空行是未初始化的情况下不会触发规则计算，这时需要主动调用行初始化方法 |

> ⚠️ builder 版**未列出** Form API 版中的 `editFlag`（行状态 `'add' | ...`）。不能推定其在 builder 中可用。

#### 6.6 builder 节点模型的寻址规则总结

| 层级 | 从哪拿 | 用什么 key 寻址 |
| --- | --- | --- |
| 表单根 | `builder.getFormNode()`（示例） / `ctx.getFormContext().form` | — |
| 表头字段 | `formNode.getField(path)` | `addField({ id })` 的 `id` |
| 明细表 | `formNode.getSubGrid(path)` | `addSubGrid({ id / fieldName })` 的值 |
| 明细行 | `subGridNode.rows` / `getRowAt(index)` / `appendRow()` 返回值 | 索引 `index`（从 0 开始） |
| 行内字段 | `rowNode.getField(path)` | `subGrid.addField({ id })` 的 `id` |
| 子树表 | `formNode.getSubTreeGrid(id)` | `addSubTreeGrid({ id })` 的 `id` |
| 子树表视图 | `formNode.getSubTreeGridView(id)` | `addSubTreeGridView({ id })` 的 `id` |

> `getSubTreeGrid` / `getSubTreeGridView` **未出现在 `Form Nodes.md` 的 API 表中**，仅由 `basic-usage.md` 示例使用。

---


### 7. 完整基础示例逐段讲解

以下示例全部来自 `VPage API__VPage API Reference__Examples__basic-usage.md`，含三节：**用户管理页面**、**订单详情页面**、**测试脚本**。

#### 7.1 示例：用户管理页面

```javascript
// 监听页面初始化事件
thisApp.pageOnInit = (context) => {
  // 创建用户表单
  const formBuilder = context.addForm();

  // 创建搜索条件字段集合
  const searchFieldSet = formBuilder.addFieldSet({
    title: '搜索条件',
    fieldsPerLine: 2
  });

  searchFieldSet
    .addField({
      id: 'search',
      type: 'text',
      title: '搜索关键词',
      placeholder: '输入用户名或邮箱搜索'
    })
    .addField({
      id: 'status',
      type: 'select',
      title: '状态',
      options: [
        { label: '全部', value: '' },
        { label: '启用', value: 'active' },
        { label: '禁用', value: 'inactive' }
      ]
    });

  // 添加操作按钮
  const actionBar = context.getActionBar();
  actionBar.addButton({
    id: 'search-btn',
    text: '搜索',
    title: '根据当前搜索条件执行搜索',
    type: 'raised',
    onClick: (formExecutionContext) => {
      // 搜索逻辑
      console.log('执行搜索');
    }
  });
  actionBar.addButton({
    id: 'add-user',
    text: '新增用户',
    title: '打开用户添加页面',
    type: 'outline',
    onClick: (formExecutionContext) => {
      // 跳转到用户添加页面
      console.log('打开用户添加页面');
    }
  });
};

// 监听页面激活事件
thisApp.pageOnActive = async (context) => {
  // 获取页面上下文
  const pageContext = context.getPageContext();
  const params = pageContext.getQueryParams();

  // 更新页面标题
  pageContext.changeTitle(`用户管理 - ${params.department || '全部'}`);

  // 加载用户列表数据
  try {
    const result = await pageContext.graphql(`
      query {
        users: User(criteriaStr: "department = ${params.department}") {
          id
          name
          email
          department
        }
      }
    `);
    console.log('用户数据加载完成:', result.users);
  } catch (error) {
    console.error('加载用户数据失败:', error);
  }
};

// 监听页面取消激活事件
thisApp.pageOnDeActive = (context) => {
  console.log('用户管理页面即将失去焦点');
  // 可以在这里保存搜索条件等状态
};
```

**逐段解释：**

| 段落 | 做什么 |
| --- | --- |
| `thisApp.pageOnInit = (context) => {...}` | 注册页面初始化事件。**注意此示例是同步函数**（没有 `async`）。 |
| `context.addForm()` | 通过 `PageInitContext.addForm()` 拿到表单构建器。 |
| `formBuilder.addFieldSet({ title: '搜索条件', fieldsPerLine: 2 })` | 建一个两列布局的字段集合区域，标题「搜索条件」。 |
| `.addField({ id: 'search', type: 'text', ... })` | 加一个搜索关键词字段，带 `placeholder`。 |
| `.addField({ id: 'status', type: 'select', options: [...] })` | 加一个下拉字段，`options` 为 `{ label, value }` 数组。 |
| `context.getActionBar()` | 拿操作栏。 |
| `actionBar.addButton({...})` × 2 | 加「搜索」（`type: 'raised'`）与「新增用户」（`type: 'outline'`）两个按钮；`onClick` 形参为 `formExecutionContext`。 |
| `thisApp.pageOnActive = async (context) => {...}` | 注册页签激活事件，异步。 |
| `context.getPageContext()` | 取 `PageContext`。 |
| `pageContext.getQueryParams()` | 读页面参数（本例读 `params.department`）。 |
| `pageContext.changeTitle(...)` | 用模板串拼标题。 |
| `await pageContext.graphql(\`...\`)` | 直接发 GraphQL 查询 `User`，用 `criteriaStr` 过滤；用 `try/catch` 包裹。 |
| `thisApp.pageOnDeActive = (context) => {...}` | 注册取消激活事件；示例仅打印日志，注释提示可保存搜索条件状态。 |

#### 7.2 示例：订单详情页面

```javascript
thisApp.pageOnInit = (context) => {
  const formBuilder = context.addForm();

  // 创建订单详情表单
  const orderFieldSet = formBuilder.addFieldSet({
    title: '订单信息',
    fieldsPerLine: 2
  });

  orderFieldSet
    .addField({
      id: 'orderNumber',
      type: 'Text',
      title: '订单编号',
      readonly: true
    })
    .addField({
      id: 'customerName',
      type: 'Text',
      title: '客户名称',
      readonly: true
    })
    .addField({
      id: 'totalAmount',
      type: 'Amount',
      title: '订单金额',
      readonly: true
    })
    .addField({
      id: 'status',
      type: 'Select',
      title: '订单状态',
      options: [
        { label: '待处理', value: 'pending' },
        { label: '已确认', value: 'confirmed' },
        { label: '已发货', value: 'shipped' },
        { label: '已完成', value: 'completed' }
      ]
    });

  // 添加操作按钮
  const actionBar = context.getActionBar();
  actionBar.addButton({
    id: 'confirm',
    text: '确认订单',
    title: '确认当前订单',
    type: 'raised',
    onClick: async (formExecutionContext) => {
      // 确认订单逻辑
      console.log('确认订单');
    }
  });
  actionBar.addButton({
    id: 'ship',
    text: '发货',
    title: '执行发货操作',
    type: 'outline',
    onClick: (formExecutionContext) => {
      console.log('发货操作');
    }
  });
  actionBar.addButton({
    id: 'close',
    text: '关闭',
    title: '关闭当前页面',
    type: 'flat',
    onClick: (formExecutionContext) => {
      const pageContext = context.getPageContext();
      pageContext.closeTab();
    }
  });
};

thisApp.pageOnActive = async (context) => {
  // 获取页面上下文
  const pageContext = context.getPageContext();
  const params = pageContext.getQueryParams();

  if (params.orderId) {
    try {
      const result = await pageContext.graphql(`
        query {
          order :Order(criteriaStr: "id = ${params.orderId}") {
            id
            orderNumber
            customerName
            totalAmount
            status
          }
        }
      `);

      // 填充表单数据
      console.log('订单数据:', result.order);
      pageContext.changeTitle(`订单详情 - ${result.order?.[0].orderNumber}`);
    } catch (error) {
      console.error('加载订单数据失败:', error);
    }
  }
};
```

**逐段解释：**

| 段落 | 做什么 |
| --- | --- |
| `addFieldSet({ title: '订单信息', fieldsPerLine: 2 })` | 订单信息两列区块。 |
| 4 个 `addField` | 订单编号 / 客户名称 / 订单金额（`type: 'Amount'`，均 `readonly: true`）+ 订单状态（`type: 'Select'`，4 个 `options`）。 |
| 三个按钮 | 「确认订单」（`raised`，`onClick` 为 `async`）、「发货」（`outline`）、「关闭」（`flat`，点击后取 `context.getPageContext().closeTab()` 关页签）。 |
| `pageOnActive` | 读 `params.orderId` → GraphQL 查 `Order` → 从 `result.order?.[0].orderNumber` 拼标题。 |

> 注意：注释写「填充表单数据」，但示例**只打印了数据**，并未实际写回表单（文档未给出写回表单的方法，见 §8）。

#### 7.3 示例：测试脚本（最完整的 builder 综合用例）

这是文档中唯一的**综合示例**，把 `addStackBlock` / `addStackItem` / `addFieldSet` / `addSubTreeGrid` / `addSubTreeGridView` / `addTabs` / `addSubTreeGridViewTab` / `addSubGridTab` / `load` / `getFormNode` / `getToolBar` 等全部串了起来。

```javascript
thisApp.pageOnActive = async (ctx) => {
  console.log("页签激活")
}

thisApp.pageOnDeActive = async (ctx) => {
  console.log("页签隐藏")
}

thisApp.pageOnInit = async (ctx) => {
  const pageCtx = ctx.getCurrentContext();
  const pageTitle = ctx.getPageContext().getTitle()
  ctx.getPageContext().changeTitle("新增" + pageTitle)

  const builder2 = pageCtx.addForm();

  const block1 = builder2.addStackBlock({
    direction: "row",
    spacing: 10
  })

  const row1 = block1.addStackItem({
    style: {
      height: '150px'
    }
  })

  const fieldSet = row1.addFieldSet({
    title: "基础信息",
    fieldsPerLine: 4
  })

  fieldSet.addField({
    id: 'name',
    title: '名称',
    type: 'Text'
  })
  fieldSet.addField({
    id: 'businessDate',
    title: '业务日期',
    type: 'Date'
  })
  fieldSet.addField({
    id: 'project',
    title: '项目',
    type: 'EntityRef',
    source: 'Project'
  });
  fieldSet.addField({
    id: 'description',
    title: '备注',
    type: 'MultiText'
  });

  let num = 6

  const row2 = block1.addStackItem({
    style: {
      height: 'calc(100vh - 310px)'
    }
  })

  subGrid = row2.addSubTreeGrid({
    id: "department",
    title: "部门",
    visible: false,
    style: {
      height: '100%'
    },
    parentIdFieldName: "parentId",
    idFieldName: "id",
    hasChildrenFieldName: "hasChildren"
  })

  subGrid.addField({
    id: 'name',
    title: '名称',
    type: 'Text'
  })
  subGrid.addField({
    id: 'id',
    title: 'id',
    type: 'Text',
    readonly: true
  })
  subGrid.addField({
    id: 'parentId',
    title: 'parentId',
    type: 'Text',
    readonly: true
  })
  subGrid.addField({
    id: 'hasChildren',
    title: 'hasChildren',
    type: 'Checkbox',
    readonly: true,
    hidden: true
  })
  subGrid.addField({
    id: 'hasCategory',
    title: 'hasCategory',
    type: 'Checkbox',
    readonly: true,
    hidden: true
  })

  const block = row2.addStackBlock({
    direction: "horizontal",
    spacing: 10,
    style: {
      height: '100%'
    },
  })

  const departmentData = [
    {
      id: 1,
      name: "部门1",
      hasChildren: true,
      hasCategory: true
    },
    {
      id: 2,
      name: "部1-1",
      parentId: 1,
      hasChildren: false
    },
    {
      id: 4,
      name: "部1-2",
      parentId: 1,
      hasChildren: true,
      hasCategory: false
    },
    {
      id: 5,
      name: "部1-2-1",
      parentId: 4,
      hasChildren: false
    },
    {
      id: 3,
      name: "部门3",
      hasChildren: false
    }
  ]

  const column1 = block.addStackItem({
    style: {
      width: '25%',
      height: '100%'
    }
  })

  const subGrid1 = column1.addSubTreeGridView({
    id: "category",
    title: "部门分类",
    refFieldName: "department",
    wdith: 300,
    parentIdFieldName: "parentId",
    idFieldName: "id",
    hasChildrenFieldName: "hasCategory",
    actions: {
      disable: true
    },
    style: {
      height: '100%'
    },
    onRowSelectionChanged: (data) => {
      console.log("选择部门", data)
      const id = data[0] && data[0].id
      builder2.getFormNode().getSubTreeGridView("departmentDisplay").setFilter((item) => {
        let temp = builder2.getFormNode().getSubTreeGrid("department").value
        if (id) {
          temp = findNodeAndDescendants(builder2.getFormNode().getSubTreeGrid("department").value, id)
        }
        return item.id === id || temp.find(i => i.id === item.id)
      })
    }
  })
  subGrid1.changeRowSelection("single")
  subGrid1.addField({
    id: 'name',
    title: '名称',
    type: 'Text',
    readonly: true,
    width: 100
  })
  subGrid1.addField({
    id: 'id',
    title: 'id',
    type: 'Text',
    readonly: true
  })

  const column2 = block.addStackItem({
    style: {
      width: '75%',
      height: '100%'
    }
  })

  const tabs = column2.addTabs({
    style: {
      height: '100%'
    }
  })

  subGrid2 = tabs.addSubTreeGridViewTab({
    id: "departmentDisplay",
    title: "部门展示",
    refFieldName: "department",
    style: {
      height: '100%'
    },
    parentIdFieldName: "parentId",
    idFieldName: "id",
    hasChildrenFieldName: "hasChildren",
    actions: {
      customActions: [{
        key: "add",
        title: "添加下级",
        onClick: function onClick(index, data) {
          num += 1;
          data.hasChildren = true;
          data.hasCategory = true
          qiqi.builder.createDialogFormBuilder()
          builder2.getFormNode().getSubTreeGrid("department").appendChild(data.id, {
            id: num
          });
          rebuildCategory()
        }
      },
      {
        key: "addToSameLevel",
        title: "添加同级",
        onClick: function onClick(index, data) {
          num += 1;
          builder2.getFormNode().getSubTreeGrid("department").appendChild(data.parentId, {
            id: num
          });
          rebuildCategory()
        }
      },
      {
        key: "moveUp",
        title: "移动到上级",
        onClick: function onClick(index, data) {
          num += 1;
          parent = builder2.getFormNode().value.department.find(i => i.id === data.parentId)
          if (parent) {
            data.parentId = parent.parentId
          } else {
            data.parentId = ""
          }
          rebuildCategory()
        }
      }
      ]
    }
  })

  subGrid2.addField({
    id: 'name',
    title: '名称',
    type: 'Text'
  })
  subGrid2.addField({
    id: 'id',
    title: 'id',
    type: 'Text',
    readonly: true
  })
  subGrid2.addField({
    id: 'parentId',
    title: 'parentId',
    type: 'Text',
    readonly: true
  })
  subGrid2.addField({
    id: 'hasChildren',
    title: 'hasChildren',
    type: 'Checkbox',
    readonly: true,
    hidden: true
  })

  const subGrid3 = tabs.addSubGridTab({
    id: "projectList",
    title: "项目明细",
    style: {
      height: '100%'
    }
  })

  subGrid3.addField({
    id: 'name',
    title: '名称',
    type: 'Text'
  })

  builder2.load({
    formOnLoad: function formOnLoad(ctx) {
      console.log("表单加载完成", ctx.getCurrentContext().form)

      builder2.getFormNode().getSubTreeGridView("category").setFilter((item) => {
        return isFirstTwoLevel(item)
      })
    },
    value: {
      code: "20250111",
      department: departmentData
    }
  });

  const actionBar = pageCtx.getActionBar()
  actionBar.addButton({
    text: "保存",
    onClick: function () {
      console.log("保存", builder2.getFormNode())
    },
    type: "raised"
  });
  actionBar.addButton({
    text: "关闭",
    onClick: function () {
      ctx.getPageContext().closeTab()
    }
  })

  function findNodeAndDescendants(data, targetId, idKey = 'id', parentIdKey = 'parentId') {
    const result = [];
    const visited = new Set(); // 避免重复处理
    // 首先找到目标节点
    const targetNode = data.find(item => item[idKey] === targetId);
    if (!targetNode) {
      return result;
    }
    // 添加目标节点
    result.push(targetNode);
    visited.add(targetNode[idKey]);
    // 递归查找所有下级节点
    function findDescendants(parentId) {
      const children = data.filter(item =>
        item[parentIdKey] === parentId && !visited.has(item[idKey])
      );
      for (const child of children) {
        if (!visited.has(child[idKey])) {
          result.push(child);
          visited.add(child[idKey]);
          findDescendants(child[idKey]);
        }
      }
    }
    // 从目标节点开始查找下级
    findDescendants(targetId);
    return result;
  }

  function isFirstTwoLevel(item, idField = 'id', parentIdField = 'parentId') {
    const data = builder2.getFormNode().getSubTreeGrid("department").value
    if (!Array.isArray(data) || data.length === 0) {
      return false
    }
    // 第一级节点：没有parentId或parentId为null/undefined
    if (!item[parentIdField]) {
      return true
    }
    const parent = data.find(i => i.id === item[parentIdField])
    if (!parent || !parent[parentIdField]) {
      return true
    }
    return false
  }

  const rebuildCategory = () => {
    const data = builder2.getFormNode().getSubTreeGrid("department").value
    data.forEach(i => {
      if (!i.parentId) {
        i.hasCategory = !!data.find(item => item.parentId === i.id)
        return
      }
      i.hasCategory = false
    })
  }
}
```

##### 7.3.1 整体工作流（分步）

| 步骤 | 代码 | 说明 |
| --- | --- | --- |
| **0. 注册三个生命周期事件** | `thisApp.pageOnActive` / `pageOnDeActive` / `pageOnInit` | 前两个仅打印日志；真正逻辑都在 `pageOnInit`。 |
| **1. 取页面上下文与标题** | `ctx.getCurrentContext()` → `pageCtx`；`ctx.getPageContext().getTitle()` / `.changeTitle(...)` | `pageCtx` 上有 `addForm()` / `getActionBar()`；`ctx.getPageContext()` 用于标题与 `closeTab()`。 |
| **2. 建根流式布局** | `builder2.addStackBlock({ direction: "row", spacing: 10 })` | 得到 `block1`（竖直排布两个 `StackItem`）。 |
| **3. 上半区：基础信息** | `block1.addStackItem({ style: { height: '150px' } })` → `row1.addFieldSet({ title: "基础信息", fieldsPerLine: 4 })` | 固定高 150px 的区块，内放 4 列字段集。 |
| **4. 上半区字段** | `name`（Text）、`businessDate`（Date）、`project`（`EntityRef` + `source: 'Project'`）、`description`（`MultiText`） | 表头字段。 |
| **5. 下半区容器** | `block1.addStackItem({ style: { height: 'calc(100vh - 310px)' } })` → `row2` | 撑满剩余视口高度。 |
| **6. 下半区左列** | `row2.addSubTreeGrid({ id: "department", visible: false, ... })` | **隐藏的**数据宿主子树表：只存数据不显示（`visible: false`），字段含 `name` / `id` / `parentId` / `hasChildren` / `hasCategory`。 |
| **7. 下半区左右分栏** | `row2.addStackBlock({ direction: "horizontal", spacing: 10, style: { height: '100%' } })` → `block` | 水平布局。 |
| **8. 准备数据** | `departmentData` 数组 | 树形数据：`1` 为根；`2`、`4` 的 `parentId` 为 `1`；`5` 的 `parentId` 为 `4`；`3` 为另一个根。 |
| **9. 左栏 25%** | `block.addStackItem({ style: { width: '25%', height: '100%' } })` → `column1` | — |
| **10. 分类树视图** | `column1.addSubTreeGridView({ id: "category", refFieldName: "department", ... })` | 视图，引用 `department` 字段的数据。设置了 `actions: { disable: true }`、`style`，以及 `onRowSelectionChanged` 回调与 `wdith: 300`（**原文拼写错误，疑为 `width`**）。 |
| **11. 行选择联动** | `onRowSelectionChanged(data)` 内调用 `builder2.getFormNode().getSubTreeGridView("departmentDisplay").setFilter(...)` | 选中某节点后，把右侧「部门展示」视图的**过滤函数**设为「该节点自身 + 其所有后代」。`setFilter` 接收一个 `(item) => boolean` 的谓词。 |
| **12. 选择模式与列** | `subGrid1.changeRowSelection("single")` + `addField({ name })` + `addField({ id })` | 单选；`name` 列 `readonly: true`、`width: 100`。 |
| **13. 右栏 75%** | `block.addStackItem({ style: { width: '75%', height: '100%' } })` → `column2` | — |
| **14. 页签容器** | `column2.addTabs({ style: { height: '100%' } })` → `tabs` | — |
| **15. 页签一：部门展示** | `tabs.addSubTreeGridViewTab({ id: "departmentDisplay", refFieldName: "department", actions: { customActions: [ ... ] } })` | 带 3 个自定义行操作：`add`（添加下级）、`addToSameLevel`（添加同级）、`moveUp`（移动到上级）。`onClick(index, data)` 签名。 |
| **16. 自定义操作实现** | `builder2.getFormNode().getSubTreeGrid("department").appendChild(data.id, { id: num })` | 向**隐藏的数据源** `department` 追加子节点；随后 `rebuildCategory()` 重算 `hasCategory`。`moveUp` 里用 `builder2.getFormNode().value.department.find(...)` 直接读原始数据数组。 |
| **17. 页签一字段** | `subGrid2.addField` × 4（`name` / `id` / `parentId` / `hasChildren`） | `parentId`、`hasChildren` 标 `readonly` + `hidden`。 |
| **18. 页签二：项目明细** | `tabs.addSubGridTab({ id: "projectList", title: "项目明细", style: {...} })` → `subGrid3.addField({ id: 'name' })` | 明细表页签。 |
| **19. 加载与初值** | `builder2.load({ formOnLoad, value: { code: "20250111", department: departmentData } })` | `formOnLoad` 内打印 `ctx.getCurrentContext().form`，并给左栏 `category` 视图设置「只看前两级」的 `setFilter`。`value` 里 `department` 即第 6 步隐藏子树表的数据源。 |
| **20. 操作栏按钮** | `pageCtx.getActionBar().addButton({...})` × 2 | 「保存」（`type: "raised"`，打印 `builder2.getFormNode()`）、「关闭」（`ctx.getPageContext().closeTab()`）。**此处的按钮对象没有 `id` / `title` 字段。** |
| **21. 工具函数** | `findNodeAndDescendants` / `isFirstTwoLevel` / `rebuildCategory` | 纯 JS 工具：取节点及全部后代；判断是否前两级；重算每个根节点的 `hasCategory`（是否存在子节点）。 |

##### 7.3.2 该示例暴露的、文档正文中没有的能力

以下 API **只在示例中出现**，未在 `FormDialogBuilder.md` 的方法表里列出。使用前请以运行时为准：

| API | 出现位置 | 说明 |
| --- | --- | --- |
| `builder.load(options)` | `builder2.load({ formOnLoad, value })` | 注册表单事件 + 传初值 |
| `builder.getFormNode()` | 多处 | 取 `FormNode` 根节点 |
| `formNode.getSubTreeGrid(id)` | `getSubTreeGrid("department").value` / `.appendChild(...)` | 取子树表节点；`.value` 为原始数据数组 |
| `formNode.getSubTreeGridView(id)` | `getSubTreeGridView("category").setFilter(...)` | 取子树表视图节点 |
| `SubTreeGridNode.appendChild(parentId, node)` | `.appendChild(data.id, { id: num })` | 追加子节点 |
| `SubTreeGridGridViewNode.setFilter(predicate)` | `.setFilter((item) => boolean)` | 设置视图过滤谓词（**注意：此 `setFilter` 接收的是函数，与 `FieldNode.addFilter(where)` 完全不同，不要混淆**） |
| `addSubTreeGridView` 的 `actions: { disable: true }` | `subGrid1` | 关闭行操作 |
| `addSubTreeGridView(Tab)` 的 `actions: { customActions: [{ key, title, onClick }] }` | `subGrid2` | 自定义行操作按钮 |
| `addSubTreeGridView(Tab)` 的 `onRowSelectionChanged: (data) => {}` | `subGrid1` | 行选择变化回调 |
| `addSubTreeGridView(Tab)` 的 `wdith` / `width` | `wdith: 300`（原文笔误） / `width: 100`（`addField` 中） | 宽度 |
| `qiqi.builder.createDialogFormBuilder()` | 自定义操作 `add` 内 | **调用后未接收返回值**，语义不明 |

##### 7.3.3 该示例中的可疑/错误之处（原样保留，供核对）

- `subGrid = ...`、`subGrid2 = ...`、`parent = ...` **未用 `let`/`const`/`var` 声明**（隐式全局）。
- `wdith: 300` — 拼写错误，疑为 `width`。
- `qiqi.builder.createDialogFormBuilder()` 的调用结果被丢弃。
- `moveUp` 操作里 `num += 1;` 之后**并未使用 `num`**。
- `addStackBlock({ direction: "row" })` — `direction` 的文档取值是 `'horizontal' | 'vertical'`，此处 `"row"` 不在其中。
- `addStackBlock({ direction: "horizontal" })` 两次出现（`"row"` 与 `"horizontal"`）语义上疑似都指水平方向。
- `addSubTreeGrid` 的示例里 `visible: false` 但仍调用 `addField` 配置列 — 符合「隐藏的数据宿主」用法。
- `pageCtx.getActionBar()`（而非 `context.getActionBar()`）在本例中可用，见 §4.2。

---

### 8. 文档未覆盖 / 存疑之处

以下条目是**文档明确缺失或自相矛盾**的地方。**不得臆造 API 名称或方法**，遇到这些场景应回到平台/运行时核实。

#### 8.1 VPage 侧

1. **自定义页面的创建与注册路径未文档化。** 没有说明「自定义页面」在平台 UI 中的位置、如何新建、如何填「页面路径」、`pageId` 从何而来、如何发布。仅有 `summary__started.md` 的通用「新建脚本 → 选运行时机 → 发布」三步。
2. **脚本是否要求「页面」运行时机未说明。** VPage 脚本与表单脚本共用 `thisApp.*` 注册方式，但文档未说明如何界定一个脚本是 VPage 脚本（是否由页面对象类型决定）。
3. **事件处理函数的返回值语义未定义。** 三个页面事件都未说明返回值是否被使用（对比 `formOnLoad` 明确说明「返回 Promise 则变为异步」）。
4. **`pageOnInit` / `pageOnActive` 是否支持异步超时未说明。** builder 的 `formOnLoad` 有 10 秒超时与 `disableAsyncTimeout()`，页面事件没有对应说明。
5. **`pageOnInit` 的 `context` 类型冲突。** `PageInitContext` 接口只定义 `addForm()` 与 `getActionBar()`，但 `pageOnActive.md` / `PageContext.md` / `basic-usage.md` 的示例都在 `context` 上调用 `getPageContext()`。而 `basic-usage.md` 又在 `pageOnInit` 中用 `ctx.getCurrentContext()` 取页面上下文。**三种写法并存，文档未澄清哪个是权威签名。**
6. **`ActionBar` 无接口定义文档。** 字段名（`id` vs Form API 的 `key`）、`type` 的合法取值集合（`raised` / `outline` / `flat` / 其他？）、是否有 `removeButton` / `disableButton` / `menuItems`，VPage 文档均未给出。
7. **`PageContext` 是否有 `getActionBar()` 未确认。** Form API 的 Page Context 有 `getActionBar()` / `getToolBar()` / `graphql()` / `getPassParams()`，但 VPage 的 `PageContext` 接口只列出 5 个成员。
8. **`getQueryParams()` 与 `openVPage({ params })` 的关系未显式说明。** 从命名与示例推断是同一份数据，文档未确认。
9. **如何把数据写回 `addForm()` 创建的表单未说明。** 「订单详情页面」示例注释写「填充表单数据」但只做了 `console.log`；VPage 文档未给出类似 `getFormNode()` / `getField()` 的写回路径。
10. **`qiqiLibs.qiqiBuilderLibs.FormBuilder` 无独立文档。** 它与 `FormDialogBuilder` 的关系只有一句「详细表单API请参考 FormDialogBuilder」。
11. **`qiqi.events.on('pageOnInit', ...)` 订阅写法 vs `thisApp.pageOnInit = ...` 赋值写法** 的等价性未说明。

#### 8.2 builder 侧

12. **入口函数名有三种写法且未统一**：`createFormDialogBuilder(options)`（intro）、`createDialogBuilder()`（FormDialogBuilder 全部示例）、`createDialogFormBuilder()`（basic-usage 示例）。`options` 参数的内容也**完全未说明**。
13. **`open(options)` 与 `load(options)` 的关系未说明。** 两者的 options 高度重叠。
14. **`SubGridChangedContext.op` 声称「三种类型」但只列了两个**（`add`、`remove`）。第三个值未知。
15. **`DialogOnConfirmContext` / `DialogOnCancelContext` 没有任何字段表**，只有一句关于 `getEventArgs.cancel()` 的说明。
16. **`Field` 对象只有 `id` / `type` 两个只读属性被文档化，没有方法清单。** `FieldType` 表提到 `*Select` 需要 `addSelectOption`，但该方法**无任何签名或参数说明**。
17. **`addField(options)` 的参数表不完整。** 表中只有 `id` / `title` / `type`（SubGrid 另加 `source`），但示例中广泛使用 `readonly`、`hidden`、`width`、`placeholder`、`options`、`style`、`decimal`（仅 Number/Percent 表列出 `decimal`）。这些字段的类型与默认值**均未文档化**。
18. **`addSubGrid` 的参数表用 `id`，示例用 `fieldName`**；`addSubGridTab` 的参数表用 `fieldName`。不一致。
19. **`IDetailToolBar.addButton` 在同一文档内有两套不兼容签名**（`DetailToolBarButton` 单个 / `FormDialogButton[]` 可变参数），返回类型也一个标 `DetailToolBarButton`、一个标 `void`。
20. **`SubGrid` 与 `SubTreeGrid` 的 `changeRowSelection` / `getToolBar` 返回类型列错位**（原文把 `getToolBar()` 的返回类型写成 `void`，把 `changeRowSelection` 的返回类型写成 `'single' | 'multiple' | 'none'`）。
21. **`addTabs(options)` 的 `AddTabsOptions` 从未定义。** `FormDialogBuilder` 总表写 `addTabs()`（无参），`StackBlock` 总表写 `addTabs(options)`；示例中 `addTabs({ style: {...} })` 可传参。
22. **`Amount` 的类型值写法不一致**：`FieldType` 表里是 `*Amount`，示例里是 `"Amount"`。同理 `*Select` vs 示例里的 `'select'` / `'Select'`。
23. **`FieldType` 表未包含 `TextArea`**，但 `Howto.md` 与 `FormDialogBuilder.md` 的示例都使用了 `type: 'TextArea'`。VPage 示例中还有小写的 `'text'` / `'select'`。
24. **`getSubTreeGrid` / `getSubTreeGridView` / `appendChild` / `setFilter` / `actions` / `onRowSelectionChanged` 均未出现在 builder 的正式 API 表中**，只存在于示例。
25. **builder 的 `FormContext` 是否也有 `mode` / `entityQuery` 未说明。** 文档只列出 `form` 与 `runInAction`。
26. **builder 的 `FormNode` 是否也有 `findUnique` / `findMany` / `addDependentValidator` / `setForceWriteFields` 未说明。** 文档只列出 `getField` / `getSubGrid`。
27. **`subGridRowOnCreated` 的触发清单里包含「对最后一个空白行进行赋值操作」**，但 `Node.value` 的 setter 行为在未初始化行上的语义（是否自动 `initialize()`）未说明 —— 只有 `RowNode.initialize()` 的说明提到「添加的空行是未初始化的情况下不会触发规则计算，这时需要主动调用行初始化方法」。
28. **示例中的若干语法错误**（缺逗号、未声明变量、`row.getField('price') = 100`、`width` 拼成 `wdith`、重复的 `id: "businessDate"`）均系原文问题，本文档已逐处标注，未做静默修正。

---

### 附：速查索引

#### VPage API

| 事件 / 对象 | 成员 |
| --- | --- |
| `thisApp.pageOnInit` | `(context: PageInitContext)` |
| `thisApp.pageOnActive` | `(context: PageContext)` |
| `thisApp.pageOnDeActive` | `(context: PageContext)` |
| `PageInitContext` | `addForm()`, `getActionBar()` |
| `PageContext` | `graphql(gql)`, `changeTitle(title)`, `getTitle()`, `closeTab()`, `getQueryParams()` |
| `qiqi.page.openVPage` | `{ pageId: string, params: Record<string, any> }` |

#### qiqi.builder

| 对象 | 成员 |
| --- | --- |
| `qiqi.builder` | `createFormDialogBuilder(options)` / `createDialogBuilder()` / `createDialogFormBuilder()`（三写法并存） |
| `FormDialogBuilder` | `addFieldSet`, `addSubGrid`, `addSubTreeGrid`, `addSubGridView`, `addSubTreeGridView`, `addTabs`, `addStackBlock`, `open`（+ 示例中的 `load`, `getFormNode`） |
| `open(options)` | `title`, `size`, `value`, `formOnLoad`, `fieldOnChanged`, `subGridOnChanged`, `subGridRowOnCreated`, `subGridRowOnInit`, `dialogOnCancel`, `dialogOnConfirm`, `extraButtons`, `suppressCancelButton`, `suppressConfirmButton` |
| `FormDialogButton` | `id`☑, `text`, `title`, `type`(`flat`/`raised`/`outline`/`icon`), `icon`, `iconSize`, `onClick`☑ |
| `FieldSet` | `addField(options)` |
| `SubGrid` | `addField(options)`, `changeRowSelection(mode)`, `getToolBar()` |
| `SubTreeGrid` | `addField(options)`, `changeRowSelection(mode)`, `getToolBar()` |
| `Tabs` | `addFieldSetTab`, `addSubGridTab`, `addSubTreeGridTab`, `addSubTreeGridViewTab` |
| `StackBlock` | `addFieldSet`, `addSubGrid`, `addSubTreeGrid`, `addSubGridView`, `addSubTreeGridView`, `addTabs`, `addStackItem`, `addStackBlock` |
| `IDetailToolBar` | `addButton(...)`, `getButtons()` |
| Execution Context | `getFormContext`, `getCurrentContext`, `getEventArgs`, `getSharedVariable`, `setSharedVariable` |
| `FormContext` | `form`, `runInAction(action)` |
| `FieldChangedContext` | `fieldName`, `subGridName`, `subGridLine`, `currentField` |
| `SubGridChangedContext` | `subGridName`, `subGridLine`, `currentField`, `op` |
| `SubGridRowOnCreatedContext` | `subGridName`, `subGridLine`, `currentField` |
| `SubGridRowOnInitContext` | `subGridName`, `subGridLine`, `currentField` |
| `DialogOnConfirmContext` / `DialogOnCancelContext` | 文档未列字段；可 `getEventArgs().cancel()` |
| `FieldType`（23 项） | `Text`, `MultiText`, `Number`, `Percent`, `*Amount`, `Year`, `YearMonth`, `Date`, `DateTime`, `DateTimeSecond`, `Time`, `Checkbox`, `*Select`, `EntityRef`, `EnumRef`, `MultiEntityRef`, `MultiEnumRef`, `Image`, `Color`, `Geolocation`, `Attachment`, `ForeignKeyLink`, `RadioGroup` |

---
