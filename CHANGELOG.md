# 版本说明 / Changelog

## v1.0.1 — 2026-12-19

- 新增：遇到人机验证/滑块/短信/人脸等过不了的验证，立即停下弹提示叫用户本人过，不硬闯不绕过；等待时保持页面不动；用户可能看不到主聊天时用备用通道叫人
  Added: stop and alert the user at human verification (CAPTCHA, slider, SMS, face check); never solve or bypass it; keep the page untouched while waiting; use a backup channel if the user may miss the main chat

## v1.0.0 — 2026-12-19

首个公开版本。First public release.

- 领取前摸清全部权益：逐项列入口、截止日期、到账证据，登录前讲清用户本人步骤
  Map the whole claim before login: per-benefit route, deadline, proof; user-only steps named up front
- 一次性授权步骤只点一次，提前警告
  One-time authorization steps clicked exactly once, with advance warning
- 登录卡防坑：登录方式提前说明、选错发新卡覆盖、验证码收件地址先核对
  Login-card pitfalls: sign-in method named up front, wrong saved choice fixed by fresh card, code destination verified first
- 登录窗口时效管理：同一次登录批量领取，过期明确报告状态
  Login-window expiry management: batch claims into one session, plain status report on expiry
- 逐项验收到账：已领 / 待确认 / 未核对分开报告
  Per-benefit verification: claimed / pending / unverified reported separately
