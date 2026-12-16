---
name: territool-find-leads
description: "Finds and saves new business leads in a US city or ZIP with TerriTool AI Find Leads. Use for prospecting, lead lists, requests such as find me restaurants, dentists or gyms in a named city, target-account searches, or saving leads from a search into the rep's TerriTool accounts."
---

# TerriTool: find leads

Follows TerriTool AI Find Leads: where, who, search, review, save.

## 1. Collect only what is missing

- **Where**: a city with its state (New York, NY or Alameda, CA) or a 5-digit ZIP (94501), in the user's own words. CA means California. A state alone, "near me" or a region is not enough: ask for a city or ZIP. Never make one up, and never infer it from saved routes.
- **Who**: the type of business and any exclusions ("independent coffee shops, no chains"). Optional: the rep's own company website, passed as `company_website`, for a better match.

If the user already gave these, do not ask again. Do not pass a radius or another person's id.

## 2. Search (costs no credits)

- Make one `find_ai_leads` call per request, with the place in `territories` and the business type in `sell_description`. For two business types, put both in `sell_description` so every lead comes back in one search. Use the user's own words for the business type; do not expand them into a long description.
- If the tool says the place is ambiguous or not found and returns options, show those options and ask which one. If it says a state alone was given, ask for a city or ZIP. Do not switch to a ZIP of your own choosing: a ZIP search covers a much smaller area than a city search.
- Tell the user the place that was searched, and pass on any note the tool returns about it.
- The companies come back in the same call. Call `resume_ai_lead_search` only while the search is still in progress. To show a finished search again, use `get_ai_lead_search` if it is available; otherwise show the results from the earlier call.
- Run one search at a time. Do not start a second search unless the user changes the city or the business type: an unsaved search is replaced and cannot be saved afterwards. If the first search has leads the user may still want, say so before starting another.
- Show a short table: name, address, rating, website, phone. When `summary_status` or `fit_status` is `ready`, also show What they sell, Why a good fit, and the match score (High, Medium, or Low). When a status is `pending`, say pending. Missing fields are unknown, not empty. Viewing these fields uses no credits.

## 3. Save (uses credits)

Only when the user asks to save:

1. Call `get_credits`.
2. Call `save_ai_leads` with the `search_id`, and `names` or `limit` for a subset. The first call is always a preview, even for one company. Show the companies and the total cost, then stop and wait.
3. After a clear yes, repeat the identical call with `confirm_all` set to true and the confirmation value the preview returned. Changing the names or the limit cancels that preview.
4. Read back the saved leads, then call `search_companies` to confirm they are in the rep's accounts.

Never use `add_company` for search results. That tool is for a place the rep walked into.

If `save_ai_leads` (or `buy_contacts`) fails for lack of credits, say the API `message`, `credits_needed`, and `credits_available`. No subscription: also give `billing_url` (`/subscription/upgrade`). Short on credits: also give `billing_url` (`/subscription/credits-addon`). Same link if they subscribed on iOS. Business Sales Agent or a manager: no link — only the API message and the two counts. Offer a smaller selection that fits the balance. `find_ai_leads` and `find_contacts` do not fail for credits.

## 4. Offer the next step

After saving, offer these without doing them: find the decision-makers (territool-find-contacts), then build the route (territool-build-route). A list (territool-build-list) is optional.
