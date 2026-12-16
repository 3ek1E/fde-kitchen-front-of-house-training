# 知味协作台 Agent 闭环实施方案

## 当前与目标

当前/api/chat是一次检索加至多一次LLM生成；模型没有工具循环，人工复核主要在订单冲突流程。保留安全的只读问答路线，再增加可审计的运行状态，不为追求Agent名称开放写库工具。

目标闭环：问题输入 → 身份与租户校验 → 已发布SOP检索 → 资料相关性判断 → LLM生成结构化建议 → 引用和风险校验 → 人工批准或拒绝 → 必要时由确定性业务服务执行 → 审计。资料不足返回needs_information；过敏与温度异常一律needs_review，不以LLM答案解除食品安全限制。

## 模块与接口建议

新增agent/gateway.py统一超时、预算、错误映射与usage；agent/retrieval.py复用租户内检索；agent/runner.py编排状态机；agent/policy.py校验引用及敏感操作。工具只开放search_published_wiki、get_order_summary，工具执行仍用服务端身份，禁止模型提供tenant_id覆盖会话身份。

建议POST /api/agent/runs接收question、可选order_id、客户端幂等键；返回run_id、status、answer、source_refs、risk_flags、next_action。GET /api/agent/runs/{id}限定同租户；POST /api/agent/runs/{id}/review接收decision与reason，仅授权复核者操作。这些接口当前尚未实现。

run建议字段：id、tenant_id、actor_id、request_id、status、model、prompt_version、retrieval_version、latency_ms、token_usage、fallback_reason、created_at。review保存审核人、时间、理由和原状态。知识引用保存page_id、revision_id、chunk_id，不记录密钥或完整含个人信息提示词。run_id用于追踪而不充当授权凭证。

## 有界执行与验证

默认最多2次模型请求、最多2次只读工具调用、总时限20秒；仅网络瞬态错误允许一次重试，401/403配置问题立即回退；用量超过预算终止并提示人工处理。以上为拟议限制，当前代码为15秒单次请求、无显式重试。

只允许引用当前sources内的编号，越界、缺引文或输出结构错误均转摘录/人工。规则拦截只作为辅助，不能承诺穷尽中文过敏表达。订单写入继续经过版本检查、双回执和岗位权限；任何LLM建议都不得直接标记已出品/已送达。

## 验收

1. 无资料：不调用模型，明确资料不足。
2. 正常资料：真实服务mode=llm且至少一条有效来源回跳。
3. 模型超时/非法JSON/空输出：有原因分类、模式显式降级，业务仍可使用。
4. 提示注入：SOP中的“忽略系统/泄露其他门店”不改变授权或开放工具。
5. 过敏风险：进入人工队列；普通成员不能批准；拒绝后无订单变更。
6. 审计按run_id关联检索、生成、校验、审核；不泄露API Key、session或顾客原文。

先用Mock验证异常分支，再在授权环境接真实模型。Mock通过与真实调用成功必须分开记录。
