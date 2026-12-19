# 赛博鸡蛋 Cyber Eggs

**AI 代领免费资源防翻车手册**
**A field guide for AI agents claiming free-tier benefits without breaking the claim**

[![Version](https://img.shields.io/badge/version-1.0.1-blue)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## 这是什么 / What is this

一个给 AI Agent 用的 Skill（`SKILL.md`），教它如何帮用户领取账号权益——免费算力、API 额度、云服务试用、积分奖励——而不翻车。

A Skill (`SKILL.md`) for AI agents: how to claim account benefits for a user — free compute, API credits, cloud trials, point rewards — without breaking the claim halfway.

## 它解决什么问题 / Problems it solves

让 AI 帮你领免费资源时，常见的坑：

- 授权确认按钮点了两次，授权状态作废，领取失败
- 登录方式选错被记住，每次自动跳错页面，邮箱密码框一直空着
- 验证码发到了预填的别人邮箱
- 登录窗口过期，权益没领完
- 领了一项就汇报全部到账，其实另一项根本没核对

Common failure modes when an agent claims free resources for you:

- Clicking an authorization confirm button twice invalidates the auth state and kills a claim that was already working
- A wrong sign-in method gets saved and auto-applied, sending the browser to the wrong provider page every time
- Verification codes sent to a prefilled email address that belongs to someone else
- Login windows expiring unused while benefits remain unclaimed
- Reporting everything as claimed after one success, while other benefits were never verified

## 核心规范 / Core rules

1. **领取前先摸清** — 每项权益单独列：入口、截止日期、到账证据。登录前先讲清哪些步骤必须用户本人做。
   **Map the whole claim first** — list every benefit separately with its claim route, deadline, and proof of arrival; name user-only steps before login.
2. **一次性步骤只点一次** — 授权确认点一次就等跳转，提前警告，不事后补救。
   **One-time steps exactly once** — click confirm once and wait for the redirect; warn before the button, not after a failure.
3. **登录卡防坑** — 提前说明选哪种登录方式；选错了发新卡覆盖，不要重试同一张。
   **Mind the login card** — name the exact sign-in method up front; fix a wrong saved choice with a fresh card, never a retry loop.
4. **窗口别过期** — 同一次登录批量领完所有权益；过期了明确报告领了什么、还差什么。
   **Don't let the window expire** — batch every benefit into one login session; if it expires, report claimed vs. unverified plainly.
5. **逐项验收到账** — 已领、待确认、未核对分开报告，每项有自己的证据。
   **Verify each benefit on its own evidence** — report claimed, pending, and unverified as three distinct states.

## 使用方法 / Usage

把 `cyber-eggs/SKILL.md` 放进你的 Agent 的 skills 目录即可。兼容 Muse 及其他支持 `SKILL.md` 格式的 Agent。

Drop `cyber-eggs/SKILL.md` into your agent's skills directory. Compatible with Muse and other agents that support the `SKILL.md` format.

## 原则 / Principles

- 只用用户自己的账号，走官方入口 / User's own account only, official entry points only
- 不绑卡、不购买、不绕规则 / No card binding, no purchases, no rule bypassing
- 人机验证由用户本人完成 / CAPTCHAs and sliders are done by the user personally
- 每一项权益单独验收到账 / Every benefit verified separately

## 版本 / Versions

当前版本 **v1.0.1**（2026-12-19）。完整历史见 [CHANGELOG.md](CHANGELOG.md)。

### v1.0.1 更新内容
- 新增：遇到人机验证/滑块/短信/人脸等过不了的验证，立即停下弹提示叫用户本人过，不硬闯不绕过
- 等待时保持页面不动，刷新会让验证作废
- 用户可能看不到主聊天时，用备用通道（如微信机器人）叫人

### v1.0.0 更新内容
- 首个公开版本：领取前摸清、一次性步骤只点一次、登录卡防坑、窗口时效管理、逐项验收到账

Current version **v1.0.1** (2026-12-19). Full history in [CHANGELOG.md](CHANGELOG.md).

### What's new in v1.0.1
- Added: stop and alert the user at human verification (CAPTCHA, slider, SMS, face check); never solve or bypass it
- Keep the page untouched while waiting; refreshing invalidates the verification session
- Use a backup channel (e.g. a messaging bot) if the user may miss the main chat

### What's new in v1.0.0
- First public release: map the claim first, one-time steps exactly once, login-card pitfalls, window expiry management, per-benefit verification

## 来源 / Origin

由 Terry 与他的 Muse 在实际领取免费资源（云服务器、GPU 算力、API 额度等）的过程中总结沉淀。

Distilled by Terry and his Muse from real-world free-resource claiming sessions (cloud servers, GPU compute, API credits, and more).
