---
name: territool-get-started
description: "First run and account check for TerriTool. Use when a rep first connects TerriTool, says hi, asks what TerriTool can do in this chat, asks about their plan or credits, or when a TerriTool tool is missing or returns a sign-in, expired-plan or not-enough-credits error."
---

# TerriTool: get started

TerriTool is a field sales AI operating system for outside sales reps in the United States. From this chat a rep can find new leads, find decision-maker contacts, build a route through them, keep lists and log the day. This plugin covers the signed-in rep's own accounts.

## 1. Check the connection

Call `get_account` first. It is read-only and costs nothing. It returns the plan name, subscription status, credit balance and role. If `get_account` is not available, call `get_credits` for the credit balance.

- No TerriTool tools are available, or a tool returns a sign-in error: ask the user to connect TerriTool and sign in with their own TerriTool login. Do not present results from anywhere else as TerriTool data.
- The subscription is expired or inactive, or a tool returns an upgrade link: show that link and stop. Do not retry.
- A skill names a tool that is not available: do not call it and do not make up a result. Use the fallback the skill gives, or tell the user that step is done in the TerriTool app.

## 2. Say what they can do

Keep it to one short message that uses their real plan and credit balance. Lead with the first three, in this order:

- **Find leads**: "Find dentists in Austin, TX" (territool-find-leads)
- **Find contacts**: "Who is the owner at Smile Dental?" (territool-find-contacts)
- **Build the route**: "Route me through these 10 tomorrow" (territool-build-route)
- **Keep a list**: "Make a list of my Gold accounts in 94501" (territool-build-list)
- **Log the day and look up accounts**: "I just visited Smile Dental, they want a demo Friday" or "Show my accounts in 94501" (territool-log-activity)
- **All of it at once**: "Find 15 gyms in Tempe, AZ, get the owners and route me" (territool-prospect)

Finding leads and discovering contacts cost no credits. Saving a lead costs 1 credit. Unlocking a contact costs 2 credits (FullEnrich) or 1 credit (Claude). Nothing is charged without a preview and a yes.

## 3. Credits

- Before anything that uses credits, call `get_credits` and quote the exact cost from the preview. Do not quote a cost from memory.
- If `save_ai_leads` or `buy_contacts` fails for lack of credits, say the API `message`, `credits_needed`, and `credits_available`. No subscription: also give `billing_url` (`/subscription/upgrade`). Short on credits: also give `billing_url` (`/subscription/credits-addon`). Same link if they subscribed on iOS. Business Sales Agent or a manager: no link — only the API message and the two counts. Offer a smaller selection that fits the balance. Buying credits is always done by the user in TerriTool, never from the chat, and only mention it when credits have actually run short. `find_ai_leads` and `find_contacts` do not fail for credits.

## Rules for every TerriTool skill

- Work only on the signed-in rep's own accounts. Never pass another person's id. If the user asks for team work, such as assigning leads to someone else or a team report, say that team management is done in the TerriTool app.
- TerriTool is the source of truth for companies, contacts, lists, routes and credits. Results from anywhere else are not TerriTool data; if the user asks for another source, say clearly which results came from where.
- Never invent companies, contacts, counts, ids, route links or a reason a tool failed. If a tool returns nothing or an error, say so.
- A search never authorizes saving, unlocking contacts or creating a route. Do what was asked, then offer the next step.
- Lead searches need a US city and state, or a 5-digit ZIP. "Near me", a state alone or a region is not enough: ask for a city or ZIP.
