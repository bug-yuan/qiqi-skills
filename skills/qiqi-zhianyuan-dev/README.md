# qiqi-zhianyuan-dev

智元平台（企企低代码扩展平台）**脚本开发与排查**技能。

面向开发者：写前端脚本（Form / List / VPage / `qiqi.builder`）、写后端脚本（JSF）、
排查「脚本不生效／报错／行为与文档不符」。

## 结构

```
qiqi-zhianyuan-dev/
├─ SKILL.md                  ← 常驻：路由 + 铁律 + 决策树 + 挂载点 + A级冲突 + 陷阱
├─ notes.md                  ← 按需：三方分工、实测路径、已知限制
├─ references/               ← 按需：API 契约（9 份切片 + 1 份手写件）
│  ├─ methodology.md         §0 + §4   开发方法论、决策树、25 陷阱
│  ├─ platform-config.md     §1–§3     平台定位、配置模型、迭代
│  ├─ form-api.md            §5        Form API（表单前端脚本）
│  ├─ list-api.md            §6        List API（列表前端脚本）
│  ├─ global-api.md          §7        Global API `qiqi.*`
│  ├─ jsf-backend.md         §8        JSF 后端函数（含 §8.4 明细对象禁令、§8.5.1 @backend/、§8.6.1 聚合查询 group by）
│  ├─ vpage-builder.md       §9        VPage API 与 qiqi.builder
│  ├─ risk-control.md        §10       A/B/C 级缺口 + 交付前检查清单
│  ├─ sources.md             §11       来源与证据溯源
│  └─ restapi-endpoints.md   ✍️ 手写    脚本内 `restapi` 请求载荷与自查顺序（端点清单见乐享 `[PL-311]`）
├─ slices.manifest           ← 追溯：各切片对应的源文档行区间与生成时 sha256
```

本仓**不含构建链路**（生成器、校验脚本、源文档指针均已移除）：`npx skills add` 复制到的就是最终内容。

## 来源与修订

`references/` 下 **10 份**文件都是**仓内静态文件，可直接编辑**。本仓已移除生成器、校验脚本与
源文档指针，安装方拿到即最终内容，不需要任何构建步骤；发现条目过期时，按
`references/sources.md` §11.2 的在线文档 URL 核对原页后直接改对应文件。

### 来源区分

- **9 份逐字快照**：源自《智元平台开发说明文档》（10,829 行），头部记录原始行区间与生成时 sha256；
  若与在线文档不符，按 `references/sources.md` §11.2 核对后**直接改本文件**。
- **1 份手写件** `restapi-endpoints.md`：只收 `restapi` 的请求载荷与自查顺序（素材件 `企企restapi.xlsx` + §8.7 签名）；
  **端点清单与 `appName` 以乐享 `[PL-311]` 为准**，本仓不复述。

源文档与抓取素材**不在本仓内**，也不随技能分发；需要原文时查在线文档 URL。

## 内容状态

10 份参考件在抽取时已逐份与源文档核对；此后如有修订以文件正文为准（头部 sha256 仅记录生成时状态）。

## 权威边界（重要）

| 问题 | 去哪儿 |
| --- | --- |
| API 契约、开发方法论 | **本技能** |
| 产品定义（字段类型、预置规则、哪年上线） | `qiqi-product-knowledge`（乐享 v2） |
| 当前租户事实（是否开通、脚本实际内容、编译产物） | `qw` CLI 实测（配置定义用 `qw find` / `qw read`，运行态数据用 `qw data`） |
| 把脚本直接部署到租户（新建 / 更新 / 发布） | 本技能 `notes.md` §2.7：`qw change` + `script.upsert` + `lifecycle: PUBLISH`（`qw 0.1.5` 实测） |

冲突裁决：**实测 > 客开内部文档 🔒 > 在线文档 + 知识库（取较晚者）**。

引用契约时必须带证据等级标注（⚠️ 矛盾 / 🕳️ 缺口 / 🔬 待实测 / 📌 租户实测 / 🔒 客开内部），
否则会把「文档矛盾」当成「确定答案」。
