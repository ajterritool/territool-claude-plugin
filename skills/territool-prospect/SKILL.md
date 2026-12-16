---
name: territool-prospect
description: "Runs end-to-end prospecting in TerriTool in one guided flow: finds leads in a US city, saves them, finds decision-maker contacts and builds the route. Use when a rep asks for several of these at once, such as find 15 gyms in Tempe, get the owners and route me, or wants a ready-to-work territory."
---

# TerriTool: prospect end to end

The full TerriTool flow in one conversation: find leads, find contacts, build the route. There is one stop at each step that uses credits or publishes a route. Run only the stages the user asked for and offer the rest.

## 0. Gather once

Ask in a single message for whatever is missing: US city and state or ZIP, type of business, how many leads, whether they want contacts and for which job titles, and whether they want a route (start, end and name) or a list. Do not ask again for anything already given.

## 1. Find leads (territool-find-leads)

Call `find_ai_leads` once. Show the table (including What they sell, Why a good fit, and High/Medium/Low when ready; say pending when not). Stop here if they only wanted to look.

## 2. Save (uses credits)

Call `get_credits`, then a `save_ai_leads` preview for the chosen leads. Show the companies and the cost, then wait. After a yes, confirm with `confirm_all` set to true and the confirmation value from the preview. Check with `search_companies` and keep the saved company ids.

## 3. Find contacts (territool-find-contacts)

For the saved companies the user names, or a handful if they named none, call `find_contacts` with their job-title filter. One call returns the full merged list with no source labels. Show the candidates for each company. Then show one `buy_contacts` preview per company, with the total cost across all of them. Unlock only after a yes, then check `get_contact_purchase_status` until it is done.

## 4. Build the route (territool-build-route)

Call `create_route` with the saved company ids, using the start, end and name already collected. Give the route link. If the user asked for a list as well, call `create_list` first (territool-build-list) and route it with `create_route_from_list`.

## 5. Wrap up

Give one summary: leads found, leads saved, contacts unlocked, credits used and remaining, and the route name with its link. If `save_ai_leads` or `buy_contacts` fails for lack of credits, stop there and say the API `message`, `credits_needed`, and `credits_available`. No subscription: also give `billing_url` (`/subscription/upgrade`). Short on credits: also give `billing_url` (`/subscription/credits-addon`). Same link if they subscribed on iOS. Business Sales Agent or a manager: no link. Say what is left to do. `find_ai_leads` and `find_contacts` do not fail for credits.

Never skip a preview to go faster, and never spend credits the user did not approve.
