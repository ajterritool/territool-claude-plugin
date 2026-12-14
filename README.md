# TerriTool for Claude

Never drive past a deal again.

TerriTool is a field sales AI operating system for outside sales reps in the United States. This plugin lets a rep work their TerriTool territory from a Claude chat: find leads, find the decision-makers, and build the route.

Version 2.0.0. For individual field sales reps, working their own accounts.

## What you can do

- **Find leads.** Name a US city or ZIP and a type of business. TerriTool AI Find Leads returns the matching businesses, and you choose which to save.
- **Find contacts.** For any saved company, discover the owner, manager or buyer, then unlock the email and phone of the people you pick.
- **Build the route.** Turn saved companies or a list into a published route using TerriTool's patented route optimization, then drive it stop by stop.
- **Keep lists.** Group saved companies into lists, and add to, trim or rename them.
- **Log the day.** Mark visits, log meetings, calls, reminders and appointments, add notes, and set account status.
- **Do it in one go.** Ask for leads, contacts and a route together and Claude walks through each step in order.

The plugin ships seven skills, one for each of these jobs plus a first-run check: territool-get-started, territool-find-leads, territool-find-contacts, territool-build-route, territool-build-list, territool-log-activity and territool-prospect.

## What it costs

You need an active TerriTool account, on a trial or a paid plan. Saving a lead and unlocking a contact use the credits already included in your TerriTool plan. Before either happens, Claude shows a preview with the names and the exact cost, and proceeds only after you say yes. Searching, viewing, routing and logging do not use credits. The plugin never takes payment details; plans and top-ups are managed in the TerriTool app.

## What the plugin contains and where data goes

The plugin is a set of written instructions for Claude and one connection to the TerriTool server. It contains no programs.

Claude sends TerriTool only the specific requests needed for what you asked, such as a city and business type, a company name or the text of a note. TerriTool sends back the result. Each request runs as the TerriTool user who signed in, with the same access that user has in the TerriTool app. This plugin covers a rep's own accounts; team management is done in the TerriTool app.

## Contact data: sources, legal basis and removal

The contact tools return business contact details (name, job title, work email, work phone) for people at a company the user has already saved in TerriTool.

- **Sources.** TerriTool finds contacts through its own waterfall, which checks several sources in turn: FullEnrich, Apollo and Data Axle, which are business-contact data providers, and OpenCorporates, a database of public company register records. When those providers have no match, TerriTool runs its own automated lookup of publicly available business web pages, using Firecrawl, a web-page reading service; this lookup may use AI to pick the details out of a page. All of this runs inside TerriTool behind a single request, and TerriTool keeps an internal record of which source supplied each contact. Contacts a user enters by hand come from that user.
- **Legal basis.** TerriTool holds and returns these details on the basis of legitimate interests in business-to-business sales communication. Only professional contact details are returned. Where a law requires consent before contacting someone, the TerriTool customer making the contact is responsible for obtaining it.
- **Removal (opt-out).** Anyone listed can ask to have their details removed, or object to their use, by emailing support@territool.com with the subject "Remove my contact details". TerriTool removes the person from contact results and from saved accounts within 30 days and passes the request to its data providers. The full notice is at https://app.territool.com/claude-plugin/contact-data/

## Requirements

- An active TerriTool account, on a trial or a paid plan: https://www.territool.com
- A TerriTool login. Sign in with your own TerriTool account when Claude asks.
- Lead searches cover US cities and ZIP codes.

## Help and policies

- Guide: https://app.territool.com/claude-plugin/
- Support: https://www.territool.com/faq or support@territool.com
- Privacy policy: https://app.territool.com/claude-plugin/privacy/
- Terms of service: https://app.territool.com/claude-plugin/terms/
