---
name: territool-find-contacts
description: "Finds decision-maker contacts such as the owner, manager or buyer, with work email and phone, for companies saved in TerriTool, unlocks the ones the rep picks, or adds a person the rep already knows. Use for who runs a company, get me the owner's email, contact enrichment or decision-maker lookups."
---

# TerriTool: find contacts

Follows TerriTool Find Contacts on a company: discover, pick, unlock.

## A person they already know

Call `add_contact` with the company id or company name and the contact's name, plus any position, email and phone. It costs no credits. Do not record a known person as a note, and do not use `buy_contacts` for them.

## Discover (costs no credits)

1. The company must be saved. Find it with `search_companies`; typos are fine. If it is only a lead from a search, save it first (territool-find-leads).
2. Call `find_contacts` with the company id, and optionally a position such as owner or sales, or a name. One call checks every TerriTool contact source; there is no second search to run. Results are prepared in the background and usually arrive as a batch of people.
3. Show each candidate's name and title, exactly as the tool returns them. Flag any whose company or title looks wrong, and do not recommend those for unlocking.
4. If the tool reports more pages of people than it showed, offer the next page and call `find_contacts` again with that `page` number.
5. If the count is 0 and a position or name filter was used, run `find_contacts` once more without the filter and say the search was widened. If it is still 0, quote the message the tool returns and list any contacts already saved for that company.
6. If the tool reports there are not enough credits, say the credit check blocked discovery and show the link for buying more credits if the tool returned one. That does not mean there are no contacts. If the tool reports an error, say the lookup failed and offer to retry.

For many companies at once (a route, a list or a city), `find_contacts_bulk` gives counts only, a page of companies at a time. A count of 0 there is not final, and some rows are flagged as needing a follow-up count: run `find_contacts` on each of those companies before saying there is nobody.

## Unlock (uses credits)

1. Call `get_credits`.
2. Call `buy_contacts` with the company id, the `discovery_id` and the chosen `contact_ids`. This first call is a preview: show the names and the total cost, then wait. A preview is not approval.
3. After an explicit yes to those contacts and that cost, repeat the same selection with `confirm_all` set to true, the confirmation value the preview returned and a new retry value that you generate. If the outcome is uncertain, retry with the same retry value and the same arguments; never generate a new one for a retry.
4. Check `get_contact_purchase_status` with the job id until it is done. Confirm the job reports success before saying anything was saved, then report exactly how many contacts were saved. If it did not succeed, say so.

A `discovery_id` and a preview's confirmation value both expire after a short time. If the tool says either has expired, discover again.

## Where the data comes from

If the user asks where contact details come from: TerriTool gathers them from business-contact data providers, public company records and publicly available business web pages, all behind the one lookup. Results do not show which source each contact came from; the plugin's listing names the sources. If someone asks how a listed person can be removed, say that TerriTool support handles removal requests and removes the person from contact results.

## Next step

After contacts are unlocked, offer to build the route through those companies (territool-build-route).
