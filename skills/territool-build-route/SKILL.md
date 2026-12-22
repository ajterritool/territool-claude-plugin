---
name: territool-build-route
description: "Builds, shows, updates, reorders and deletes optimized TerriTool driving routes, and drives them stop by stop. Use for route me through these, plan my day, add a company to my route, remove a stop, delete a route, what is my next stop, or turning a list into a route."
---

# TerriTool: build and update routes

Follows TerriTool Routes: pick saved companies, optimize, publish, drive. Every create or update publishes the route and returns a route link. Always give that link.

## Show

- All routes: `view_routes`. One route: `view_route` with its name (part of the name is fine) or its id. If the tool returns closest matches instead of a route, show them and ask which one.
- Today's route: `get_active_route`. If it says there is no active route, or the tool is not available, call `view_routes` and ask which route they are driving.
- Next stop while driving: `next_waypoint`. It accepts an optional latitude and longitude.

## Create (only when asked)

1. Stops must be saved companies. Find them with `search_companies` by city, ZIP or name, or use a saved list. Leads from a search that are not saved yet must be saved first (territool-find-leads).
2. Ask only for what is missing: start company, end company and route name. If the user skips them, leave out the start and end (TerriTool picks a short tour) and generate a name. Do not ask again for anything already given.
3. From companies: `create_route` with the company ids, plus the name and the start and end company ids if given. From a list: `create_route_from_list` with the list id. Keep a route to 15 stops or fewer unless the user asks for more.
4. If the call times out, call `view_routes` before retrying. The route may already exist.

## Update

Always call `view_route` first, so the route id and current stops are known. Then call `update_route` with that route id and:

- `add_company_ids` to add stops (saved company ids, separated by commas).
- `remove_company_ids` to remove stops.
- `start_company_id` or `end_company_id` for a new start or end.
- `new_name` to rename.
- `company_order` for the rep's own order: the full list of company ids in order. This skips optimizing.

For a new place that is not saved yet, call `add_company` with the name, the address or city, and the route id.

Unless `company_order` is given, the route is optimized again. It is published and the route link is returned. A long route may come back with a warning but still saves.

After every update, call `view_route` again and read back the stop order it shows, not the order in the update's reply. If the user asked for a new start or end and `view_route` shows it did not change, set it with `company_order`: the full list of stops with that company moved to first or last, and say the order was set by hand.

## Delete

Call `delete_route` with the route id. The first call shows the name and stop count and deletes nothing. Wait for a yes, then call again with `confirm` set to true. This deletes the route, not the companies on it. If `delete_route` is not available, tell the user to delete the route in the TerriTool app.

## On the road

When the rep says they visited a stop, call `mark_visited` with the company id and the route id. To record what happened there, use territool-log-activity.
