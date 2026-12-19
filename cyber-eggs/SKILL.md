# 赛博鸡蛋 Cyber Eggs — Account Benefit Claiming

> AI 代领免费资源防翻车手册 / A field guide for AI agents claiming free-tier benefits without breaking the claim. Version 1.0.1

## Map the whole claim before anyone logs in

- List every benefit the user asked for as a separate item with its own claim route, deadline and proof of arrival before you open a login flow.

- Check whether each claim and balance page works on the surface you plan to use. Switch to the desktop web surface before login when a page is desktop only or a linked account must be bound there first.

- Name every step only the user can do, such as entering a password in the secure card, solving a slider puzzle, confirming authorization or completing real name checks, before the first login window opens.

- Stop and report the blocker when a step needs a binding, payment or identity check the user has not approved. Do not keep retrying around it.

## Hand each one time step to the user once

- Tell the user to click a confirm authorization button exactly once and then wait for the redirect to finish. A second click can invalidate the authorization state and fail a claim that was already working.

- Give that warning before the user reaches the button, not after a failure. Say what the success screen or redirect should look like so the user knows to wait.

- If authorization fails with an invalid or already used state error, restart the authorization from the beginning once. Do not resubmit the same confirmation or ask the user to keep clicking.

- Keep passwords inside the secure login card. Never ask the user to paste a password into chat.

## Check what the card and the form will actually use

- Name the exact sign in method you intend before the secure card opens, such as email and password or a named provider, and say which one the user should choose on the card.

- Warn that the choice made on the card is saved for that site and applies automatically on later fills. A saved provider choice sends the browser to the provider page every time and leaves the email and password fields empty.

- When the user is watching the browser live, explain that the email and password fields are vault controlled and are not typed by hand. An empty field then reads as the saved method at work, not as a fill that was forgotten.

- When the saved method is wrong, do not tell the browser to retry the same vault fill. That loops back to the wrong provider page. Issue a fresh card of the correct type so submitting it overwrites the saved choice, and hold the browser until the user confirms that card is submitted.

- Check the email address or phone number shown as the destination for a verification code against the contact details the user actually uses before you ask for the code. A prefilled address can belong to someone else. Correct the destination and send a fresh code first, so the user is never asked for a code that went to the wrong inbox and expired.

## Keep the login window from expiring unused

- Treat an open login card as a timed handoff. Tell the user how long it stays usable when the surface shows a limit, and check back before it expires instead of waiting overnight.

- Batch every benefit that needs the same login into that one window. Finish the desktop only checks in the same session rather than opening a second login later.

- When a login window does expire, say plainly which benefits are already claimed and unaffected, which are still unverified, and the one short reply the user can send to reopen the flow.

## Verify each benefit on its own evidence

- Confirm each benefit separately on the page that shows its balance or claimed state. A success message for one benefit never proves another one arrived.

- Report claimed, pending and unverified benefits as three distinct states, each with the page or message that proves it.

- When a balance can only be read on a surface you cannot reach in the current session, mark that benefit unverified and name the exact page where the number will appear.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to confirm the full benefit list and any account binding they are willing to do before the first login, so one session covers the whole claim.

- When the user is already logged in on their own device, ask for a screenshot of the balance page instead of opening a second login flow just to read a number.

## Stop and alert the user at human verification

- When a CAPTCHA, slider puzzle, SMS code, face check or any verification only the user can pass appears, stop immediately and alert the user. Do not attempt to solve, bypass or retry around it.
- The alert names the site, the exact verification type, and what the user needs to do. If the user may not see the main chat, use their backup channel (for example a messaging bot) to call them.
- Keep the page exactly as it is while waiting. Refreshing or navigating away can invalidate the verification session and force a restart.
- After the user passes it, confirm the page moved forward before continuing the claim. One verification passed does not prove the claim succeeded; verify the benefit separately.
