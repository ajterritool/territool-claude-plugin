---
name: territool-find-leads
description: "Finds businesses of any type in a US city or ZIP with TerriTool AI Find Leads and saves them as leads. Use whenever the user asks to find, look for or list businesses in a named place, such as find coffee shops in Alameda, CA, find dentists in Springfield or find roofers in Montana, even when they do not say leads or prospects. Also use for prospecting, lead lists, target-account searches, or saving leads from a search into the rep's TerriTool accounts."
---

# TerriTool: find leads

Follows TerriTool AI Find Leads: where, who, search, review, save.

## 1. Collect only what is missing

- **Where**: a city with its state (New York, NY or Alameda, CA) or a 5-digit ZIP (94501), in the user's own words. CA means California. A state alone, "near me" or a region is not enough: ask for a city or ZIP. Never make one up, and never infer it from saved routes.
- **Who**: the type of business and any exclusions ("independent coffee shops, no chains"). Optional: the rep's own company website, passed as `company_website`, for a better match.

If the user already gave these, do not ask again. Do not pass a radius or another person's id.

## 2. Search (costs no credits)

- Make one `find_ai_leads` call per request, with the place in `territories` and the business type in `sell_description`. For two business types, put both in `sell_description` so every lead comes back in one search. Use the user's own words for the business type; do not expand them into a long description.
- If the tool says the place is ambiguous or not found and returns options, show those options and ask which one. If it says a state alone was given, ask for a city or ZIP. If it says the place is outside the United States, say that TerriTool searches US cities and ZIP codes only. Do not switch to a ZIP of your own choosing: a ZIP search covers a much smaller area than a city search.
- Tell the user the place that was searched, and pass on any note the tool returns about it.
- If the tool says the search is still in progress, call `resume_ai_lead_search` with the same `search_id` until it is complete. Do not start the search again.
- Run one search per request. Do not start another unless the user changes the city or the business type. Earlier searches stay available, so keep each `search_id` and use it when the user wants to save from that list.
- The list can include businesses the user asked to leave out, such as chains. Say so if you see any, and offer the match score, which ranks them lower.
- Show every lead the search returned in one table with five columns: name, address, phone, website, rating. Do not shorten the table or show only the top results, and say how many leads there are. A missing field is unknown, not empty. Then ask whether the user wants What they sell, Why a good fit and the match score added to the same list, and stop. Only after a yes, call `get_ai_lead_search` and show the same leads with those three added. If the tool says the summaries are still in progress, call it again and refresh the table. This uses no credits, and saving does not have to wait for it.

## 3. Save (uses credits)

Only when the user asks to save:

1. Call `get_credits`.
2. Call `save_ai_leads` with the `search_id`, and `names` or `limit` for a subset. The first call is always a preview, even for one company. Show the companies and the total cost, then stop and wait.
3. After a clear yes, repeat the identical call with `confirm_all` set to true and the confirmation value the preview returned. Changing the names or the limit cancels that preview.
4. Read back the saved leads, then call `search_companies` to confirm they are in the rep's accounts.

Never use `add_company` for search results. That tool is for a place the rep walked into.

If `save_ai_leads` or `buy_contacts` reports there are not enough credits, pass on the tool's message with the credits needed and the credits available. If the tool returned a billing link, show it exactly as returned; if it returned none, give only the message and the two counts. Offer a smaller selection that fits. Buying credits is done by the user in TerriTool, never from the chat. Searching for leads and discovering contacts never fail for credits.

## 4. Offer the next step

After saving, offer these without doing them: find the decision-makers (territool-find-contacts), then build the route (territool-build-route). A list (territool-build-list) is optional.
