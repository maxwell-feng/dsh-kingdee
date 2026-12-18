---
name: kingdee-bos
description: >-
  金蝶云·星空（Kingdee Cloud Starry Sky）业务对象二次开发指导：字段与枚举、单据状态约定，
  以及 WebAPI 数据层与平台插件层的边界。
whenToUse: >-
  当任务涉及用 dsh-kingdee 查询、创建、保存、提交或审核金蝶云·星空单据、基础资料，
  或需要理解字段、枚举与状态约定时加载。
---

# Kingdee BOS 二次开发（kingdee-bos）

本技能提供 **dsh-kingdee** 0.26.0 的领域知识，用于通过 `kingdee_*` 工具做数据层二次开发。工具参数见仓库根目录下的 `docs/USAGE.zh.md`，安装与配置见 `README.zh.md` 和 `docs/CONFIG.zh.md`。

## 常用 FormId

以下只是示例，具体以账套为准：销售订单 `SAL_SaleOrder`、采购订单 `PUR_PurchaseOrder`、销售出库单 `SAL_OutStock`、销售发票 `SAL_SaleInvoice`；物料 `BD_MATERIAL`、客户 `BD_Customer`、供应商 `BD_Supplier`。可用 `kingdee_query` 在开发环境确认准确 FormId。

## 关键字段与枚举

- **FDocumentStatus**（单据状态）：`Z` 暂存，`A` 创建（已保存），`B` 审核中（已提交），`C` 已审核，`D` 重新审核。部分单据另有 `E` 作废，或使用单独的作废状态字段。
- **单据编号**：`FBillNo`；**内码**：`FID`。
- **物料**：`FMaterialId`（内码引用）、`FMaterialId.FNumber`（编码）；**客户、供应商**：`FCustId`、`FSupplierId`。
- **组织**：`FUseOrgId`（使用组织）。业务对象常按组织、单据类型隔离。
- **计量单位**：`FUnitId`；**仓库**：`FStockId`。
- **金额、数量**：通常带 `F` 前缀（`FALLAMOUNTFOR`、`FQty` 等），注意精度与舍入。

以上为通用约定。具体字段须用 `kingdee_query` 在目标账套核对，不要凭记忆硬编码。

## 单据状态与常用操作

状态值按 `Z`（暂存）、`A`（创建）、`B`（审核中）、`C`（已审核）、`D`（重新审核）排列。实际流转由账套的单据类型配置决定，操作前先查当前 `FDocumentStatus`。

- **提交**：把已保存的单据送入审核流程，对应 `kingdee_submit`。
- **审核**：审核已提交的单据，对应 `kingdee_audit`。审核后多数单据不能直接编辑或删除。
- **反审核**：把已审核单据退回可编辑状态，对应 `kingdee_unaudit`。有下游单据引用时可能被拒。
- **反提交**：撤回已提交、仍在审核中的单据，对应 `kingdee_unsubmit`。
- **删除草稿**：删除 `Z`（暂存）状态的记录，对应 `kingdee_delete_draft`。不要与 `kingdee_delete` 混淆；普通删除通常需要先反审核或反提交。
- `kingdee_save` 的 `interaction: true` 会跳过平台表单插件校验，慎用。批量保存用 `kingdee_batch_save`；结构化查询优先用 `kingdee_query_business_data`。

## 查询与分页（V9.1）

- **稳定分页**：同时给 `orderString`、`limit`、`startRow`。`orderString` 要包含能唯一确定排序的字段（如 `FModifyDate ASC`、`FBillNo ASC`）；不排序会跳行或重复行。
- **判断末页**：返回行数小于 `limit` 即到末页，不要依赖总行数。
- **单页行数**：未指定 `limit` 时请设安全上限（社区经验约 2000 行/页，官方未公布硬上限）。不要用 `topCount` 做分页。
- **增量同步**：用 `filter` 按修改时间筛选（如 `FModifyDate >= '...'`），比大偏移分页更稳。
- **FieldKeys 必须真实存在**：不存在的字段标识会导致整次调用失败，而不是该字段为空。先用 `kingdee_query` 小样本核对。
- **权限**：V9.1 收紧了 WebAPI 外部用户权限；缺权限时可能返回空结果而不是报错。查询意外为空时，先确认集成用户对该 `FormId` 的查询权限。

## 幂等与重试（V9.1）

- 不要把超时后的保存请求直接重发。重发前先用 `kingdee_query` 按单据编号回查；`FBillNo` 加上分录序号可作业务幂等键。
- WebAPI 限流支持白名单。请加入调用方出口 IP，并对限流、超时使用指数退避加抖动重试，不要假定固定 QPS。
- 服务端会记录 WebAPI 请求报文日志。条件允许时优先用 `app`（第三方应用）模式，减少明文口令进入报文。
- 从 `9.1.0.20250807` 起，`Delete` 返回的 `SuccessEntitys[].Number` 可以直接信任，无需用 `Id` 反查。

## 二开流程

1. 用 `kingdee_query` 核对目标单据或基础资料的 FormId 与字段。
2. 构造 `data`，用 `kingdee_save` 创建或更新记录，读取返回的 `Id`、`Number`。
3. 用 `kingdee_submit` 提交，用 `kingdee_audit` 审核。
4. 用 `kingdee_invoke` 调用自建 BOS 服务，完成平台插件层逻辑（如校验、回写、触发流程）。`serviceName` 传账套真实的 stub 路径，格式为 `{命名空间}.{类名}.{方法},{组件名}`，例如 `GetCust.GetCust.ExecuteService,GetCust`。
5. 用 `kingdee_query` 回查结果。

> 自定义 BOS 服务需继承 `AbstractWebApiBusinessService`，构造函数接收 `KDServiceContext`。DLL 部署到 `WebSite\bin` 后重启 IIS。服务收到的业务参数就是 `payload`。

## 平台插件层边界

- **WebAPI 覆盖**：数据读写、字段和单据操作、调用 BOS 自定义服务。
- **WebAPI 不覆盖**：表单或列表上的 C# 服务端插件、界面布局、后台事件。这些需要在金蝶 BOS 集成开发环境中编译，并把 DLL 上传到服务器，`kingdee_*` 工具无法触达。
- **衔接方式**：平台插件层的效果一般通过自定义服务（`kingdee_invoke`）或表单、数据结果（`kingdee_query`、`kingdee_save`）对接数据层。

## 常见错误

- `IsSuccess=false` 且 `Message` 提示缺少字段或数据：补全必填字段，核对 `FormId` 和字段名。
- 认证失败：检查 `acctId`、用户名密码（`user`）或 `appId`、`appSecret` 加集成用户名（`app`），确认 WebAPI 已启用、账号未锁定。
- **2022-11-29 之后开通、产品版本 V8.1+ 的公有云租户**：金蝶不再接受账号密码登录，必须改用 `app`（第三方系统登录授权）模式，并先把调用方出口 IP 加入「第三方系统登录授权」白名单。
- 查询返回空集但应有数据：先查权限（V9.1 无权限可能表现为空结果），再查 `filter` 与 `FieldKeys`。
- 单据状态不允许该操作：检查 `FDocumentStatus` 和当前单据类型允许的操作。
- 保存或提交超时后不要盲目重发：先按单据编号回查是否已落库。

具体字段或校验报错，优先用 `kingdee_query` 在目标账套核对，不要凭常识猜测。
