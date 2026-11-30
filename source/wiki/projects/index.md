---
title: 我的项目
collection:
  profile: wiki
  id: projects
updated: 2026-11-30 08:00:00
description: "这里收录我做过的代表性项目，包含项目背景、我的角色与技术实现，持续补充中。 提示这是项目文档的起始页，后续可以把每个项目拆成单独页面，在左侧目录树中组织阅读顺序。"
---

<h2 id="checkin">Check-in Skills · 签到 Agent 技能</h2>

一套遵循 [Agent Skills](https://code.claude.com/docs/en/skills) 规范的签到技能包：装进 Claude Code / WorkBuddy 等 Agent 后，用一句自然语言就能完成每日签到——「帮我把 Trae 的积分领一下」「看看今天签了没」。脚本直接读取本机客户端落盘的登录态调用官方签到接口，不模拟点击、不需要开着客户端。

-   **自然语言触发**：SKILL.md 声明触发词，Agent 识别「签到 / 领积分 / 打卡 / 签了没」等意图后自动调用
-   **限流友好**：Trae 接口高峰返回 9074 时按 7s → 16s → 25s 递增重试，整轮 30~90 秒自动完成
-   **幂等安全**：重复执行不会重复领取；WorkBuddy token 不足 2 天自动续期，长期免登录
-   **凭据本地化**：账号 token 只存本机 accounts.json，.gitignore 全量拦截，永不入库

{% note color:cyan 我的角色 独立完成脚本与技能封装：登录态捕获与解密、官方接口调用、限流重试策略、SKILL.md 触发词设计与双环境（Claude / WorkBuddy）适配。 %} {% note color:purple 技术栈 Python · requests / pycryptodome · Agent Skills 规范 · GitHub Actions 仓库托管 %}

开源地址：[github.com/john-1217/check\_in\_skills](https://github.com/john-1217/check_in_skills)　·　Windows 完整版（计划任务 + 切号 + 邮件日报）：[edrin09/checkin](https://github.com/edrin09/checkin)

<h2 id="tcg">Test Case Generator · 用例生成智能体</h2>

一个把「读需求、写用例、整理 Excel」自动化掉的开源平台：上传需求文档，LangGraph 工作流自动完成需求分析、测试策略、用例生成和覆盖总结，产出结构化 Markdown 用例表与 Excel 文件。

-   **四阶段工作流**：需求分析 → 测试策略 → 用例生成 → 覆盖总结，每阶段产物独立可审计
-   **人机澄清（HITL）**：需求信息不足时进入待澄清状态，补充说明后继续，而不是硬编用例
-   **知识库 RAG**：业务规则文档向量化后按需求模块检索注入，附检索测试页验证知识质量（BM25 + LLM 引用溯源）
-   **多模型接入**：OpenAI / Gemini / DeepSeek / Kimi / OpenRouter，界面化配置与连接测试

{% note color:cyan 我的角色 独立完成架构设计与全部开发：LangGraph 工作流编排、文档解析、知识库检索、Vue 3 管理界面与 Docker 部署。 %} {% note color:purple 技术栈 FastAPI · LangGraph · ChromaDB · Vue 3 + Element Plus · LangSmith 可观测 · Docker %}

开源地址：[github.com/john-1217/test\_case\_generator](https://github.com/john-1217/test_case_generator)　·　设计思路见文章 [《用例生成智能体：从需求文档到测试用例的开源实践》](/posts/introducing-test-case-generator/)
