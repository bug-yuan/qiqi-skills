<!-- provenance: verbatim slice of 智元平台开发说明文档.md [3255-4995] sha256:2c9d3ff4beeb -->
<!-- 一次性抽取快照；本仓不含生成器，正文可直接编辑修订。 -->
<!-- 已在切片之外新增：`qiqi.util.groupBy` 示例下方「内存分组 vs 数据库分组」的区分说明（指向 §8.6.1）。 -->

# Global API `qiqi.*` 完整参考（§7）

> **原始出处**：`智元平台开发说明文档.md` 第 3255–4995 行（全文共 10829 行）。
> **内容为逐字副本，未作改写。** 引用其中任何契约前，请遵守文中的证据等级标注（⚠️ 文档矛盾 / 🕳️ 文档缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部文档）。
> 定位与排查入口见技能根目录 `SKILL.md`；产品定义请走 `qiqi-product-knowledge`（乐享）。

---

## 7. Global API（`qiqi.*`）完整参考

> 这些模块**前端脚本（Form / List / VPage / builder）通用**。
> ⚠️ 模块之间方法名有冲突，见 §7.1。

### 7.1 模块总览

| 模块 | 用途 |
| --- | --- |
| `qiqi.util` | 对象、集合、数值工具函数（30+ 个） |
| `qiqi.format` | 格式化 |
| `qiqi.math` | 精确计算（避免浮点误差） |
| `qiqi.dayjs` | 日期处理 |
| `qiqi.sdk` | SDK 能力 |
| `qiqi.runtime` | 运行时信息（`loginUser` / `loginOrg`） |
| `qiqi.page` | 页面能力（`openVPage({ pageId, params })`） |
| `qiqi.jsf` | 调用后端 JSF 函数（`qiqi.jsf.call`） |
| `qiqi.ui.dialog` | 对话框（alert / confirm） |
| `qiqi.ui.message` | 消息提示 |
| `qiqi.ui.spinner` | 加载指示 |
| `qiqi.builder` | 动态表单构建（见 §9） |

> ⚠️ **重大命名冲突（会直接导致代码报错）**：
> - **`qiqi.ui.message`**：模块文档定义 **`show` / `showWarning` / `showSuccess` / `showError` / `clearMessage`**，但列表示例用的是 **`.warning()` / `.success()` / `.error()`**。
> - **`qiqi.ui.dialog.confirm`**：示例用 **`content`**，模块文档定义的是 **`message`**。
>
> **这两处写代码前必须实测。** 见 §10。


### 7.2 附：Global API 完整参考

> **使用范围**：`qiqi.*` 是脚本沙箱注入的全局对象（见 [2.2 节](#22-编译产物的结构) 编译产物参数 `(function anonymous(qiqi, __debug__, console))`），**表单脚本与列表脚本共用**，也可在 `qiqi.builder` 场景中使用。
>
> **文档风格说明**：多数模块页以 `globalApi.util.xxx` 形式给出示例（`globalApi` 是文档站的示例命名），**在实际脚本中应写作 `qiqi.util.xxx`**。本文档在示例中按原文保留 `globalApi.`，并在小节标题使用真实路径 `qiqi.*`。

#### 7.0 模块总览

| 模块 | 用途 | 来源文件 |
| --- | --- | --- |
| `qiqi.util` | 基础工具函数（lodash 风格） | `summary__Global API__qiqi.util.md` |
| `qiqi.format` | 数值与日期格式化 | `summary__Global API__qiqi.format.md` |
| `qiqi.math` | 高精度数学运算（Decimal） | `summary__Global API__qiqi.math.md` |
| `qiqi.dayjs` | 日期时间计算与比较 | `summary__Global API__qiqi.dayjs.md` |
| `qiqi.sdk` | 移动端设备能力 | `summary__Global API__qiqi.sdk.md` |
| `qiqi.runtime` | 运行环境与登录身份 | `summary__Global API__qiqi.runtime.md` |
| `qiqi.page` | 页面跳转 | `summary__Global API__qiqi.page.md` |
| `qiqi.jsf` | 调用后端脚本函数 | `summary__Global API__qiqi.jsf.md` |
| `qiqi.ui.dialog` | 对话框 | `summary__Global API__qiqi.ui__dialog.md` |
| `qiqi.ui.message` | 全局提示 | `summary__Global API__qiqi.ui__message.md` |
| `qiqi.ui.spinner` | 加载中状态 | `summary__Global API__qiqi.ui__spinner.md` |
| `qiqi.builder` | 编程式构建界面 | `summary__Global API__qiqi.builder__intro.md` |

---

#### 7.1 `qiqi.util`

(来源: `summary__Global API__qiqi.util.md`)

> 提供了一些基础的有用的方法。

##### 类型判断

| 方法 | 说明 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `isNumber(value)` | 检查 `value` 是否是原始 Number 数值型或者对象。 | `value: any` — 判断的值 | 如果 `value` 为一个数值，那么返回 `true`，否则返回 `false`。 |
| `isPlainObject(value)` | 检查 `value` 是否是普通对象。也就是说该对象由 `Object` 构造函数创建，或者 `[[Prototype]]` 为 `null`。 | `value: any` | 如果 `value` 为一个普通对象，那么返回 `true`，否则返回 `false`。 |
| `isEmpty(value)` | 检查 `value` 是否为一个空对象、集合、映射或者 set。判断的依据是除非是有枚举属性的对象，`length` 大于 0 的 arguments object、array、string 或类 jQuery 选择器。对象如果被认为为空，那么它们没有自己的可枚举属性。类数组值，比如 arguments 对象、array、buffer、string 或者类 jQuery 集合的 `length` 为 0，被认为是空。类似的，map（映射）和 set 的 `size` 为 0，被认为是空。 | `value: any` | 如果 `value` 为空，那么返回 `true`，否则返回 `false`。 |
| `isDate(value)` | 检查 `value` 是否是 `Date` 对象。 | `value: any` — 要检查的值 | 如果 `value` 是一个日期对象，那么返回 `true`，否则返回 `false`。 |
| `isArray(value)` | 检查 `value` 是否是数组对象。（原文描述误写为「是否是 Date 对象」） | `value: any` — 要检查的值 | 如果 `value` 是一个数组对象，那么返回 `true`，否则返回 `false`。 |

```javascript
globalApi.util.isDate(new Date); 
// => true

globalApi.util.isArray([1, 2, 3]);
// => true

globalApi.util.isArray('abc');
// => false
```

##### 集合遍历与断言

| 方法 | 说明 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `forEach(collection, callback)` | 调用 iteratee 遍历 collection（集合）中的每个元素，iteratee 调用 3 个参数：`(value, index\|key, collection)`。如果迭代函数显式返回 `false`，迭代会提前退出。 | `collection: Array \| Object` — 一个用来迭代的集合；`callback: Function` — 每次迭代调用的函数，参数为 `value` / `index\|key` / `collection`，显式返回 `false` 时提前退出 | 无 |
| `includes(collection, value, [fromIndex=0])` | 检查 `value` 是否在 `collection` 中。如果 `collection` 是字符串，那么检查 `value`（子字符串）是否在字符串中，否则做等值比较。如果指定 `fromIndex` 是负数，那么从 `collection` 的结尾开始检索。 | `collection: Array \| Object` — 要检索的集合；`value: any` — 要检索的值；`fromIndex: number`（默认 `0`）— 要检索的索引位置 | 如果找到 `value` 返回 `true`，否则返回 `false` |
| `sortBy(collection, [iteratees])` | 创建一个元素数组，以 iteratee 处理的结果**升序**排序。稳定排序，相同元素保持原始排序。iteratees 调用 1 个参数：`(value)`。 | `collection: Array \| Object`；`iteratees: any` — 决定如何排序（`...(Array \| Array[])`） | 返回排序后的数组 |
| `every(collection, predicate)` | 通过 predicate 检查 collection 中的**所有**元素是否都返回真值。一旦返回假值，迭代马上停止。predicate 调用三个参数：`(value, index\|key, collection)`。 | `collection: Array \| Object`；`predicate: (Array \| Function)` | 如果所有元素经 predicate 检查后都返回真值，返回 `true`，否则返回 `false` |
| `some(collection, predicate)` | 通过 predicate 检查 collection 中是否存在**任意** truthy 元素。一旦返回 truthy，迭代马上停止。predicate 调用三个参数：`(value, index\|key, collection)`。 | `collection: Array \| Object`；`predicate: (Array \| Function)` | 如果任意元素经 predicate 检查都为 truthy，返回 `true`，否则返回 `false` |
| `filter(collection, predicate)` | 遍历 collection 元素，返回 predicate 返回真值的所有元素的数组。predicate 调用三个参数：`(value, index\|key, collection)`。 | `collection: Array \| Object`；`predicate: (Array \| Function)` | 返回一个新的过滤后的数组 |
| `find(collection, predicate, [fromIndex])` | 遍历 collection 元素，返回 predicate 返回真值的**第一个**元素。predicate 调用三个参数：`(value, index\|key, collection)`。 | `collection: Array \| Object`；`predicate: (Array \| Function)`；`fromIndex: number`（默认 `0`）— 开始搜索的索引位置 | 返回匹配元素，否则返回 `undefined` |
| `findLast(collection, predicate, [fromIndex])` | 类似 `find`，不同之处在于 `findLast` 是**从右至左**遍历 collection 元素的。 | 同上 | 返回匹配元素，否则返回 `undefined` |
| `groupBy(collection, iteratee)` | 创建一个对象，key 是 iteratee 遍历 collection 中的每个元素返回的结果。分组值的顺序由它们出现在 collection 中的顺序确定。每个键对应的值负责生成 key 的元素组成的数组。iteratee 调用 1 个参数：`(value)`。 | `collection: Array \| Object`；`iteratee: (Array \| Function)` — 用来转换 key | 返回一个组成聚合的对象 |

```javascript
globalApi.util.includes([1, 2, 3], 1); // => true
globalApi.util.includes([1, 2, 3], 1, 2); // => false
globalApi.util.includes({ 'user': 'fred', 'age': 40 }, 'fred'); // => true
globalApi.util.includes('pebbles', 'eb'); // => true
```

```javascript
const users = [
  { 'user': 'fred', 'age': 48 },
  { 'user': 'barney', 'age': 36 },
  { 'user': 'fred', 'age': 40 },
  { 'user': 'barney', 'age': 34 }
];

globalApi.util.sortBy(users, function(o) { return o.user; });
// => objects for [['barney', 36], ['barney', 34], ['fred', 48], ['fred', 40]]

globalApi.util.sortBy(users, ['user', 'age']);
// => objects for [['barney', 34], ['barney', 36], ['fred', 40], ['fred', 48]]

globalApi.util.sortBy(users, 'user', function(o) {
  return Math.floor(o.age / 10);
});
// => objects for [['barney', 36], ['barney', 34], ['fred', 48], ['fred', 40]]
```

```javascript
globalApi.util.every([true, 1, null, 'yes'], Boolean);
// => false

const users = [
  { 'user': 'barney', 'age': 36, 'active': false },
  { 'user': 'fred', 'age': 40, 'active': false }
];

globalApi.util.every(users, { 'user': 'barney', 'active': false });
// => false
globalApi.util.every(users, ['active', false]);
// => true
globalApi.util.every(users, 'active');
// => false
```

```javascript
globalApi.util.some([null, 0, 'yes', false], Boolean);
// => true

const users = [
  { 'user': 'barney', 'active': true },
  { 'user': 'fred', 'active': false }
];

globalApi.util.some(users, { 'user': 'barney', 'active': false });
// => false
globalApi.util.some(users, ['active', false]);
// => true
globalApi.util.some(users, 'active');
// => true
```

```javascript
const users = [
  { 'user': 'barney', 'age': 36, 'active': true },
  { 'user': 'fred', 'age': 40, 'active': false }
];

globalApi.util.filter(users, function(o) { return !o.active; });
// => objects for ['fred']

globalApi.util.filter(users, { 'age': 36, 'active': true });
// => objects for ['barney']

globalApi.util.filter(users, ['active', false]);
// => objects for ['fred']

globalApi.util.filter(users, 'active');
// => objects for ['barney']
```

```javascript
const users = [
  { 'user': 'barney', 'age': 36, 'active': true },
  { 'user': 'fred', 'age': 40, 'active': false },
  { 'user': 'pebbles', 'age': 1, 'active': true }
];

globalApi.util.find(users, function(o) { return o.age < 40; });
// => object for 'barney'

globalApi.util.find(users, { 'age': 1, 'active': true });
// => object for 'pebbles'

globalApi.util.find(users, ['active', false]);
// => object for 'fred'

globalApi.util.find(users, 'active');
// => object for 'barney'
```

```javascript
globalApi.util.findLast([1, 2, 3, 4], function(n) {
  return n % 2 == 1;
});
// => 3
```

```javascript
globalApi.util.groupBy([6.1, 4.2, 6.3], Math.floor);
// => { '4': [4.2], '6': [6.1, 6.3] }

globalApi.util.groupBy(['one', 'two', 'three'], 'length');
// => { '3': ['one', 'two'], '5': ['three'] }
```

> ⚠️ **这是内存分组，不是数据库分组**：前提是数据**已全部取回内存**，十万级数据不可行。要在数据库层做 `group by` / `having`（分组统计、找重复键），用 `graphql()` 里的 `AggregateQueryList`，见 `jsf-backend.md` §8.6.1。

##### 对象路径访问

| 方法 | 说明 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `get(object, path, [defaultValue])` | 根据 `object` 对象的 `path` 路径获取值。如果解析 value 是 `undefined` 会以 `defaultValue` 取代。 | `object: Object` — 要检索的对象；`path: Array \| string` — 要获取属性的路径；`defaultValue: any` — 如果解析值是 `undefined`，这值会被返回 | 返回解析的值 |
| `set(object, path, value)` | 设置 `object` 对象中对应 `path` 属性路径上的值，如果 path 不存在，则创建。缺少的索引属性会创建为数组，而缺少的属性会创建为对象。 | `object: Object` — 要修改的对象；`path: Array \| string` — 要设置的对象路径；`value: any` — 要设置的值 | 返回 `object` |
| `merge(object, ...sources)` | 递归合并 `sources` 来源对象自身和继承的可枚举属性到 `object` 目标对象。如果目标值存在，被解析为 `undefined` 的 sources 来源对象属性将被跳过。数组和普通对象会递归合并，其他对象和值会被直接分配覆盖。源对象从左到右分配。后续的来源对象属性会覆盖之前分配的属性。 | `object: Object` — 目标对象；`sources: ...Object` — 来源对象 | 返回 `object` |
| `keys(object)` | 创建一个 `object` 的自身可枚举属性名为数组。 | `object: Object` — 要检索的对象 | 返回包含属性名的数组 `Array` |
| `values(object)` | 创建 `object` 自身可枚举属性的值为数组。 | `object: Object` — 要检索的对象 | 返回对象属性的值的数组 |
| `defaultTo(value, defaultValue)` | 检查 `value`，以确定一个默认值是否应被返回。如果 `value` 为 `NaN`、`null` 或者 `undefined`，那么返回 `defaultValue` 默认值。 | `value: any` — 要检查的值；`defaultValue: any` — 默认值 | 返回 resolved 值 |

```javascript
const object = { 'a': [{ 'b': { 'c': 3 } }] };

globalApi.util.get(object, 'a[0].b.c');
// => 3

globalApi.util.get(object, ['a', '0', 'b', 'c']);
// => 3

globalApi.util.get(object, 'a.b.c', 'default');
// => 'default'
```

```javascript
const object = { 'a': [{ 'b': { 'c': 3 } }] };

globalApi.util.set(object, 'a[0].b.c', 4);
console.log(object.a[0].b.c);
// => 4

globalApi.util.set(object, ['x', '0', 'y', 'z'], 5);
console.log(object.x[0].y.z);
// => 5
```

```javascript
const object = {
  'a': [{ 'b': 2 }, { 'd': 4 }]
};

const other = {
  'a': [{ 'c': 3 }, { 'e': 5 }]
};

globalApi.util.merge(object, other);
// => { 'a': [{ 'b': 2, 'c': 3 }, { 'd': 4, 'e': 5 }] }
```

```javascript
function Foo() {
  this.a = 1;
  this.b = 2;
}
Foo.prototype.c = 3;

globalApi.util.keys(new Foo);
// => ['a', 'b'] (iteration order is not guaranteed)

globalApi.util.keys('hi');
// => ['0', '1']
```

```javascript
function Foo() {
  this.a = 1;
  this.b = 2;
}
Foo.prototype.c = 3;

globalApi.util.values(new Foo);
// => [1, 2] (无法保证遍历的顺序)

globalApi.util.values('hi');
// => ['h', 'i']
```

```javascript
globalApi.util.defaultTo(1, 10);
// => 1

globalApi.util.defaultTo(undefined, 10);
// => 10
```

##### 数值工具

| 方法 | 说明 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `ceil(number, [precision])` | 根据 `precision`（精度）**向上**舍入 `number`。（注：`precision` 可以理解为保留几位小数。） | `number: Object` — 要向上舍入的值；`precision: Number`（默认 `0`）— 向上舍入的精度 | 返回舍入后的值 |
| `floor(number, [precision])` | 根据 `precision`（精度）舍入 `number`。（原文描述写「向上舍入」，疑为「向下」笔误） | `number: Object`；`precision: Number`（默认 `0`） | 返回舍入后的值 |
| `round(number, [precision])` | 根据 `precision`（精度）**四舍五入** `number`。 | `number: Object` — 要四舍五入的数字；`precision: Number`（默认 `0`）— 四舍五入的精度 | 返回舍入后的值 |
| `sum(array)` | 计算 `array` 中值的总和。 | `array: Number` — 要迭代的数组 | 返回总和 |

```javascript
globalApi.util.round(4.006);
// => 4

globalApi.util.round(4.006, 2);
// => 4.01

globalApi.util.round(4060, -2);
// => 4100
```

```javascript
globalApi.util.sum([4, 2, 8, 6]);
// => 20
```

> **原文问题**：`ceil` / `floor` 的示例代码块误复制了 `values` 的示例（与 `values` 章节内容完全相同），**没有 `ceil` / `floor` 的真实示例**。此外两者「返回值」栏原文都写「返回对象属性的值的数组」，明显是从 `values` 复制而来。**文档未给出正确示例。**

##### 数组转换

| 方法 | 说明 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `castArray(value)` | 如果 `value` 不是数组，那么强制转为数组。 | `value: any` — 要处理的值 | 返回转换后的数组 |

```javascript
globalApi.util.castArray(1);
// => [1]

globalApi.util.castArray({ 'a': 1 });
// => [{ 'a': 1 }]

globalApi.util.castArray();
// => []
```

##### 实体序列号

| 方法 | 说明 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `getCurrentEntitySerialNumber(key)` | 获取实体的**当前**序列号，`key` 是序列的名称，可以是合法的任意标识符，视具体使用场景而定。建议使用实体名称（如：`Project`），或者实体 + 字段名（如：`ProjectCode`）。如果还不清楚 key 怎么传，咨询谷宇老师。前端给 code 赋值时，`isManualCode` 必须赋值为 `true`，并且 `isManualCode` 必须赋值为 `true` 只能在 `onSave` 中 data 中改。 | `key: string` — 序列的名称 | 返回 `Promise<number>` 值 |
| `getNextEntitySerialNumber(key)` | 同上，但**获取的序列值会被占用**。 | `key: string` — 序列的名称 | 返回 `Promise<number>` 值 |

> **注意**：`getNextEntitySerialNumber` 的描述文字原文重复了 `getCurrentEntitySerialNumber` 的整段说明，只在末行补了「获取的序列值会被占用」。两者差异在于 `getCurrent` 只读不占号，`getNext` 会消费（占用）序列号。

```javascript
const code = await qiqi.util.getCurrentEntitySerialNumber('Product');
```

```javascript
const code = await qiqi.util.getNextEntitySerialNumber('Product');
```

##### 地理位置

| 方法 | 说明 | 参数 | 返回值 |
| --- | --- | --- | --- |
| `getGeocoder(latitude: number, longitude: number)` | 根据经纬度获取地理位置。 | `latitude: number` — 纬度；`longitude: number` — 经度 | 返回 `Promise<any>` 值 |

```javascript
const result = await qiqi.util.getGeocoder(39.54, 116.23);
```

---

#### 7.2 `qiqi.format`

(来源: `summary__Global API__qiqi.format.md`)

##### 方法

| 方法 | 描述 |
| --- | --- |
| `formatNumber(value: number, format: string): string` | 格式化一个数值。 |
| `formatDate(value: Date, format: string): string` | 格式化一个日期。 |

##### 数值格式化 — 标准说明符

支持的数字格式有：**标准**、**自定义**。

- **"n" 说明符** — 将数字格式化为十进制数。要指定精度，请在 "n" 之后添加一个数字。默认情况下，该数字经过格式化并四舍五入为小数点后两位。

```javascript
qiqi.format.formatNumber(1234.5678, "n"); // 1,234.57
qiqi.format.formatNumber(1234.5678, "n5"); // 1,234.56780
```

- **"p" 说明符** — 将数字格式化为百分比。传递的数字乘以 100。要指定精度，请在 "p" 之后添加一个数字。默认情况下，数字被格式化并四舍五入到小数点后两位。

```javascript
qiqi.format.formatNumber(0.56786, "p"); // 56.79%
qiqi.format.formatNumber(0.5678, "p5"); // 56.78000%
```

- **"e" 说明符** — 以指数表示法格式化数字。

```javascript
qiqi.format.formatNumber(0.45678, "e0"); // 5e-1
```

##### 数值格式化 — 自定义说明符

您可以使用一个或多个自定义数字说明符创建自定义数字格式字符串。自定义数字格式字符串是任何非标准数字格式的字符串。支持的格式说明符是：

- **"0" 说明符** — 零占位符。如果存在一个，它将用相应的数字替换零。否则，结果字符串中将出现零。

```javascript
qiqi.format.formatNumber(1234.5678, "00000"); // 01235
```

- **"#" 说明符** — 数字占位符。如果存在，它将用相应的数字替换 "#" 符号。否则，结果字符串中不会出现数字。

```javascript
qiqi.format.formatNumber(1234.5678, "#####"): // 1235
```

> 原文此处使用的是冒号 `:` 而非分号 `;`，属原文笔误。

- **"." 说明符** — 小数占位符。它确定结果字符串中小数点分隔符的位置。

```javascript
qiqi.format.formatNumber(0.45678, "0.00"); // 0.46
```

- **"," 说明符** — 组分隔符占位符。它在每个组之间插入一个本地化的组分隔符。

```javascript
qiqi.format.formatNumber(12345678, "##,#"); // 12,345,678
```

- **"%" 说明符** — 百分比占位符。它将一个数字乘以 100 并在结果字符串中插入一个本地化的百分比符号。

> `%` 符号会被解释为格式字符串中的格式说明符。为防止这种情况，可以在 `%` 符号前加上一个**双反斜杠** — `formatNumber(12, "# \\%")` 得到 `12 %`。

```javascript
qiqi.format.formatNumber(1.1, "#.0 %"); // 110.0 %
```

- **";" 说明符** — 节分隔符。它为正数、负数和零数定义了具有单独格式字符串的部分。

```javascript
qiqi.format.formatNumber(-123, "##,#;(##,#)"); // (123)
```

##### 日期格式化 — 标准说明符

支持的日期格式有：**标准**、**自定义**。

| 说明符 | 呈现模式 | 示例 |
| --- | --- | --- |
| `"d"` | 短日期模式：`yyyy/MM/d` | `formatDate(new Date(2000, 10, 6), "d")` // 2000/11/6 |
| `"D"` | 长日期模式：`yyyy年M月d日` | `formatDate(new Date(2000, 10, 6), "D")` // 2000年11月6日 |
| `"F"` | 完整的日期和时间模式：`yyyy年M月d日 hh:mm:ss` | `formatDate(new Date(2000, 7, 6, 20, 22, 12), "F")` // 2000年8月6日 20:22:12 |
| `"g"` | 短日期和时间模式：`yyyy/M/d hh:mm` | 见下方注记 |
| `"G"` | 短日期和时间模式：`yyyy/M/d hh:mm:ss` | 见下方注记 |
| `"M"` | 月和日模式：`M月d日` | `formatDate(new Date(2000, 7, 6), "M")` // 8月6日 |
| `"m"` | 月和日模式：`M月d日` | `formatDate(new Date(2000, 7, 6), "m")` // 8月6日 |
| `"Y"` | 缩写的模式：`yyyy年M月` | `formatDate(new Date(2000, 10, 6), "Y")` // 2000年11月 |
| `"y"` | 缩写的模式：`yyyy年M月` | `formatDate(new Date(2000, 10, 6), "y")` // 2000年11月 |

```javascript
qiqi.format.formatDate(new Date(2000, 10, 6), "d"); // 2000/11/6
qiqi.format.formatDate(new Date(2000, 10, 6), "D"); // 2000年11月6日
qiqi.format.formatDate(new Date(2000, 7, 6, 20, 22, 12), "F"); // 2000年8月6日 20:22:12
qiqi.format.formatDate(new Date(2000, 7, 6), "M"); // 8月6日
qiqi.format.formatDate(new Date(2000, 7, 6), "m"); // 8月6日
qiqi.format.formatDate(new Date(2000, 10, 6), "Y"); // 2000年11月
qiqi.format.formatDate(new Date(2000, 10, 6), "y"); // 2000年11月
```

> **原文问题（重要）**：`"g"` 与 `"G"` 说明符的示例代码都写成了 `"F"`：
> ```javascript
> qiqi.format.formatDate(new Date(2000, 7, 6, 20, 22, 12), "F"); // 2000/8/6 20:22
> qiqi.format.formatDate(new Date(2000, 7, 6, 20, 22, 12), "F"); // 2000/8/6 20:22:12
> ```
> 注释结果显然对应 `"g"` 和 `"G"`（因为 `"F"` 的示例结果已在上面给出为 `2000年8月6日 20:22:12`）。**示例中的格式串应为 `"g"` / `"G"`，属原文笔误。**

##### 日期格式化 — 自定义说明符

- **"y" 说明符** — 呈现年份。要呈现全年，请使用一个字母。要呈现两位数的年份，请使用两个字母。

```javascript
qiqi.format.formatDate(new Date(2011, 0, 1), "yy"); // 11
qiqi.format.formatDate(new Date(2011, 0, 1), "yyyy"); // 2011
```

- **"M" 说明符** — 呈现月份。

```javascript
qiqi.format.formatDate(new Date(2011, 10, 6), "MM"); // 11
qiqi.format.formatDate(new Date(2011, 10, 6), "MMM"); // 11月
qiqi.format.formatDate(new Date(2011, 10, 6), "MMMM"); // 十一月
```

- **"d" 说明符** — 呈现月份中的某一天。要显示最小位数，请使用 `"d"`。要始终显示两位数，请使用 `"dd"`（必要时补零，例如 `"08"`）。

```javascript
qiqi.format.formatDate(new Date(2021, 10, 6), "yy d"); // 21 6
qiqi.format.formatDate(new Date(2021, 10, 6), "yy dd"); // 21 06
```

- **"h" 说明符** — 使用从 1 到 12 的 **12 小时制**呈现小时。要显示最小位数，请使用 `"h"`。要始终显示两位数，请使用 `"hh"`。

```javascript
qiqi.format.formatDate(new Date(2000, 0, 1, 13), "h"); // 1
qiqi.format.formatDate(new Date(2000, 0, 1, 13), "h"); // 01
```

> 原文第二个示例的格式串也写作 `"h"`，但注释为 `01`。**按语义应为 `"hh"`。** 文档未修正。

- **"H" 说明符** — 使用从 1 到 23 的 **24 小时制**呈现小时。要显示最小位数，请使用 `"H"`。要始终显示两位数，请使用 `"HH"`。

```javascript
qiqi.format.formatDate(new Date(2000, 0, 1, 13), "H"); // 13
qiqi.format.formatDate(new Date(2000, 0, 1, 9), "HH"); // 09
```

- **"m" 说明符** — 呈现从 0 到 59 的分钟。要显示最小位数，请使用 `"m"`。要始终显示两位数，请使用 `"mm"`。

```javascript
qiqi.format.formatDate(new Date(2000, 0, 1, 1, 1), "H:m"); // 1:1
qiqi.format.formatDate(new Date(2000, 0, 1, 1, 1), "H:mm"); // 1:01
```

- **"s" 说明符** — 呈现从 0 到 59 的秒数。要显示最小位数，请使用 `"s"`。要始终显示两位数，请使用 `"ss"`。

```javascript
qiqi.format.formatDate(new Date(2000, 0, 1, 1, 1, 1), "HH:mm:s"); // 01:01:1
qiqi.format.formatDate(new Date(2000, 0, 1, 1, 1, 1), "HH:mm:ss"); // 01:01:01
```

---

#### 7.3 `qiqi.math`

(来源: `summary__Global API__qiqi.math.md`)

> math 模块提供加、减、乘、除等运算方法。

**为什么要提供额外的计算方法？** JS 中提供的运算操作符在处理浮点数时会导致精度问题，比如：

```javascript
0.55 * 100 // 55.00000000000001
0.3 - 0.1 // 0.19999999999999998
0.1 + 0.2 // 0.30000000000000004
```

##### `decimal(x)`

将基本数值包装成 `Decimal` 包装类型，以便使用 `Decimal` 对象下的操作方法。

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 数值 | `number` | 是 |

返回值：`Decimal`

```javascript
 qiqi.math.div(10, 2).value //5
 // 等同于：
 qiqi.math.decimal(10).div(2).value //5
```

##### `value`

> `value` **不是 math 的属性，是 `Decimal` 对象的属性**，用来获取值类型

返回值：`number`

```javascript
 qiqi.math.decimal(10).value // 10 
```

##### `add(x, y)`

加法

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 加数 | `number` | |
| `y` | 加数 | `number` | 可选 |

返回值：`Decimal`

```javascript
 qiqi.math.add(0.1, 0.2).value //0.3
 // 等同于：
 qiqi.math.decimal(0.1).add(0.2).value 
```

##### `sub(x, y)`

减法

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 被减数 | `number` | |
| `y` | 加数 | `number` | 可选 |

> 只传一个参数时，`x` 是减数；传两个参数时，`x` 是被减数。

返回值：`Decimal`

```javascript
 qiqi.math.sub(0.3, 0.2).value //0.1
 // 等同于：
 qiqi.math.decimal(0.3).sub(0.2).value //0.1
```

##### `mul(x, y)`

> 原文小标题说明误写为「减法」。

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 乘数 | `number` | |
| `y` | 乘数 | `number` | 可选 |

返回值：`Decimal`

```javascript
 qiqi.math.mul(3, 2).value //6
 // 等同于：
 qiqi.math.decimal(3).mul(2).value //6
```

##### `div(x, y)`

除法

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 被除数 | `number` | |
| `y` | 除数 | `number` | 可选 |

> 只传一个参数时，`x` 是除数；传两个参数时，`x` 是被除数。

返回值：`Decimal`

```javascript
 qiqi.math.div(10, 2).value //5
 // 等同于：
 qiqi.math.decimal(10).div(2).value //5
```

##### `abs(x)`

绝对值

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 取绝对值 | `number` | 可选 |

返回值：`Decimal`

```javascript
 qiqi.math.abs(-1).value //1
 // 等同于：
 qiqi.math.decimal(-1).abs().value //5
```

> 原文注释 `//5` 为笔误，应为 `//1`。

##### `random(dp)`

生成随机数

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `dp` | 小数位数 | `number` | 可选 |

返回值：`Decimal`

```javascript
 qiqi.math.random(10).value // '0.4117936847'
```

##### `round(x)`

返回与给出的数值表达式最接近的整数（四舍五入）

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 取整的数 | `number` | 可选 |

返回值：`Decimal`

```javascript
qiqi.math.round(4.4).value // 4
qiqi.math.round(4.7).value // 5
// 等同于
qiqi.math.decimal(4.7).round().value
```

##### `floor(x)`

返回小于等于其数值参数的最大整数。

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 取整的数 | `number` | 可选 |

返回值：`Decimal`

```javascript
qiqi.math.floor(4.7).value // 4 
// 等同于
qiqi.math.decimal(4.7).floor().value
```

##### `ceil(x)`

返回大于等于其数字参数的最小整数。

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 取整的数 | `number` | 可选 |

返回值：`Decimal`

```javascript
qiqi.math.ceil(4.1).value // 5
qiqi.math.ceil(4.7).value // 5
// 等同于
qiqi.math.ceil(4.7).floor().value
```

> 原文「等同于」一行写成 `qiqi.math.ceil(4.7).floor().value`（**在 Decimal 上调用 `floor`**），与上面的 `ceil` 语义不符，疑似笔误。

##### `toDp(x)`

> `toDecimalPlaces` —— 设置小数位精度

| 参数 | 说明 | 类型 | 必须 |
| --- | --- | --- | --- |
| `x` | 小数位数 | `number` | 必填 |
| `dp` | 最后一位向上向下取关系 | `number` | `0`：向上取整<br>`1`：向下取整<br>`4`：四舍五入（默认） |

返回值：`Decimal`

```javascript
qiqi.math.decimal(12.34567).toDp(2).value // 12.34

const y = qiqi.math.decimal(9876.56371);
y.toDP(3).value // 9876.564
y.toDP(1, 0).value // '9876.6'
y.toDP(1, 1).value //9876.5 
y.toDP(1, 1).value //9876.6
```

> **原文问题**：示例中方法名混用了 `toDp` 与 `toDP`（大小写不一致），且最后两行调用参数完全相同（`toDP(1, 1)`）但注释结果不同（`9876.5` 与 `9876.6`）。**文档未说明正确写法**；参数表把 `x` 与 `dp` 的顺序也写得与示例不同（示例中第一个参数是小数位数）。使用时建议以参数表为准：`toDp(x: 小数位数, dp?: 取整模式)`。

##### `qiqi.math` 使用注意（caution）

> - 所有的运算函数，返回的是一个 **`Decimal` 的包装对象**，这样可以做到链式调用，比如：

```javascript
qiqi.math.add(5, 3).sub(2).mul(2)
```

> 计算结果返回的是一个对象，**给 form 表单的表单项赋值的时候需要调用 `value` 属性转化成数值**：

```javascript
qiqi.math.add(1,2).value
```

> - 运算函数的**入参是数值**，传入 `Decimal` 对象是错误的：

```javascript
const math = qiqi.math;
math.add(1, 2).div(math.sub(2,1)) // ☠️ 错误写法， div方法入参必须是数值
math.add(1, 2).div(math.sub(2,1).value) // 👍 正确写法
```

> - 解构时**只能解构到 `math`，不能再往下解构**：

```javascript
const math = qiqi.math;
math.add(1, 2); // 👍 正确写法
const add = math.add; // ☠️ 使用错误
add(1, 2) // ❌ 会包this指针错误
```

---

#### 7.4 `qiqi.dayjs`

(来源: `summary__Global API__qiqi.dayjs.md`)

> dayjs 模块提供了和日期时间相关的一些方法。

| 方法 | 描述 |
| --- | --- |
| `add(date: Date, amount, unit?): Date` | 返回增加一定时间的新的 `Date` 对象。`add(new Date(), 1, 'year')` |
| `subtract(date: Date, amount, unit?): Date` | 返回减去一定时间的新的 `Date` 对象。`subtract(new Date(), 1, 'year')` |
| `startOf(date: Date, unit): Date` | 返回一个新的 `Date` 对象，并设置到一个时间的开始。`startOf(new Date(), 1, 'year')` |
| `endOf(date: Date, unit): Date` | 返回一个新的 `Date` 对象，并设置到一个时间的末尾。`endOf(new Date(), 1, 'year')` |
| `diff(d1: Date, d2: Date, unit?): number` | 返回指定单位下两个日期时间之间的差异。`diff(d1, d2, 'month')` |
| `daysInMonth(date: Date): number` | 获取当前月份包含的天数。 |
| `isBefore(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean` | （描述栏原文为空） |
| `isAfter(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean` | （描述栏原文为空） |
| `isSame(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean` | （描述栏原文为空） |
| `isBetween(d1: Date, d2: Date, unit: QUnitType = 'date'): boolean` | （描述栏原文为空） |
| `isToday(date: Date): boolean` | （描述栏原文为空） |

> **原文问题**：`startOf` / `endOf` 的签名写作 `(date: Date, unit): Date`（两个参数），但示例却写成 `startOf(new Date(), 1, 'year')`（三个参数）。**签名与示例不一致，文档未澄清。**
>
> `isBefore` 等比较方法的具体语义（是否包含边界、`unit` 的作用）**文档未说明**。

**支持的 `unit` 列表**：

| 单位 | 缩写 | 详情 |
| --- | --- | --- |
| `day` | `d` | 星期几（星期天 0，星期六 6） |
| `week` | `w` | Week of Year |
| `month` | `M` | 月份（一月 0，十二月 11） |
| `quarter` | `Q` | 季度 |
| `year` | `y` | Year |
| `hour` | `h` | Hour |
| `minute` | `m` | Minute |
| `second` | `s` | Second |
| `millisecond` | `ms` | Millisecond |

---

#### 7.5 `qiqi.sdk`

(来源: `summary__Global API__qiqi.sdk.md`)

> sdk 提供调用移动端设备能力的方法

##### sdk 汇总

| 类型 | api | 描述 | 平台支持（微信小程序 / 企业微信 / 钉钉 / 飞书） |
| --- | --- | --- | --- |
| 媒体类 | `chooseImages` | 选择图片 | 原文表格此列全部为空 |
| | `previewImages` | 预览图片 | 同上 |
| | `uploadImages` | 上传图片 | 同上 |
| | `chooseAndUploadImages` | 选择并上传图片 | 同上 |
| 位置 | `getLocation` | 获取定位 | 同上 |
| 设备 | `scanCode` | 扫码 | 同上 |

> **原文问题**：平台支持矩阵（微信小程序 / 企业微信 / 钉钉 / 飞书）在清洗后的 markdown 中**全部为空单元格**，即**平台支持情况文档未提供有效信息**。

**使用方式**：

```javascript
qiqi.sdk.[apiName](option):Promise<NativeSDKResult<T>>
```

所有 api 的返回如下结构的结果：

```typescript
type NativeSDKResult<T> = {
  errCode: string // 错误码
  errMessage: string // 错误信息
  data: T // 返回结果 T 不同的Api 返回不同的结果泛型
}
```

调用例子：

```javascript
async function upload(){
  const { errCode, errMessage, data } = await qiqi.sdk.chooseImages({
    ...
  })
  if(data){
    await qiqi.sdk.uploadImages({
      ...
    })
  }
  ...
}
```

##### 媒体 — `chooseImages(Object object)`

**功能描述**：从本地相册选择图片或使用相机拍照。

| 参数 | 说明 | 类型 | 默认值 | 必填 |
| --- | --- | --- | --- | --- |
| `count` | 最多可以选择的图片张数 | `number` | `9` | 否 |
| `sizeType` | 所选的图片的尺寸 | `Array<string>` | `['original','compressed']` | 否 |
| `sourceType` | 选择图片的来源 | `Array<string>` | `['album','camera']` | 否 |

`sizeType` 可用值：

- `original` 原图
- `compressed` 压缩图

`sourceType` 可用值：

- `album` 从相册选图
- `camera` 使用相机

> 由于我们使用的钉钉的 SDK 是比较早期的版本，`sizeType` 和 `sourceType` **在钉钉上不生效**。未来我们升级到新版的 SDK 支持此参数。

返回值：`Promise<NativeSDKResult<ChooseImageResult>>`

```typescript
type ChooseImageResult = {
  tempFilePaths: Array<string> // 图片的本地临时文件路径列表 (本地路径)
  files?: Array<File> // 文件列表 飞书和移动端浏览器上传 会返回files
}
```

例子：

```javascript
const { errCode, errMessage, data} = await qiqi.sdk.chooseImages({
  sourceType: ['camera'], // 只允许相机
})
```

##### 媒体 — `previewImages(Object object)`

**功能描述**：在新页面中全屏预览图片。预览的过程中用户可以进行保存图片、发送给朋友等操作。

| 参数 | 说明 | 类型 | 默认值 | 必填 |
| --- | --- | --- | --- | --- |
| `urls` | 需要预览的图片链接列表 | `Array<string>` | | 是 |
| `current` | 当前显示图片的链接 | `string` | `urls` 的第一张 | 否 |

返回值：`Promise<NativeSDKResult<boolean>>`

例子：

```javascript
const { errCode, errMessage, data} = await qiqi.sdk.previewImages({
  urls: [
    'https://img.500px.me/photo/125fe154e495795525293c5bf0dfa2043/17b6e927903c4c5f98c3ccc85bfbe9c7.jpg!p5',
    'https://img.500px.me/photo/125fe154e495795525293c5bf0dfa2043/02963964949b4f41a172c4e829a081b3.jpg!p5'
  ]
})
if(data){
  console.log('invoke success!')
}
```

##### 媒体 — `uploadImages(Object object)`

**功能描述**：将本地选择的图片上传到 **企企 S3 服务临时存储**，返回 file key。后续通过开发可以将文件从临时存储空间读取。

| 参数 | 说明 | 类型 | 默认值 | 必填 |
| --- | --- | --- | --- | --- |
| `filePaths` | 要上传文件资源的路径（本地路径） | `string[]` | | |
| `files` | 要上传文件资源的路径（本地路径） | `File[]` | | 是 |
| `expireTime` | 上传到 S3 过期时间 | `string` | `HOUR24` | 否 |
| `showProgress` | 是否显示上传进度 | `boolean` | `true` | 否 |

`expireTime` 可选值：

- `HOUR24`
- `HOUR48`

> 此参数传其他值**会报错**。

返回值：`Promise<NativeSDKResult<UploadImageResult[]>>`

```typescript
type UploadImageResult = {
  key:string // 上传的key 使用此key 可以下载上传的临时文件
  url:string // 文件地址
  name: string // 文件名称
  type: string // 类型
  size: number // 文件大小
  ext: string // 文件后缀
  tempFilePath: string // 本地文件地址
  headers: Record<string, string> // S3 上传的认证信息
  status: 'success' | 'fail' // 状态
}
```

例子：

```javascript
const { errCode, errMessage, data } = await qiqi.sdk.chooseImages({
  ...
})
if(data){
  const result = await qiqi.sdk.uploadImages({
    filePaths: data.tempFilePaths,
    files: data.files,
    showProgress: false // 不显示上传进度
  })
}
```

##### 媒体 — `chooseAndUploadImages(Object object)`

**功能描述**：选择文件直接上传，不需要再次调用 `uploadImages`。这个功能相当于将 `chooseImages` 和 `uploadImages` 整合起来。

| 参数 | 说明 | 类型 | 默认值 | 必填 |
| --- | --- | --- | --- | --- |
| `count` | 最多可以选择的图片张数 | `number` | `9` | 否 |
| `sizeType` | 所选的图片的尺寸 | `Array<string>` | `['original','compressed']` | 否 |
| `sourceType` | 选择图片的来源 | `Array<string>` | `['album','camera']` | 否 |
| `expireTime` | 上传到 S3 过期时间 | `string` | `HOUR24` | 否 |
| `showProgress` | 是否显示上传进度 | `boolean` | `true` | 否 |

返回值：`Promise<NativeSDKResult<UploadImageResult[]>>`

例子：

```javascript
const { errCode, errMessage, data } = await qiqi.sdk.chooseAndUploadImages({
  ...
})
```

##### 位置 — `getLocation(Object object)`

**功能描述**：获取当前的地理位置。

| 参数 | 说明 | 类型 | 默认值 | 必填 |
| --- | --- | --- | --- | --- |
| `type` | `wgs84` 返回 gps 坐标 | `string` | `wgs84` | 否 |

返回值：`Promise<NativeSDKResult<GetLocationResult>>`

```typescript
type GetLocationResult = {
  latitude: number // 纬度，范围为 -90~90，负数表示南纬
  longitude: number // 经度，范围为 -180~180，负数表示西经
}
```

例子：

```javascript
const { data } = await qiqi.sdk.getLocation({
  ...
})
```

##### 设备 — `scanCode(Object object)`

**功能描述**：调起客户端扫码界面进行扫码，支持条形码和二维码。

**参数**：暂时不需要提供参数。

返回值：`Promise<NativeSDKResult<ScanCodeResult>>`

```typescript
type ScanCodeResult = {
  resultStr: string
}
```

例子：

```javascript
const { data } = await qiqi.sdk.scanCode({
  ...
})
```

---

#### 7.6 `qiqi.runtime`

(来源: `summary__Global API__qiqi.runtime.md`)

详见 [5.5 节](#55-关于-tenantid--userid--currentorgid)。汇总如下。

##### 属性

| 属性 | 返回 | 说明 |
| --- | --- | --- |
| `qiqi.runtime.loginUser` | `Object` | 登录用户（字段见 [5.5 节](#55-关于-tenantid--userid--currentorgid)） |
| `qiqi.runtime.loginOrg` | `Object` | 用户登录组织（`id` / `code` / `name`） |
| `qiqi.runtime.businessDate` | `Date` | 用户登录日期 |
| `qiqi.runtime.device` | `string` | 当前脚本运行的设备环境 |

`qiqi.runtime.device` 取值：

- `web` — 桌面浏览器端
- `mobile` — 移动设备端（微信、企业微信、钉钉、飞书）

> **`qiqi.runtime` 下是否有方法？文档只列出了上述 4 个属性，未列出任何方法。**

---

#### 7.7 `qiqi.page`

(来源: `summary__Global API__qiqi.page.md`)

> page 模块提供跳转到指定界面的功能。

##### `openForm(options): Promise<boolean>`

打开单据卡片详情界面。

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `mode` | 模式（`View` 查看态、`Edit` 编辑态、`Create` 创建态） | `string` | - |
| `id` | 单据 id，对于查看态/编辑态**必传** | `string` | - |
| `entityName` | 业务对象的名称 | `string` | |
| `contextOrgId` | 使用组织 id，对于受管控档案**必传** | `string` | |
| `billTypeId` | 单据类型 id | `string` | |

```javascript
// 打开报销单查看态
qiqi.page.openForm({
  id: 'xxxx',
  mode: 'View',
  entityName: 'Reimburse'
});
```

##### `openReport(options): void`

打开报表界面。

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `groupId` | 报表分组 ID | `string` | - |
| `definitionId` | 报表定义 ID | `string` | - |
| `criterias` | 查询条件数组 | `array` | - |
| `entityName` | 业务对象名称（可选，没有 `entityName` 会有业务特殊扩展可能会走不到，查询没有问题，不强制要求） | `string` | - |

其中 `criterias` 数组中的每个对象包含：

| 参数 | 说明 | 类型 |
| --- | --- | --- |
| `operator` | 操作符 | `IEnumValue` |
| `fieldName` | 字段名称 | `string` |
| `fieldType` | 字段类型 | `string` |
| `value` | 字段值对象 | `object` |

`value` 对象属性：

| 参数 | 说明 | 类型 |
| --- | --- | --- |
| `values` | 值数组（多值时使用） | `array` |
| `value` | 单个值 | `any` |
| `from` | 范围查询起始值 | `any` |
| `to` | 范围查询结束值 | `any` |
| `unit` | 相对时间单位 | `string` |
| `offset` | 相对时间偏移量 | `number` |
| `length` | 相对时间长度 | `number` |

```javascript
// 打开报表
qiqi.page.openReport({
  groupId: 'financial_reports',
  definitionId: 'expense_summary',
  entityName: 'Expense'
});
```

##### `openVPage(options): void`

打开 VPage 界面。

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `pageId` | 页面 ID | `string` | - |
| `params` | 页面参数对象 | `Record<string, any>` | - |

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

---

#### 7.8 `qiqi.jsf`

(来源: `summary__Global API__qiqi.jsf.md`)

> jsf 模块提供了前端调用后端脚本的能力。

| 方法 | 描述 |
| --- | --- |
| `call(funcName: string, args: [any]): Promise<{status: string, data: any, message: string}>` | 调用指定名称的 jsf 后端函数。`call('test', [1,2])` |

> 原文返回类型写作 `Promise<{status: string, data: any, message: string>`（**缺少一个 `}`**），属原文笔误，此处按语义补全。

##### Demo

**后端脚本定义**：定义后端脚本类型为 `jsf`。新增脚本如下，脚本名为 `testjsf`：

```javascript
return async function (id) {
  var result = await query('ArContract',['id', 'name'],"id='"+id+"'")
  return JSON.stringify(result);
}
```

**前端脚本**：

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  console.log('form onload');
  const result = await qiqi.jsf.call('testjsf',[1]);
  console.log(result); 
};
```

> 可实现调用后端脚本功能。

> #### 注意不可直接调用后端 sdk 方法，如 `"query"`
> （即前端**不能**直接调用 `query(...)`，必须写在 jsf 后端脚本里由 `qiqi.jsf.call` 间接调用。）

**List API 中的实际用法**（来自 `List API__List API Reference__Howto.md`）：

```javascript
await qiqi.jsf.call('ReimburseApperoveUser', ids.map(id => ({
  id,
  csBaoXiaoDanDaiShenPiRen: userId,
  editFlag: 'update',
})))
```

---

#### 7.9 `qiqi.ui.dialog`

(来源: `summary__Global API__qiqi.ui__dialog.md`)

> 对话框将一个任务告知给用户，它承载了一些需要用户进行确认的关键信息或者多个任务。
>
> 对话框是模态窗体的一种类型，它通常在应用程序内容之前呈现，来提供一些关键信息，或者要求用户做出决策。对话框出现的时候会禁用应用程序的所有功能，只有被确认、被取消或已采取其他必要的操作时，对话框会从屏幕中消失。
>
> 对话框会带有目的性地打断工作流程，所以请您谨慎使用。

##### 警告框

`alert(options): Promise<boolean>`

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `options` | 提示内容 | `string ｜ object` | |

也可以对象的形式传递参数。`options` 对象属性如下：

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `title` | 标题 | `string` | - |
| `message` | 提示内容 | `string` | - |
| `confirmText` | 确定按钮文字 | `string` | `确认` |

##### 确认对话框

`confirm(options): Promise<boolean>`

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `options` | 提示内容 | `string ｜ object` | |

也可以对象的形式传递参数。`options` 对象属性如下：

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `title` | 标题 | `string` | - |
| `message` | 提示内容 | `string` | - |
| `confirmText` | 确定按钮文字 | `string` | `确认` |
| `cancelText` | 取消按钮文字 | `string` | `取消` |

> **列表文档与本文档的不一致**：`List API__Examples__button.md` 中使用的是 `qiqi.ui.dialog.confirm({ title, content })`，其中 **`content` 未在本文档的 options 中定义**。**文档未说明** `content` 是否为 `message` 的别名。使用 `message` 更稳妥。

---

#### 7.10 `qiqi.ui.message`

(来源: `summary__Global API__qiqi.ui__message.md`)

> message 模块提供了在页面全局展示操作反馈信息的方法。

| API | 说明 |
| --- | --- |
| `show(message: string, duration: number)` | 展示提示 |
| `showWarning(message: string, duration: number)` | 展示警告提示 |
| `showSuccess(message: string, duration: number)` | 展示成功提示 |
| `showError(message: string, duration: number)` | 展示错误提示 |
| `clearMessage()` | 清除所有的全局提示消息 |

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `message` | 提示内容 | `string` | - |
| `duration` | 自动关闭的延时，单位秒。默认为 3 | `number` | `3`；`showSuccess` 默认值为 `1.5` |

> **重要不一致**：`List API__Examples__button.md` 中使用的是 **`qiqi.ui.message.warning(...)` / `.success(...)` / `.error(...)`**，这三个方法名**与本文档定义的 `showWarning` / `showSuccess` / `showError` 不符**。这是文档内部的重要冲突。本文档（`summary__Global API__qiqi.ui__message.md`）是 message 模块的专门文档，其定义的四方法 + `clearMessage` 应视为权威；`button.md` 示例中的短名**可能**是别名，但**文档未说明**。建议的实际做法：先按 `showXxx` 编写，若运行报错再尝试短名，或向官方确认。

---

#### 7.11 `qiqi.ui.spinner`

(来源: `summary__Global API__qiqi.ui__spinner.md`)

> 用于页面的加载中或者工作中状态。

| API | 说明 |
| --- | --- |
| `show(message)` | 显示加载中状态。`message` 参数说明文档未给出 |
| `hide()` | 隐藏加载中状态 |

**推荐用法（`List API__Howto.md` 中的官方模式）**：用 `try ... finally` 保证异常时也能隐藏 spinner：

```javascript
const batchUpdate = async (ids, userId) => {
  try {
    qiqi.ui.spinner.show()
    await qiqi.jsf.call('ReimburseApperoveUser', ids.map(id => ({
      id,
      csBaoXiaoDanDaiShenPiRen: userId,
      editFlag: 'update',
    })))
  } finally {
    qiqi.ui.spinner.hide()
  }
}
```

---

#### 7.12 `qiqi.builder`（补充）

(来源: `summary__Global API__qiqi.builder__intro.md`)

> `qiqi.builder` 以编程的方式创建界面。

| 类型 | 名称 | 返回类型 | 说明 |
| --- | --- | --- | --- |
| 方法 | `createFormDialogBuilder(options)` | `FormDialogBuilder` | 创建对话框形式的表单构造器。 |

> **原文内部不一致**：正文写「通过 `qiqi.builder.createDialogFormBuilder()` 可以创建一个表单构造器」，但表格中登记的方法名是 **`createFormDialogBuilder`**。两者名称顺序不同（`createDialogFormBuilder` vs `createFormDialogBuilder`），**文档未说明哪个正确**。表格中的方法名 `createFormDialogBuilder` 出现于结构化 API 表，可视为更可信，但请以实测为准。
>
> `FormDialogBuilder` 的详细 API 有独立页面（`summary__Global API__qiqi.builder__Builder__FormDialogBuilder.md`），属于 **`qiqi.builder`** 主题，不在本文档（List API + Global API）范围内，此处仅登记入口。

---


### 8. 与表单脚本（Form API）的差异对照

(来源: `Form API__Form API Reference__Context__Execution Context.md`、`Form API__Form API Reference__Context__Page Context.md`、`summary__intro.md`、`summary__started.md`)

#### 8.1 创建方式对照

| 维度 | 表单脚本 | 列表脚本 |
| --- | --- | --- |
| 创建入口 | 对象配置 → **前端脚本** → **表单** 子页签 | 对象配置 → **前端脚本** → **列表** 子页签 |
| 运行时机选项 | **有 4 个**：新增或编辑 / 新增 / 编辑 / 查看 | 文档**未提及**列表脚本有运行时机选项（List intro 中只写了输入名称→创建脚本） |
| 发布 | 必须发布才生效 | 必须发布才生效（同） |
| 自动保存 | 每 5 秒；Ctrl/Cmd + S | 每 5 秒；Ctrl/Cmd + S（同） |
| 编译产物文件名 | `_js_client_api_form_<对象>`（列表为 `_js_client_api_list_<对象>`，表单命名按同规则推断，**表单文档未明确给出**） | `_js_client_api_list_<对象名称>` |
| 调试开关 | `window.__debug_jsf__ = true` | 同 |

#### 8.2 入口点对照

| 表单脚本入口点 | 列表脚本入口点 |
| --- | --- |
| `formOnLoad` | `listOnTableLoaded` |
| `fieldOnChanged` | — （无对应） |
| `subGridOnChanged` | — （无对应） |
| `subGridRowOnInit` | — （无对应） |
| `onSave` | — （无对应） |
| `formBeforeSave` / `formOnBeforeSave` | — （无对应） |
| `subGridRowBeforeDelete` / `subGridRowOnBeforeDelete` | — （无对应） |
| `subGridRowBeforeCopy` | — （无对应） |
| `sourceBillTypeOnSelected` / `sourceBillTypeSelect` | — （无对应） |
| — | `listOnTableDataChanged` |
| — | `listOnSelectedRowsChanged` |

`summary__started.md` 中的表单脚本入口点清单（原文）：

> | Script 入口点 | 描述 |
> | --- | --- |
> | `FormLoad` | 定义在页面完成加载或表单重置时执行的函数。支持 async 异步函数。 |
> | `FieldOnChanged` | 定义用户或客户端调用更改字段时执行的函数。 |
> | `SubGridChanged` | 定义在子表新增行，插入行或者删除行后执行的函数。 |
> | `SubGridRowOnInit` | 定义在子表行第一次初始化时候触发。 |
> | `OnSave` | 定义保存记录时执行的函数（在按下"提交" 或者 "保存" 按钮之后，但在提交表单之前）。支持 async 异步函数。 |

表单 `thisApp` 注册写法（原文）：

```javascript
thisApp.formOnLoad = async (ctx) => {
  ...
}

thisApp.fieldOnChanged = async(ctx) => {
  ...
}

thisApp.subGridOnChanged = async(ctx) => {
  ...
}

thisApp.subGridRowOnInit = async(ctx) => {
  ...
}

thisApp.onSave = async(ctx) => {
  ...
}
```

**列表脚本没有保存/校验类事件，因此无法做「提交前拦截」**。列表脚本的定位是**列表 UI 扩展**（加按钮、控状态、查数据、跳页面）。

#### 8.3 `ExecutionContext` 对照

| 方法 | 表单版返回 | 列表版返回 |
| --- | --- | --- |
| `getFormContext` | `FormContext` | — （列表**没有** `getFormContext`） |
| `getListContext` | — （表单纯文档中**没有**） | `ListContext` |
| `getPageContext` | `PageContext` | `PageContext`（列表版只文档化 `graphql`） |
| `getCurrentContext` | `CurrentContext` | `CurrentContext` |
| `getEventArgs` | `Object` | `Object` |
| `getSharedVariable` | `any` | `any` |
| `setSharedVariable` | `any` | （原文空白） |

表单版 `getCurrentContext` 返回值表：

| 事件 | 返回对象 |
| --- | --- |
| `formOnLoad` | `FormContext` |
| `fieldOnChanged` | `FieldChangedContext` |
| `subGridOnChanged` | `SubGridChangedContext` |
| `subGridRowOnFocused` | `SubGridRowFocusedContext` |
| `onSave` | `OnSaveContext` |

表单版 `getEventArgs` 返回值表：

| 事件 | 返回对象 |
| --- | --- |
| `formOnLoad` | `Object` 包括方法和属性：`disableAsyncTimeout()` |
| `fieldOnChanged` | 空对象 |
| `subGridOnChanged` | 空对象 |
| `subGridRowOnFocused` | 空对象 |
| `onSave` | `Object` 包括方法和属性：`disableAsyncTimeout()`、`cancel()` |

> **对比要点**：**表单**的 `getEventArgs()` 提供 `disableAsyncTimeout()`（取消异步超时）和 `cancel()`（取消保存）；**列表事件没有任何此类能力**（列表版只写「`Object`」）。

#### 8.4 表单 `PageContext` 的方法（列表可能共用）

(来源: `Form API__Form API Reference__Context__Page Context.md`)

表单版 `PageContext` 提供以下方法。**列表版 `PageContext` 文档未列出这些方法**，是否在列表页面可用**文档未说明**；如需在列表脚本中使用，请实测确认。

##### `getActionBar()`

> 通过这个方法获取表单页面的按钮区域。通过 `actionBar` 可以给页面加入自定义的动作按钮。
>
> 返回：`ActionBar`
>
> 目前，这个方法只针对 web 端表单和表单模式处于：`"create"`, `"edit"`, `"copy"` 时候有效，当表单处于 `"view"` 状态时候是无效的。

**`actionBar.addButton(...buttons)`**

参数：`ButtonOptions[]`

`ButtonOptions` 类型参数：

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `text` | `string` | 按钮的标签文本。 |
| `key` | `string` | 按钮的识别标识。 |
| `disabled` | `boolean` | 按钮可用状态。 |
| `visible` | `boolean` | 按钮可见状态。 |
| `onClick` | `Function` | 点击按钮的执行程序。 |
| `menuItems` | `MenuItem[]` | 按钮的菜单项。 |

`MenuItem` 类型参数：

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `text` | `string` | 菜单项的标签文本 |
| `disabled` | `boolean` | 菜单项可用状态 |
| `onClick` | `Function` | 点击菜单项的执行程序。 |

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;

  // 给表单页面增加一个有两个菜单项的按钮。
  // 第一个菜单项给子表增加行
  // 第二个菜单项清空子表的所有行
  ctx.getPageContext().getActionBar().addButton({
    key: 'clickMe',
    text: '点我',
    menuItems: [
      {
        text: 'Append Rows',
        onClick: () => {
          form.getSubGrid('receiptItems').appendRow(); // one
          form.getSubGrid('receiptItems').appendRow(); // two
        },
      },
      {
        text: 'Clear All Rows',
        onClick: () => {
          form.getSubGrid('receiptItems').removeAllRows(); // clear all rows
        }
      }
    ]
  })
}
```

**`actionBar.removeButton(key)`**

> 在增加的自定义按钮中，找到 `key` 对应的按钮并且删除。

参数：`key: string`

**`actionBar.disableButton(key, disabled)`**

> 在增加的自定义按钮中，找到 `key` 对应的按钮并且设置可用状态为 `disabled` 参数的值。

参数：`key: string`；`disabled: boolean`

##### `getToolBar()`

> 通过这个方法获可以给智元平台中增加的自定义按钮绑定点击事件，给设置隐藏显示
>
> 返回：`ToolBar`

| 方法 | 说明 | 参数 |
| --- | --- | --- |
| `toolbar.registerMenuOnClick(apiName, onClick)` | 给在智元平台中增加的表单右上区、左下区、右下区自定义按钮，注册 `onClick` 事件 | `apiName: string`；`onClick: Function` |
| `toolbar.registerSubGridOnClick(subgridName, apiName, onClick)` | 给在智元平台中增加的子表列表按钮，注册 `onClick` 事件 | `subgridName: string`；`apiName: string`；`onClick: Function` |
| `toolbar.registerSubGridRowOnClick(apiName, onClick)` | 给在智元平台中增加的子表行操作按钮，注册 `onClick` 事件 | `subgridName: string`；`apiName: string`；`onClick: Function`（原文参数表列出了 `subgridName`，但签名中没有） |
| `toolbar.setMenuVisible(apiName, visible)` | 给在智元平台中增加的表单右上区、左下区、右下区自定义按钮，设置隐藏显示 | `apiName: string`；`visible: boolean` |
| `toolbar.setSubGridVisible(subgridName, apiName, visible)` | 给在智元平台中增加的子表按钮，设置隐藏显示 | `subgridName: string`；`apiName: string`；`visible: boolean` |
| `toolbar.setSubGridRowVisible(subgridName, rowIndex, apiName, visible)` | 给在智元平台中增加的表单右上区、左下区、右下区自定义按钮，设置隐藏显示 | `subgridName: string`；`rowIndex: number`；`apiName: string`；`visible: boolean` |

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  ctx.getPageContext().getToolBar().registerMenuOnClick("csZidingyiAnniu", (event) => {
    console.log(event);
  })
}
```

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  ctx.getPageContext().getToolBar().registerSubGridOnClick("arContractSubjectMatterItems", "csZiDingYiAnNiu3", (event) => {
    console.log(event)
  });
}
```

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  ctx.getPageContext().getToolBar().registerSubGridRowOnClick("arContractSubjectMatterItems", "csZiDingYiAnNiu4", (event) => {
    console.log(event)
  });
}
```

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  ctx.getPageContext().getToolBar().setMenuVisible("csZiDingYiAnNiu4", false)
}
```

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  ctx.getPageContext().getToolBar().setSubGridVisible("arContractSubjectMatterItems","csZiDingYiAnNiu4", false)
}
```

```javascript
thisApp.formOnLoad = async (ctx) => {
  const form = ctx.getFormContext().form;
  // 给arContractSubjectMatterItems子表的第二行的csZiDingYiAnNiu4按钮隐藏
  ctx.getPageContext().getToolBar().setSubGridRowVisible("arContractSubjectMatterItems", 1, "csZiDingYiAnNiu4", false)
  // 给arContractSubjectMatterItems子表上所有的行的csZiDingYiAnNiu4按钮隐藏
  ctx.getPageContext().getToolBar().setSubGridVisible("arContractSubjectMatterItems", "csZiDingYiAnNiu4", false)
}
```

**对照结论**：表单侧通过 `getToolBar().registerXxxOnClick / setXxxVisible` **按 `apiName` 操作平台配置的按钮**；列表侧则通过 `getToolbar().getButton(key).registerOnClick(...)` **拿到按钮实例再注册**。列表**没有** `setMenuVisible` 之类的批量显隐接口，改为对 `Button.visible` 直接赋值。列表**没有** `getActionBar()` 的文档化等价物（`addButton` 直接挂在 `Toolbar` / `RowActionBar` 上）。

##### `getPassParams()`

> 通过这个方法可以获取通过 `eo.dialogs` 创建的表单页面中，调用方通过 `passParams` 传递的参数。

**仅表单版 `PageContext` 文档化**。列表版**未列出**。

---

### 9. 文档缺口与歧义清单

以下项目在官方文档中**缺失、含糊或自相矛盾**，使用前需实测确认。**本文档不对其做推测性补充。**

#### 9.1 缺失的文档

| 项目 | 状态 |
| --- | --- |
| `TableLoadedContext` | 在 `Execution Context` 表中登记，但**无独立文档页**，字段/方法**完全未知** |
| `SelectedRowsChangedContext` / `TableDataChangedContext` | 类型名与页面标题（`OnSelectedRowsChanged Context` / `OnTableDataChanged Context`）不一致；页面只列出 `selectedRows` / `rows` + `isRefresh` |
| `OnRowActionClick Context` / `OnToolbarActionClick Context` | 只有 `row` / `toggleValue` 两个字段；`toggleValue` 的用途与触发条件**未说明** |
| `ListRowNode.id` | **属性表中不存在**，但所有官方示例都使用 `row.masterRowNode.id` / `row.id` |
| `ListRowNode.billFullStatusObject` | **属性表中不存在**，但示例中使用 `row.billFullStatusObject.id` |
| `BillStatus` 枚举 | 全文档只出现一个值 `BillStatus.approving`，**完整取值清单未提供** |
| `ButtonOptions.icon` | 示例中使用（`icon: 'iconbianji'`），**定义表中不存在**；图标名取值规范未提供 |
| `ButtonOptions.disabled` / `visible` | 表单版有，列表版定义表中**没有**；但可通过 `Button` 实例设置 |
| 列表脚本的「运行时机」选项 | 表单有 4 个选项，列表**未提及**是否有 |
| 列表 `PageContext` 的完整方法集 | 列表页只文档化 `graphql`；`getActionBar` / `getToolBar` / `getPassParams` 是否可用**未知** |
| 列表事件的异步超时 / 中止机制 | 完全没有对应 `disableAsyncTimeout()` / `cancel()` 的说明 |
| `qiqi.sdk` 平台支持矩阵 | 微信小程序 / 企业微信 / 钉钉 / 飞书 四列**全部为空** |
| `qiqi.util.ceil` / `floor` 的真实示例 | 原文示例误复制了 `values` 的内容 |
| `qiqi.dayjs.isBefore` / `isAfter` / `isSame` / `isBetween` / `isToday` 的语义 | 描述栏为空 |

#### 9.2 文档内部矛盾

| 冲突点 | A 说法 | B 说法 | 建议 |
| --- | --- | --- | --- |
| 入口点名 | `listOnSelectedRowsChanged`（`Execution Context`、编译产物） | `listOnRowSelectedChanged`（`Examples__button.md` 两处） | 用 `listOnSelectedRowsChanged` |
| 行按钮上下文获取 | `clickCtx.getCurrentContext().row`（`registerOnClick` 示例） | `clickCtx.getCurrent().row`（`List Context`、`添加行按钮` 示例） | 用 `getCurrentContext()` |
| 行按钮实例获取 | `getRowButton(key, rowIndex)`（API 表） | `getButton(key, rowIndex)`（`根据行数据控制行按钮状态` 示例） | 优先 `getRowButton` |
| `RowActionBar.removeButton` 描述 | 文字写「设置对应按钮的可见状态」 | `Form API` 同名方法写「删除」 | 语义应为**删除**，List 描述文字有误 |
| message 方法名 | `show` / `showWarning` / `showSuccess` / `showError`（message 模块文档） | `warning` / `success` / `error`（`button.md` 示例） | 以模块文档为准，实测确认 |
| dialog 参数 | `{ title, message, ... }`（dialog 模块文档） | `{ title, content }`（`button.md` 示例） | 以模块文档的 `message` 为准 |
| `qiqi.builder` 工厂方法名 | `createDialogFormBuilder`（正文） | `createFormDialogBuilder`（API 表） | 以 API 表为准，实测确认 |
| `toDp` vs `toDP`；参数顺序 | 参数表 `toDp(x, dp)` | 示例混用 `toDp` / `toDP`，且顺序相反 | 实测确认 |
| `qiqi.math.startOf/endOf`（dayjs） | 签名 `(date, unit)` | 示例 `(new Date(), 1, 'year')` 三参数 | 实测确认 |
| 行按钮添加 | `addButton` 加在 `getRowActionBar()`（部分示例） | `addButton` 加在 `getToolbar()`（`添加行按钮`、`行按钮状态控制` 示例） | 用 `getRowActionBar()` |
| 列表的 actionBar | `Page Context` 示例用 `getListContext().getActionBar()` | `ListContext` API 表**无此方法** | 用 `list.getToolbar()` |

#### 9.3 已确认的原文笔误（在正文对应位置已标注）

1. `qiqi.format` 中 `"g"` / `"G"` 示例误写为 `"F"`。
2. `qiqi.format` 中 `"h"` 的第二个示例格式串应为 `"hh"`。
3. `qiqi.format` 中 `"#"` 说明符示例结尾用 `:` 而非 `;`。
4. `qiqi.math` 中 `abs` 示例注释 `//5` 应为 `//1`。
5. `qiqi.math` 中 `mul` 小节说明误写为「减法」。
6. `qiqi.math` 中 `ceil` 的「等同于」写成 `.floor()`。
7. `qiqi.util` 中 `isArray` 的描述误写为「是否是 Date 对象」。
8. `qiqi.util` 中 `ceil` / `floor` 的返回值描述误写为「返回对象属性的值的数组」（复制自 `values`）。
9. `qiqi.jsf` 中 `call` 返回类型缺少一个 `}`。
10. `qiqi.sdk` 中 `ChooseImageResult` / `UploadImageResult` 等类型定义缺失结尾分号（原文如此，属格式问题）。
11. `List API__Howto.md` 的 `Execution Context` 描述中保留了表单术语「表单或表单项」。
12. `List API__Models__RowActionBar.md` 的引言误复制了 `Toolbar` 的描述文字。
13. 列表 `Button`/`ButtonOptions` 表格中 `isSubGridModereadonly`、`pageNumberreadonly` 等为清洗时的粘连，原文有单元格分隔。

---

### 附录 A：快速上手模板

**在客户列表添加一个「批量导出」toolbar 按钮，并根据选中行启用/禁用：**

```javascript
// 1) 列表加载完成后添加按钮
thisApp.listOnTableLoaded = (ctx) => {
  ctx.getListContext().list.getToolbar().addButton({
    key: 'batch-export',
    text: '批量导出',
    onClick: async (clickCtx) => {
      const list = clickCtx.getListContext().list;
      const ids = Array.from(new Set(list.selectedRows.map(row => row.masterRowNode.id)));
      qiqi.ui.spinner.show();
      try {
        await qiqi.jsf.call('ExportCustomers', [{ ids }]);
        qiqi.ui.message.showSuccess('导出成功');
      } catch (e) {
        qiqi.ui.message.showError('导出失败：' + e.message);
      } finally {
        qiqi.ui.spinner.hide();
      }
    }
  });
};

// 2) 选中行变化时控制按钮可用性（必须在此事件中处理）
thisApp.listOnSelectedRowsChanged = (ctx) => {
  const list = ctx.getListContext().list;
  ctx.getListContext().runInAction(() => {
    list.getToolbar().getButton('batch-export').disabled = list.selectedRows.length === 0;
  });
};
```

**在行上加一个「审批」按钮，仅对审批中单据显示：**

```javascript
// 1) 添加行按钮
thisApp.listOnTableLoaded = (ctx) => {
  ctx.getListContext().list.getRowActionBar().addButton({
    key: 'approval',
    text: '审批',
    onClick: async (clickCtx) => {
      const row = clickCtx.getCurrentContext().row;
      const masterId = row.masterRowNode.id;
      await qiqi.jsf.call('ApproveBill', [{ id: masterId }]);
      clickCtx.getListContext().list.refresh();
    }
  });
};

// 2) 数据加载后按行数据控制显隐（必须在此事件中处理）
thisApp.listOnTableDataChanged = (ctx) => {
  const list = ctx.getListContext().list;
  const rowActionBar = list.getRowActionBar();
  ctx.getListContext().runInAction(() => {
    list.rows.forEach(row => {
      rowActionBar.getRowButton('approval', row.rowIndex).visible =
        row.billFullStatusObject.id === 'BillStatus.approving';
    });
  });
};
```

> 上面模板中 `qiqi.ui.message.showSuccess` / `showError` / `row.billFullStatusObject` 均按「模块文档优先」原则选取，但仍受 [9.1 节](#91-缺失的文档) 的缺口影响，上线前请实测。

---

### 附录 B：来源文件清单

| 主题 | 源文件（在线文档抽取件） |
| --- | --- |
| List API 介绍 | `List API__intro.md` |
| 调试 | `List API__List API Reference__Howto.md` |
| 事件 | `List API__List API Reference__Client-side Events__List OnTableLoaded.md`<br>`...__List OnTableDataChanged.md`<br>`...__List OnSelectedRowsChanged.md` |
| 上下文 | `List API__List API Reference__Context__Execution Context.md`<br>`...__List Context.md`<br>`...__Page Context.md`<br>`...__OnRowActionClick Context.md`<br>`...__OnSelectedRowsChanged Context.md`<br>`...__OnTableDataChanged Context.md`<br>`...__OnToolbarActionClick Context.md` |
| 模型 | `List API__List API Reference__Models__Button.md`<br>`...__ListNode.md`<br>`...__ListRowNode.md`<br>`...__RowActionBar.md`<br>`...__Toolbar.md` |
| 示例 | `List API__List API Reference__Examples__button.md` |
| 共享上下文 | `summary__intro.md`、`summary__started.md`、`summary__change-log.md`<br>`Form API__Form API Reference__Context__Execution Context.md`<br>`Form API__Form API Reference__Context__Page Context.md` |
| 全局模块 | `summary__Global API__qiqi.util.md`<br>`...__qiqi.format.md`<br>`...__qiqi.math.md`<br>`...__qiqi.dayjs.md`<br>`...__qiqi.sdk.md`<br>`...__qiqi.runtime.md`<br>`...__qiqi.page.md`<br>`...__qiqi.jsf.md`<br>`...__qiqi.ui__dialog.md`<br>`...__qiqi.ui__message.md`<br>`...__qiqi.ui__spinner.md`<br>`...__qiqi.builder__intro.md` |

---
