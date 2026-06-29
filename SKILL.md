---
name: low-stock-auto-alert
description: Use this skill when an ecommerce operator needs to plan or check 低库存自动预警 using n8n as the reference platform. This skill produces practical workflow plans, templates, checklists, and human review points. It does not claim one-click automation unless the required accounts, integrations, permissions, and business rules are already available.
---

# 低库存自动预警

## 作用

基于 n8n 规划库存定时检查、低库存判断、补货提醒和重复预警控制，生成低库存自动预警方案。

## 适用场景

- 电商运营需要把重复流程整理成可执行方案。
- 需要先明确触发条件、输入字段、输出结果和异常处理。
- 需要给 AI、运营人员或后续自动化配置一个统一口径。

## 不适用场景

不替代真实库存盘点，不自动下采购单，不直接修改库存数量。

## 输入

- 业务流程说明。
- 数据来源或消息渠道。
- 需要处理的字段。
- 通知对象、客服团队或负责人。
- 异常情况和人工审核规则。

## 输出

- 低库存预警流程图
- 库存字段与阈值表
- 补货提醒消息模板
- 重复预警控制规则
- 异常库存处理规则
- 测试用例清单

## 执行流程

1. 确认库存数据来源，例如电商后台 API、数据库、表格或库存导出文件。
2. 定义检查频率，例如每小时、每天或工作日固定时间。
3. 整理 SKU、可售库存、安全库存、在途库存和补货周期。
4. 设置低库存判断规则，区分缺货、临近缺货和库存异常。
5. 设计提醒对象和渠道，例如运营、采购、仓库负责人。
6. 设置重复预警控制，避免同一 SKU 频繁刷屏。
7. 输出 n8n 节点流程、提醒模板和上线检查清单。

## Prompt 模板

```text
你是电商工作流配置助手。请根据我提供的 SKU、库存数据来源、安全库存阈值和通知渠道，设计一套 n8n 低库存自动预警流程。

输入资料：
【粘贴订单、库存、渠道、客服样例、通知对象、业务规则或现有流程】

请输出：
1. 流程总览
2. 输入字段表
3. 规则配置表
4. 模板或消息内容
5. 异常处理规则
6. 人工审核点
7. 上线测试清单

要求：
- 不要虚构输入中没有的事实。
- 不要承诺一键自动执行。
- 不确定的信息标记为待确认。
- 输出用 Markdown 表格。
```

## 质量标准

- 阈值规则有业务依据。
- 同一 SKU 不会在短时间重复提醒。
- 缺货、临近缺货、负库存等异常分开处理。
- 通知对象和处理动作明确。
- 不会自动改库存或自动采购。

## 人工审核点

- 影响客户体验、金额、订单状态、库存准确性或品牌承诺的节点必须人工确认。
- 第三方账号权限、接口权限和消息发送范围必须人工确认。

## 使用 references

- 来源和边界：`references/source-and-scope.md`。
- 执行步骤：`references/usage-guide.md`。
- 发布前审核：`references/quality-checklist.md`。
