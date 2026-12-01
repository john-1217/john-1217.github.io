---
title: Check-in Skills · 签到 Agent 技能
collection:
  profile: wiki
  id: checkin-skills
updated: 2026-11-30 08:00:00
description: "把每日签到封装成 Agent 技能：自然语言触发，读取本机登录态调用官方签到接口，限流自动重试、幂等安全、凭据全部留在本机。"
---

一套遵循 [Agent Skills](https://code.claude.com/docs/en/skills) 规范的签到技能包：装进 Claude Code / WorkBuddy 等 Agent 后，用一句自然语言就能完成每日签到——「帮我把 Trae 的积分领一下」「看看今天签了没」。脚本直接读取本机客户端落盘的登录态调用官方签到接口，不模拟点击、不需要开着客户端。

-   **自然语言触发**：SKILL.md 声明触发词，Agent 识别「签到 / 领积分 / 打卡 / 签了没」等意图后自动调用
-   **限流友好**：Trae 接口高峰返回 9074 时按 7s → 16s → 25s 递增重试，整轮 30~90 秒自动完成
-   **幂等安全**：重复执行不会重复领取；WorkBuddy token 不足 2 天自动续期，长期免登录
-   **凭据本地化**：账号 token 只存本机 accounts.json，.gitignore 全量拦截，永不入库

{% note color:cyan 我的角色 独立完成脚本与技能封装：登录态捕获与解密、官方接口调用、限流重试策略、SKILL.md 触发词设计与双环境（Claude / WorkBuddy）适配。 %} {% note color:purple 技术栈 Python · requests / pycryptodome · Agent Skills 规范 · GitHub 仓库托管 %}

开源地址：[github.com/john-1217/check\_in\_skills](https://github.com/john-1217/check_in_skills)　·　Windows 完整版（计划任务 + 切号 + 邮件日报）：[edrin09/checkin](https://github.com/edrin09/checkin)
