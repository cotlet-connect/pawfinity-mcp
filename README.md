# PawFinity API integration and MCP server: connect PawFinity to ChatGPT, Claude and any AI agent

**PawFinity API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your PawFinity account.** PawFinity has no official MCP server and no ChatGPT or Claude app, and no public API we could find (checked 27 Nov 2026). Cotlet.dev connects your own signed-in PawFinity account to any AI agent, so you ask in plain words and the AI helps you find reminders that did not go out, check vaccine records, catch missing clock-outs and list duplicate clients.

## What you can ask

> Which appointments tomorrow show a reminder not sent or failed, and which clients have not confirmed? List them so I can call or text.

> Which clients booked this week have an expired or missing vaccine record? List dog and owner and draft a request for the update.

> Compare yesterday's closed sales in PawFinity with the totals I paste from QuickBooks and list transactions that differ.

> Show each employee's hours and commission for the last pay period and flag missing clock-outs.

> List duplicate client files (same phone or the same dog name) so I can decide which one to keep. Delete nothing.

## What owners, managers and front desks of grooming salons, mobile groomers, kennels and daycares ask their AI to do in PawFinity

From owners, managers and front desks of grooming salons, mobile groomers, kennels and daycares' posts on Reddit, forums, review sites and the PawFinity help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Reminders that did not go out | "Which appointments tomorrow show a reminder not sent or failed, and which clients have not confirmed? List them so I can call or text." | Daily |
| Expired vaccines before the visit | "Which clients booked this week have an expired or missing vaccine record? List dog and owner and draft a request for the update." | Daily |
| Sales that did not reach QuickBooks | "Compare yesterday's closed sales in PawFinity with the totals I paste from QuickBooks and list transactions that differ." | Your own endpoint, called from a sheet or n8n |
| Time clock and pay for the period | "Show each employee's hours and commission for the last pay period and flag missing clock-outs." | Weekly |
| Duplicate clients cleanup | "List duplicate client files (same phone or the same dog name) so I can decide which one to keep. Delete nothing." | When you ask |
| Client and pet list for a backup or a move | "Export all clients and pets with last visit, notes and vaccine dates into a sheet I can keep, in case I switch software." | Your own endpoint, called from a sheet or n8n |
| Mobile day route and gaps | "Show tomorrow's stops per van on the map order with drive time between them and list gaps over 20 minutes." | When you ask |
| Clients due to rebook | "List clients whose last visit was more than their usual interval ago and who have no future appointment, and draft a rebook text for each." | Weekly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## PawFinity API

PawFinity has no public API we could find; the only integration is a one-way nightly push of transactions to QuickBooks Online (checked 27 Nov 2026). With Cotlet.dev you build your own PawFinity API: show your AI agent a job once in your signed-in PawFinity account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/pawfinity

Endpoints you can build in a few minutes (none of them exists until you build it):

- `failed-reminders`: Tomorrow's appointments with a reminder not sent or not confirmed
- `pay-period-hours`: Hours and commission per employee for a pay period
- `closed-sales`: A day of closed sales by payment type, to compare with QuickBooks
- `vaccine-requests`: Send a request for an updated vaccine record after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/failed-reminders`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its PawFinity tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"pawfinity":{"command":"uvx","args":["pawfinity-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t pawfinity-mcp .
docker run -i --rm -e COTLET_API_KEY pawfinity-mcp
```

Tools: `pawfinity_guide`, `pawfinity_status`, `pawfinity_open`, `pawfinity_read`, `pawfinity_click`, `pawfinity_type`, `pawfinity_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install pawfinity-mcp        # or run it once: uvx pawfinity-mcp connect
pawfinity-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 pawfinity_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 pawfinity_agent.py status    # is PawFinity ready in your Cotlet.dev account
python3 pawfinity_agent.py guide     # PawFinity screens and sign-in link
python3 pawfinity_agent.py read      # open PawFinity, read the page, close the browser
python3 pawfinity_agent.py tools     # list Cotlet.dev tools
python3 pawfinity_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in PawFinity

These are real jobs PawFinity users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in PawFinity account.

### Reminders and rebooking

#### How do I see which PawFinity appointments tomorrow have a reminder that was not sent or failed, and who has not confirmed?

Yes. PawFinity sends 2-way SMS and email reminders on its own. With Cotlet, ChatGPT or Claude reads tomorrow's Calendar in your signed-in PawFinity account and lists every appointment with a reminder not sent or failed, and every client who has not confirmed, so you can call or text them.

Ask your agent: "Which PawFinity appointments tomorrow show a reminder not sent or failed, and which clients have not confirmed? List them so I can call or text."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier to email you the list of clients to call.

#### Can AI find PawFinity clients who are due to rebook and draft a rebook text for each?

Yes. With Cotlet, your agent reads visit history in your signed-in PawFinity account, finds clients whose last visit is longer ago than their usual interval and who have no future appointment, and drafts a rebook text for each. Cotlet does not send texts itself. Nothing is sent until you say yes.

Ask your agent: "List PawFinity clients whose last visit was longer ago than their usual interval and who have nothing booked, and draft a rebook text for each."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to get the rebook drafts by email.

### Clients, pets and vaccines

#### How do I find PawFinity clients booked this week with an expired or missing vaccine record?

Yes. PawFinity stores vaccine records on each pet's profile. With Cotlet, ChatGPT or Claude checks the pets booked this week in your signed-in account, lists each dog and owner with an expired or missing vaccine and drafts a request for the update. Nothing is sent until you say yes.

Ask your agent: "Which PawFinity clients booked this week have an expired or missing vaccine record? List dog and owner and draft a request for the update."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to email you the dogs with a vaccine problem.

#### Can AI list duplicate client files in PawFinity, with the same phone or the same dog name, so I can decide which to keep?

Yes. With Cotlet, ChatGPT or Claude reads the clients and pets in your signed-in PawFinity account and lists files that share a phone number or a dog name, side by side. It only reads. You decide which one to keep and nothing is deleted.

Ask your agent: "List duplicate PawFinity client files with the same phone or the same dog name, side by side, so I can decide which to keep. Delete nothing."

#### How do I get all my PawFinity clients and pets into a sheet as a backup in case I switch software?

Yes. PawFinity imports your clients and pets for free when you move in, and its site shows no data export for the owner. With Cotlet, your agent reads each client and pet in your signed-in account and adds last visit, notes and vaccine dates to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Export all PawFinity clients and pets with last visit, notes and vaccine dates into my Google Sheet, one row per pet."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet that returns clients and pets as JSON, and call it monthly from n8n, Make or a script to keep a backup.

### Sales, pay and QuickBooks

#### How do I find PawFinity sales that did not reach QuickBooks?

Yes. PawFinity's Quickbooks Connect pushes transactions one way to QuickBooks Online every night and is US only. With Cotlet, your agent reads yesterday's closed sales in PawFinity, compares them with the totals you paste from QuickBooks and lists the transactions that differ. It changes nothing.

Ask your agent: "Compare yesterday's closed PawFinity sales with the totals I paste from QuickBooks and list the transactions that differ."

As an API endpoint: Yes. Save the sales read as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to compare it with QuickBooks.

#### Can AI show each employee's hours and commission for the last pay period in PawFinity and flag missing clock-outs?

Yes. PawFinity has its own time clock with payroll. With Cotlet, ChatGPT or Claude reads the time clock and payroll pages in your signed-in account, lists hours and commission for each employee for the last pay period and flags shifts with no clock-out. It changes nothing.

Ask your agent: "Show each employee's hours and commission for the last PawFinity pay period and flag any missing clock-outs."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet that returns hours and commission per employee, and call it every pay period from n8n, Make or Zapier.

### Mobile routes

#### Can AI show tomorrow's stops for each van in PawFinity with drive times and gaps over 20 minutes?

Partly. PawFinity's mapping for mobile grooming shows the day's stops on a map. With Cotlet, your agent reads each van's appointments and addresses in your signed-in account, works out drive time between stops where the screen shows none and lists gaps over 20 minutes. It changes nothing.

Ask your agent: "Show tomorrow's PawFinity stops per van in map order with drive time between them and list any gaps over 20 minutes."

## Questions from PawFinity users

**Does PawFinity have an API?**

PawFinity has no public API we could find; the only integration is a one-way nightly push of transactions to QuickBooks Online (checked 27 Nov 2026). With Cotlet.dev you build your own PawFinity API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/pawfinity

**How do I connect PawFinity to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to PawFinity once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no PawFinity API key.

**Is there a way to use Claude with PawFinity?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own PawFinity account.

**Is there a PawFinity MCP server?**

PawFinity has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own PawFinity account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does PawFinity have an API or MCP server I can use for my grooming business?**

PawFinity has no official MCP server and no public API we could find. The only integration is a one-way nightly push to QuickBooks Online (checked 27 Nov 2026). Cotlet.dev works in your PawFinity account in a browser.

**Can ChatGPT or Claude read my PawFinity calendar and clients?**

Yes, through your own browser session in PawFinity. Texts, charges and changes wait for your approval.

## Find it on

- [PawFinity on Cotlet.dev](https://cotlet.dev/integrations/mcp/pawfinity?utm_source=github&utm_medium=readme&utm_campaign=pawfinity&utm_content=find)
- [PyPI package pawfinity-mcp](https://pypi.org/project/pawfinity-mcp/)
- [Odel](https://odel.app/modules/cotlet/pawfinity)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/pawfinity/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/pawfinity?utm_source=github&utm_medium=readme&utm_campaign=pawfinity

Start free: https://cotlet.dev/signup?app=pawfinity&utm_source=github&utm_medium=readme&utm_campaign=pawfinity
