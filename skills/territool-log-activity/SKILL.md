---
name: territool-log-activity
description: "Looks up the rep's saved TerriTool accounts and logs their day: visits, meetings, calls, reminders, appointments, notes and account status, plus new places the rep walked into. Use for show my accounts in a city or ZIP, what are the hours or phone for a company, I just visited, log a call, remind me Friday, change that meeting, mark them Gold or High Priority, add a note, or add this store I found."
---

# TerriTool: look up accounts and log activity

Follows the TerriTool company page: details, activities, notes, status and contacts.

## Saved accounts

- Accounts in a city or ZIP, or by name: `search_companies`. Typos are fine. A city search can also match a street with that name in another city, so check the city shown on each row. These are companies the rep has already saved, not new leads; for new leads use territool-find-leads.
- One company's details, such as hours, website, phone and address: `view_company` with its name or id.
- Only build a route from saved accounts if the user asks for one.

For everything below, find the company first with `search_companies` or `view_company`, and use the real ids from the response.

## Activities (Meeting, Call, Visit, Reminder, Appointment)

- New: `add_activity` with the company id, the note, the type, the date as year-month-day and an optional time as hours and minutes. Turn "Friday" or "tomorrow" into a real date and say which date was used.
- See them: `view_activities`, optionally for one company. They come back as today, upcoming and past.
- Change one: call `view_activities` first to get its id, then `edit_activity` with the id, note, type, date and time. All five are required, so carry over the fields the user did not change.

## Visits on a route

When the rep says they were there, call `mark_visited` with the company id and the route id. Take the route id from `get_active_route`. If it says there is no active route, or the tool is not available, use `view_routes` and ask which route. Then offer to log what happened as a Visit activity.

## Notes

- Add: `add_note` with the company id and the note text.
- Read: `get_notes`.
- Edit: `update_note` with the note id from `get_notes`.
- Delete: `delete_note`. The first call shows what will be deleted. After a yes, call again with `confirm` set to true.

If the read, edit or delete tools are not available, notes can still be added. Tell the user to read, edit or delete notes on the company page in the TerriTool app.

## Status and people

- High Priority, Gold, Active, Idle, Potential, Reject or Unclassified: `set_company_status`. A status is not a note.
- A person they met: `add_contact`. It costs no credits. A person is not a note.

## A place they walked into

If it is not saved yet, call `add_company` with the name and the address or city. It costs no credits. Do not use `add_contact` or `add_note` to record a new company. Add the route id to put it on today's route; the route is optimized again and the route link is returned. Do not use `save_ai_leads` for this.

When one message holds several updates ("visited A, B wants a demo Friday, mark C Gold"), do each with the right tool, then give one short summary.
