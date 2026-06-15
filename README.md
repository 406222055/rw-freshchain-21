# 社区团购供应链系统

`rw-freshchain` 是一个最小闭环的社区团购供应链全栈 WEB 应用，覆盖供应商供货、商品上架、团长开团、用户下单、仓库分拣和订单履约。

## 目录结构

```text
rw-freshchain/
├── backend/
│   ├── data.json
│   ├── schema.sql
│   └── server.js
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
└── README.md
```

## 启动方式

需要本机已安装 Node.js。

```bash
cd backend
node server.js
```

启动后访问：

- 前端页面：http://localhost:5178
- 后端接口：http://localhost:5178/api/summary

## 主要功能

- 供应商档案：维护供应商、联系人、供货品类和结算周期。
- 商品上架：维护商品、采购价、团购价、库存、供应商和上下架状态。
- 团长管理：维护社区团长、社区名称、联系电话和服务地址。
- 团购下单：选择团长与商品生成订单，自动扣减库存。
- 履约流转：订单支持从待分拣、已分拣、配送中到已签收的状态推进。
- 分拣看板：按商品汇总待处理订单数量，方便仓库备货。
- 经营概览：展示今日订单、销售额、待分拣数量、在售商品和库存预警。

---

## 下单主流程完整链路分析

### 一、前端：表单组织与参数提交

#### 1.1 表单结构

下单表单位于"订单"模块，由 [index.html](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/frontend/index.html#L98-L106) 中的 `#orderForm` 定义，包含以下固定字段：

| 字段 | 控件类型 | 是否必填 | 说明 |
|------|---------|---------|------|
| leaderId | `<select>` | 是 | 团长下拉，选项由 `state.leaders` 动态渲染 |
| customerName | `<input>` | 是 | 客户姓名 |
| customerPhone | `<input>` | 是 | 客户电话 |
| pickupTime | `<input>` | 是 | 提货时间 |

商品行（order items）通过"添加商品"按钮动态插入到 `#orderItems` 容器中，每行包含：

| 字段 | 控件类型 | 说明 |
|------|---------|------|
| productId | `<select class="order-product">` | 仅展示 `status === 'active'` 且 `stock > 0` 的商品 |
| quantity | `<input class="order-quantity" type="number" min="1">` | 默认值为 1 |

页面初始化时自动添加一行商品行（[script.js#L339](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/frontend/script.js#L339)），删除最后一行后会自动再补一行，保证表单中始终至少有一行。

#### 1.2 参数组装与提交

点击"提交订单"后，前端执行以下流程（[script.js#L298-L317](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/frontend/script.js#L298-L317)）：

1. **阻止默认提交**：`event.preventDefault()`
2. **组装 payload**：
   - `formPayload(form)` 提取表单固定字段（leaderId、customerName、customerPhone、pickupTime），**全部为字符串类型**（来自 `FormData`）
   - `collectOrderItems()` 遍历所有 `.order-line` 元素，提取 `{ productId: Number, quantity: Number }` 数组，**显式做了 `Number()` 转换**
   - 合并为 `{ ...formPayload, items: collectOrderItems() }`
3. **发送请求**：`POST /api/orders`，Content-Type 为 `application/json`
4. **成功处理**：重置表单、清空商品行、重新添加一行、调用 `loadData()` 刷新全局状态、弹出"订单已提交"提示
5. **失败处理**：捕获 `Error`，弹出后端返回的 `error.message`

最终发送的 JSON 结构示例：

```json
{
  "leaderId": "1",
  "customerName": "刘女士",
  "customerPhone": "13600000000",
  "pickupTime": "明日 18:00-20:00",
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 3, "quantity": 1 }
  ]
}
```

| 字段 | 路径 | 前端实际类型 | 说明 |
|------|------|------------|------|
| leaderId | payload.leaderId | String | 来自 `<select>` 的 value，FormData 原样返回 |
| customerName | payload.customerName | String | 来自 `<input>` 的 value |
| customerPhone | payload.customerPhone | String | 来自 `<input>` 的 value |
| pickupTime | payload.pickupTime | String | 来自 `<input>` 的 value |
| productId | payload.items[].productId | Number | `collectOrderItems` 中通过 `Number()` 显式转换 |
| quantity | payload.items[].quantity | Number | `collectOrderItems` 中通过 `Number()` 显式转换 |

> 后端在 `createOrder` 中对 `leaderId` 做 `Number(payload.leaderId)` 转换；而 `productId` 和 `quantity` 在前端已转为数字，后端直接使用。

---

### 二、后端：校验、库存扣减与订单写入

#### 2.1 请求入口

[server.js#L348-L354](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/backend/server.js#L348-L354) 中，`POST /api/orders` 的处理流程为：

```
readData() → parseBody(req) → createOrder(data, payload) → writeData(data) → sendJson(res, 201, order)
```

所有写操作共享同一模式：**先读全量数据 → 内存中修改 → 写回全量数据**。

#### 2.2 createOrder 执行步骤

[createOrder](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/backend/server.js#L203-L264) 是下单的核心函数，按以下顺序严格执行：

**第一步：必填字段校验**

```javascript
const missing = validateRequired(payload, ['leaderId', 'customerName', 'customerPhone', 'pickupTime']);
// 缺少任一字段 → throw Error("缺少字段：xxx")
```

`validateRequired` 对 `undefined`、`null`、空白字符串均视为缺失。

**第二步：订单行校验**

```javascript
if (!Array.isArray(payload.items) || payload.items.length === 0)
  // → throw Error("订单至少需要 1 个商品")
```

**第三步：团长关联校验**

```javascript
if (!data.leaders.some(leader => leader.id === leaderId))
  // → throw Error("团长不存在")
```

**第四步：逐行商品校验与库存检查**

遍历 `payload.items`，对每一行首先执行类型转换（与前文参数类型描述保持一致：前端已转为 Number，后端仍做防御性转换）：

```javascript
const productId = Number(item.productId);
const quantity = Number(item.quantity);
```

然后执行以下校验：

| 校验项 | 条件 | 异常信息 |
|--------|------|---------|
| 商品存在性 | `!product` | "订单中存在不可售商品" |
| 商品可售状态 | `product.status !== 'active'` | "订单中存在不可售商品" |
| 数量正整数 | `!Number.isInteger(quantity) \|\| quantity <= 0` | "商品数量必须是正整数" |
| 库存充足 | `product.stock < quantity` | "{商品名} 库存不足" |

校验通过后，将商品引用和单价暂存到 `orderItems` 数组。

> 关键细节：库存检查是**逐行校验**的。如果第 1 行通过但第 2 行库存不足，第 1 行的检查已通过但尚未扣减，此时直接抛出异常中断流程。

**第五步：库存扣减**

```javascript
orderItems.forEach(item => {
  item.product.stock -= item.quantity;
});
```

对**所有校验通过的商品行**一次性扣减库存。扣减操作直接修改内存中的 `data.products` 数组引用对象。

**第六步：订单对象构建**

- 计算每行 `subtotal = quantity × unitPrice`，保留两位小数
- 计算 `totalAmount` 为所有行 subtotal 之和
- 生成 `orderNo`：格式 `FC{yyyyMMdd}{id补零4位}`，如 `FC2026061500001`
- 初始 `status` 为 `"待分拣"`
- `items` 中只保存 `productId`、`quantity`、`unitPrice`、`subtotal`，不保存商品名称等冗余信息

**第七步：订单插入**

```javascript
data.orders.unshift(order);
```

使用 `unshift` 将新订单插入数组头部（最新的在前）。

**第八步：返回富化订单**

调用 `enrichOrder(order, data)` 将 `leaderName`、`community`、`address` 以及每行的 `productName`、`unit` 合并到返回对象中。

#### 2.3 执行顺序总结

```
字段校验 → 订单行校验 → 团长校验 → 逐行商品+库存校验 → 全量库存扣减 → 订单写入 → 数据持久化 → 返回
```

库存扣减**先于**订单写入执行，且两者在同一内存对象上操作；内存修改完成后，由一次 `writeData` 调用尝试将全量数据写回文件。需要注意，该文件写回操作**并不具备原子性**（详见第五节并发边界问题分析）。

---

### 三、异常场景的后端返回行为

所有异常均由 [handleApi](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/backend/server.js#L303-L368) 中的 `try-catch` 统一捕获，返回格式为：

```json
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{ "error": "具体错误信息" }
```

| 场景 | HTTP 状态码 | error 信息 |
|------|-----------|-----------|
| 缺少必填字段 | 400 | `"缺少字段：leaderId, customerName"` |
| items 为空或非数组 | 400 | `"订单至少需要 1 个商品"` |
| leaderId 对应的团长不存在 | 400 | `"团长不存在"` |
| 商品不存在或已下架 | 400 | `"订单中存在不可售商品"` |
| 数量非正整数 | 400 | `"商品数量必须是正整数"` |
| 库存不足 | 400 | `"{商品名} 库存不足"` |
| 接口路径不存在 | 404 | `"接口不存在"` |
| 静态文件路径越界 | 403 | `"禁止访问"` |
| JSON 解析失败 | 400 | `SyntaxError 原始信息` |
| 请求体超过 1MB | 连接中断 | 请求被 `req.destroy()` 强制关闭 |

**重要特征**：

- 当前实现**不区分业务异常与系统异常**，所有 `throw Error` 统一返回 400，没有 500 状态码
- 库存不足时，后端不做部分扣减——校验阶段任一行失败即中断，已通过的行也不会扣减
- 前端通过 `response.ok` 判断是否成功（非 2xx 即抛出），将 `payload.error` 展示为 toast

---

### 四、关键数据对象

#### 4.1 核心实体与关系

```
Supplier (1) ──→ (N) Product
Leader  (1) ──→ (N) Order   (1) ──→ (N) OrderItem ──→ Product
```

#### 4.2 各对象字段与初始化状态

**Supplier**（供应商）

| 字段 | 类型 | 来源 | 说明 |
|------|------|------|------|
| id | Number | `nextId(data.suppliers)` | 自增主键 |
| name | String | `payload.name` trim | 供应商名称 |
| contactName | String | `payload.contactName` trim | 联系人 |
| phone | String | `payload.phone` trim | 联系电话 |
| category | String | `payload.category` trim | 供货品类 |
| settlementCycle | String | `payload.settlementCycle` trim | 结算周期 |

**Product**（商品）

| 字段 | 类型 | 来源 | 说明 |
|------|------|------|------|
| id | Number | `nextId(data.products)` | 自增主键 |
| supplierId | Number | `Number(payload.supplierId)` | 关联供应商，创建时校验存在性 |
| name | String | trim | 商品名称 |
| category | String | trim | 品类 |
| unit | String | trim | 单位 |
| purchasePrice | Number | `Number()` | 采购价，校验非 NaN |
| salePrice | Number | `Number()` | 团购价，校验非 NaN |
| stock | Number | `Number()` | 当前库存，下单时直接减扣 |
| minStock | Number | `Number()` | 安全库存，仅用于前端预警展示 |
| status | String | 默认 `"active"` | 仅 `payload.status === 'inactive'` 时为 inactive |

**Leader**（团长）

| 字段 | 类型 | 来源 | 说明 |
|------|------|------|------|
| id | Number | `nextId(data.leaders)` | 自增主键 |
| name | String | trim | 团长姓名 |
| community | String | trim | 社区名称 |
| phone | String | trim | 联系电话 |
| address | String | trim | 自提地址 |

**Order**（订单）

| 字段 | 类型 | 来源 | 说明 |
|------|------|------|------|
| id | Number | `nextId(data.orders)` | 自增主键 |
| orderNo | String | `FC{date}{id}` | 单号，日期+序号 |
| leaderId | Number | `Number(payload.leaderId)` | 关联团长 |
| customerName | String | trim | 客户姓名 |
| customerPhone | String | trim | 客户电话 |
| pickupTime | String | trim | 提货时间 |
| status | String | 初始 `"待分拣"` | 流转状态 |
| totalAmount | Number | 行小计之和 | 保留两位小数 |
| createdAt | String | `new Date().toISOString()` | 创建时间 |
| items | Array | 见下方 | 订单明细 |

**OrderItem**（订单明细，嵌套在 Order.items 中）

| 字段 | 类型 | 来源 | 说明 |
|------|------|------|------|
| productId | Number | `product.id` | 关联商品 |
| quantity | Number | 用户提交 | 购买数量 |
| unitPrice | Number | `product.salePrice` | 下单时的团购价快照 |
| subtotal | Number | `quantity × unitPrice` | 行小计，保留两位小数 |

> 注意：订单中不保存商品名称和单位，展示时通过 `enrichOrder` 实时从 `data.products` 关联。如果商品被删除，`enrichOrder` 会回退到"未知商品"。

#### 4.3 订单状态流转

```
待分拣 → 已分拣 → 配送中 → 已签收
```

通过 `PATCH /api/orders/{id}/advance` 推进。`STATUS_FLOW` 数组定义了正向流转路径（[server.js#L10](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/backend/server.js#L10)），当前已签收的订单调用推进接口不做任何变更。已取消状态不在流转路径中，意味着已取消的订单无法通过推进接口恢复。

---

### 五、JSON 文件读写实现的并发边界问题

当前所有数据操作均基于 `data.json` 的"全量读取 → 内存修改 → 全量写回"模式（[readData](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/backend/server.js#L12-L14) / [writeData](file:///d:/project/work/work-r/rw-freshchain-代码理解-21/rw-freshchain-代码理解-21/backend/server.js#L16-L18)），在并发场景下存在以下边界问题：

#### 5.1 读写竞态（Lost Update）

```
请求 A: readData()  ──→  修改内存  ──→  writeData()
请求 B:        readData()  ──→  修改内存  ──→  writeData()
                                                    ↑ 覆盖 A 的写入
```

两个并发请求读取到同一份数据快照，各自在内存中修改后依次写回。**后写入者会覆盖先写入者的全部变更**，导致 A 的订单和库存扣减丢失。

#### 5.2 库存超卖

由于库存检查（`product.stock < quantity`）和库存扣减（`product.stock -= quantity`）之间没有互斥机制：

- 请求 A 读取库存为 5，需要 3 件，检查通过
- 请求 B 读取库存仍为 5（A 尚未写回），需要 4 件，检查通过
- A 扣减后写回库存 2
- B 扣减后写回库存 1
- 实际卖出 7 件，原始库存仅 5 件 → **超卖**

#### 5.3 ID 冲突

`nextId()` 基于 `Math.max(...items.map(item => Number(item.id))) + 1` 计算。两个并发请求读取相同的最大 ID，计算出相同的下一个 ID，写入后会产生重复 ID 的订单。

#### 5.4 非原子的写回操作

`writeData` 使用 `fs.writeFileSync`，在底层操作系统层面并非原子操作。如果进程在写入过程中崩溃：

- `JSON.stringify` 生成完整 JSON 字符串后一次性写入，但文件系统可能存在部分写入
- 如果写入中断，`data.json` 可能包含不完整的 JSON，导致后续 `readData()` 的 `JSON.parse` 抛出异常，**整个数据文件不可用**

#### 5.5 库存扣减与订单写入的一致性

在单次请求中，库存扣减和订单写入在同一内存对象上操作，最终由一次 `writeData` 写回，因此在**单请求内部**保持一致。但如果 `writeData` 失败（如磁盘满、权限问题），内存中的修改不会回滚——不过由于 `writeData` 失败会抛出异常被 `handleApi` 的 catch 捕获，返回 400 给前端，而文件内容保持不变，所以不会出现"库存扣了但订单没写"的情况。

#### 5.6 无事务隔离

商品上架（`createProduct`）、下单（`createOrder`）、状态推进（`advanceOrder`）等操作共享同一个 `data.json`，任何两个写操作并发都可能互相覆盖。Node.js 单线程特性保证同一时刻只有一个 JavaScript 代码在执行，但 `readData` → `writeData` 之间的异步间隙（如 `parseBody` 中的 `await`）允许其他请求插入执行：

```
请求 A: readData() → await parseBody() ← 异步让出
请求 B: readData() → 修改 → writeData() ← 完成写入
请求 A: → 继续修改（基于旧快照） → writeData() ← 覆盖 B 的写入
```

#### 5.7 并发问题总结

| 问题 | 触发条件 | 后果 |
|------|---------|------|
| 读写竞态 | 两个写操作并发 | 数据丢失 |
| 库存超卖 | 两个下单请求同时检查库存 | 卖出数量超过实际库存 |
| ID 冲突 | 两个创建请求同时计算 nextId | 重复 ID，数据覆盖 |
| 文件损坏 | 写入过程中进程崩溃 | JSON 解析失败，服务不可用 |
| 异步间隙竞态 | 写操作间存在 await | 旧快照覆盖新数据 |

---

### 六、现有局限分析

1. **持久化方案**：JSON 文件全量读写无法支持并发安全，不适合多用户同时操作的场景。`schema.sql` 中已设计关系型数据库表结构，可作为后续迁移参考。

2. **无用户认证**：所有接口无鉴权，任何人可调用全部 API。

3. **错误码粗糙**：业务异常与系统异常统一返回 400，前端无法根据状态码区分错误类型做差异化处理。

4. **商品删除风险**：订单不冗余商品名称，展示时实时关联。商品被删除后订单展示为"未知商品"，历史订单信息不完整。

5. **订单不可取消**：状态流转仅支持正向推进，没有取消和库存回退机制。

6. **无分页**：`GET /api/bootstrap` 一次返回全量数据，数据量增大后性能下降。

7. **无输入长度限制**：字符串字段仅做 trim，未限制最大长度，可能写入超长数据。

8. **价格精度**：使用 JavaScript 浮点数计算金额，存在精度风险（如 `0.1 + 0.2 !== 0.3`），当前通过 `toFixed(2)` 缓解但未根本解决。

9. **库存扣减无回退**：订单取消或退货时没有库存回补逻辑，库存一旦扣减不可逆。

10. **前端无防重提交**：点击"提交订单"后未禁用按钮，网络延迟时用户可能重复点击导致重复下单。

---

## 数据说明

演示数据保存在 `backend/data.json`。首次启动时如果文件不存在，服务会自动写入一份初始化数据。

`backend/schema.sql` 提供了对应的关系型数据库建表脚本，包含供应商、商品、团长、订单和订单明细等核心实体。

## 注意事项

- 当前版本使用 Node 原生能力实现，不依赖第三方包。
- 数据通过 JSON 文件持久化，适合演示和任务评审，不建议直接用于生产环境。
- 前端和接口由同一个服务提供，避免额外配置跨域。
