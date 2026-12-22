---
name: territool-build-list
description: "Creates, shows, renames, adds to, removes from and deletes saved TerriTool lists of companies. Use for make a list of, add a company to my list, take a company off the list, show my lists, or organizing saved accounts into groups."
---

# TerriTool: build and update lists

Follows TerriTool Lists. A list holds saved companies only. Editing or deleting a list never deletes a company.

## Show

- All lists: `view_lists`. It returns ids, titles, and company and contact counts.
- One list: `view_list` with its name (part of the name is fine) or its id. If the tool returns closest matches instead of a list, show them and ask which one.

## Create

1. Find the companies with `search_companies` by city, ZIP or name. A city search can also match a street with that name in another city, so check the city shown on each row. Leads from a search that are not saved yet must be saved first (territool-find-leads).
2. Ask for a list name only if the user did not give one. If they skip it, generate a short name such as "Austin dentists Dec".
3. Call `create_list` with the name and the company ids, separated by commas. Read back the name and the count.

## Update

Always call `view_list` first, so the list id and current company ids are known. Then call `update_list` with that list id and:

- `add_company_ids` to add saved companies (ids separated by commas).
- `remove_company_ids` to remove companies that are on the list.
- `new_name` to rename.

These can be combined in one call. Read back the new name and company count.

## Delete

Call `delete_list` with the list id. The first call shows the name and company count and deletes nothing. Show it and wait. After a yes, call again with `confirm` set to true. If `delete_list` is not available, tell the user to delete the list in the TerriTool app.

## Next steps to offer

- Route the list: `create_route_from_list` (territool-build-route).
- Count the contacts on the list: `find_contacts_bulk` with the list id (territool-find-contacts).
