<!-- provenance: verbatim slice of 智元平台开发说明文档.md [4996-7842] sha256:b48f042a2e78 -->
<!-- 一次性抽取快照；本仓不含生成器，正文可直接编辑修订。 -->
<!-- 已在切片之外新增：§8.5.1（@backend/ 实测）、§8.6.1（聚合查询 AggregateQueryList，2026-11-18 实测校正）、§8.4「明细（子表）对象禁止直连增删改」（依乐享 [PL-306]，2026-11-22）。新增段不属上述源文档行区间。 -->

# JSF 后端函数完整参考（§8，含 §8.5.1 @backend/ 实测结论、§8.6.1 聚合查询）

> **原始出处**：`智元平台开发说明文档.md` 第 4996–7842 行（全文共 10829 行）。
> **内容取自上述来源，已作脱敏改写**（客户名称、租户 ID、租户实测的自定义字段/脚本名与记录 ID 均替换为占位或通用名；契约与证据等级未改）。引用其中任何契约前，请遵守文中的证据等级标注（⚠️ 文档矛盾 / 🕳️ 文档缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部文档）。
> 定位与排查入口见技能根目录 `SKILL.md`；产品定义请走 `qiqi-product-knowledge`（乐享）。

---

## 8. JSF 后端函数完整参考

> 来源：`https://openapi.77hub.com/doc-v2/docs/jsf-dev` 及其子页（Backend SDK / qiqi.http / qiqi.util / qiqi.dayjs 与 qiqi.math）

### 8.1 是什么

JSF 函数采用 **JavaScript**，支持 **ES 2017** 语法。脚本中可用 JavaScript 基本能力、**Backend SDK** 以及 **`qiqi` 内置模块**。

> 官方原文：*「JSF 按使用场景，有不同的上下文变量和返回值，**目前 backend 仅支持流程调用这一种后端场景函数**，实际在编写 JSF 函数时，**只需要提供函数体即可**。」*（来源: `docs__jsf-dev.md`）

### 8.2 场景函数模板

```javascript
function ${funcName}(userContext, objectType, objectId, variables) {
    ${jsfContent}
}
```

| 参数 | 说明 | 类型 | 必填 |
| --- | --- | --- | --- |
| `userContext` | 只读当前用户上下文对象；当前调用的上下文对象，不需要用户传递 | object | **Y** |
| `objectType` | 当前流程的单据对象类型 | string | **Y** |
| `objectId` | 当前流程的单据对象 ID | string | **Y** |
| `variables` | 流程中设置的变量。KV 结构，key 为变量名，value 为变量值对象（如 `{"var1": {"type": "String", "value": "var1Value"}}`） | object | |
| `qiqi` | 内置模块集合，可直接使用（如 `qiqi.util.isNumber(1)`） | object | **Y** |

### 8.3 返回值契约

```javascript
{
  status: "success|error|warning", // 函数是否成功执行的状态
  code: "",                        // 执行不成功时的错误码
  message: "",                     // 执行不成功时的错误提示信息
  description: "",                 // 执行不成功时的错误详细描述
  data: null,                      // 成功时需要返回的数据对象
  args: null,                      // 出错时需要返回的其他错误数据
  logs: []                         // 函数中输出的日志信息
}
```

| 字段 | 说明 | 类型 | 必填 |
| --- | --- | --- | --- |
| `status` | 执行函数状态，取值 `success` / `error` / `warning` | string | **Y** |
| `code` | 错误码 | string | |
| `message` | 错误提示信息 | string | |
| `description` | 错误详细描述 | string | |
| `data` | 成功时需要返回的数据对象 | any | |
| `args` | 出错时需要返回的其他错误数据 | map | |
| `logs` | 函数中输出的日志信息 | array | |

> 🔬 **简写规则（很重要）**：**如果 JSF 函数体没有返回数据，或者返回的数据中没有 `status` 字段，则默认函数执行成功，并把返回值放入 `data`**：
> `return {status: "success", data: {id: "123"}};` 等价于 `return {id: "123"};`

**怎么阻断操作**：返回 `{status: 'error', message: '...'}` —— 官方两个的例子（收款单检查、发票弃审）都用这个模式打回单据。

### 8.4 运行上下文（`userContext`）

```javascript
{
    rootRequestId: string,        // 根请求ID；若当前请求是别的请求触发的，保存别的请求的 requestId，用于跟踪调用链
    requestId: string,            // 当前请求ID；当前请求的唯一标识
    tenantId: string,             // 当前租户ID
    userId: string,               // 当前用户ID
    departmentId: string,         // 当前用户所属部门ID
    currentRoleId: string,        // 当前用户使用的角色ID
    currentOrgId: string,         // 当前的组织ID
    isDisableDataScope: boolean,  // 是否禁用数据权限
    roles: Map<string, boolean>   // 当前用户具有的角色信息，key 为角色ID，value 表示该角色是否有管理员身份
}
```

> 🔬 **幂等性提示**：*「相同 requestId 以相同参数调用时，后端只响应第一次成功调用结果」* —— 这解释了为什么重复调用是安全的。

### 8.5 内置模块使用方式

**内置模块**有两种使用方式：
- **直接通过全局对象调用**：`qiqi.util`、`qiqi.dayjs`、`qiqi.math`、`qiqi.http`
- **`import` 方式**（脚本以 `import` 开头时）：`@qiqi/util`、`@qiqi/dayjs`、`@qiqi/math`、`@qiqi/http`
  - `util`、`dayjs`、`http` 支持**默认导入和具名导入**；**`math` 使用默认导入**。

```javascript
import util, { isEmpty } from '@qiqi/util';
import math from '@qiqi/math';

if (isEmpty(variables)) {
  return math.add(0.1, 0.2).value;
}
return util.keys(variables);
```

> ⚠️ **`qiqi.http` 目前仅本地化部署环境支持**，其他部署形态暂不可用。

> 📌 除内置模块外，脚本**还能 `import` 本租户的公共后端脚本**（`@backend/<函数名称>`）—— **官方文档未记载**，见 §8.5.1。

#### 8.5.1 引用其他后端脚本：`@backend/<脚本名>`

**官方在线文档（openapi.77hub.com）没有这一节** —— 它只写了内置模块（`@qiqi/*`）的 import 方式。本节依据两类来源补齐：

| 来源 | 性质 | 内容 |
| --- | --- | --- |
| **客开内部飞书文档**《后端脚本import引用（11月班车上线）》（2025-11-04 修订） | **官方客开口径** | 语法 `import xxx from '@backend/脚本名称'`；`const result = xxx();` 拿到返回值；**引用后代码格式校验更严，行结束必须加分号** |
| **租户 A 脚本实测**（2026-10-10 只读查询） | 租户运行时事实 | 真实脚本 `SubjectSync` / `ReimburseSubjectSync` / `CorporateReimburseSubjectSync` 的完整写法与挂载配置 |

> 📌 **本能力属「客开内部知晓、未进公开文档」**。企企官方在线文档并非记载了全部功能，部分能力仅在客开人员内部文档中说明（另有若干未声明的 `restapi` 同属此类）。

**一句话规则**：想要复用的那段逻辑（典型：**查预算数、查执行数**）→ 建成**公共后端脚本** → 在别的后端脚本里 `import xxx from '@backend/脚本名称'`，然后 `const result = xxx();` 拿到返回值。

**⚠️ 最重要的一条：引用后代码格式校验更严**

> 官方原文：*「注意，脚本引用后会对代码格式要求更校验，比如行结束时一定要加上分号。」*

**凡用了 `@backend/` 引用的脚本，按官方要求语句行末必须写分号。** 这与普通后端脚本（不强制分号）的书写习惯不同，是迁移老脚本时最容易踩的坑。

> 🔬 **一个需要留意的实测反差**：租户 A 那两个引用方脚本的**原文里一个分号都没有**（`semicolon count = 0`），但它们**已发布且已注册到单据流程上**（`isRelease = true`、`ProcVarInjectTime.AS`）。这可能意味着：① 该格式校验是**较晚**才加严的（本条能力标注「11月班车上线」，而这两个脚本记录较新）；② 或分号缺失只在**特定写法/特定解析路径**下才报错。
> **又一处佐证**：测试租户 `TestJsfD` 的编译产物中，`return 222`（**无分号**）**通过了编译**，说明 **ASI 仍然生效**（§8.5.1「编译与运行机制」）。
> **结论：按官方要求写分号（成本为零），但看到「存量脚本没写分号也能跑」时不必困惑。** 本文档上方示例代码因此按**分号补齐**的形式排版，便于直接照抄。

**语法（官方飞书文档给出）**

```javascript
import xxx from '@backend/脚本名称'

const result = xxx(); // 拿到脚本返回值
```

**真实案例（租户 A，三个脚本构成最小闭环）**：

| 角色 | 脚本名 | 类型 / 应用场景 | 关键内容 |
| --- | --- | --- | --- |
| **被引用的公共脚本** | `SubjectSync` | 后端函数；应用场景「定时调度」（`JsfScenarioType.schedule`） | 函数体以 `return async function syncSubjectMapping(objectType, objectId) { ... }` 开头，内部用 `graphql` 查中间对照表、再用 `update` 批量回填「对照」字段 |
| **引用方 A** | `ReimburseSubjectSync` | 后端函数；应用场景「工作流触发」（`JsfScenarioType.workflow`） | 见下方代码 |
| **引用方 B** | `CorporateReimburseSubjectSync` | 后端函数；应用场景「工作流触发」 | 与 A 同构，差别仅在注释里演示的是 `CorporateReimburse` |

引用方脚本正文（**原文照录，注意原文无分号**）：

```javascript
import subjectSyncFunc from '@backend/SubjectSync'

const res = await subjectSyncFunc(objectType, objectId)
if (res.status != 'success') {
    return { status: 'error', message: JSON.stringify(res) }
}
// …（注释掉的批量补数示例略）
console.log('执行完成')
```

> 对照**按官方要求加分号**后的版本（推荐照此书写）：
>
> ```javascript
> import subjectSyncFunc from '@backend/SubjectSync';
>
> const res = await subjectSyncFunc(objectType, objectId);
> if (res.status != 'success') {
>     return { status: 'error', message: JSON.stringify(res) };
> }
> console.log('执行完成');
> ```
>
> `CorporateReimburseSubjectSync` 的差别只在错误分支写成 `return { status: 'error', message: res.message }`。

**要点提炼**：

| # | 要点 | 说明 |
| --- | --- | --- |
| 1 | **引用路径前缀是 `@backend/`**，不是 `@qiqi/` | `@qiqi/*` 引用的是**平台内置模块**；`@backend/*` 引用的是**本租户的公共后端脚本** |
| 2 | **`@backend/` 后面跟「脚本名称」** | 飞书文档写作 `@backend/脚本名称`；实测中该值即公共后端脚本的**函数名称**（本例 `SubjectSync`），**不是**函数标题、也**不是**记录 ID |
| 3 | **默认导入即拿到被引用脚本导出的函数** | `import subjectSyncFunc from '@backend/SubjectSync'` → `subjectSyncFunc` 就是被引用脚本 `return` 出来的函数，可直接 `await` |
| 4 | ⚠️ **按官方要求行末加分号** | 官方明确提示「引用后对代码格式要求更校验」。**实测存在无分号仍可发布的存量脚本**（见上方反差说明），但新写脚本建议按要求加分号 |
| 5 | **被引用脚本必须 `return` 出东西** | ⚠️ 准确表述是「**有 `return`**」，不是「必须返回函数」。两种都可用：`return <函数>` → 别名即该函数；`return <值>` → 别名是零参包装函数。**只有声明、无 `return`（如 `function calc(i){...}`）会编译静默通过但运行时取不到值**（忽略返回值则不生效；取其属性则抛 `TypeError`）—— 实测 `TestJsfB`，见「编译与运行机制」 |
| 6 | **`import` 放在脚本最前面** | 与内置模块 import 的既有前提一致：*「当脚本以 `import` 开头时」*（§8.5）。实测样例中引用方脚本**第一行**就是 `import` |
| 7 | **引用方仍是普通后端脚本** | 引用方自己也是「函数名称 + 应用场景 + 发布」的后端函数，可正常挂到工作流/定时任务上（本例两个引用方都是 `JsfScenarioType.workflow`，并被注册到 `Reimburse` / `CorporateReimburse` 单据的**提交后（`ProcVarInjectTime.AS`）**时机） |
| 8 | **被引用脚本不必依附某个单据** | 本例 `SubjectSync` 的应用场景是「定时调度」而非某个单据的流程节点，说明它作为**模块**被调用时不依赖自身场景；运行时所需的 `objectType`/`objectId` 由**引用方**传入 |
| 9 | **错误传播要自己写** | 被引用函数返回的是普通对象（本例 `{status, message}`），**平台不会替你拦截**。引用方必须自己判 `res.status != 'success'` 并 `return { status: 'error', ... }` 才能阻断流程 |
| 10 | **发布仍然生效于两者** | 被引用脚本与引用方脚本都要**已发布**（`isRelease = true`）；被引用脚本改了但没发布，引用方跑的还是旧版本 |

**🔬 编译与运行机制（实测：脚本编辑器「调试」运行态，测试租户）**

在智元平台脚本编辑器的**调试**模式下，可以看到平台把源码编译后的**实际形态**。这是回答「`@backend/` 到底怎么解析」最直接的证据 —— 比编辑器源码和 `qiqi` 查询都更接近真相。

**被测对象**：`TestJsfD`（绑定 `Project` 对象）连续 `import` 三个公共脚本 `TestJsfA` / `TestJsfB` / `TestJsfC`。

**引用方 `TestJsfD` 源码（编辑态）**：

```javascript
import testJsfA from '@backend/TestJsfA'
import testJsfB from '@backend/TestJsfB'
import testJsfC from '@backend/TestJsfC'

console.log('this TestJsfD')
debugger
```

**三个被引用公共脚本的源内容**（本次由用户提供，**这是关键对照数据**）：

| 公共脚本 | 源内容 | 形态分类 |
| --- | --- | --- |
| `TestJsfA` | `return 222` | **`return` 一个值** |
| `TestJsfB` | `function calc (i) { return i++ }` | **有函数声明但无 `return`** |
| `TestJsfC` | `return function calc(i) { return i++ }` | **`return` 一个函数** |

**编译产物（用户提供的完整编译结果）**：

```javascript
(function anonymous(
) {
return async function makeBackGeneratFun(params) {
        debugger;
        const { userContext, objectType, objectId, query, create, update, remove,
                unapprove, graphql, emailTo, change, batch, qiqi, restapi } = params;

      const testJsfA = function() {
      "use strict";


return 222
    };
const testJsfB = function() {
      "use strict";


function calc (i) {
    return i++
}
    };
const testJsfC = function calc(i) {
    return i++
};




console.log('this TestJsfD')
debugger

      }
})
```

**源码 → 编译产物 → 调用结果 对照（本节最重要的一张表）**：

| 公共脚本 | 源内容 | 编译后（内联进引用方） | 引用方调用结果 |
| --- | --- | --- | --- |
| `TestJsfA` | `return 222` | `const testJsfA = function() { "use strict"; return 222 };` | `testJsfA()` → **`222`**（别名是**零参包装函数**） |
| `TestJsfB` | `function calc (i) { return i++ }` | `const testJsfB = function() { "use strict"; function calc (i) { return i++ } };`<br>⚠️ **函数声明被原样保留**，但**外层包装函数没有 `return`** | `testJsfB()` → **`undefined`**（编译/发布**静默通过**；引用方若对结果取属性会抛 `TypeError`） |
| `TestJsfC` | `return function calc(i) { return i++ }` | `const testJsfC = function calc(i) { return i++ };` | `testJsfC(5)` → **`5`**（**别名即 `calc` 本身**，按它的签名传参） |

> 📌 **口径说明**：「编译后」一列是**编译产物原文**；「引用方调用结果」一列是**由该产物推导**（`function(){...}` 无 `return` 即得 `undefined`），**未单独执行验证**。
> ⚠️ **包装函数名以本次提供的原文为准：`makeBackGeneratFun`**（此前从截图目视读取为 `makeBackendGeneralFun`，**以本次为准**）。

**由此得出的规则（修正此前的过窄结论）**：

1. **必须 `return`** —— `TestJsfB` 是反例：它**只声明了** `function calc(i){...}`（**声明被完整保留**），但外层包装函数**没有 `return`**，所以 `testJsfB()` 得到 **`undefined`**。
   - ⚠️ **编译/发布阶段「静默通过」**：无 `return` **不会导致编译失败**，脚本能编译、能发布 —— 问题被推迟到运行时。
   - ⚠️ **运行时是否报错，取决于引用方怎么用**：
     - 直接忽略返回值 → **不报错**，逻辑静默不生效；
     - 若像常见写法那样接着取值判断（如 `const res = await testJsfB(); if (res.status != 'success')`）→ 会对 `undefined` 取属性，**抛 `TypeError`**。
   - 📌 **综上**：这是**最难排查的一类问题** —— 编译期无告警，运行时可能不报错、也可能报一个看起来与 `import` 无关的 `TypeError`。
   - ⚠️ **注意与「函数体被清空」区分**：本文档早先依据截图误写为「编译产物被清空成空函数」，**该描述错误**。实测产物中 `function calc (i) { return i++ }` **原样保留在内**，只是**没有被 `return` 出去**。
2. **`return <函数>` → 别名就是那个函数**（`TestJsfC`）：包装层被**折叠掉**，`testJsfC` 直接等于 `calc`，**按被返回函数的签名传参**。这才是飞书文档所说「**封装成一个公共的脚本方法**」的正统写法。
3. **`return <值>` → 别名是零参包装函数**（`TestJsfA`）：平台把模块体包进 `function () { "use strict"; ... }`，别名成为**取该值的函数**，须写 `testJsfA()` 调用。
4. ⚠️ **`"use strict";` 只在「保留包装层」时出现**：A、B 的编译产物首行都有 `"use strict";`，而**被折叠包装层的 C 没有** —— 这也从侧面印证 C 走的是「展开」路径。

> 📌 **纠正两处此前的错误**：
> ① 早先写「被引用脚本**要写成「返回函数」的形态**，否则引用方拿不到可调用的东西」—— **过窄且不准确**。据 `TestJsfA`，**`return` 一个普通值同样可用**（别名成为零参函数）；真正必需的是**有 `return`**，而不是「必须返回函数」。
> ② 早先写 `TestJsfB` 的「**函数体被清空**」—— **错误**。实测产物保留了 `function calc (i) { return i++ }`，**没有清空**；失效原因是**没有 `return`**，而非内容被删。

该编译结果同时**直接回答了几个此前「未证实」的问题**：

| 结论 | 依据 |
| --- | --- |
| **支持一次 `import` 多个脚本** | 第 1–3 行**连续三条** `import` 均生效（此前的 §14.6 疑问已解答） |
| **`@backend/X` 是编译期「按名内联」，不是运行时模块加载** | `import testJsfA from '@backend/TestJsfA'` 被编译成函数体内的 `const testJsfA = …` —— 把**被引用脚本的内容搬进引用方**，不存在独立的模块表 |
| **本地别名可任意命名** | 源码别名 `testJsfA`（小写开头）对应脚本名 `TestJsfA`；**别名与脚本名不必一致** |
| **引用的「成败」取决于被引用脚本有无 `return`** | `TestJsfB` 只声明函数、无 `return` → 调用得 `undefined`（**编译静默通过**，声明内容仍保留在产物中，见上方规则 1） |
| **`@backend/X` 会按名去「找」被引用脚本** | 内联用 `@backend/` 后的名字定位脚本；**名字写错或脚本不存在的行为**仍未测（见 §10.2 B17） |
| **`debugger` 语句可用** | 源码 `debugger` 保留在编译产物中，编辑器显示「已在调试/控制台暂停」 |
| **平台以单个 `params` 对象注入上下文** | 包装函数签名为 `makeBackGeneratFun(params)`，从 `params` 解构出全部上下文与 SDK 函数（**与 §8.2 的 `function ${funcName}(userContext, objectType, objectId, variables)` 模板不同**，见 §14.2） |

> 📌 **「必须加分号」的机制仍未完全解释**：内联时注入的 `"use strict";` 常被认为是「格式要求更严」的来源，但**编译产物里 `return 222` 并没有分号、且通过了编译** —— 说明 **ASI 仍然生效**。官方那句「行结束必须加分号」的**确切触发条件仍未被解释**。实践建议不变：**按要求加分号**（成本为零）。

> 🆕 **附带发现：一个未声明的后端函数 `unapprove`**
> 上面的解构列表、以及 DevTools 作用域面板中，都出现了 **`unapprove`**；而官方 Backend SDK 只文档化了 **9 个**函数（`query`/`create`/`update`/`remove`/`graphql`/`restapi`/`emailTo`/`change`/`batch`，见 §8.6）。**`unapprove` 是第 10 个，属未声明能力**（签名与语义未知，见 §10.2 B18）。
> ⚠️ 该「通用后端函数」形态注入的是**超集**，**不代表所有场景都注入 `unapprove`**。
> 这与 `@backend/` 引用同属**客开内部才知晓、公开在线文档未记载**的能力 —— 再次印证「在线文档查不到 ≠ 不存在」（§0.4）。

**参数传递**：被引用脚本的函数是**普通 JS 函数**，参数由引用方自由定义，**不受** `(userContext, objectType, objectId, variables)` 这套平台签名的约束。本例引用方把平台注入的 `objectType` / `objectId` **原样透传**给被引用函数，这是最省事的写法，但不是唯一写法 —— 被引用函数完全可以接受别的入参（如项目编码、日期区间）。

**典型适用场景（据飞书文档）**：**预算控制**类开发 —— 多个单据后端脚本里都要「查预算数、查执行数」，把这些函数封成公共脚本后各单据脚本只写一行 `import` + 一行调用，避免大量重复脚本。

**⚠️ 与内置模块 import 混用**：同一脚本里可以同时 `import` 内置模块与公共后端脚本。**下面这是「语法形态上应该成立」的写法，但 ⚠️ 本次实测的脚本里没有出现混用样例，属未实测推断**：

```javascript
import math from '@qiqi/math'
import subjectSyncFunc from '@backend/SubjectSync'

const res = await subjectSyncFunc(objectType, objectId)
// …
```

**🕳️ 仍未证实（不臆造）**：`@backend/` 是否支持**具名导入**（`import { fn } from '@backend/X'`）、是否支持**相对/绝对路径**（对比同类产品的 `./x.action`、`/APP/x.action` 写法）、**大小写敏感性**、被引用脚本能否**再引用**第三个脚本（多级依赖）、以及引用关系在「**一键搬家**」跨租户迁移时是否自动带上（§2.16），**本文档均未找到依据**。详见 §10.2 B17。

> ✅ **已由上述编译实例解答**：**支持连续多行 `import`**（一次引入多个脚本）；**别名可自取**，不必与脚本名同名；`@backend/X` 是**编译期按名内联**而非运行时加载；**被引用脚本有 `return` 即可用**（值或函数皆可），**无 `return` 则失效**。

> 📌 **实测的清晰边界**：被引用脚本的三种写法中，只有「**无 `return`**」会失败。
> - `return 222` → ✅ 别名是零参函数，`testJsfA()` 得 `222`
> - `function calc(i){...}`（无 return） → ❌ **编译静默通过，运行时取不到值**：声明仍在产物中，但无 `return`，调用得 `undefined`
> - `return function calc(i){...}` → ✅ 别名即 `calc`，`testJsfC(5)` 得 `5`

### 8.6 Backend SDK（9 个函数）

| 函数 | 用途 |
| --- | --- |
| `query` | 数据查询 |
| `create` | 新增 |
| `update` | 修改 |
| `remove` | 删除 |
| `graphql` | GraphQL 查询 |
| `restapi` | 内部 API 调用 |
| `emailTo` | 邮件发送 |
| `change` | 变更 ⚠️ 签名**没有** `asAdmin` |
| `batch` | 批处理 |

> ⚠️ **但实际可用函数不止 9 个**：实测编译产物（`TestJsfD` 调试态）的解构列表中含 **`unapprove`**，官方文档**零记载**。另注：`qiqi` 也在该列表中，属内置模块集合（非 Backend SDK）。详见 §14.4 与 §10.2 B18。
>
> 📌 `graphql()` 的 gql 里可用 `AggregateQueryList` / `AggregateQueryOne` 做分组汇总（group by），写法见 §8.6.1。

**典型用法（官方示例 a）**：收款单检查 —— 收款部门为 `'AA'` 且收款金额 > 100 时打回。

```javascript
if (objectType != 'Receipt') {
    return;
}
var result = await query(objectType, ['id'], `id = '${objectId}' and ownerDept.name = 'AA' and amount > 100`);
if (result.status != 'success') {
    return result;
}
if (result.data.length == 1) {
    return {
        status: 'error',
        message: 'AA部门收款不能超过100'
    };
}
return true;
```

**官方示例 b**：插入 Comment。

```javascript
return create('Comment', {
  objectType: objectType,
  objectId: objectId,
  content: '这是一个自动增加的评论'
});
```

**官方示例 c**：删除自动添加的评论。

```javascript
var result = await query('Comment', ['id'], `objectType = '${objectType}' and objectId = '${objectId}' and content='这是一个自动增加的评论'`);
if (result.status != 'success') {
    return result;
}
if(result.data.length != 0){
  return remove('Comment', result.data[0].id);
}
```

**官方示例 d**：发票弃审检查 —— 金额 > 1000 不允许弃审。

```javascript
if (objectType != 'Invoice') {
    return;
}
var result = await query(objectType, ['id'], `id = '${objectId}' and amount > 1000`);
if (result.status != 'success') {
    return result;
}
if (result.data.length == 1) {
    return {
        status: 'error',
        message: '发票金额大于1000，不允许弃审'
    };
}
return true;
```

> 💡 **观察**：这 4 个官方示例的**结构高度一致** —— ① 先按 `objectType` 过滤（不是目标单据就直接 `return` 放行）② 查数 ③ 查失败原样返回 `result` ④ 命中则返回 `error` ⑤ 都不满足返回 `true`。**这是 JSF 流程脚本的标准骨架，应作为模板使用。**

### 8.7 `qiqi.util` / `qiqi.dayjs` / `qiqi.math` / `qiqi.http`

- **`qiqi.util`**：全量 **25 个函数**（对象/集合/数值工具）。
- **`qiqi.dayjs`**：**11 个方法** + unit 表。
- **`qiqi.math`**：**12 个方法**，用于精确计算。⚠️ 三条 warning 约束。
- **`qiqi.http`**：`request` + **5 个快捷方法**、import 模式、**13 个错误码**。

### 8.8 前端调用后端：`qiqi.jsf.call`

前端脚本可通过 **`qiqi.jsf.call`** 调用后端 JSF 函数（案例见 `case_doc/front_call_back`）。此时函数形态与流程场景不同：

```javascript
return async function (fName, param) { ... }
```

### 8.9 附：JSF 完整参考

> 本文是对企企管理云 / 智元平台「**JSF 后端函数**（后端脚本）」官方文档的中文技术参考整理。
> 主要来源：`docs__jsf-dev.md`、`docs__jsf__backend-sdk.md`、`docs__jsf__util.md`、`docs__jsf__date-math.md`、`docs__jsf__http.md`。
> 辅助来源：`docs__case_doc__front_call_back.md`、`docs__case_doc__write_back.md`、`docs__case_doc__generate_documents.md`、`docs__case_doc__scheduled_task.md`、`docs__case_doc__front_call_back.md`、`summary__Global API__qiqi.jsf.md`。
>
> 整理约定：
> - 所有**英文标识符、方法签名、参数名、类型、枚举值一律原文保留**，不做翻译或改写。
> - 引用来源标注为 `(来源: <文件名>.md)`。
> - 凡文档未写、写得含糊或前后不一致之处，均以「**文档未说明**」显式标注，**不臆造 API**。
> - ⚠️ **唯一的例外是第 7.4 节**（`@backend/` 引用公共后端脚本）：官方文档全文未记载该能力，该节内容来自**租户脚本实测**，不标 `(来源: …)`，来源见 §11.4。

---

### 1. JSF 后端函数是什么

JSF 函数是**运行在服务端的 JavaScript 自定义函数**，是智元平台「后端脚本」的实现载体。

> JSF 函数采用 JavaScript 作为脚本语言，支持 ES 2017 语法。脚本中可以使用 JavaScript 基本能力、Backend SDK 以及 qiqi 内置模块。
>
> JSF按使用场景，有不同的上下文变量和返回值， 目前backend仅支持流程调用这一种后端场景函数， 实际在编写JSF函数时，只需要提供函数体即可。

(来源: docs__jsf-dev.md:3-5)

**要点归纳：**

| 项目 | 内容 | 来源 |
| --- | --- | --- |
| 名称 | JSF 函数（后端 JSF 函数 / 后端脚本） | docs__jsf-dev.md:1 |
| 脚本语言 | JavaScript，**支持 ES 2017 语法** | docs__jsf-dev.md:3 |
| 可用能力 | 1) JavaScript 基本能力；2) **Backend SDK**；3) **qiqi 内置模块** | docs__jsf-dev.md:3 |
| 编写粒度 | 编写时**只需要提供函数体**（`${jsfContent}`），函数外壳由平台按场景生成 | docs__jsf-dev.md:5, 42-48 |
| 后端场景 | **目前 backend 仅支持「流程调用」这一种后端场景函数** | docs__jsf-dev.md:5 |
| 数据访问方式 | Backend SDK 是「JSF 脚本访问 77hub 数据和内部服务的主要方式」 | docs__jsf__backend-sdk.md:3 |
| 文档导航 | 数据查询、增删改、GraphQL、内部 API、邮件和批处理 → Backend SDK；调用外部 HTTP/HTTPS 接口（目前仅本地化部署支持）→ qiqi.http；对象、集合和数值工具函数 → qiqi.util；日期处理和精确计算 → qiqi.dayjs 与 qiqi.math | docs__jsf-dev.md:9-14 |

**关于「后端场景」的核实结论（重要）：**

任务描述中提到的「intro 说目前只有流程调用被支持」——经逐字核对，该表述出现在**主页面 `docs__jsf-dev.md`**（不是 `docs__intro.md`；`docs__intro.md` 实际是 OpenAPI 快速开始页，与 JSF 无关）。原文为：

> 目前backend仅支持流程调用这一种后端场景函数

(来源: docs__jsf-dev.md:5)

即：**官方文档明确声明后端场景当前只有「流程调用」一种**。

**但需注意文档内部的张力（未说明处）：** 案例文档中同时出现了其它「运行时机 / 触发方式」，它们与「仅支持流程调用」的表述并不完全自洽，文档未给出统一解释：

| 案例文档中出现的触发方式 | 原文表述 | 来源 |
| --- | --- | --- |
| 流程调用（生效后 / 弃审后等） | 「在一个单据执行的工作流程过程中，可以调用的函数，比如单据生效后调用，单据弃审后调用等」 | docs__jsf-dev.md:40 |
| 前端触发 | 「公共后端平台-> 新建脚本houduanapi，并选择**运行时机为前端出触发**」 | docs__case_doc__front_call_back.md:17 |
| 定时触发 | 「在智元平台，公共后端脚本, 新建脚本updateYuSuanDangAn，并选择**运行时机定时触发**」；「新增定时任务，设置-> 导入与任务->基础数据-> 后端脚本-> 新建」 | docs__case_doc__scheduled_task.md:23, 89-95 |
| 单后端脚本挂到单据上，由工作流生效后触发 | 「在智元平台，字段与对象->【信息价更新单】-> 后端脚本, 新建后端脚本」＋「设置工作流，生效后触发，脚本出错后重试」 | docs__case_doc__write_back.md:39, 159 |

> **结论**：`docs__jsf-dev.md` 的权威表述是「backend 仅支持流程调用」。前端触发、定时触发在案例文档中出现，但**这些是否属于 `docs__jsf-dev.md` 语境下同一种「JSF 后端函数」形态，文档未说明**。读者不应据此推断存在除「流程调用」之外**已文档化的后端场景模板**。

> 📌 **补充（租户实测）**：平台在「应用场景」上的实际取值共 **4 个** —— `JsfScenarioType.workflow`（工作流触发）、`JsfScenarioType.schedule`（定时调度）、`JsfScenarioType.frontend`（前端调用）、`JsfScenarioType.preDo`（预审规则）。这也是「backend 仅支持流程调用」这一表述与现实的差异所在。详见 §11.4。

---

### 2. 语言与运行时

| 项目 | 官方表述 | 来源 |
| --- | --- | --- |
| 脚本语言 | JavaScript | docs__jsf-dev.md:3 |
| 语法版本 | **ES 2017** | docs__jsf-dev.md:3 |
| 异步能力 | 示例中普遍使用 `await` + `Promise`（Backend SDK 全部返回 `Promise<RestResponse>`） | docs__jsf-dev.md:106, docs__jsf__backend-sdk.md:7-23 |
| 全局可用对象 | `qiqi`（内置模块集合）、Backend SDK 函数（`query`/`create`/`update`/`remove`/`graphql`/`restapi`/`emailTo`/`change`/`batch`） | docs__jsf-dev.md:58, docs__jsf__backend-sdk.md:7-23 |
| 代码块语言标记 | 官方站点代码块使用 `language-text`（纯文本）渲染，非 `javascript` 高亮 | 原始 HTML `jsf/docs__jsf-dev.html` |

**文档未说明**：运行时是否支持 `async function` 顶层声明、是否支持 `require`/Node.js API、模块解析规则、单次执行超时时间的具体数值（`docs__case_doc__time_out.md` 存在，但本文未展开）。Backend SDK 的 `batch` 函数说明中提到「防止jsf 函数执行超时」(docs__jsf__backend-sdk.md:491)，证明**存在执行超时限制**，但文档未给出该限制的具体数值。

---

### 3. 部署与场景模型

#### 3.1 部署形态相关限制

| 能力 | 部署限制 | 来源 |
| --- | --- | --- |
| `qiqi.http`（外部 HTTP/HTTPS） | 「**qiqi.http 目前仅本地化部署环境支持，其他部署形态暂不可用。**」 | docs__jsf-dev.md:24、docs__jsf__http.md:6 |
| `qiqi.util` / `qiqi.dayjs` / `qiqi.math` | 文档未记载部署限制 | — |
| Backend SDK | 文档未记载部署限制 | — |

#### 3.2 流程场景函数的定义

> 流程场景函数，是在一个单据执行的工作流程过程中，可以调用的函数，比如单据生效后调用，单据弃审后调用等。

(来源: docs__jsf-dev.md:40)

即：**函数由工作流（流程）在单据的流程动作节点上调用**，平台已注入上下文，开发者只写函数体。典型节点包括：

- **单据生效后**调用（示例 a、d，以及 docs__case_doc__write_back.md 的回写场景）
- **单据弃审后**调用（示例 d 的发票弃审检查）

#### 3.3 参数注入模型

`userContext`、`objectType`、`objectId`、`variables` 由平台注入，**「不需要用户传递」**（来源: docs__jsf-dev.md:54-57）。`qiqi` 是可直接使用的内置模块集合。

---

### 4. 场景函数模板与参数表

#### 4.1 模板

(来源: docs__jsf-dev.md:42-48)

```text
function ${funcName}(userContext, objectType, objectId, variables) {
	${jsfContent}
}
```

> 说明：`${funcName}` 为函数名占位，`${jsfContent}` 为开发者编写的函数体占位。**实际在编写 JSF 函数时，只需要提供函数体即可。**（来源: docs__jsf-dev.md:5）

#### 4.2 参数说明（完整表）

(来源: docs__jsf-dev.md:50-58)

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `userContext` | 只读当前用户上下文对象 | `object` | Y | 当前调用的上下文对象， 不需要用户传递，为只读类型， 字段说明参考运行上下文 |
| `objectType` | 当前流程的单据对象类型 | `string` | Y | - |
| `objectId` | 当前流程的单据对象ID | `string` | Y | - |
| `variables` | 流程中设置的变量 | `object` | （空） | 它是一个 KV 结构， key为变量名，value为变量值对象（例如： `{"var1": {"type": "String", "value": "var1Value"}}`） |
| `qiqi` | 内置模块集合 | `object` | Y | 可以直接使用，例如 `qiqi.util.isNumber(1)`、`qiqi.math.add(0.1, 0.2).value`，参考内置模块使用方式 |

**注意两点：**

1. `variables` 的「必填」列为**空**（既非 `Y` 也非 `-`），即文档未声明其为必填。(来源: docs__jsf-dev.md:57)
2. `qiqi` 出现在参数表中，但**不在模板的函数签名里**（模板签名为 `(userContext, objectType, objectId, variables)`）。它属于可直接访问的全局对象。文档未解释这一不一致。(来源: docs__jsf-dev.md:44, 58)

`variables` 的值对象形状（来自文档示例）：

```json
{ "var1": { "type": "String", "value": "var1Value" } }
```

即每个变量是一个 `{ type, value }` 结构。文档**只给出了 `String` 这一种 `type` 取值示例**，其余类型枚举**文档未说明**。(来源: docs__jsf-dev.md:57)

---

### 5. 返回值契约

#### 5.1 标准返回结构

(来源: docs__jsf-dev.md:62-78)

```javascript
{
	status: "success|error|warning", //函数是否成功执行的状态
	code: "", //如果执行不成功时，提供的错误码
	message: "", //如果执行不成功时，提供的错误提示信息
	description: "", //如果执行不成功时，提供的错误详细描述
	data: null, //成功时需要返回的数据对象
	args: null, //如果出错时，需要返回的其他错误数据
}
```

#### 5.2 返回值属性说明（完整表）

(来源: docs__jsf-dev.md:80-90)

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `status` | 执行函数状态 | `string` | Y | 函数是否成功执行的状态， 取值为 `success`/`error`/`warning` |
| `code` | 错误码 | `string` | - | 如果执行不成功时，提供的错误码 |
| `message` | 错误信息 | `string` | - | 如果执行不成功时，提供的错误提示信息 |
| `description` | 错误描述 | `string` | - | 如果执行不成功时，提供的错误详细描述 |
| `data` | 返回的数据 | `any` | - | 成功时需要返回的数据对象 |
| `args` | 错误附加参数 | `map` | - | 如果出错时，需要返回的其他错误数据 |
| `logs` | 函数中输出的日志信息 | `array` | - | 函数中输出的日志信息 |

**`status` 枚举值（原文逐字）：** `success`、`error`、`warning`。

> ⚠️ **文档不一致（照实记录）**：`logs` 字段**只出现在 5.2 的属性说明表中**，**没有出现在 5.1 的返回结构代码块里**。而 Backend SDK 的 `RestResponse` 结构同样不含 `logs`，但其 `graphql` / `restapi` 的**返回值示例中却出现了 `"logs": []`**（docs__jsf__backend-sdk.md:326, 346, 403）。文档未说明 `logs` 的填充机制、内容格式或由谁写入。

#### 5.3 简写规则（关键）

> 如果 JSF 函数体没有返回数据，或者返回的数据中没有 `status` 字段，则默认函数执行成功，并把返回值放入 `data`：
>
> `return {status: "success", data: {id: "123"}};` 等价于 `return {id: "123"};`。

(来源: docs__jsf-dev.md:92-94)

**推论（文档亦通过示例体现）：**

| 写法 | 等价含义 |
| --- | --- |
| `return {id: "123"};` | `{status: "success", data: {id: "123"}}` |
| `return;`（无返回） | 默认执行成功 |
| `return true;` | 默认执行成功（示例 a、d 的结尾写法） |
| 返回 Backend SDK 的 `RestResponse` | 该对象本身含 `status`，因此按原样作为函数结果 |

**文档未说明**：`warning` 状态在流程场景下的具体业务效果（是否阻断流程）；`return false` / `return null` 的语义；`args` 中 `map` 的具体键名约定。

---

### 6. 运行上下文 userContext

上下文对象为 JSF 函数运行时上下文信息对象。(来源: docs__jsf-dev.md:188-212)

```typescript
{
	rootRequestId: string; //根请求ID， 如果当前请求是别的请求触发的，保存的别的请求的requestId, 以便输出日志时，用来跟踪调用链
	requestId: string; //当前请求ID，当前请求的唯一标识；相同requestId以相同参数调用时，后端只响应第一次成功调用结果
	tenantId: string; //当前租户ID
	userId: string; //当前用户ID
	departmentId: string; //当前用户所属部门ID
	currentRoleId: string; //当前用户使用的角色ID
	currentOrgId: string; //当前的组织ID
	isDisableDataScope: boolean; //是否禁用数据权限
	roles: Map<string, boolean>; //当前用户具有的角色信息， key为角色ID， value表示该角色是否有管理员身份
}
```

#### 6.1 字段逐项说明

| 字段 | 类型 | 含义 | 来源 |
| --- | --- | --- | --- |
| `rootRequestId` | `string` | 根请求ID。如果当前请求是别的请求触发的，保存的是别的请求的 `requestId`，以便输出日志时用来跟踪调用链 | docs__jsf-dev.md:194 |
| `requestId` | `string` | 当前请求ID，当前请求的唯一标识；**相同 requestId 以相同参数调用时，后端只响应第一次成功调用结果**（即幂等语义） | docs__jsf-dev.md:196 |
| `tenantId` | `string` | 当前租户ID | docs__jsf-dev.md:198 |
| `userId` | `string` | 当前用户ID | docs__jsf-dev.md:200 |
| `departmentId` | `string` | 当前用户所属部门ID | docs__jsf-dev.md:202 |
| `currentRoleId` | `string` | 当前用户使用的角色ID | docs__jsf-dev.md:204 |
| `currentOrgId` | `string` | 当前的组织ID | docs__jsf-dev.md:206 |
| `isDisableDataScope` | `boolean` | 是否禁用数据权限 | docs__jsf-dev.md:208 |
| `roles` | `Map<string, boolean>` | 当前用户具有的角色信息，key 为角色ID，value 表示该角色是否有管理员身份 | docs__jsf-dev.md:210 |

**关键语义提醒：** `requestId` 的幂等规则是文档明确写出的行为——**相同 requestId 以相同参数调用时，后端只响应第一次成功调用结果**。这对流程重试（如「脚本出错后重试」）有直接影响。

**文档未说明：** `roles` 的遍历/取值方式；`userContext` 是否包含用户姓名、语言、时区等字段（表中未列，不应假定存在）。

---

### 7. 内置模块使用方式

(来源: docs__jsf-dev.md:16-36)

内置模块支持**两种**使用方式：

1. **直接通过全局对象调用**：`qiqi.util`、`qiqi.dayjs`、`qiqi.math`、`qiqi.http`。
2. **当脚本以 `import` 开头时**，通过 `@qiqi/util`、`@qiqi/dayjs`、`@qiqi/math`、`@qiqi/http` 导入。

> 📌 **另一类 import（官方未记载）**：脚本还可 `import` 本租户的**公共后端脚本**，写法 `import <别名> from '@backend/<函数名称>'`。见 §8.5.1 与本节 7.4。

#### 7.1 默认导入 vs 具名导入（重要）

> `util`、`dayjs`、`http` 支持默认导入和具名导入，**`math` 使用默认导入**。

(来源: docs__jsf-dev.md:22)

| 模块 | 全局对象 | import 路径 | 默认导入 | 具名导入 |
| --- | --- | --- | --- | --- |
| util | `qiqi.util` | `@qiqi/util` | ✅ 支持 | ✅ 支持 |
| dayjs | `qiqi.dayjs` | `@qiqi/dayjs` | ✅ 支持 | ✅ 支持 |
| math | `qiqi.math` | `@qiqi/math` | ✅ **必须用默认导入** | ❌ 文档未列为支持 |
| http | `qiqi.http` | `@qiqi/http` | ✅ 支持 | ✅ 支持 |

> 关于 `math`：「`math` 使用默认导入」/「精确计算通过 `qiqi.math` 或 `@qiqi/math` 的**默认导入**使用」(来源: docs__jsf-dev.md:22、docs__jsf__date-math.md:3)。**文档未提供任何 `math` 具名导入的写法**，因此不要臆造如 `import { add } from '@qiqi/math'` 的用法。

#### 7.2 官方示例

(来源: docs__jsf-dev.md:26-36)

```javascript
import util, { isEmpty } from '@qiqi/util';

import math from '@qiqi/math';

if (isEmpty(variables)) {
	return math.add(0.1, 0.2).value;
}

return util.keys(variables);
```

该示例同时演示了：**默认导入 `util` ＋ 具名导入 `isEmpty`**，以及 **`math` 的默认导入**。

#### 7.3 部署限制

> `qiqi.http` 目前仅本地化部署环境支持，其他部署形态暂不可用。

(来源: docs__jsf-dev.md:24)

#### 7.4 引用公共后端脚本：`@backend/<脚本名>`（在线文档未记载；见客开内部飞书文档）

> ⚠️ **本节不是 openapi.77hub.com 在线文档的内容。** 官方在线 jsf-dev 页只文档化了 `@qiqi/*`（内置模块）的 import 方式，**通篇没有 `@backend` 字样**（已于 jsf 在线文档全集检索确认零命中）。
> 但**客开内部飞书文档有**：**《后端脚本import引用（11月班车上线）》（2025-11-04 修订）**，原文要点为「通过封装成一个公共的脚本方法，在其他地方可以进行引用执行，以此避免书写大量重复的脚本」，并明确「**脚本引用后会对代码格式要求更校验，比如行结束时一定要加上分号**」。语法与真实案例另经租户 A 脚本只读核查（见 §8.5.1 / §11.4）。

**语法（官方飞书文档）**

```javascript
import xxx from '@backend/脚本名称'

const result = xxx(); // 拿到脚本返回值
```

| 项 | 取值 | 说明 |
| --- | --- | --- |
| 路径前缀 | `@backend/` | 引用**本租户的公共后端脚本**；与引用平台内置模块的 `@qiqi/` 是两套前缀 |
| 路径主体 | 脚本名称 | 飞书文档写作「脚本名称」；实测中即该公共脚本的**函数名称**（如 `SubjectSync`），不是函数标题、不是记录 ID |
| 导入形式（实测） | **默认导入** | `import subjectSyncFunc from '@backend/SubjectSync'` |
| 导入形式（未证实） | 具名导入 / 相对路径 | **未找到任何依据，不要臆造** |
| ⚠️ 代码格式 | **行结束必须加分号** | 飞书文档明确提示；在线文档未提。实测存量脚本存在无分号情形（见 §8.5.1） |
| 位置约束 | 脚本最前面 | 与内置模块 import 的既有前提一致：「当脚本以 import 开头时」(docs__jsf-dev.md:22) |

**被引用脚本的形态**（租户 A `SubjectSync`，函数体开头）

```javascript
return async function syncSubjectMapping(objectType, objectId) {
    // 查中间对照表 → 批量 update 回写「对照」字段
    // …
    return { status: 'success', message: `${objectType}对照更新完成，共更新${totalUpdated}条明细` };
}
```

要点：**被引用脚本要 `return` 出东西**（此处 `return` 的是函数）；其内部照常使用 Backend SDK（本例用了 `graphql` 与 `update`）。
**引用方脚本**（租户 A `ReimburseSubjectSync`，应用场景 `JsfScenarioType.workflow`，**原文照录，注意原文无分号**）

```javascript
import subjectSyncFunc from '@backend/SubjectSync'

const res = await subjectSyncFunc(objectType, objectId)
if (res.status != 'success') {
    return { status: 'error', message: JSON.stringify(res) }
}
```

**配套的注册信息**（同租户 `JsfProcessRegister` 实测）

| 引用方脚本 | 注册业务对象 | 触发时机 | 出错处理 |
| --- | --- | --- | --- |
| `ReimburseSubjectSync` | `Reimburse` | `ProcVarInjectTime.AS`（提交后） | `JsfErrorHandling.rollback` |
| `CorporateReimburseSubjectSync` | `CorporateReimburse` | `ProcVarInjectTime.AS`（提交后） | `JsfErrorHandling.rollback` |

**与官方来源的关系**

| 维度 | 状态 |
| --- | --- |
| `@backend/` 语法 | **在线文档完全未记载**（jsf-dev / backend-sdk / http / util / date-math 全无）；**客开内部飞书文档有**（《后端脚本import引用（11月班车上线）》，2025-11-04 修订） |
| 行末分号要求 | **飞书文档明确要求**；在线文档未提。实测存量脚本无分号（见 §8.5.1 反差说明） |
| 「公共后端脚本」这一对象 | **知识库原有**（`[PL-165] 预警源设置`），但原文只说「可被所有的单据使用」、**未提脚本间 import**；**本次已补入 import 引用说明**（同条目 `[PL-166] 公共后端脚本`）与迭代条目（`迭代新增能力` 节，🗂️ 标记） |
| 函数形态 | 官方模板为 `function ${funcName}(userContext, objectType, objectId, variables)`；被引用脚本的 `return async function (a, b)` 形态**在线文档未记载**（与「前端调用」的 `return async function (fName, param)` 形态同族，见 §14.2） |

> 📌 **落地建议**：① **新写脚本按官方要求加分号**；② 在测试租户里用一个最小样例（建 2 个脚本、互相 import、发布、触发）先验证目标租户版本是否支持，再在客户租户推广；③ 若租户侧报错（例如提示找不到模块），**先核对被引用脚本的「函数名称」拼写与「是否已发布」**，再考虑降级为脚本内复制逻辑。

---


### 8. Backend SDK 全量

> Backend SDK 是 JSF 脚本访问 77hub 数据和内部服务的主要方式。脚本结构、上下文和返回值规则见后端 JSF 函数开发说明。

(来源: docs__jsf__backend-sdk.md:3)

#### 8.0 函数总览（完整签名清单）

(来源: docs__jsf__backend-sdk.md:5-23)

| # | 用途 | 签名 |
| --- | --- | --- |
| 1 | 查询对象 | `query(objectType: string, fields: string[], criteriaStr: string, sorts: object, offset: number, limit: number, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>` |
| 2 | 新增对象 | `create(objectType: string, data: object, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>` |
| 3 | 修改对象 | `update(objectType: string, data: object, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>` |
| 4 | 删除对象 | `remove(objectType: string, id: string, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>` |
| 5 | Gql查询 | `graphql(gql: string, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>` |
| 6 | 通用api调用 | `restapi(appName: string, method: string, url: string, data: object, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>` |
| 7 | 发送邮件 | `emailTo(data: object, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>` |
| 8 | 新增变更单 | `change(objectType: string, data: object, headers: Map<string, string>): Promise<RestResponse>` |
| 9 | 异步批量触发 JSF 函数 | `batch(objectType: string, execUserId: string, criteriaStr: string, bindVars: Record<string, any>, batchSize: number, jsfDefName: string, remarks: string, headers: Map<string, string>): Promise<RestResponse>` |

> **文档原文措辞为「目前backend sdk支持以下函数」**（来源: docs__jsf__backend-sdk.md:5）——即以上 9 个是文档列出的全部。

#### 8.1 返回对象 `RestResponse`

(来源: docs__jsf__backend-sdk.md:25-52)

```typescript
{
	status: string;
	code: string;
	message: string;
	description: string;
	data: any;
	args: any;
}
```

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `status` | 执行函数状态 | `string` | Y | 函数是否成功执行的状态， 取值为 `success`/`error`/`warning` |
| `code` | 错误码 | `string` | - | 如果执行不成功时，提供的错误码 |
| `message` | 错误信息 | `string` | - | 如果执行不成功时，提供的错误提示信息 |
| `description` | 错误描述 | `string` | - | 如果执行不成功时，提供的错误详细描述 |
| `data` | 返回的数据 | `any` | - | 成功时需要返回的数据对象 |
| `args` | 错误附加参数 | `map` | - | 如果出错时，需要返回的其他错误数据 |

> 注意：`RestResponse` 的字段与 JSF 函数返回值字段**同构**（除 `logs` 外），因此可以 **直接 `return result;`** 把 SDK 结果作为函数返回值透传（示例 a 即在 `result.status != 'success'` 时 `return result;`）。

#### 8.2 查询对象 `query`

(来源: docs__jsf__backend-sdk.md:54-101)

```typescript
query(objectType: string, fields: string[], criteriaStr: string, sorts: object, offset: number, limit: number, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>
```

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `objectType` | 查询对象名 | `string` | Y | |
| `fields` | 查询的字段列表 | `string[]` | Y | **至少指定一个字段** |
| `criteriaStr` | 查询条件表达式 | `string` | - | 指定查询的 eql 条件表达式, **与 postgresql sql 条件表达式一致**， 只字段使用的是对象属性名，并且**支持级联（a.b.c)**， 不指定条件表示无条件查询 |
| `sorts` | 排序 | `object` | - | 要排序的字段列表，例如：`[{name: "name"}, {name: "createdTime", isDesending: true}]` |
| `offset` | 查询起始行 | `integer` | - | 从0开始的起始行，不指定表示从0开始 |
| `limit` | 返回最大的行数 | `integer` | - | 不指定表示返回所有记录，但**受系统最大行10000限制** |
| `asAdmin` | 以管理员权限运行 | `boolean` | - | 如果不指定或者为 `false`，表示以当前用户身份执行 |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

**语义要点：**

- 成功执行后返回值中 `data` 值为**查询的对象的数据列表**。(来源: docs__jsf__backend-sdk.md:71)
- 排序字段属性名在文档中写作 **`isDesending`**（原文如此拼写，疑为 `isDescending` 的笔误）。**文档全篇均使用 `isDesending`**，本文照录，不擅自更正。(来源: docs__jsf__backend-sdk.md:65)
- `criteriaStr` 使用**对象属性名**而非数据库列名，支持级联 `a.b.c`（示例 a 中 `ownerDept.name = 'AA'` 即为级联）。(来源: docs__jsf__backend-sdk.md:64、docs__jsf-dev.md:106)
- `headers` 目前**仅文档化了 `Ignore-Warn=true`** 一个取值。

**成功返回值示例**（执行 `query('User', ['id', 'name', 'createdTime'], "id='1'")`）(来源: docs__jsf__backend-sdk.md:73-101)：

```json
{
	"status": "success",
	"code": null,
	"message": null,
	"description": null,
	"data": [
		{
			"id": "1",
			"name": "小企",
			"createdTime": 1626916982389
		}
	],
	"args": null
}
```

> 注意 `createdTime` 返回的是**毫秒时间戳数值** `1626916982389`。

#### 8.3 新增对象 `create`

(来源: docs__jsf__backend-sdk.md:103-134)

```typescript
create(objectType: string, data: object, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>
```

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `objectType` | 新增对象名 | `string` | Y | |
| `data` | 新增对象结构化数据 | `object` | Y | 为一个 Json 对象，包括 key 为字段名，值为字段值的数据项 |
| `asAdmin` | 以管理员权限运行 | `boolean` | - | 如果不指定或者为 `false`，表示以当前用户身份执行 |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

**成功执行后返回值中 `data` 值 = 新增加的对象的ID。**(来源: docs__jsf__backend-sdk.md:116)

**成功返回值示例**（`create('Role', {code: '001', name: 'manager'})`）(来源: docs__jsf__backend-sdk.md:118-134)：

```json
{
	"status": "success",
	"code": null,
	"message": null,
	"description": null,
	"data": "<记录ID>",
	"args": null
}
```

**出错返回值示例**（`create('User', {code: '001', name: 'testuser'})`）(来源: docs__jsf__backend-sdk.md:136-196)：

```json
{
	"status": "error",
	"code": "0010",
	"message": "提交的数据存在问题",
	"description": "Object validation found 2 problems, error codes: [0011, baseapp-200108]",
	"data": null,
	"args": {
		"problems": {
			"default": {
				"ERROR": [
					{
						"fieldPath": "department",
						"type": "error",
						"code": "0011",
						"message": "字段的值必须指定"
					},
					{
						"fieldPath": "jobRelationships",
						"type": "error",
						"code": "baseapp-200108",
						"message": "用户任职记录中必须包含一条主职记录",
						"args": {
							"jobRelationships": "用户任职记录中必须包含一条主职记录"
						}
					}
				]
			}
		}
	}
}
```

> 错误结构路径为 `args.problems.<scope>.ERROR[]`，每个元素含 `fieldPath` / `type` / `code` / `message`（部分含 `args`）。文档未说明 `<scope>`（示例为 `default`）的全部取值。

#### 8.4 修改对象 `update`

(来源: docs__jsf__backend-sdk.md:198-227)

```typescript
update(objectType: string, data: object, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>
```

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `objectType` | 新增对象名 | `string` | Y | （原文如此，应为「修改对象名」；文档照抄了 create 的描述） |
| `data` | 修改对象结构化数据 | `object` | Y | 为一个 Json 对象，包括 key 为字段名，值为字段值的数据项, **其中 `id` 必须指定**，表示要修改的对象ID |
| `asAdmin` | 以管理员权限运行 | `boolean` | - | 如果不指定或者为 `false`，表示以当前用户身份执行 |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

> `objectType` 的「字段说明」列在原文中确实写作「新增对象名」——`update` 与 `remove` 两节均沿用了 create 的描述文字。这是**原文的复制粘贴痕迹**，本文照录并在此标注。

**返回值示例**（`update('Role', {id: '<记录ID>', code: '001', name: 'manager2'})`）(来源: docs__jsf__backend-sdk.md:211-227)：

```json
{
	"status": "success",
	"code": null,
	"message": null,
	"description": null,
	"data": "",
	"args": null
}
```

> 注意：`update` 成功时 **`data` 为空字符串 `""`**（与 `create` 返回 ID 不同）。

> ⚠️ **明细（子表）对象禁止直连增删改**（切片外新增，依据见下）：`create` / `update` / `remove` 以及 `batchAdd` / `batchUpdate` / `batchDo`，**都不得以明细（子表）对象为 `objectType`**。对明细行的任何增删改，都必须通过**其所属主对象**完成：`update(主对象, { id, <子表字段名>: [ ...行 ] })`，并在行上用 `editFlag` 标记 `add` / `update` / `delete`（批量场景用 `batchUpdate` / `batchAdd` 更新主对象）。⚠️ 直连明细对象会绕过主表统计口径，导致主表与子表数据不一致（主表金额/数量合计与实际明细对不上）。
> **依据**：乐享 `[PL-306] 功能：后端脚本客开实践参考（API 速查）`（`entry_id 1c8585d6166f4d80a07b9b2fdad6673b`，🔒 客开内部，用户确认 2026-11-13；`[PL-161]` 已补指针）。⚠️ 官方 Backend SDK 与在线 JSF 文档**均未记载**该限制（本节只列函数签名）——**文档没写 ≠ 允许**。
> **下方示例只带 `id`、未写 `editFlag`**：它演示的是「改已有的行」，按本约束补齐后再用；新增行须不带 `id` 且 `editFlag: 'add'`。

**子表（明细）更新写法**（来自案例文档，`data` 中以子表字段名数组承载明细行，`id` 指定行ID）(来源: docs__case_doc__write_back.md:125-145)：

```javascript
var aupdatePurComparisonDto = {
	id: id,
	purReceiptItems: [ //子表字段名
		{
			id: pc.purReceiptItems[j].id,
			csCanKaoJiaGe: csGengXinJiaGe //参考价格
		}
	]
}

// 更新采购入库单明细参考价格
var back = await update('PurReceipt', aupdatePurComparisonDto, true);
```

#### 8.5 删除对象 `remove`

(来源: docs__jsf__backend-sdk.md:229-282)

```typescript
remove(objectType: string, id: string, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>
```

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `objectType` | 新增对象名 | `string` | Y | （原文如此） |
| `id` | 删除的对象的ID | `string` | Y | |
| `asAdmin` | 以管理员权限运行 | `boolean` | - | 如果不指定或者为 `false`，表示以当前用户身份执行 |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

**成功返回值示例**（`remove('Role','<记录ID>')`）(来源: docs__jsf__backend-sdk.md:242-258)：

```json
{
	"status": "success",
	"code": null,
	"message": null,
	"description": null,
	"data": "",
	"args": null
}
```

**出错返回值示例**（同一调用）(来源: docs__jsf__backend-sdk.md:260-282)：

```json
{
	"status": "error",
	"code": "0100",
	"message": "对象不存在或已被删除",
	"description": "entity Role not found: <记录ID>",
	"data": null,
	"args": {
		"objectType": "Role",
		"objectId": "<记录ID>"
	}
}
```

#### 8.6 Gql查询 `graphql`

(来源: docs__jsf__backend-sdk.md:284-348)

```typescript
graphql(gql: string, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>
```

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `gql` | gql查询语法 | `string` | Y | |
| `asAdmin` | 以管理员权限运行 | `boolean` | - | 如果不指定或者为 `false`，表示以当前用户身份执行 |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

**成功返回值示例**（`graphql('{User{id,name}}')`）(来源: docs__jsf__backend-sdk.md:296-328)：

```json
{
	"status": "success",
	"code": null,
	"message": null,
	"description": null,
	"data": {
		"User": [
			{
				"id": "1",
				"name": "小企"
			}
		]
	},
	"args": null,
	"logs": []
}
```

> **重要结构差异**：`graphql` 的 `data` 是**图查询结果对象**（键为对象类型名，值为记录数组）。案例文档中访问方式为 `result.data.CsXinXiJiaGengXinDan[0]`（来源: docs__case_doc__write_back.md:71）。

**出错返回值示例**（`graphql('{User{id,name1}}')`，注意原文此处缺少右花括号）(来源: docs__jsf__backend-sdk.md:330-348)：

```json
{
	"status": "error",
	"code": "400",
	"message": "查询出错",
	"description": "[{\"message\":\"Validation error of type FieldUndefined: Field 'name1' in type 'UserSchemaType' is undefined\",\"locations\":[{\"line\":1,\"column\":10}],\"description\":\"Field 'name1' in type 'UserSchemaType' is undefined\",\"validationErrorType\":\"FieldUndefined\"}]",
	"data": null,
	"args": null,
	"logs": []
}
```

**GQL 在 `criteriaStr` 中的用法补充**（来自案例文档，说明 criteria 支持 `criteriaStr` / 排序 / 状态枚举）：(来源: docs__case_doc__write_back.md:45-61, 203-219)

```javascript
const result = await graphql(`{
	CsXinXiJiaGengXinDan(criteriaStr:"csCaiGouRuKu='${id}' and billStatus = 'BillStatus.effective' order by csGengXinRiQi desc"){
		id
		csGengXinJiaGe
		csGongYingShang
		csGengXinRiQi
		csCaiGouRuKu
	}
}`);
```

> 可见 GQL 字段参数支持 `criteriaStr`，且其中可写 `order by <字段> desc`，状态枚举形如 `BillStatus.effective`。**这些细节在 `docs__jsf__backend-sdk.md` 中并未文档化**，属于案例文档的用法示例。

#### 8.6.1 聚合查询 `AggregateQueryList`（group by）

(来源：🔒 客开内部 wiki《浏览器Gql查询》「Gql group by 聚合查询」`https://my.feishu.cn/wiki/wikcnoFmM8e9wsqmDQJkMTZHxKc`；**该文示例经 2026-11-18 租户实测校正**，下文全部结论均以实测为准，官方在线文档零记载 —— 见 §10.2 B20)

> 📍 产品知识库侧的入口在乐享 `[PL-306] 后端脚本客开实践参考（API 速查）` 的「graphql 与聚合」条（entry_id `1c8585d6166f4d80a07b9b2fdad6673b`），那里只有一行指针，**正文以本节为准**（2026-11-19 已同步补入该指针，见 `[GOV-05]` C-040）。

`graphql()` 的 gql 里可以并列 `AggregateQueryList` / `AggregateQueryOne` 两个根字段做分组汇总。二者参数集相同，仅返回形状不同：`AggregateQueryList` 返回数组、`AggregateQueryOne` 返回单个对象（**即使带 `isGroup` 也只返回 1 行**，📌 实测）。聚合的写法是：**分组列与度量列全部走 `aggr()`**。

##### 参数

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `entity` | Y | 对象名（= ObjectType）。写错报 `entity not found: <名>`，📌 实测 |
| `criteriaStr` | - | 同普通查询，用**存储列名**；📌 实测也可用 `criteria` 结构化对象与 `bindVars` 命名参数 |
| `havingStr` | - | 分组后过滤，见下 |
| `sorts` | - | `[{name, isDesending}]`；`name` 可用**别名**或**原始字段名**（📌 两者均实测可用）。⚠️ 它是**根字段的独立参数**，不能写进 `criteriaStr` 字符串里 |
| `firstResult` / `maxResult` | - | 分页；**语义与普通查询不同，见「分页」** |

> 其余根字段参数（`distinct` / `actionId` / `context*` 等）与普通查询同源，未逐一实测。

##### 分组与度量

```graphql
{
  AggregateQueryList(entity: "<对象名>", criteriaStr: "isDeleted = false", maxResult: 500) {
    k1: aggr(expr: "accountingBookId", isGroup: true)           # 分组列：必须 isGroup: true
    k2: aggr(expr: "voucherSync.targetBookId", isGroup: true)   # 分组列可为级联字段 a.b.c
    cnt: aggr(expr: "count(*)")                                 # 度量列
    amt: aggr(expr: "sum(originAmount)")
    c1: aggr(expr: "count(distinct subjectId)")
    c2: aggr(expr: "sum(case when amount > 0 then 1 else 0 end)")
  }
}
```

- 度量支持：`count(*)` / `count(<字段>)` / `count(distinct <字段>)` / `sum()` / `max()` / `min()` / `avg()`，以及 `case when` 条件表达式（📌 均实测可用）。
- 分组键可直接写 SQL 表达式，如 `aggr(expr: "to_char_cn(createdTime, 'YYYY')", isGroup: true)`、`substring(businessDate::text, 1, 4)`（📌 实测可用）—— 按年/月分组靠这个。
- ⚠️ **`isGroup: true` 不能省**。省掉后报错形态按对象类型不同，两种报错看起来毫无关联（📌 均实测）：
  - 系统对象：`Validation error of type FieldUndefined: Field '<字段>' in type 'AggregateQuerySchemaType' is undefined`
  - 自定义对象：`column "m.customized_fields" must appear in the GROUP BY clause or be used in an aggregate function`
- ⚠️ 聚合里**不能混 `exprField`**（`Field 'exprField' in type 'AggregateQuerySchemaType' is undefined`），也不能直接选非 `aggr` 的普通列。
- ⚠️ **别和 `qiqi.util.groupBy(collection, iteratee)` 混淆**：那是把**已取回内存的数组**在 JS 里分组（lodash 风格，见 §9.24 / `global-api.md`）。用它的前提是你已经把全表拉进内存 —— 十万级数据不可行。要在数据库层分组就用本节写法。

##### `havingStr`（分组后过滤）

```graphql
{ AggregateQueryList(entity: "<对象名>", havingStr: "count(*) > 1", maxResult: 500) { ... } }
```

- 📌 实测可用：`count(*) > n`、`>=`、`=`、`count(*) > 1 and count(*) < 4`、`sum(<字段>) > 0`。
- 📌 **也可直接用查询别名**：`havingStr: "cnt > 1"`（别名 `cnt: aggr(expr:"count(*)")`）同样生效 —— 可读性更好，推荐。
- 无匹配分组时返回 `[]`，不是报错。
- 🕳️ 未测：`in` / `like` / `between` / `isnull` 等运算符、子查询。

##### 分页：与普通查询相反

⚠️ **不传 `maxResult` 时返回「全部分组」，不是默认约 10 条**（📌 实测：某对象按单字段分组 97790 组，不传 `maxResult` 一次全部返回）。这一点与普通对象查询「不传 `maxResult` 约 10 条」的行为**完全相反**，照普通查询的习惯写会拉回巨量数据。

- 显式 `maxResult` 生效（`maxResult: 10000` → 恰好 10000 行）。
- `firstResult` 偏移生效，可翻到尾部（`firstResult: 97000` 有数据）。
- 🕳️ 未探到硬上限：实测 `maxResult: 200000` 未截断（97790 组全返回），平台是否存在上限未知。
- 判断拉完：本页条数 < `maxResult` 即到底（同普通查询）。

##### 分组键为 NULL 时单独成组

📌 实测：`Project` 按 `ownerUserId` 分组，`ownerUserId` 为空的行聚成**一整组**返回（`ownerUserId` 键缺省、`cnt` 为实际行数）。

> ⚠️ 这与 `criteriaStr` 里元组 `(a, b) in (select ...)` 的行为**方向相反** —— 元组比较遇 NULL 永不相等、静默漏行；而聚合分组把 NULL 归为一组。同一份数据用两种写法核对会得到不同结论，排查时注意。

##### 已删除行

📌 实测：**不传 `criteriaStr` 时聚合自动排除已删除行**（与普通查询一致）。要统计已删除行必须显式写 `criteriaStr: "isDeleted = true"`。反过来，若在自定义对象上发现聚合结果与明细条数对不上，先检查是不是漏了 `isDeleted` 口径。

> ⚠️ 另注平台对 `criteriaStr` **子查询**的处理：平台会自动给子查询注入 `is_deleted = false`（📌 实测），要查含已删除口径必须在子查询里显式写 `where isDeleted = true`。

##### 返回结构与数值类型

- `AggregateQueryList` → `[{ 别名: 值, ... }]`；`AggregateQueryOne` → `{ 别名: 值, ... }`。在 `graphql()` 里分别取 `result.data.AggregateQueryList` / `result.data.AggregateQueryOne`。
- ⚠️ **别名不支持中文**（`{ 件数: aggr(...) }` → `Invalid Syntax`），只能用英文字母/数字/下划线。
- ⚠️ **BigDecimal 聚合结果为零时返回科学计数法 `0E-8`**，不是 `0`（📌 实测 `sum(exchangeRate)`）。脚本里直接比较或传给 `qiqi.math` 前需转换。
- 📌 金额型 `sum()` 返回正常十进制（实测 `579166998.26`），未观测精度丢失。
- 字段名写错报 `invalid field '<x>' (xId in metadata)`，**报错本身会给出正确列名**（📌 实测）—— 排查时先看报错。

##### 与 `AggregateQueryOne` 的选择

- 只要一个总数（不带分组）→ `AggregateQueryOne`，直接取 `.data.AggregateQueryOne.别名`，不必取数组首元素。
- 要分组明细 → `AggregateQueryList`。
- `AggregateQueryOne` **带 `isGroup` 只返回 1 行**（📌 实测），不要用它取分组。

##### 在 JSF 里调用（完整片段）

```javascript
const result = await graphql(`{
  AggregateQueryList(
    entity: "VoucherSyncItem"
    havingStr: "cnt > 1"
    sorts: [{ name: "cnt", isDesending: true }]
    maxResult: 500
  ) {
    srcId: aggr(expr: "coalesce(sourceVoucherId, '')", isGroup: true)
    tgtBookId: aggr(expr: "coalesce(targetBookId, '')", isGroup: true)
    cnt: aggr(expr: "count(*)")
  }
}`, false);

if (result.status !== 'success') {
  return { status: 'error', message: result.description };
}
const groups = result.data.AggregateQueryList;   // 数组；无匹配时为 []
```

> ⚠️ 上面 `VoucherSyncItem` / `sourceVoucherId` / `targetBookId` 均为**占位名**，实际写码时换成目标对象与字段的存储列名（写错会报 `invalid field '<x>' (xId in metadata)`，报错里会给出正确列名）。
>
> ⚠️ 分组键要自己判重时**建议两侧都 `coalesce`**：`coalesce(x, '')` 能让 NULL 与空串归到同一组，避免「同一业务键被拆成两组」或下游 `in` 比对漏行（📌 实测：元组 `(a,b) in (select ...)` 里 NULL 永不相等，加 `coalesce` 后行数由 194 变为 196，与全量基准一致；当时作用于**文本列**）。🔬 非文本列（uuid / 数值 / 日期）的兜底值未实测，须与列类型匹配。

**典型用法：找重复组合 + 再取明细**

```javascript
// 1) 先分组找出重复的业务键
//    havingStr 用别名 cnt，比 count(*) > 1 可读
// 2) 再用明细查询把这些键的行拉回来
const keys = groups.map(g => g.srcId);   // 仅示意：单键；复合键需拼元组
const detail = await graphql(`{
  VoucherSyncItem(
    criteriaStr: "sourceVoucherId in (${keys.map(k => `'${k}'`).join(',')})"
    maxResult: 500
  ) { id sourceVoucherId targetBookId createdTime }
}`);
```

> ⚠️ 键多时不要拼巨型 `in` 列表（有长度与性能风险）；按 `maxResult` 分批查。

#### 8.7 通用api调用 `restapi`

(来源: docs__jsf__backend-sdk.md:350-405)

```typescript
restapi(appName: string, method: string, url: string, data: object, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>
```

> 该方法为**支持特定的场景使用的方法**，可以访问租户服务的 api, 调用成功后，返回值的 `data` 中为接口实际的返回结果。

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `appName` | restapi 所在的服务名, eg: baseapp | `string` | Y | |
| `method` | 请求类型：`get`,`post`,`put`,`delete` | `string` | Y | |
| `url` | restapi 相对于服务的 url, 比如：`"/User/1"` | `string` | Y | |
| `data` | 请求数据 | `object` | - | **`get`、`delete` 请求会将键值对作为 URL 查询参数，其他请求会将其作为 JSON 请求体** |
| `asAdmin` | 以管理员权限运行 | `boolean` | - | 如果不指定或者为 `false`，表示以当前用户身份执行 |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

**成功返回值示例**（`restapi('graphql', 'post', '/', {query:'{User{id,name}}'})`）(来源: docs__jsf__backend-sdk.md:367-405)：

```json
{
	"status": "success",
	"code": null,
	"message": null,
	"description": null,
	"data": {
		"data": {
			"User": [
				{
					"id": "1",
					"name": "小企"
				}
			]
		},
		"errors": []
	},
	"args": null,
	"logs": []
}
```

> 注意 `data` 内**再包一层** `{ data, errors }`（即 HTTP 响应体原样透传）。

**`headers` 传 `Map` 的写法示例**（来自案例文档）(来源: docs__case_doc__scheduled_task.md:67-81)：

```javascript
let update_res = await restapi(
	'baseapp', // appname
	'put', // 请求方法
	'/CsYuSuanDangAn/batchUpdate', // url
	arr,
	true,
	new Map([['Ignore-Warn', true]])
);
```

> 该示例同时说明：`restapi` 的 `url` 可以是**对象名 + 动作**形式（`/CsYuSuanDangAn/batchUpdate`），`data` 可以是**数组**（批量修改）。这些用法未在 SDK 参考页的表格中说明。

**生单映射接口用法示例**（机制：调用生单映射接口取数后 `create` 下游单据）(来源: docs__case_doc__generate_documents.md:37-105)：

```javascript
if (objectType != "RevenueConfirmation") {
	return;
}

// 获取映射数据参数
var receiptDTO = {
	"from": objectType,
	"to": "Receipt",
	"fromIds": [objectId], // 映射到收款单
	"isPreview": true,
	"childrenIds": {},
	"commonParams": {
		"isPush": true
	},
	"parameters": {
		"srcObjectType": "RevenueConfirmation", //来源单据类型
		"billIoTypeId": "BillIoType.blue", // 收款单单据方向
		"billTypeId": "N3EGHL501QD0031", // 收款单单据类型
		"businessTypeId": "0H3L8K501JR0024", // 收款单业务类型
		"webEditTemplateId": "MBAw5wzWR" // 收款单单据模版
	}
};

// 获取映射数据
var mappingData = await restapi('baseapp', 'post', '/Projection/transformWithParams', receiptDTO);

if (mappingData.status != 'success') {
	return { status: 'error', message: '获取映射数据出错！' + JSON.stringify(mappingData) };
}

let data = mappingData.data[0];
data.billFullStatus = 'BillStatus.submitting';
console.log(` 创建参数==》 ${JSON.stringify(data)} `);

// 创建收款单
var create_re = await create('Receipt', data, true);

if (create_re.status != 'success') {
	console.log(` 创建失败结果==》 ${JSON.stringify(create_re)} 《==`);
	return { status: 'error', message: ` 创建失败 ${JSON.stringify(create_re)} ` };
}
```

#### 8.8 发送邮件 `emailTo`

(来源: docs__jsf__backend-sdk.md:407-435)

```typescript
emailTo(data: object, asAdmin: boolean, headers: Map<string, string>): Promise<RestResponse>
```

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `data` | 邮件内容 | `object` | Y | |
| `asAdmin` | 以管理员权限运行 | `boolean` | - | 如果不指定或者为 `false`，表示以当前用户身份执行 |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

**`data` 参数说明（完整表）**(来源: docs__jsf__backend-sdk.md:419-435)

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `objectType` | 单据对象 | `string` | Y | |
| `objectId` | 单据id | `string` | Y | |
| `receiverDefIds` | 接收人角色ids | `string` | N | `","` 分隔 |
| `userIds` | 接收用户ids | `string` | N | `","` 分隔 |
| `purposeId` | 邮件用途 | `string` | Y | `MailPurpose.billIssued`-出账；`MailPurpose.dunning`-催缴； `MailPurpose.share`-分享 |
| `messageTmplId` | 消息模板 | `boolean` | Y | （原文类型写作 `boolean`，与「模板」语义不符，**疑为原文笔误**；文档未给出正确类型） |
| `subject` | 邮件主题 | `string` | Y | |
| `content` | 邮件内容 | `string` | Y | |
| `remarks` | 备注 | `string` | N | |
| `attachmentIds` | 附件ids | `string` | N | `","` 分隔 |
| `billTypeTemplateId` | 打印模板id | `string` | N | |
| `mailSenderId` | 发件人邮件账户 | `string` | N | |
| `isFeedbackRead` | 是否需要反馈已读 | `boolean` | Y | |

**关于 `isCombinedMode`（任务中特别询问）：**

> **经全文检索确认，`isCombinedMode`（及 `combinedMode`、`合并模式`）在 jsf 在线文档全集中均不存在。** 检索覆盖 `docs__jsf-dev.md`、`docs__jsf__backend-sdk.md`、`docs__jsf__util.md`、`docs__jsf__date-math.md`、`docs__jsf__http.md` 及全部 `docs__case_doc__*.md`。
>
> **文档未记载 `isCombinedMode` 属性。** 本文不臆造其语义、类型或默认值。若交付中确实需要，应以实际系统/后台脚本编辑器为准，或向平台方确认。
>
> 已知 `emailTo` 的 `data` 字段仅为上表所列 13 项。文档亦**未提供 `emailTo` 的返回值示例**。

#### 8.9 新增变更单 `change`

(来源: docs__jsf__backend-sdk.md:437-485)

```typescript
change(objectType: string, data: object, headers: Map<string, string>): Promise<RestResponse>
```

> `change` 函数支持： **自定义单据新增变更单**

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `objectType` | 新增变更单对象 | `string` | Y | |
| `data` | 对象结构化数据 | `object` | Y | 数据以**增量形式**来提交，其中 `baseBillId` 和 `baseBillItemId` **无需指定**，系统会自动根据 `id` 补齐，和修改接口参数一致 |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

> **注意：`change` 的函数签名没有 `asAdmin` 参数**（对比 create/update/remove 都有）。这是文档明确写出的签名差异。

**成功返回值示例**（`change('CsZiDingYiBianGengDan01', {id: '<记录ID>', code: '001', name: 'manager2'})`）(来源: docs__jsf__backend-sdk.md:451-467)：

```json
{
	"status":"success",
	"code":null,
	"message":null,
	"description":null,
	"data":"<变更单ID>", // 新增的变更单id
	"args":null
}
```

**出错返回值示例**（同一调用）(来源: docs__jsf__backend-sdk.md:469-485)：

```json
{
	"status":"error",
	"code":"500",
	"message":"服务器端运行您的请求出现错误！",
	"description":"post http://inventory/inventory/PickingApply/changeBill: NoSuchElementException No value present",
	"data":null,
	"args":null
}
```

#### 8.10 异步批量触发 JSF 函数 `batch`

(来源: docs__jsf__backend-sdk.md:487-520)

```typescript
batch(objectType: string, execUserId: string, criteriaStr: string, bindVars: Record<string, any>, batchSize: number, jsfDefName: string, remarks: string, headers: Map<string, string>): Promise<RestResponse>
```

> 异步批量触发 jsf 函数。**当 jsf 函数批量处理大量数据时，可以考虑使用此函数来拆分，防止 jsf 函数执行超时。**

| 字段名称 | 字段说明 | 类型 | 必填 | 备注 |
| --- | --- | --- | --- | --- |
| `objectType` | jsf 待处理的对象 | `string` | Y | |
| `execUserId` | 执行人 | `string` | Y | **以执行人的身份触发 jsf 函数** |
| `criteriaStr` | 包含占位符的 gql 查询条件 | `string` | Y | |
| `bindVars` | 查询条件中的占位符绑定变量 | `Record<string, any>` | - | |
| `batchSize` | 每批数据量大小 | `number` | - | **默认值 10** |
| `jsfDefName` | jsf 函数名 | `string` | Y | 异步批量调用的 jsf 函数 |
| `remarks` | 备注 | `string` | - | |
| `headers` | 附加请求头 | `Map<string,string>` | - | 目前支持 `Ignore-Warn=true`，表示忽略警告错误 |

**成功返回值示例**(来源: docs__jsf__backend-sdk.md:506-522)：

调用：

```javascript
batch("CsZiDingYiBianGengDan01", "<单据ID>", "billFullStatus=:billStatusTest", { billStatusTest: "BillStatus.draft" }, 1, "testJsfDSL", "测试一下", null)
```

返回：

```json
{
	"status":"success",
	"code":null,
	"message":null,
	"description":null,
	"data":"<异步任务ID>", // 用于查询异步任务的执行情况
	"args":null
}
```

**查询异步任务执行情况（GQL）**(来源: docs__jsf__backend-sdk.md:524-558)：

> 可以根据返回的 `<异步任务ID>` 使用 GQL 查看异步任务的执行情况

```graphql
{
	JsfBatch(criteriaStr:"id='<异步任务ID>'") {
		id
		backlogNbr // 按criteriaStr查询出的符合条件的记录总数
		asyncTaskId
		asyncTask{
			beanName
			params
			isCompleted
			successRate
			asyncTaskItems{
				batchNo
				lastErrorMsg
			}
		}
	}
}
```

**字段含义（文档注释）**：

| 字段 | 含义 |
| --- | --- |
| `id` | JsfBatch 记录 ID（即 `batch` 返回的 `data`） |
| `backlogNbr` | 按 `criteriaStr` 查询出的符合条件的记录总数 |
| `asyncTaskId` | 关联的异步任务 ID |
| `asyncTask.beanName` | 异步任务 bean 名 |
| `asyncTask.params` | 参数 |
| `asyncTask.isCompleted` | 是否完成 |
| `asyncTask.successRate` | 成功率 |
| `asyncTask.asyncTaskItems.batchNo` | 批次号 |
| `asyncTask.asyncTaskItems.lastErrorMsg` | 最近错误信息 |

> 除 `backlogNbr` 有官方注释外，其余字段的名称/含义按 GQL 语句结构照录；**文档未逐字段给出中文说明**。

**出错返回值示例**(来源: docs__jsf__backend-sdk.md:560-576)：

```json
{
	"status":"error",
	"code":"500",
	"message":"服务器端运行您的请求出现错误！",
	"description":"post http://baseapp/baseapp/JsfBatch: StringIndexOutOfBoundsException String index out of range: -1",
	"data":null,
	"args":null
}
```

---


### 9. qiqi.util 全量

> 可以直接通过全局对象 `qiqi.util` 调用，也可以在 `import` 模式下使用默认导入或具名导入

(来源: docs__jsf__util.md:3)

```javascript
import util, { isEmpty } from '@qiqi/util';

if (isEmpty(variables)) {
	return;
}

return util.keys(variables);
```

(来源: docs__jsf__util.md:5-13)

**函数清单（共 25 个）**

| # | 函数签名 | 用途 | 来源行 |
| --- | --- | --- | --- |
| 1 | `isNumber(value)` | 检查 value 是否是原始 Number 数值型 或者 对象 | util:17 |
| 2 | `isPlainObject(value)` | 检查 value 是否是普通对象（由 `Object` 构造，或 `[[Prototype]]` 为 `null`） | util:29 |
| 3 | `isEmpty(value)` | 检查 value 是否为一个空对象、集合、映射或者 set | util:41 |
| 4 | `forEach(collection, callback)` | 遍历 collection，iteratee 调用 `(value, index\|key, collection)`；显式返回 `false` 提前退出 | util:57 |
| 5 | `includes(collection, value, [fromIndex=0])` | 检查 value 是否在 collection 中；字符串做子串检查，否则等值比较 | util:70 |
| 6 | `sortBy(collection, [iteratees])` | 以 iteratee 处理结果升序排序，稳定排序 | util:94 |
| 7 | `get(object, path, [defaultValue])` | 按 path 取值，解析为 `undefined` 时以 defaultValue 取代 | util:129 |
| 8 | `set(object, path, value)` | 设置 path 上的值，path 不存在则创建 | util:159 |
| 9 | `merge(object, ...sources)` | 递归合并 sources 自身和继承的可枚举属性到 object | util:189 |
| 10 | `keys(object)` | 创建 object 的自身可枚举属性名数组 | util:220 |
| 11 | `values(object)` | 创建 object 自身可枚举属性的值数组 | util:252 |
| 12 | `ceil(number, [precision])` | 按精度向上舍入 | util:284 |
| 13 | `floor(number, [precision])` | 按精度向下舍入 | util:303 |
| 14 | `round(number, [precision])` | 按精度四舍五入 | util:322 |
| 15 | `sum(array)` | 计算 array 中值的总和 | util:349 |
| 16 | `isDate(value)` | 检查 value 是否是 `Date` 对象 | util:367 |
| 17 | `isArray(value)` | 检查 value 是否是数组 | util:385 |
| 18 | `castArray(value)` | 如果 value 不是数组，强制转为数组 | util:407 |
| 19 | `every(collection, predicate)` | 检查是否**所有**元素经 predicate 都返回真值 | util:433 |
| 20 | `some(collection, predicate)` | 检查是否存在**任意** truthy 的元素 | util:472 |
| 21 | `filter(collection, predicate)` | 返回 predicate 为真值的所有元素组成的数组 | util:511 |
| 22 | `find(collection, predicate, [fromIndex])` | 返回 predicate 为真值的**第一个**元素 | util:550 |
| 23 | `findLast(collection, predicate, [fromIndex])` | 类似 `find`，但从右至左遍历 | util:592 |
| 24 | `groupBy(collection, iteratee)` | 创建以 iteratee 结果为 key 的分组对象 | util:616 |
| 25 | `defaultTo(value, defaultValue)` | value 为 `NaN`、`null` 或 `undefined` 时返回 defaultValue | util:639 |

以下逐项给出官方参数表与示例。

#### 9.1 `isNumber(value)`

检查 value 是否是原始 Number 数值型 或者 对象。(来源: docs__jsf__util.md:17-27)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `value` | 判断的值 | `any` | |

- **返回值**：如果 value 为一个数值，那么返回 `true`，否则返回 `false`。

#### 9.2 `isPlainObject(value)`

检查 value 是否是普通对象。 也就是说该对象由 `Object` 构造函数创建，或者 `[[Prototype]]` 为 `null`。(来源: docs__jsf__util.md:29-39)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `value` | 判断的值 | `any` | |

- **返回值**：如果 value 为一个普通对象，那么返回 `true`，否则返回 `false`。

#### 9.3 `isEmpty(value)`

检查 value 是否为一个空对象，集合，映射或者 set。 判断的依据是除非是有枚举属性的对象，length 大于 0 的 arguments object, array, string 或类 jquery 选择器。(来源: docs__jsf__util.md:41-55)

- 对象如果被认为为空，那么他们没有自己的可枚举属性的对象。
- 类数组值，比如 arguments 对象，array，buffer，string 或者类 jQuery 集合的 length 为 0，被认为是空。类似的，map（映射）和 set 的 size 为 0，被认为是空。

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `value` | 判断的值 | `any` | |

- **返回值**：如果 value 为空，那么返回 `true`，否则返回 `false`。

#### 9.4 `forEach(collection, callback)`

调用 iteratee 遍历 collection(集合) 中的每个元素， iteratee 调用 3 个参数： `(value, index|key, collection)`。 如果迭代函数（iteratee）显式的返回 `false` ，迭代会提前退出。(来源: docs__jsf__util.md:57-68)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 一个用来迭代的集合。 | `Array / Object` | |
| `callback` | 每次迭代调用的函数，参数为 `(value, index或key, collection)`；显式返回 `false` 时提前退出 | `Function` | |

- **返回值**：无。

#### 9.5 `includes(collection, value, [fromIndex=0])`

检查 value (值) 是否在 collection (集合) 中。如果 collection 是一个字符串，那么检查 value（子字符串）是否在字符串中，否则做等值比较。 如果指定 fromIndex 是负数，那么从 collection 的结尾开始检索。(来源: docs__jsf__util.md:70-92)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 要检索的集合。 | `Array / Object / string` | |
| `value` | 要检索的值。 | `any` | |
| `fromIndex` | 要检索的索引位置。 | `number` | `0` |

- **返回值**：如果找到 value 返回 `true`， 否则返回 `false`。

```javascript
qiqi.util.includes([1, 2, 3], 1); // => true
qiqi.util.includes([1, 2, 3], 1, 2); // => false
qiqi.util.includes({ 'user': 'fred', 'age': 40 }, 'fred'); // => true
qiqi.util.includes('pebbles', 'eb'); // => true
```

#### 9.6 `sortBy(collection, [iteratees])`

创建一个元素数组。 以 iteratee 处理的结果升序排序。 这个方法执行稳定排序，也就是说相同元素会保持原始排序。 iteratees 调用 1 个参数： `(value)`。(来源: docs__jsf__util.md:94-127)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 用来迭代的集合。 | `Array / Object` | |
| `iteratees` | 决定如何排序。 | `any` | |

- **返回值**：返回排序后的数组。

```javascript
const users = [
	{ 'user': 'fred', 'age': 48 },
	{ 'user': 'barney', 'age': 36 },
	{ 'user': 'fred', 'age': 40 },
	{ 'user': 'barney', 'age': 34 }
];

qiqi.util.sortBy(users, function(o) { return o.user; });
// => objects for [['barney', 36], ['barney', 34], ['fred', 48], ['fred', 40]]

qiqi.util.sortBy(users, ['user', 'age']);
// => objects for [['barney', 34], ['barney', 36], ['fred', 40], ['fred', 48]]
```

#### 9.7 `get(object, path, [defaultValue])`

根据 object 对象的 path 路径获取值。 如果解析 value 是 `undefined` 会以 defaultValue 取代。(来源: docs__jsf__util.md:129-157)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `object` | 要检索的对象。 | `Object` | |
| `path` | 要获取属性的路径。 | `Array / string` | |
| `defaultValue` | 如果解析值是 `undefined` ，这值会被返回。 | `any` | |

- **返回值**：返回解析的值。

```javascript
const object = { 'a': [{ 'b': { 'c': 3 } }] };

qiqi.util.get(object, 'a[0].b.c');
// => 3

qiqi.util.get(object, ['a', '0', 'b', 'c']);
// => 3

qiqi.util.get(object, 'a.b.c', 'default');
// => 'default'
```

#### 9.8 `set(object, path, value)`

设置 object 对象中对应 path 属性路径上的值，如果 path 不存在，则创建。 缺少的索引属性会创建为数组，而缺少的属性会创建为对象。(来源: docs__jsf__util.md:159-187)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `object` | 要修改的对象。 | `Object` | |
| `path` | 要设置的对象路径。 | `Array / string` | |
| `value` | 要设置的值。 | `any` | |

- **返回值**：返回 object。

```javascript
const object = { 'a': [{ 'b': { 'c': 3 } }] };

qiqi.util.set(object, 'a[0].b.c', 4);
console.log(object.a[0].b.c);
// => 4

qiqi.util.set(object, ['x', '0', 'y', 'z'], 5);
console.log(object.x[0].y.z);
// => 5
```

#### 9.9 `merge(object, ...sources)`

递归合并 sources 来源对象自身和继承的可枚举属性到 object 目标对象。如果目标值存在，被解析为 `undefined` 的 sources 来源对象属性将被跳过。数组和普通对象会递归合并，其他对象和值会被直接分配覆盖。源对象从左到右分配。后续的来源对象属性会覆盖之前分配的属性。(来源: docs__jsf__util.md:189-218)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `object` | 目标对象。 | `Object` | |
| `sources` | 来源对象。 | `...Object` | |

- **返回值**：返回 object。

```javascript
const object = {
	'a': [{ 'b': 2 }, { 'd': 4 }]
};

const other = {
	'a': [{ 'c': 3 }, { 'e': 5 }]
};

qiqi.util.merge(object, other);
// => { 'a': [{ 'b': 2, 'c': 3 }, { 'd': 4, 'e': 5 }] }
```

#### 9.10 `keys(object)`

创建一个 object 的自身可枚举属性名为数组。(来源: docs__jsf__util.md:220-250)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `object` | 要检索的对象。 | `Object` | |

- **返回值**：返回包含属性名的数组 `Array`。

```javascript
function Foo() {
	this.a = 1;
	this.b = 2;
}

Foo.prototype.c = 3;

qiqi.util.keys(new Foo);
// => ['a', 'b'] (iteration order is not guaranteed)

qiqi.util.keys('hi');
// => ['0', '1']
```

#### 9.11 `values(object)`

创建 object 自身可枚举属性的值为数组。(来源: docs__jsf__util.md:252-282)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `object` | 要检索的对象。 | `Object` | |

- **返回值**：返回对象属性的值的数组。

```javascript
function Foo() {
	this.a = 1;
	this.b = 2;
}

Foo.prototype.c = 3;

qiqi.util.values(new Foo);
// => [1, 2] (无法保证遍历的顺序)

qiqi.util.values('hi');
// => ['h', 'i']
```

#### 9.12 `ceil(number, [precision])`

根据 precision（精度）向上舍入 number。（precision 可以理解为保留几位小数。）(来源: docs__jsf__util.md:284-301)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `number` | 要向上舍入的值。 | `number` | |
| `precision` | 向上舍入的精度。 | `number` | `0` |

- **返回值**：返回向上舍入后的数值。

```javascript
qiqi.util.ceil(4.006, 2);
// => 4.01
```

#### 9.13 `floor(number, [precision])`

根据 precision（精度）向下舍入 number。(来源: docs__jsf__util.md:303-320)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `number` | 要向下舍入的值。 | `number` | |
| `precision` | 向下舍入的精度。 | `number` | `0` |

- **返回值**：返回向下舍入后的数值。

```javascript
qiqi.util.floor(4.006, 2);
// => 4
```

> ⚠️ 文档给出的示例结果 `4` 与其「向下舍入、precision=2」描述不符（按描述应为 `4.00`/`4`）。**原文如此**，照录。如对精度敏感，建议以 `qiqi.math` 的 `toDP` 为准。

#### 9.14 `round(number, [precision])`

根据 precision（精度）四舍五入 number。(来源: docs__jsf__util.md:322-347)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `number` | 要四舍五入的数字。 | `number` | |
| `precision` | 四舍五入的精度。 | `number` | `0` |

- **返回值**：返回四舍五入后的数值。

```javascript
qiqi.util.round(4.006);
// => 4

qiqi.util.round(4.006, 2);
// => 4.01

qiqi.util.round(4060, -2);
// => 4100
```

> `precision` 可为负数（示例 `-2`）。

#### 9.15 `sum(array)`

计算 array 中值的总和。(来源: docs__jsf__util.md:349-365)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `array` | 要迭代的数组。 | `Number` | |

> 「类型」列在原文中写作 `Number`，但参数名为 `array` 且语义为「要迭代的数组」。**疑为原文笔误**（应为 `Array`）。照录并标注。

- **返回值**：返回总和。

```javascript
qiqi.util.sum([4, 2, 8, 6]);
// => 20
```

#### 9.16 `isDate(value)`

检查 value 是否是 `Date` 对象。(来源: docs__jsf__util.md:367-383)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `value` | 要检查的值。 | `any` | |

- **返回值**：如果 value 是一个日期对象，那么返回 `true`，否则返回 `false`。

```javascript
qiqi.util.isDate(new Date);
// => true
```

#### 9.17 `isArray(value)`

检查 value 是否是数组。(来源: docs__jsf__util.md:385-405)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `value` | 要检查的值。 | `any` | |

- **返回值**：如果 value 是一个数组对象，那么返回 `true`，否则返回 `false`。

```javascript
qiqi.util.isArray([1, 2, 3]);
// => true

qiqi.util.isArray('abc');
// => false
```

#### 9.18 `castArray(value)`

如果 value 不是数组, 那么强制转为数组。(来源: docs__jsf__util.md:407-431)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `value` | 要处理的值。 | `any` | |

- **返回值**：返回转换后的数组。

```javascript
qiqi.util.castArray(1);
// => [1]

qiqi.util.castArray({ 'a': 1 });
// => [{ 'a': 1 }]

qiqi.util.castArray();
// => []
```

#### 9.19 `every(collection, predicate)`

通过 predicate（断言函数）检查 collection（集合）中的**所有**元素是否都返回真值。一旦 predicate 返回假值，迭代就马上停止。predicate 调用三个参数： `(value, index|key, collection)`。(来源: docs__jsf__util.md:433-470)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 一个用来迭代的集合。 | `Array / Object` | |
| `predicate` | 每次迭代调用的函数或匹配条件。 | `Array / Function / Object / string` | |

- **返回值**：如果所有元素经 predicate 检查后都返回真值，那么就返回 `true`，否则返回 `false` 。

```javascript
qiqi.util.every([true, 1, null, 'yes'], Boolean);
// => false

const users = [
	{ 'user': 'barney', 'age': 36, 'active': false },
	{ 'user': 'fred', 'age': 40, 'active': false }
];

qiqi.util.every(users, { 'user': 'barney', 'active': false });
// => false

qiqi.util.every(users, ['active', false]);
// => true

qiqi.util.every(users, 'active');
// => false
```

#### 9.20 `some(collection, predicate)`

通过 predicate 检查 collection 中的元素是否存在**任意** truthy（真值）的元素。一旦 predicate 返回 truthy，迭代就马上停止。predicate 调用三个参数： `(value, index|key, collection)`。(来源: docs__jsf__util.md:472-509)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 一个用来迭代的集合。 | `Array / Object` | |
| `predicate` | 每次迭代调用的函数或匹配条件。 | `Array / Function / Object / string` | |

- **返回值**：如果任意元素经 predicate 检查都为 truthy，那么就返回 `true`，否则返回 `false` 。

```javascript
qiqi.util.some([null, 0, 'yes', false], Boolean);
// => true

const users = [
	{ 'user': 'barney', 'active': true },
	{ 'user': 'fred', 'active': false }
];

qiqi.util.some(users, { 'user': 'barney', 'active': false });
// => false

qiqi.util.some(users, ['active', false]);
// => true

qiqi.util.some(users, 'active');
// => true
```

#### 9.21 `filter(collection, predicate)`

遍历 collection（集合）元素，返回 predicate 返回真值的所有元素的数组。predicate 调用三个参数：`(value, index|key, collection)`。(来源: docs__jsf__util.md:511-548)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 一个用来迭代的集合。 | `Array / Object` | |
| `predicate` | 每次迭代调用的函数或匹配条件。 | `Array / Function / Object / string` | |

- **返回值**：返回一个新的过滤后的数组。

```javascript
const users = [
	{ 'user': 'barney', 'age': 36, 'active': true },
	{ 'user': 'fred', 'age': 40, 'active': false }
];

qiqi.util.filter(users, function(o) { return !o.active; });
// => objects for ['fred']

qiqi.util.filter(users, { 'age': 36, 'active': true });
// => objects for ['barney']

qiqi.util.filter(users, ['active', false]);
// => objects for ['fred']

qiqi.util.filter(users, 'active');
// => objects for ['barney']
```

#### 9.22 `find(collection, predicate, [fromIndex])`

遍历 collection 元素，返回 predicate 返回真值的**第一个**元素。predicate 调用三个参数：`(value, index|key, collection)`。(来源: docs__jsf__util.md:550-590)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 一个用来迭代的集合。 | `Array / Object` | |
| `predicate` | 每次迭代调用的函数或匹配条件。 | `Array / Function / Object / string` | |
| `fromIndex` | 开始搜索的索引位置。 | `number` | `0` |

- **返回值**：返回匹配元素，否则返回 `undefined`。

```javascript
const users = [
	{ 'user': 'barney', 'age': 36, 'active': true },
	{ 'user': 'fred', 'age': 40, 'active': false },
	{ 'user': 'pebbles', 'age': 1, 'active': true }
];

qiqi.util.find(users, function(o) { return o.age < 40; });
// => object for 'barney'

qiqi.util.find(users, { 'age': 1, 'active': true });
// => object for 'pebbles'

qiqi.util.find(users, ['active', false]);
// => object for 'fred'

qiqi.util.find(users, 'active');
// => object for 'barney'
```

#### 9.23 `findLast(collection, predicate, [fromIndex])`

这个方法类似 `find`，不同之处在于，`findLast` 是从右至左遍历 collection 元素的。(来源: docs__jsf__util.md:592-614)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 一个用来迭代的集合。 | `Array / Object` | |
| `predicate` | 每次迭代调用的函数或匹配条件。 | `Array / Function / Object / string` | |
| `fromIndex` | 开始搜索的索引位置。 | `number` | `0` |

- **返回值**：返回匹配元素，否则返回 `undefined`。

```javascript
qiqi.util.findLast([1, 2, 3, 4], function(n) {
	return n % 2 == 1;
});
// => 3
```

#### 9.24 `groupBy(collection, iteratee)`

创建一个对象，key 是 iteratee 遍历 collection 中的每个元素返回的结果。分组值的顺序是由他们出现在 collection 中的顺序确定的。每个键对应的值负责生成 key 的元素组成的数组。iteratee 调用 1 个参数： `(value)`。(来源: docs__jsf__util.md:616-637)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `collection` | 一个用来迭代的集合。 | `Array / Object` | |
| `iteratee` | 这个迭代函数用来转换 key。 | `Array / Function / Object / string` | |

- **返回值**：返回一个组成聚合的对象。

```javascript
qiqi.util.groupBy([6.1, 4.2, 6.3], Math.floor);
// => { '4': [4.2], '6': [6.1, 6.3] }

qiqi.util.groupBy(['one', 'two', 'three'], 'length');
// => { '3': ['one', 'two'], '5': ['three'] }
```

> ⚠️ **内存分组，不是数据库分组**：前提是集合**已在内存里**。要在数据库层 `group by` + `having`（分组统计、找重复业务键），用 `graphql()` 的 `AggregateQueryList`，见 §8.6.1。

#### 9.25 `defaultTo(value, defaultValue)`

检查 value，以确定一个默认值是否应被返回。如果 value 为 `NaN`, `null`, 或者 `undefined`，那么返回 defaultValue 默认值。(来源: docs__jsf__util.md:639-660)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `value` | 要检查的值。 | `any` | |
| `defaultValue` | 默认值。 | `any` | |

- **返回值**：返回 resolved 值。

```javascript
qiqi.util.defaultTo(1, 10);
// => 1

qiqi.util.defaultTo(undefined, 10);
// => 10
```

---


### 10. qiqi.dayjs 与 qiqi.math

> 日期函数可通过 `qiqi.dayjs` 或 `@qiqi/dayjs` 使用；精确计算通过 `qiqi.math` 或 `@qiqi/math` 的**默认导入**使用。

(来源: docs__jsf__date-math.md:3)

#### 10.1 qiqi.dayjs

dayjs 模块提供了和日期时间相关的一些方法。(来源: docs__jsf__date-math.md:5-21)

| 方法 | 描述 |
| --- | --- |
| `add(date: Date, amount, unit?): Date` | 返回增加一定时间的新的 Date 对象。`add(new Date(), 1, 'year')` |
| `subtract(date: Date, amount, unit?): Date` | 返回减去一定时间的新的 Date 对象。`subtract(new Date(),1, 'year')` |
| `startOf(date: Date, unit): Date` | 返回一个新的 Date 对象，并设置到一个时间的开始。`startOf(new Date(), 'year')` |
| `endOf(date: Date, unit): Date` | 返回一个新的 Date 对象，并设置到一个时间的末尾。`endOf(new Date(), 'year')` |
| `diff(d1: Date, d2: Date, unit?): number` | 返回指定单位下两个日期时间之间的差异。`diff(d1,d2, 'month')` |
| `daysInMonth(date: Date): number` | 获取当前月份包含的天数。 |
| `isBefore(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean` | （文档未给出中文描述） |
| `isAfter(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean` | （文档未给出中文描述） |
| `isSame(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean` | （文档未给出中文描述） |
| `isBetween(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean` | （文档未给出中文描述） |
| `isToday(date: Date): boolean` | （文档未给出中文描述） |

> **关于 `isBetween`**：文档给出的签名是 `isBetween(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean`，**只有两个日期参数**。注意标准 dayjs 的 `isBetween(a, b, unit)` 需要三个日期参数，此处**疑似文档笔误**，但文档未说明，照录不臆改。
>
> `QUnitType` 是文档中出现的类型名，**文档未定义其取值范围**（未说明它是否等同于下方「支持的 unit 列表」）。

**支持的 unit 列表**（原文标题为「支持的 unit 列表」）(来源: docs__jsf__date-math.md:23-35)

| 单位 | 缩写 | 详情 |
| --- | --- | --- |
| `day` | `d` | 星期几 (星期天0，星期六6) |
| `week` | `w` | Week of Year |
| `month` | `M` | 月份 (一月 0， 十二月 11) |
| `quarter` | `Q` | 季度 |
| `year` | `y` | Year |
| `hour` | `h` | Hour |
| `minute` | `m` | Minute |
| `second` | `s` | Second |
| `millisecond` | `ms` | Millisecond |

> 注意：`day` 的「详情」说明的是「星期几」的**取值约定**（星期天 0，星期六 6），而 `week` 才是 Week of Year。这是一处容易误读的地方，原文如此。
>
> 文档**未提供 `qiqi.dayjs` 的代码示例**（仅在上表的「描述」列给出调用片段）。`docs__case_doc__data_supplement.md:69` 中有前端脚本用法 `qiqi.dayjs.diff(endDate,begindate, 'day')`，可作为参数顺序的旁证。

#### 10.2 qiqi.math

math 模块提供加、减、乘、除等运算方法。(来源: docs__jsf__date-math.md:37-39)

**为什么要提供额外的计算方法？** js 中提供的运算操作符在处理浮点数时会导致精度问题，比如：(来源: docs__jsf__date-math.md:41-48)

```javascript
0.55 * 100 // 55.00000000000001
0.3 - 0.1 // 0.19999999999999998
0.1 + 0.2 // 0.30000000000000004
```

**方法清单**（来源: docs__jsf__date-math.md:50-271）

| # | 方法 | 说明 | 返回值 |
| --- | --- | --- | --- |
| 1 | `decimal(x)` | 将基本数值包装成 Decimal 包装类型，以便使用 Decimal 对象下的操作方法 | `Decimal` |
| 2 | `.value` | **不是 math 的属性**，是 Decimal 对象的属性，用来获取值类型 | `number` |
| 3 | `add(x, y)` | 加法 | `Decimal` |
| 4 | `sub(x, y)` | 减法 | `Decimal` |
| 5 | `mul(x, y)` | 乘法 | `Decimal` |
| 6 | `div(x, y)` | 除法 | `Decimal` |
| 7 | `abs(x)` | 绝对值 | `Decimal` |
| 8 | `random(dp)` | 生成随机数 | `Decimal` |
| 9 | `round(x)` | 返回与给出的数值表达式最接近的整数 (四舍五入) | `Decimal` |
| 10 | `floor(x)` | 返回小于等于其数值参数的最大整数 | `Decimal` |
| 11 | `ceil(x)` | 返回大于等于其数字参数的最小整数 | `Decimal` |
| 12 | `toDP(dp, rounding?)` | 设置 Decimal 对象保留的小数位数 | `Decimal` |

##### 10.2.1 `decimal(x)`

- 参数：`x`｜数值｜`number`｜必须：是
- 返回值：`Decimal`

```javascript
qiqi.math.div(10, 2).value //5

// 等同于：
qiqi.math.decimal(10).div(2).value //5
```

##### 10.2.2 `value`

> `value` 不是 math 的属性，是 Decimal 对象的属性，用来获取值类型
>
> - 返回值：`number`

```javascript
qiqi.math.decimal(10).value // 10
```

##### 10.2.3 `add(x, y)`

**加法**

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 加数 | `number` | |
| `y` | 加数 | `number` | 可选 |

- 返回值：`Decimal`

```javascript
qiqi.math.add(0.1, 0.2).value //0.3

// 等同于：
qiqi.math.decimal(0.1).add(0.2).value
```

##### 10.2.4 `sub(x, y)`

**减法**

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 被减数 | `number` | |
| `y` | 加数 | `number` | 可选 |

> 只传一个参数时，`x` 是减数；传两个参数时，`x` 是被减数

- 返回值：`Decimal`

```javascript
qiqi.math.sub(0.3, 0.2).value //0.1

// 等同于：
qiqi.math.decimal(0.3).sub(0.2).value //0.1
```

##### 10.2.5 `mul(x, y)`

**乘法**

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 乘数 | `number` | |
| `y` | 乘数 | `number` | 可选 |

- 返回值：`Decimal`

```javascript
qiqi.math.mul(3, 2).value //6

// 等同于：
qiqi.math.decimal(3).mul(2).value //6
```

##### 10.2.6 `div(x, y)`

**除法**

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 被除数 | `number` | |
| `y` | 除数 | `number` | 可选 |

> 只传一个参数时，`x` 是除数；传两个参数时，`x` 是被除数

- 返回值：`Decimal`

```javascript
qiqi.math.div(10, 2).value //5

// 等同于：
qiqi.math.decimal(10).div(2).value //5
```

##### 10.2.7 `abs(x)`

**绝对值**

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 取绝对值 | `number` | 可选 |

- 返回值：`Decimal`

```javascript
qiqi.math.abs(-1).value //1

// 等同于：
qiqi.math.decimal(-1).abs().value //1
```

##### 10.2.8 `random(dp)`

**生成随机数**

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `dp` | 小数位数 | `number` | 可选 |

- 返回值：`Decimal`

```javascript
qiqi.math.random(10).value // '0.4117936847'
```

> 示例注释中结果带引号（`'0.4117936847'`），但返回值声明为 `Decimal`。**文档未解释该差异**，照录。

##### 10.2.9 `round(x)`

返回与给出的数值表达式最接近的整数 (四舍五入)

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 取整的数 | `number` | 可选 |

- 返回值：`Decimal`

```javascript
qiqi.math.round(4.4).value // 4
qiqi.math.round(4.7).value // 5

// 等同于
qiqi.math.decimal(4.7).round().value
```

##### 10.2.10 `floor(x)`

返回小于等于其数值参数的最大整数。

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 取整的数 | `number` | 可选 |

- 返回值：`Decimal`

```javascript
qiqi.math.floor(4.7).value // 4

// 等同于
qiqi.math.decimal(4.7).floor().value
```

##### 10.2.11 `ceil(x)`

返回大于等于其数字参数的最小整数。

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 取整的数 | `number` | 可选 |

- 返回值：`Decimal`

```javascript
qiqi.math.ceil(4.1).value // 5
qiqi.math.ceil(4.7).value // 5

// 等同于
qiqi.math.decimal(4.7).ceil().value
```

##### 10.2.12 `toDP(dp, rounding?)`

设置 Decimal 对象保留的小数位数。

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `dp` | 保留的小数位数 | `number` | 必填 |
| `rounding` | 舍入模式 | `number` | 可选；`0` 向上、`1` 向下、`4` 四舍五入（默认） |

- 返回值：`Decimal`

```javascript
qiqi.math.decimal(12.34567).toDP(2).value // 12.35

const y = qiqi.math.decimal(9876.56371);
y.toDP(3).value // 9876.564
y.toDP(1, 0).value // 9876.6
y.toDP(1, 1).value // 9876.5
y.toDP(1, 4).value // 9876.6
```

> `rounding` 的取值 `0` 向上、`1` 向下、`4` 四舍五入（默认），**与 decimal.js 的 `ROUND_UP=0` / `ROUND_DOWN=1` / `ROUND_HALF_UP=4` 一致**。文档未列出其他舍入模式（如 `2`/`3`/`5`/`6`/`7`/`8`）。

##### 10.2.13 ⚠️ 警告（必读，原文照录）

(来源: docs__jsf__date-math.md:273-299)

> **警告**
>
> - 所有的运算函数，返回的是一个 `Decimal` 的包装对象， 这样可以做到链式调用，比如：
>
> ```javascript
> qiqi.math.add(5, 3).sub(2).mul(2)
> ```
>
> 计算结果返回的是一个对象，给 form 表单的表单项赋值的时候需要调用 `value` 属性转化成数值
>
> ```javascript
> qiqi.math.add(1,2).value
> ```
>
> 运算函数的入参是数值， **传入 Decimal 对象是错误的：**
>
> ```javascript
> const math = qiqi.math;
> math.add(1, 2).div(math.sub(2,1)) // ☠️ 错误写法， div方法入参必须是数值
> math.add(1, 2).div(math.sub(2,1).value) // 👍 正确写法
> ```
>
> - **解构时只能解构到 math，不能再往下解构：**
>
> ```javascript
> const math = qiqi.math;
> math.add(1, 2); // 👍 正确写法
> const add = math.add; // ☠️ 使用错误
> add(1, 2) // ❌ 会包this指针错误
> ```

**要点归纳（三条硬约束）：**

1. 运算函数返回 `Decimal` **包装对象**（可链式调用），**赋值时必须 `.value`**。
2. 运算函数的**入参必须是数值**，不能传 `Decimal` 对象。
3. **只能解构到 `math` 这一层**（`const math = qiqi.math;`），不能再往下解构方法（`const add = math.add` 会报 this 指针错误）。

> 这与第 7 节「`math` 使用默认导入」是一致的：`import math from '@qiqi/math'` 得到的正是一个可注入 `this` 的对象。

---

### 11. qiqi.http

> `qiqi.http` 用于访问外部 HTTP/HTTPS 服务；**访问 77hub 内部服务时，优先使用 Backend SDK。**

(来源: docs__jsf__http.md:3)

#### 11.1 部署限制（明确且唯一）

> **部署限制**
> `qiqi.http` **目前仅本地化部署环境支持，其他部署形态暂不可用。**
>
> 注意：`qiqi.http` **只支持 `http` 和 `https` URL。**

(来源: docs__jsf__http.md:5-8；同样见 docs__jsf-dev.md:24)

#### 11.2 `request(options)`

通用请求方法，适合需要自定义 method、query、headers、body 或返回解析方式的场景。(来源: docs__jsf__http.md:10-56)

```javascript
const resp = await qiqi.http.request({
	method: 'POST',
	url: 'https://api.example.com/notify',
	query: { objectId },
	headers: {
		Authorization: `Bearer ${token}`,
	},
	body: {
		objectType,
		objectId,
	},
	timeoutMs: 5000,
	responseType: 'auto',
});

if (!resp.ok) {
	return {
		status: 'error',
		message: `外部接口调用失败: ${resp.statusCode || resp.error?.code}`,
		args: resp,
	};
}

return { status: 'success', data: resp.data };
```

**参数说明**(来源: docs__jsf__http.md:58-68)

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `method` | HTTP 方法，支持 `GET`、`POST`、`PUT`、`PATCH`、`DELETE` | `string` | `GET` |
| `url` | 外部接口地址，只支持 `http` 和 `https` | `string` | 必填 |
| `query` | URL query 参数 | `object` | - |
| `headers` | 请求 header，可用于传递第三方接口需要的鉴权或业务 header | `object` | - |
| `body` | 请求体；传入普通对象时会按 JSON 发送 | `any` | - |
| `timeoutMs` | 请求超时时间，单位毫秒 | `number` | 默认超时 |
| `responseType` | 返回解析方式：`auto`、`json`、`text` | `string` | `auto` |

**返回值结构**(来源: docs__jsf__http.md:70-88)

```javascript
{
	ok: true,
	statusCode: 200,
	statusText: 'OK',
	headers: {},
	data: {},
	url: 'https://api.example.com/notify',
	durationMs: 123
}
```

> 请求失败、超时或 HTTP 状态码不是 2xx 时，`ok` 为 `false`。其中**普通 HTTP 非 2xx 响应会保留接口返回的 `statusCode`、`statusText`、`headers` 和 `data`。**(来源: docs__jsf__http.md:90)

**错误示例**(来源: docs__jsf__http.md:92-112)

```javascript
{
	ok: false,
	headers: {},
	url: 'https://api.example.com/notify',
	durationMs: 123,
	error: {
		code: 'ERR_EXTERNAL_HTTP_TIMEOUT',
		message: 'External HTTP request timeout'
	}
}
```

#### 11.3 快捷方法

(来源: docs__jsf__http.md:114-136)

```javascript
await qiqi.http.get(url, options);

await qiqi.http.post(url, body, options);

await qiqi.http.put(url, body, options);

await qiqi.http.patch(url, body, options);

await qiqi.http.delete(url, options);
```

> 快捷方法等价于调用 `request`：
> - `get(url, options)`
> - `post(url, body, options)`
> - `put(url, body, options)`
> - `patch(url, body, options)`
> - `delete(url, options)`

> 注意 `post` / `put` / `patch` 的签名是 `(url, body, options)`——body 在第二位；`get` / `delete` 是 `(url, options)`。

#### 11.4 import 模式

脚本使用 `import` 写法时，也可以通过 `@qiqi/http` 使用同一套能力：(来源: docs__jsf__http.md:138-148)

```javascript
import http from '@qiqi/http';
import { get } from '@qiqi/http';

const resp1 = await http.get('https://api.example.com/ping');
const resp2 = await get('https://api.example.com/ping');
```

> 该示例同时印证了第 7 节的说法：`http` **支持默认导入和具名导入**。

#### 11.5 常见错误码

(来源: docs__jsf__http.md:150-166)

| 错误码 | 说明 |
| --- | --- |
| `ERR_EXTERNAL_HTTP_DISABLED` | 当前不是受支持的本地化部署环境，或未启用外部 HTTP 能力 |
| `ERR_EXTERNAL_HTTP_INVALID_URL` | URL 格式错误 |
| `ERR_EXTERNAL_HTTP_PROTOCOL_NOT_ALLOWED` | 协议不是 `http` 或 `https` |
| `ERR_EXTERNAL_HTTP_INVALID_HEADER` | 请求 header 不合法 |
| `ERR_EXTERNAL_HTTP_INVALID_BODY` | 请求体无法序列化 |
| `ERR_EXTERNAL_HTTP_TIMEOUT` | 请求超时 |
| `ERR_EXTERNAL_HTTP_REQUEST_TOO_LARGE` | 请求体内容过大 |
| `ERR_EXTERNAL_HTTP_RESPONSE_TOO_LARGE` | 响应内容过大 |
| `ERR_EXTERNAL_HTTP_TOO_MANY_REQUESTS` | 当前脚本的外部 HTTP 并发过高 |
| `ERR_EXTERNAL_HTTP_NETWORK` | 网络连接失败 |
| `ERR_EXTERNAL_HTTP_INVALID_JSON` | 指定 JSON 解析但响应不是合法 JSON |
| `ERR_EXTERNAL_HTTP_REDIRECT` | 重定向失败或重定向目标不允许访问 |
| `ERR_EXTERNAL_HTTP_UNSUPPORTED_METHOD` | 请求方法不支持 |

> `ERR_EXTERNAL_HTTP_DISABLED` 就是「非本地化部署」时的错误码，与 11.1 的部署限制对应。

---

### 12. 主页面全部示例

以下四个示例均出自 `docs__jsf-dev.md:96-186`，为流程场景函数的官方示例。
注意：官方文档在编写这些示例时**省略了最外层的 `function ${funcName}(...)` 外壳**——正文明确说「实际在编写 JSF 函数时，只需要提供函数体即可」，因此下面给出的都是**函数体**。

#### 示例 a) 收款单额外逻辑检查

> a) 收款单增加额外的逻辑检查，如果收款部门为 'AA' 并且收款金额 > 100 时，检查不通过，打回单据，并显示错误信息为"XX部门收款不能超过100"。

(来源: docs__jsf-dev.md:98)

```javascript
if (objectType != 'Receipt') {
	return;
}

var result = await query(objectType, ['id'], `id = '${objectId}' and ownerDept.name = 'AA' and amount > 100`);

if (result.status != 'success') {
	return result;
}

if (result.data.length == 1) {
	return {
		status: 'error',
		message: 'AA部门收款不能超过100'
	};
}

return true;
```

> 说明： `objectType`, `objectId` 为参数， `query` 为 Backend SDK 函数

**逐段解释：**

| 片段 | 作用 |
| --- | --- |
| `if (objectType != 'Receipt') { return; }` | 类型守卫：该函数可能挂载在多个对象上，仅当单据类型为 `Receipt`（收款单）时执行；否则 `return;`（无返回 → 按简写规则视为成功放行） |
| `` `id = '${objectId}' and ownerDept.name = 'AA' and amount > 100` `` | `criteriaStr` 使用**对象属性名**，`ownerDept.name` 为**级联（a.b.c）**写法，`id`/`amount` 为当前单据字段；占位值用模板字符串内联 |
| `if (result.status != 'success') { return result; }` | 查询失败时**透传 `RestResponse`**（因其字段与函数返回值同构） |
| `if (result.data.length == 1) { return {status:'error', message:'AA部门收款不能超过100'}; }` | 命中条件 → 返回 `error`，**阻断流程并显示错误信息** |
| `return true;` | 未命中 → 成功放行（简写规则） |

> ⚠️ 文档正文的说明文字写「收款部门为 'AA'」，而示例标题写「'AA'」，但错误信息与判据中把 `ownerDept.name = 'AA'` 描述为部门。三处措辞一致指向部门名称字段。原文标题中文引号使用不等宽引号（`’AA'`），已规范为 `'AA'`。

#### 示例 b) 插入 Comment

> b) 执行一个插入 Comment 的操作及删除自动插入的评论操作

(来源: docs__jsf-dev.md:130-140)

```javascript
return create('Comment', {
	objectType: objectType,
	objectId: objectId,
	content: '这是一个自动增加的评论'
});
```

**解释：**

- 使用 Backend SDK 的 `create`，`objectType` 固定为 `'Comment'`。
- `data` 中把函数入参 `objectType` / `objectId` 原样写入评论对象，实现**评论挂载到当前单据**。
- **省略了 `asAdmin` 参数**（签名允许因为它是可选参数），且**没有 `await`**——直接 `return` 该 `Promise`。文档对返回值 `Promise` 的处理方式未额外说明，但从示例 a、d 的 `await` 用法看，平台会 await 该 Promise。

#### 示例 c) 删除自动添加的评论

> c) 执行一个删除自动添加的评论的操作

(来源: docs__jsf-dev.md:142-156)

```javascript
var result = await query('Comment', ['id'], `objectType = '${objectType}' and objectId = '${objectId}' and content='这是一个自动增加的评论'`);

if (result.status != 'success') {
	return result;
}

if(result.data.length != 0){
	return remove('Comment', result.data[0].id);
}
```

**解释：**

- 先按「当前单据 + 固定评论内容」定位自动评论：`objectType = '...' and objectId = '...' and content='这是一个自动增加的评论'`。
- `fields` 只需 `['id']`（满足「至少指定一个字段」）。
- 命中则 `remove('Comment', result.data[0].id)` —— 取**第一条**的 `id` 删除；同样**省略 `asAdmin`** 且未 `await`。
- 未命中（`result.data.length == 0`）时**无 `return`**，函数自然结束 → 按简写规则视为成功。

> 与示例 b 配合构成一对「生效时加评论 / 弃审时删评论」的典型用法。

#### 示例 d) 发票弃审检查

> d) 发票增加额外弃审检查，发票金额 > 1000，不允许弃审，并提供弃审错误信息"发票金额大于1000，不允许弃审"。

(来源: docs__jsf-dev.md:158)

```javascript
if (objectType != 'Invoice') {
	return;
}

var result = await query(objectType, ['id'], `id = '${objectId}' and amount > 1000`);

if (result.status != 'success') {
	return result;
}

if (result.data.length == 1) {
	return {
		status: 'error',
		message: '发票金额大于1000，不允许弃审'
	};
}

return true;
```

**解释：**

- 结构与示例 a 完全同构，区别在于：对象类型为 `Invoice`、判据只有 `amount > 1000`、错误信息不同。
- 这里 `query` 的 `objectType` 直接传函数入参 `objectType`（此时已确认为 `'Invoice'`），而示例 a 传的也是 `objectType`——两处写法一致。
- 「弃审」场景说明该函数被挂在**弃审流程节点**上，`error` 返回即**阻止弃审**并弹出提示。

> 该示例也印证了 `objectId` 指向「当前流程的单据对象ID」，因此 `id = '${objectId}'` 实际是在查**当前单据自身**是否满足金额条件。

---

### 13. 前端调用后端（qiqi.jsf.call）

虽然属于**智元平台前端 API**，但它是 JSF 后端函数最主要的调用方之一，对本参考有直接关联，故单列一节。

> `qiqi.jsf` 模块提供了**前端调用后端脚本**的能力：

(来源: summary__Global API__qiqi.jsf.md:1-2)

| 方法 | 描述 |
| --- | --- |
| `call(funcName: string, args:[any],): Promise<{status: string, data: any, message: string>` | 调用指定名称的 jsf 后端函数。`call('test',[1,2])` |

(来源: summary__Global API__qiqi.jsf.md:5)

> ⚠️ 原文签名中 `Promise<{status: string, data: any, message: string>` **缺少右花括号**，且 `args:[any],` 后有多余逗号。**照录原文，未擅自修补。**

#### 13.1 官方 Demo

**后端脚本定义**（脚本名为 `testjsf`）(来源: summary__Global API__qiqi.jsf.md:14-20)：

```javascript
return async function (id) {
	var result = await query('ArContract',['id', 'name'],"id='"+id+"'")
	return JSON.stringify(result);
}
```

> **重要**：此处后端脚本形态与第 4 节的流程场景模板**不同**——它是一个 `return async function (id) {...}`，即**返回一个函数**，而不是 `function ${funcName}(userContext, objectType, objectId, variables)`。这与「前端触发」这一运行时机相对应（见 docs__case_doc__front_call_back.md:17）。**文档未说明这两种函数形态之间的关系。**

**前端脚本**(来源: summary__Global API__qiqi.jsf.md:26-36)：

```javascript
thisApp.formOnLoad = async (ctx) => {
	const form = ctx.getFormContext().form;
	console.log('form onload');
	const result = await qiqi.jsf.call('testjsf',[1]);
	console.log(result);
};
```

**注意：不可直接调用后端 sdk 方法，如 `"query"`**（前端侧不能直接用 `query`）(来源: summary__Global API__qiqi.jsf.md:42)

#### 13.2 真实案例：前端调用后端查询现存量

(来源: docs__case_doc__front_call_back.md)

**后端脚本 `houduanapi`**（运行时机为「前端出触发」）(来源: docs__case_doc__front_call_back.md:19-83)：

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

**前端脚本 `QueryInventory`**（运行时机：新增或编辑）(来源: docs__case_doc__front_call_back.md:87-217)：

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

**调用契约要点：**

| 项目 | 说明 | 来源 |
| --- | --- | --- |
| 调用形式 | `qiqi.jsf.call(funcName, args)`，`args` 是**数组**，按位置传给后端函数 | front_call_back.md:175 |
| 后端函数形态 | `return async function (fName, param) {...}` —— 第一个位置参数是「方法名」，第二个是参数对象 | front_call_back.md:23 |
| 返回读取 | `re.data` 是后端函数返回的内容；示例中后端 `return JSON.stringify(re)`，前端再做 `JSON.parse(re.data.data)` | front_call_back.md:177, 189 |
| 状态判断 | `if (!re || re.data.status != "success") { throw re.data.message; }` | front_call_back.md:179-183 |
| 后端可用 SDK | 示例中直接使用 `graphql(...)` | front_call_back.md:61 |
| 限制 | **前端脚本不可直接调用后端 SDK 方法（如 `query`）** | summary__Global API__qiqi.jsf.md:42 |

> **注意 `re.data.data` 的双层结构**：`re` 是 `qiqi.jsf.call` 的返回，`re.data` 是后端 JSF 函数的返回值（含 `status`），而后端函数返回的 `JSON.stringify(re)` 字符串又放在 `re.data.data` 中。这一嵌套是示例的实际行为，文档未额外解释。

---

### 14. 文档缺口与未说明项

本节汇总本文整理过程中发现的**文档未覆盖 / 含糊 / 疑似笔误**之处，供后续交付与核对时注意。**以下均为「文档未说明」，不应臆测。**

#### 14.1 明确不存在的内容

| 项目 | 检索结论 |
| --- | --- |
| `isCombinedMode` 属性 | **在 jsf 在线文档全集中不存在**（同时检索了 `combinedMode`、`合并模式`）。`emailTo` 的 `data` 只有 13 个已文档化字段。**文档未记载该属性。** |
| `qiqi.http` 之外的外部调用方式 | 文档只记载 `qiqi.http.request` 及其 5 个快捷方法 |
| `@backend/`（引用公共后端脚本） | **在 jsf 在线文档抽取件中不存在**（检索 `@backend`、`backend/` 均零命中）；官方在线文档只文档化 `@qiqi/*` 内置模块。**但能力确实存在** —— 见**客开内部飞书文档**《后端脚本import引用（11月班车上线）》（§8.5.1） |

#### 14.2 场景模型的不一致

| 事项 | 文档状态 |
| --- | --- |
| 「backend 仅支持流程调用」vs 案例中的「前端触发」「定时触发」 | 主页面明确写「仅支持流程调用」(docs__jsf-dev.md:5)；但案例文档出现了「运行时机为前端出触发」(front_call_back.md:17)、「运行时机定时触发」(scheduled_task.md:23)。**文档未给出统一解释。** |
| 函数形态 | 主页面模板为 `function ${funcName}(userContext, objectType, objectId, variables)`；前端调用示例为 `return async function (id) {...}` / `return async function (fName, param) {...}`。**两种形态并存，文档未说明适用边界。** |
| `qiqi` 在参数表中但不在签名中 | docs__jsf-dev.md:44 vs :58，**未说明** |

> 📌 **实测补充（部分解答）**：测试租户 `TestJsfD` 的**调试运行态编译产物**显示，平台实际用的是**第三种、也是真正落地的形态**：
> ```javascript
> return async function makeBackGeneratFun(params) {
>   const { userContext, objectType, objectId, query, create, update, remove,
>           unapprove, graphql, emailTo, change, batch, qiqi, restapi } = params;
>   // …（此处是被内联的 import 模块与脚本体）
> }
> ```
> - **上下文与 SDK 全部打包进单个 `params` 对象**，脚本内用**解构**取值 —— 这就解释了「`qiqi` 在参数表却不在签名里」：因为签名只有一个 `params`，`qiqi` 是解构出来的成员之一。
> - 开发者**仍然只写函数体**（官方口径不变），外壳由平台生成；`params` 形态是平台的**编译目标**，不是要求开发者手写的签名。
> - **`unapprove` 出现在解构列表中，而官方只文档化了 9 个函数** —— 见 §14.4 末条与 §10.2 B18。

#### 14.3 返回值契约的缺口

| 事项 | 文档状态 |
| --- | --- |
| `logs` 字段位置 | 只出现在属性表（docs__jsf-dev.md:90），不在返回结构代码块（:62-78）；但 SDK 的 `graphql`/`restapi` **返回示例**里有 `"logs": []`。**填充机制未说明。** |
| `warning` 状态的业务效果 | **未说明**（是否阻断流程、流程如何处理） |
| `return false` / `return null` 语义 | **未说明** |
| `args` 的键名约定 | **未说明**（`create` 示例中为 `{problems:{...}}`，`remove` 示例中为 `{objectType, objectId}`，不统一） |
| `variables` 中 `type` 的取值枚举 | **仅给出 `String` 示例**，其余未说明 |
| `data` 在 `update`/`remove` 成功时为空串 `""` | 与 `create` 返回 ID 不同，文档仅通过示例体现，**未在参数表中说明** |

> 📌 **实测补充（测试租户 `TestJsfD` 调试运行态）**：平台实际以**单个 `params` 对象**注入上下文，包装函数为 `makeBackGeneratFun(params)`，内部用解构取出 `{ userContext, objectType, objectId, query, create, update, remove, unapprove, graphql, emailTo, change, batch, qiqi, restapi }`。这与官方模板 `function ${funcName}(userContext, objectType, objectId, variables)` **形态不同**（见 §14.2），且解构列表里含**未声明的 `unapprove`**（见 §14.4 末条）。

#### 14.4 Backend SDK 的缺口

| 事项 | 文档状态 |
| --- | --- |
| **`unapprove`（未声明的第 10 个后端函数）** | **文档零记载**。官方 §8.6 明确列「支持以下函数」共 **9 个**（`query`/`create`/`update`/`remove`/`graphql`/`restapi`/`emailTo`/`change`/`batch`），但实测编译产物的解构列表中出现 **`unapprove`**。**签名、参数、语义、返回值、适用场景全部未知** —— 不要凭函数名臆测（`unapprove` 字面像「弃审」，但**未经证实**）。详见 §10.2 B18 |
| `sorts` 的属性名 | 原文写作 **`isDesending`**（疑为 `isDescending` 笔误），全篇一致，**未更正说明** |
| `query` 的 `limit` 上限 | 「受系统最大行 10000 限制」——**具体是 10000 行还是可配置，未说明** |
| `headers` 的可用键 | **只文档化 `Ignore-Warn=true`** |
| `update`/`remove` 的 `objectType` 说明 | 原文误写为「新增对象名」，**未更正** |
| `emailTo` 的返回示例 | **文档未提供** |
| `emailTo.data.messageTmplId` 的类型 | 原文写作 `boolean`，与「消息模板」语义不符，**疑为笔误，未给出正确类型** |
| `change` 缺少 `asAdmin` | 签名确实没有，**文档未解释为何与其他写操作不同** |
| `batch` 的 `execUserId` 获取方式 | 文档未说明如何取得用户 ID |
| `restapi` 可用的 `url` / `appName` 清单 | **未说明**（示例中出现 `baseapp`、`graphql`、`/Projection/transformWithParams`、`/CsYuSuanDangAn/batchUpdate`） |
| `RestResponse.args` 中 `<scope>`（如 `default`）的全部取值 | **未说明** |
| 批处理 `batch` 的并发/重试语义 | **未说明**（仅说明用于「防止 jsf 函数执行超时」） |

#### 14.5 qiqi.util / dayjs / math 的缺口

| 事项 | 文档状态 |
| --- | --- |
| `qiqi.util.floor(4.006, 2)` | 示例结果写作 `// => 4`，与「向下舍入、precision=2」描述不符，**原文如此** |
| `qiqi.util.sum(array)` 的类型列 | 原文写作 `Number`（应为 `Array`），**疑为笔误** |
| `qiqi.dayjs` 是否支持 `format` | **`format` 未列在方法表中**（`qiqi.format` 是另一独立模块，见 `summary__Global API__qiqi.format.md`） |
| `qiqi.dayjs.isBetween` 参数 | 签名写作 `(d1, d2, unit)`，与 dayjs 标准 `(a, b, unit)` 三日期参数不同，**疑为笔误，未说明** |
| `QUnitType` 的取值范围 | **未定义** |
| `qiqi.dayjs` 示例代码 | **文档未提供**（仅表格内片段） |
| `qiqi.math.round/floor/ceil/abs` 的「必须」列 | 原文标注「可选」，但语义上必填，**照录** |
| `qiqi.math.random(10).value` | 注释写作字符串 `'0.4117936847'`，返回值声明为 `Decimal`，**未解释** |
| `qiqi.math.toDP` 的其他 rounding 值 | 只列出 `0`/`1`/`4`，**其余未说明** |
| `qiqi.util` 是否还有未列出的函数 | 文档称「提供了一些基础的有用的方法」，**未声明完整性** |

#### 14.6 其他

| 事项 | 文档状态 |
| --- | --- |
| 单次执行超时时间的具体数值 | **未说明**（仅 `batch` 提到存在超时） |
| 运行时的内存/并发限额 | **未说明**（`docs__case_doc__current_limiting.md`、`docs__case_doc__time_out.md` 存在，但本文未展开） |
| `console.log` 的输出去处 | 示例中大量使用 `console.log`，**文档未说明其输出与返回值 `logs` 字段的关系** |
| `import` 模式下的模块解析规则 | **部分解答**：实测（测试租户 `TestJsfD`）证明**支持连续多行 `import`**，且 `@backend/X` 是**编译期按名内联**（把被引用脚本函数体搬进引用方），不是运行时模块加载。**仍未说明**：`import` 是否必须位于文件开头、是否支持混排语句 |
| `@backend/` 的模块解析规则 | **部分解答**：编译期按名内联；**别名可自取**（与脚本名不必一致）；**可一次 import 多个**。**仍未证实**：具名导入（`import { fn } from '@backend/X'`）、相对/绝对路径、大小写敏感性、多级引用（A→B→C）、改名后的报错形态 |

> 📌 **`import` 的实测补充**：关于「是否支持多行 import / 是否必须位于文件开头」，租户 A 的脚本给出了**一条实例证据**——引用方脚本的**第一行**就是 `import`，且 `import` 之后紧跟 `await` 顶层语句（§8.5.1）。**但这是单点样例，不足以判定「必须位于第一行」是硬约束**；写脚本时仍按「`import` 全部集中在脚本最前面」执行最稳妥。

---

### 附录：原始文档语言标记说明

官方站点上，`docs__jsf-dev.md` 等页面的代码块使用 `language-text`（纯文本）渲染，而非 `language-javascript`。本文为提升可读性，依据代码内容重新使用了 ` ```javascript ` / ` ```json ` / ` ```graphql ` / ` ```typescript ` / ` ```text ` 语言标记。**代码内容本身未做改动**（仅规范化了缩进与空行）。

同时，用于整理的 markdown 抽取文件存在以下已知抽取瑕疵，本文已处理并在必要时标注：

1. **代码块围栏与缩进丢失**——抽取结果中代码行之间被插入空行，缩进被压平。
2. **NUL 字节**——`docs__jsf-dev.md`（1 处）、`docs__jsf__backend-sdk.md`（6 处）、`docs__jsf__util.md`（6 处）、`docs__jsf__date-math.md`（2 处）、`docs__jsf__http.md`（2 处）、`docs__case_doc__write_back.md`（2 处）、`docs__case_doc__data_supplement.md`（2 处）、`docs__case_doc__asyncBatchDo.md`（1 处）含内嵌 `\0` 字符（例如 `docs__jsf-dev.md` 的 `description | 错\0误描述`）。本文在整理时剔除，**未改变其余字符**。
3. **HTML 残留**——各文件末尾残留 `<nav` 片段，本文未纳入。
4. **原文笔误**——如 `docs__jsf__backend-sdk.md:330` 的 `graphql('{User{id,name1}}` 缺少右花括号，本文照录。

---

*（本文档由官方文档抽取结果整理，覆盖 `docs__jsf-dev.md`、`docs__jsf__backend-sdk.md`、`docs__jsf__util.md`、`docs__jsf__date-math.md`、`docs__jsf__http.md` 全部内容，并引用相关案例文档作为补充。）*

---
