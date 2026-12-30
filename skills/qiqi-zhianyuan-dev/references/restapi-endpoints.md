<!-- provenance: hand-maintained (NOT a verbatim slice) — 端点清单以乐享 [PL-311] 为准，本文件只收请求载荷与自查顺序 -->
<!-- 本文件为手写件，不属于《智元平台开发说明文档》的抽取快照；直接编辑本文件即可。 -->

# 脚本内 `restapi` 请求载荷（端点清单见知识库）

> **原始出处**
> ① 乐享 `[PL-311] 功能：脚本可调用内部 REST 接口参考`（`entry_id ff9593d4a38d4ae682531d4b5bee08ca`）—— **端点清单、`appName`、红线与未闭环项的唯一权威源**，本文不复述。
> ② 客开实践素材件 `企企restapi.xlsx`（工作表1，8 条调用记录，2026-11-04；原件不在本仓）—— §1 各段载荷的来源。
> ③ 《智元平台开发说明文档》§8.7 —— `restapi` 的**函数签名与返回值契约**，本文件不复述签名，只点差异。
> ④ 乐享 `[PL-306]` 后端脚本客开实践参考、`[PL-307]` 生单映射脚本调用与批量生单。

---

## 0. 分工（先读，避免两处打架）

| 要什么 | 去哪 |
| --- | --- |
| 有哪些端点、`appName` 填什么、哪些高危 / 需白名单 | **`[PL-311]`**（端点清单 + 读表须知 + 未闭环项；条数以该页为准，不在本文件写死） |
| 端点之上的**完整请求载荷**（照抄即用） | **本文件 §1** |
| 签名 `restapi(appName, method, url, data, asAdmin, headers)` | 《智元平台开发说明文档》§8.7 / `references/jsf-backend.md` |
| 拿到新环境怎么验、失败按什么顺序判定 | **本文件 §2** |

**三条硬边界**（与 `[PL-311]` 同口径）：

1. **素材样例不是官方端点目录。** 官方只说明了 `restapi` 的签名，**从未给出可用的 `appName` / `url` 清单**；`[PL-311]` 现有端点里多数在官方文档零命中（逐条以该页证据列为准）。
2. **升级不保证兼容。** 内部接口官方未承诺兼容，平台升级后应回归验证。
3. **租户特定 ID 一律不得跨租户照抄。** `billTypeId` / `businessTypeId` / `taskDefId` / `jsfDefinitionId` / `createdOrgId` / `billTypeTemplateId` 均属某租户的记录 ID，换租户必须重新取（取法见 §2）。

---

## 1. 请求载荷

### 1.1 生单映射 `/Projection/transformWithParams`（`baseapp`）

```javascript
// 素材件原样（变量 objectType / objectId 由调用方提供）
var receiptDTO = {
    from: objectType,
    to: 'Invoice',
    fromIds: [objectId],
    isPreview: true,
    childrenIds: {                    // 子表行筛选：键名形如 <子表标识>Items
        csSubTableBItems: ['<子表1行ID-1>', '<子表1行ID-2>'],
        csSubTableAItems:  ['<子表2行ID-1>', '<子表2行ID-2>']
    },
    parameters: {
        billTypeId: '<单据类型ID>',      // 单据类型（租户特定，禁照抄）
        businessTypeId: '<业务类型ID>'   // 业务类型（租户特定，禁照抄）
    },
    commonParams: { isPush: true }
};
var mappingData = await restapi('baseapp', 'post', '/Projection/transformWithParams', receiptDTO);
```

- **`childrenIds` 的键名规则未文档化**（🕳️）：素材件形如 `csSubTableAItems` / `csSubTableBItems`，即「子表标识 + `Items`」；**这是观察值，不是产品定义**，换对象须到该对象配置里核对子表 API 名称。
- **官方示例（§8.7）与素材件的差异**（⚠️）：官方 `parameters` 传了 `srcObjectType` / `billIoTypeId` / `billTypeId` / `businessTypeId` / `webEditTemplateId`，素材件只传 `billTypeId` / `businessTypeId`。**哪些必填、缺省行为如何，官方未说明** → 见 `[PL-311]`「未闭环项」。
- **返回值读取方式存在文档自相矛盾**（⚠️）：SDK 页称 `data` 内再包一层 `{data, errors}`（HTTP 响应体原样透传），但案例文档取的是 `mappingData.data[0]`。**取 `data[0]` 还是 `data.data[0]` 必须按实际返回打印一次再定** → §2 步骤 3。

### 1.2 单据批量提交 `/Invoice/launchBulk`（同步）

```javascript
await restapi('<服务名>', 'post', '/Invoice/launchBulk', {
    taskSpecId: 'BatchTaskSpec_submitAwaitTakeEffect',   // 任务规格：提交并等待生效
    todoCriteria: 'srcObjectType = :srcObjectType and srcObjectId = :srcObjectId and <批次号字段> = :batchNo',
    todoBindVars: { srcObjectType: objectType, srcObjectId: objectId, batchNo: batchNo }
});
```

- `todoCriteria` 是**带命名占位符**的条件串，占位符形如 `:name`，取值在 `todoBindVars`；与官方 `batch()` 的 `criteriaStr` + `bindVars` 同一风格（可类比，但**不是同一个函数**）。
- 条件串里出现 `<批次号字段>`（批次号）—— 属**租户自定义项**，换租户必须换成该租户真实的批次号字段 API 名称。
- 「同步」与「提交并等待生效」的**超时/失败表现未记载**（🕳️）：批量量大时是否会超时、部分失败如何返回 → 见 `[PL-311]`「未闭环项」。

### 1.3 定时任务 `/ScheduledTask/*`（`batchAdd` / `batchDo` / `asyncBatchDo`）

**创建**（`batchAdd`）—— 关键字段语义：

| 字段 | 取值 | 说明 |
| --- | --- | --- |
| `code` / `name` | 字符串 | 编码/名称，素材件用模板串拼日期与合同号 |
| `createdOrgId` | 组织记录 ID | 租户特定 |
| `execUserId` | 执行人用户 ID | **以该用户身份跑任务** |
| `executeSettings.jsfDefinitionId` | 后端脚本定义 ID | 任务实际执行的脚本 |
| `executeSettings` 其余键 | 任意 | 即脚本 `variables` 的自定义参数（素材件传 `apContractId`、`apContractSettlementItemIds`） |
| `taskDefId` | 任务类型记录 ID | 素材件注释为「任务类型(后端脚本)」，租户特定 |
| `taskExecPeriodId` | 如 `ScheduledTaskExecPeriod.day` | **枚举写编码** |
| `taskExecuteInterval` | 数字 | 间隔 |
| `taskExecuteSeqs` | 字符串，逗号分隔 | 仅周期为周/月/会计月时有效；支持负数表示倒数 |
| `startTime` / `startTimeMinute` | 数字 | 执行时间（时 / 分） |
| `disabledTime` | 停用时间 | ⚠️ 素材件用 `settlementDate.setDate(...)` 的**返回值**，JS 的 `setDate()` 返回 epoch 毫秒数而非日期对象 → 传的是数字，是否符合接口预期 🔬 待实测 |
| `receivers[]` / `receiveMethods[]` / `uiOption` | 对象数组 | 接收人、接收方式、模板变量；`editFlag: 'add'`、`uid` 与 `ordinal` 均需保持 |

📌 **产品态定时任务的执行时间窗口**：产品界面上的定时任务限制在每日 1–7 时执行；**经接口创建可绕开该窗口**（`[PL-311]` 与 `[PL-95]` 同口径，属公开文档外用法）。

**弃审 / 删除**（`batchDo`，异步版 `asyncBatchDo`）：

```javascript
// 弃审
await restapi('baseapp', 'post', '/ScheduledTask/batchDo', { action: 'manualWithdraw', ids: [] }, true);
// 删除
await restapi('baseapp', 'post', '/ScheduledTask/batchDo', { action: 'manualDelete',   ids: [] }, true);
```

- 第 5 个实参 `true` 是 **`asAdmin`**（按 §8.7 签名 `restapi(appName, method, url, data, asAdmin, headers)` 对位），即以管理员身份执行。
- ⚠️ **高危**：批量直接弃审 / 删除**需要提工单把目标单据类型加入白名单**后方可执行（`[PL-311]` 与 §GOV-03 同口径）。未加白名单时失败表现未记载，🔬。
- ⚠️ 素材件 `url` 列同时写了 `batchDo` 与 `asyncBatchDo` 两行，而 `data` 只给了一份（`/ScheduledTask/batchDo`）：**同步/异步是二选一**，异步版的返回（是否返回异步任务 ID、如何查进度）🕳️ 未记载。
- `action` 的**完整取值集合未记载**（🕳️）：素材件仅见 `manualWithdraw` / `manualDelete`；`[PL-311]` 提到 batchDo/launchBulk 覆盖「保存/提交/审批/弃审/作废/关闭/打开」等动作，但**具体 action 编码未逐条列出**，禁止按字面拼。

### 1.4 任意对象 `/[ObjectType]/batchUpdate`（put）与 `/[ObjectType]/batchAdd`（post）

```javascript
// 批量修改
await restapi('[appName]', 'put', '/Xxx/batchUpdate', [ { id: '', 字段名: value } ], true);
// 批量新增
await restapi('[appName]', 'post', '/Xxx/batchAdd',   [ { id: '', 字段名: value } ], true);
```

- `data` 是**数组**，每项是一条记录；官方 §8.7 亦指出「`url` 可以是对象名 + 动作形式，`data` 可以是数组」，但同样未在参数表中说明。
- 字段名写**API 名称不写显示名**；枚举写 `API名称.选项值编码`（如 `BillStatus.effective`）。
- 关联/枚举字段赋值的载荷形态见 `[PL-161]` 脚本书写规范第 4 条：**直接赋 id 值**，不要嵌套 `{id: ...}`。
- 🕳️ `batchAdd` 里 `id: ''` 的意义（是否需要、留空是否即自动编码）未记载 → 🔬。

### 1.5 交易流水生成到账通知 `/EPayAccountTransJournal/asyncGenArrivalNotice`（`cashier`）

```javascript
await restapi('cashier', 'post', '/EPayAccountTransJournal/asyncGenArrivalNotice', {
    billTypeId: '<单据类型ID>',             // 单据类型(到账通知)，租户特定
    billTypeTemplateId: '<模板ID>',        // 模板(默认)
    createdOrgId: '<组织ID>',               // 创建组织
    ids: ids,                                                    // 交易流水 ids
    pageId: 'list_AccountTransJournalView_AccountTransJournalView_list_todo',
    summaryType: 'SummarySrcType.all',                           // 摘要，枚举写编码
    userTaskActionValue: 'AsyncGenArrivalNotice'
}, true);
```

- 函数名带 `async` 前缀 → 属**异步触发**，但「如何查生成结果/进度」🕳️ 未记载 → 见 `[PL-311]`「未闭环项」。
- `pageId` 是**列表方案/页面标识**，从产品界面可观察到；`billTypeTemplateId` 是模板记录 ID，租户特定。

### 1.6 查询联行号 `/EpayOpeningBank/searchBanks`（`identity`，get）

```javascript
// 模糊检索：name 传名称片段即可，不必全称
// 实测「工商银行海淀」命中「中国工商银行股份有限公司北京海淀支行营业部」
// 与「中国工商银行股份有限公司北京海淀西区支行营业室」两条
await restapi('identity', 'get', '/EpayOpeningBank/searchBanks', {
    name: '工商银行海淀',
    pageSize: 200,
    pageNo: 0
}, true);

// res.data 直接是数组，可多行；元素主要字段：
// id / code（联行号，12 位）/ name（支行全称）
// epayBankCode（银行简称编码，示例 ICBC）/ epayBankId（电子支付银行档案 ID）/ bankId（开户银行档案 ID）
// isHeadOffice（是否总行）/ isDeleted（是否停用）/ dataVersion / createdTime / modifiedTime（epoch 毫秒）
```

- `name` **支持模糊（包含）匹配**，片段位于名称中部也命中（`工商银行海淀` 命中名称中间的「北京海淀」），**不必传全称**。
- **一次检索可能返回多条不同支行** → 取用前须按业务再筛（比对名称、`epayBankCode` 或 `code`），不能默认 `data[0]` 就是目标支行。
- **返回层级无争议**：`data` 直接是数组，无需按 §1.1 生单映射那样纠结是否再包一层。
- 第 5 参 `true` 即 `asAdmin`（按 §8.7 签名对位）。改为 `false` 是否仍可用未验证。
- 🕳️ `pageNo` 基数（示例传 0 返回 2 条，不足以区分 0 基与 1 基）、`pageSize` 上限、响应无 total 字段时如何翻页、多命中排序规则、模糊粒度（字面包含／分词／拼音／简繁归一）均未记载 → 见 `[PL-311]`「未闭环项」。
- 数据源是预置档案 `[PL-029]` 全国支行联行号库；该档案由平台预置并定期更新，**不自建、不改写**。

---

## 2. 自查与回归顺序（拿到新环境时按序做）

1. **确认已发布**：后端脚本 `isRelease = true`，否则 `restapi` 根本不会跑。

   ```powershell
   qw find jsf <脚本名> --format json
   qw read jsf:<脚本名> --view detail --format json
   ```

   先 `find` 定位当前租户的脚本，再 `read` 读取配置定义并确认发布状态（字段名以本机 `qw` 输出版本为准；历史 `qiqi` 查 `JsfDefinition.name/isRelease` 的实测证据保留在 `notes.md` §2.1）。

   ⚠️ **运行态用 `qw data query list` 时，`--where` 的写法按 `qw` 的参数组规则**（详见 `notes.md` §2.6）；历史 `qiqi` 的引号/空格坑仅作对照，首次使用先做最小查询验证。
2. **先打日志再判**：在脚本里 `console.log(JSON.stringify(res))`，平台会把 `console` 输出收集到返回值的 `logs` 字段（§8 返回值契约）。**不要凭接口名推断返回结构**。
3. **单条最小样例**：`ids` 只传 1 条、`fromIds` 只传 1 条，先看 `status` 与 `data` 的实际层级（解决返回层级、超时、异步回查三类未闭环项）。
4. **同步/异步各验一次**：`batchDo` 与 `asyncBatchDo` 分别调，记录返回差异。
5. **回归清单**：平台升级后重跑步骤 3–4，逐个端点核对 `status == 'success'`；任一端点行为变化，同步更新 `[PL-311]` 清单与本文件载荷。

**判定失败的优先顺序**：`isRelease` → 脚本是否被挂载/触发（`JsfProcessRegister`）→ `appName` 是否正确 → 权限（`asAdmin` / 白名单）→ 参数形态 → 端点本身变更。

> **`appName` 怎么取**：它**不是业务对象自身的字段**，而是对象类型表 `ObjectType` 上的「应用名称」——对业务对象直接查该字段会报字段不存在。**不得按模块名或对象名猜、不得写死、不得跨租户照抄**；反向也不成立：对象所属服务 ≠ 端点所属服务，上表 appName 列写「未标注」的端点只能实测。
>
> 具体取法（CLI 命令、GraphQL 写法、反查某服务下有哪些对象）**见 `[PL-311]`「appName 怎么取」**，本文不复述，避免两处漂移。

> **幂等**：全部端点均无幂等键的官方说明。凡在「生效后 / 定时」场景反复调用（尤其 `batchAdd` 建任务、`batchDo` 弃审删除、`asyncGenArrivalNotice` 生成单据），**必须由调用方自设幂等**：先按业务键查存在性再调用，或把生成的记录 ID 回写到来源单据上做标记。**写不出幂等键 = 该对象缺字段**，先补字段再写脚本。

---

## 3. 与知识库、源文档的分工

| 位置 | 角色 |
| --- | --- |
| 乐享 `[PL-311]`（`ff9593d4a38d4ae682531d4b5bee08ca`） | **端点清单 + `appName` + 红线 + 未闭环项的唯一权威源**；另收录本文件未展开的 `task/ForceDeleteTask`、`ResourcePlan`、`Currency/rates`、`ProjectTask start`/`finish` |
| 本文件 | 端点之上的**请求载荷**与**自查/回归顺序**（知识库**不反向引用技能**；本文件单向引用 `[PL-311]`） |
| 《智元平台开发说明文档》§8.7 | `restapi` **签名与返回值契约**（本文件不复制） |

> 一事实一落点：**清单变更改 `[PL-311]`，载荷变更改本文件**，两边互不复制正文。查端点先看 `[PL-311]`，拿到端点后再回本文件抄载荷。
>
> **依赖是单向的**：技能引用知识库条目码；知识库不指向技能仓库或本机路径（技能是仓，会改名、移仓或不在这台机器上，写进库里必然变成死链）。
