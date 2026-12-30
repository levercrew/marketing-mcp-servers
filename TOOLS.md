# MCP server details for 53 marketing and sales tools

What the AI can read and change in each tool, which plan you need and what to know before you connect it. A to Z. Facts read on each maker’s own pages on 30 December 2026.

[Back to the list](README.md) | [Español](TOOLS.es.md)

## Ahrefs

Looks up keywords, backlinks, rankings and AI mentions, and creates or changes projects and keyword lists.

- **MCP server:** `https://api.ahrefs.com/mcp/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/ahrefs). Sign-in: your account or an API key.
- **Reads:** keywords, backlinks, rankings, AI mentions
- **Writes:** projects and competitors, keyword lists, Brand Radar reports, social media posts
- **Plan you need:** Lite, Standard, Advanced or Enterprise
- **Price:** €119 a month. Lite, with 200,000 API units
- **Before you connect:** The Starter plan (€27) and the free plan do not include the connector. The assistant can also delete projects.
- **Sources:** [docs](https://docs.ahrefs.com/en/mcp/docs/introduction), [pricing](https://ahrefs.com/pricing), [LeverCrew’s Ahrefs guide](https://www.levercrew.com/ai-tools/ahrefs/)

```bash
claude mcp add --transport http ahrefs https://api.ahrefs.com/mcp/mcp
```

## Apify

Finds and runs ready-made tools, called Actors, that collect data from social media, maps, shops and websites.

- **MCP server:** `https://mcp.apify.com`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/apify-773fbb). Sign-in: your account or an API key.
- **Reads:** social media data, Google Maps, web pages, earlier results
- **Writes:** data collection runs
- **Plan you need:** Every plan, including Free
- **Free:** $5 of use a month, without a card.
- **Price:** $19 a month. Starter, with $19 of use included
- **Before you connect:** Each Actor has its own price. For social media and maps, add the server by its address.
- **Sources:** [docs](https://docs.apify.com/platform/integrations/mcp), [pricing](https://apify.com/pricing)

```bash
claude mcp add --transport http apify https://mcp.apify.com
```

## Apollo

Finds people and companies, adds their emails and phone numbers, and puts them in email sequences.

- **MCP server:** `https://mcp.apollo.io/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/apollo-connector). Sign-in: your account or an API key.
- **Reads:** people, companies, job posts, sequence results
- **Writes:** contacts, deals, email sequences, single emails
- **Plan you need:** Every plan, including Free
- **Free:** 75 credits per user a month. The search needs a work email address.
- **Price:** $49 per user a month, billed yearly. Basic, with 2,500 credits per user
- **Before you connect:** Credits that you do not use end with the month. A search across extra data vendors can use credits even when it finds nothing.
- **Sources:** [docs](https://docs.apollo.io/docs/apollo-mcp), [pricing](https://www.apollo.io/pricing), [LeverCrew’s Apollo guide](https://www.levercrew.com/ai-tools/apollo/)

```bash
claude mcp add --transport http apollo https://mcp.apollo.io/mcp
```

## Attio

Looks up contacts and deals, searches emails and calls, logs notes, creates tasks and updates deals.

- **MCP server:** `https://mcp.attio.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/attio). Sign-in: your account.
- **Reads:** people and deals, emails, call recordings (Pro plan), sales reports
- **Writes:** people and deals, notes and tasks, list entries, custom fields
- **Plan you need:** Every plan, including Free
- **Free:** Up to 3 users and 50,000 records.
- **Price:** €45 a month. Plus, with one user. Each extra user costs €39.
- **Before you connect:** The connector asks the assistant to confirm each change with you. Reading needs no confirmation.
- **Sources:** [docs](https://docs.attio.com/mcp/overview), [pricing](https://attio.com/pricing)

```bash
claude mcp add --transport http attio https://mcp.attio.com/mcp
```

## Brevo

Reads campaign results, contacts and segments, and saves email and SMS drafts that you send.

- **MCP server:** `https://mcp.brevo.com/v1/brevo/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/brevo). Sign-in: your account or an API key.
- **Reads:** campaign results, contacts and lists, segments, SMS campaigns
- **Writes:** email drafts, email templates, SMS drafts
- **Plan you need:** Every plan, including Free
- **Free:** Up to 300 emails a day.
- **Price:** $9 a month. Starter, from 5,000 emails
- **Before you connect:** The connector in Claude’s directory cannot send or schedule campaigns. A direct connection with a key can read and change everything.
- **Sources:** [docs](https://developers.brevo.com/docs/mcp-protocol), [pricing](https://www.brevo.com/pricing/)

```bash
claude mcp add --transport http brevo https://mcp.brevo.com/v1/brevo/mcp
```

## Canva

Finds your designs, makes new ones from a description, edits them and exports them as PDF, PNG or video.

- **MCP server:** `https://mcp.canva.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/canva-connector). Sign-in: your account.
- **Reads:** designs, folders, comments, brand kits
- **Writes:** new designs, changes to designs, comments, exported files
- **Plan you need:** Every plan, including Free
- **Free:** Search, create, edit and export designs.
- **Price:** €12 a month. Pro, for one person
- **Before you connect:** Resizing, brand kits and automatic text filling need Pro or above.
- **Sources:** [docs](https://www.canva.dev/docs/apps/mcp/), [pricing](https://www.canva.com/pricing/), [LeverCrew’s Canva guide](https://www.levercrew.com/ai-tools/canva/)

```bash
claude mcp add --transport http canva https://mcp.canva.com/mcp
```

## Clay

Finds people and companies, adds contact and company data, and runs the workflows your team built in Clay.

- **MCP server:** `https://api.clay.com/v3/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/clay). Sign-in: your account.
- **Reads:** people, companies, emails and phones, credits left
- **Writes:** Clay workflows, CRM records, sequence contacts
- **Plan you need:** Every plan, including Free. CRM changes start on the Growth plan.
- **Free:** 100 data credits and 500 actions a month, without phone numbers.
- **Price:** $50 a month. Flex, with 500 data credits and 3,000 actions
- **Before you connect:** Clay’s pages disagree on whether an empty search uses credits. On paid plans, set a credit limit for each person first.
- **Sources:** [docs](https://university.clay.com/docs/using-clay-in-claude), [pricing](https://www.clay.com/pricing), [LeverCrew’s Clay guide](https://www.levercrew.com/ai-tools/clay/)

```bash
claude mcp add --transport http clay https://api.clay.com/v3/mcp
```

## Close

Searches and updates leads and deals, reads sales activity, and writes email and SMS templates.

- **MCP server:** `https://mcp.close.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/close). Sign-in: your account or an API key.
- **Reads:** leads and contacts, deals, sales activity, templates
- **Writes:** leads and contacts, deals, email and SMS templates, workflows
- **Plan you need:** Every plan
- **Price:** $19 a month. Solo, for one user. Teams start at $49 per user.
- **Before you connect:** You choose the access when you connect: read only, safe changes, or full access with deletions.
- **Sources:** [docs](https://help.close.com/docs/mcp-server), [pricing](https://www.close.com/pricing)

```bash
claude mcp add --transport http close https://mcp.close.com/mcp
```

## Crunchbase

Looks up companies, funding rounds and investors, and saves the results to a list.

- **MCP server:** `https://mcp.crunchbase.com/`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/crunchbase-mcp). Sign-in: your account.
- **Reads:** company profiles, funding rounds, investors, people
- **Writes:** company lists
- **Plan you need:** Free, Pro or Business
- **Free:** A monthly data allowance. Crunchbase does not publish its size.
- **Price:** $99 per user a month. Pro, with a monthly data allowance
- **Before you connect:** Requests stop when the monthly data allowance ends. Crunchbase does not publish its size for Free and Pro.
- **Sources:** [docs](https://data.crunchbase.com/docs/mcp-overview), [pricing](https://www.crunchbase.com/buy/select-product)

```bash
claude mcp add --transport http crunchbase https://mcp.crunchbase.com/
```

## Crustdata

Searches people and companies, adds profile data, and sends an alert when a company or person changes.

- **MCP server:** `https://mcp.crustdata.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/crustdata). Sign-in: your account or an API key.
- **Reads:** people, companies, work emails and phones, job posts
- **Writes:** change alerts, messages to Slack
- **Plan you need:** Every plan, including Free
- **Free:** Free credits. The number is not published.
- **Price:** Pay per use. Credits when you need them. The price is not published.
- **Before you connect:** The docs list the email and phone search under Enterprise plans.
- **Sources:** [docs](https://docs.crustdata.com/for-agents/mcp), [pricing](https://crustdata.com/pricing)

```bash
claude mcp add --transport http crustdata https://mcp.crustdata.com/mcp
```

## DataForSEO

Looks up search results, keyword volumes, backlinks, site audits and brand mentions in AI answers.

- **MCP server:** `https://mcp.dataforseo.com/v3/mcp`
- **Connection:** Add it by its address. Sign-in: your account or an API key.
- **Reads:** Google results, keyword volumes, backlinks, AI mentions
- **Writes:** Nothing: it only looks things up
- **Plan you need:** Any account with a balance. There are no plans.
- **Free:** $1 of trial credit, once.
- **Price:** $50 in one payment. Smallest payment. The balance does not expire.
- **Before you connect:** Each request takes money from the balance. A page of Google results starts at $0.0006.
- **Sources:** [docs](https://dataforseo.com/model-context-protocol), [pricing](https://dataforseo.com/pricing), [LeverCrew’s DataForSEO guide](https://www.levercrew.com/ai-tools/dataforseo/)

```bash
claude mcp add --transport http dataforseo https://mcp.dataforseo.com/v3/mcp
```

## DesignerBox

Makes product photos, ads and short videos from a written request, with your brand kit.

- **MCP server:** `https://mcp.designerbox.ai/api`
- **Connection:** Add it by its address. Sign-in: your account.
- **Reads:** brand kit, saved workflows and apps, your pictures and videos, plan and credits
- **Writes:** pictures and ads, videos, avatars, brand profile, workflow runs
- **Plan you need:** Every plan can make pictures from the chat, including Free. Your own product photos and your own prompts start on Pro. Videos start on the next plan up, at €75 a month. From 1 January 2027, only businesses with a valid VAT number can buy a paid plan in the EU.
- **Free:** Pictures for personal use, with a watermark.
- **Price:** €15 a month. First paid plan, for personal use. Pro costs €35 and adds your own photos, your own prompts and the licence for ads and shops.
- **Before you connect:** Each picture or video uses credits from your plan. Your chat asks you before it uses them, and you can turn this question off in the chat app. The assistant can also delete pictures, videos and workflows.
- **Disclosure:** one of LeverCrew’s founders runs this tool.
- **Sources:** [docs](https://designerbox.ai/mcp/docs), [pricing](https://designerbox.ai/pricing)

```bash
claude mcp add --transport http designerbox https://mcp.designerbox.ai/api
```

## ElevenLabs

Makes voice recordings, images, video and music from a description, and builds voice agents.

- **MCP server:** `https://api.elevenlabs.io/v1/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/elevenlabs). Sign-in: your account.
- **Reads:** voice agents, call transcripts, voices, audio you transcribe
- **Writes:** voice recordings, images and video, music and sounds, voice agents
- **Plan you need:** The pages we read name no plan
- **Free:** 10,000 credits a month, without a commercial licence.
- **Price:** $6 a month. Starter, with 30,000 credits
- **Before you connect:** The connector in Claude’s directory makes no images, video or music. For those, add the server address below.
- **Sources:** [docs](https://elevenlabs.io/docs/eleven-api/resources/mcp-server), [pricing](https://elevenlabs.io/pricing), [LeverCrew’s ElevenLabs guide](https://www.levercrew.com/ai-tools/elevenlabs/)

```bash
claude mcp add --transport http elevenlabs https://api.elevenlabs.io/v1/mcp
```

## Exa

Searches the web, reads pages, and runs longer research that can build lists of companies or people.

- **MCP server:** `https://mcp.exa.ai/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/exa-connector). Sign-in: your account or an API key.
- **Reads:** search results, web pages, companies and people, research reports
- **Writes:** Nothing: it only looks things up
- **Plan you need:** Every plan. Basic search also works without an account.
- **Free:** $10 of credit a month.
- **Price:** $4 for 1,000 Lite searches. Auto searches cost $7.
- **Before you connect:** Emails ($0.02) and phone numbers ($0.07) that the research finds cost extra.
- **Sources:** [docs](https://exa.ai/docs/get-started/exa-mcp), [pricing](https://exa.ai/pricing)

```bash
claude mcp add --transport http exa https://mcp.exa.ai/mcp
```

## Firecrawl

Searches the web and reads pages and PDFs, so the assistant can research companies and competitors.

- **MCP server:** `https://mcp.firecrawl.dev/v2/mcp-oauth`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/firecrawl-connector). Sign-in: your account or an API key.
- **Reads:** search results, web pages, PDFs, data lists
- **Writes:** Nothing: it only looks things up
- **Plan you need:** Every plan, including Free
- **Free:** 1,000 credits a month, without a card.
- **Price:** $19 a month. Hobby, with 15,000 credits
- **Before you connect:** One page read costs 1 credit. A missing page (error 404) costs 1 credit too.
- **Sources:** [docs](https://docs.firecrawl.dev/mcp-server), [pricing](https://www.firecrawl.dev/pricing)

```bash
claude mcp add --transport http firecrawl https://mcp.firecrawl.dev/v2/mcp-oauth
```

## FullEnrich

Finds people and companies, looks up work emails and mobile numbers, and exports the list as a file.

- **MCP server:** `https://mcp.fullenrich.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/fullenrich-mcp). Sign-in: your account or an API key.
- **Reads:** people, companies, work emails, mobile numbers
- **Writes:** Nothing: it only looks things up
- **Plan you need:** Pro, Enterprise or the free trial
- **Price:** €29 a month. Pro, with 500 credits
- **Before you connect:** The connector does not ask before it spends credits. Tell the assistant to show the cost first.
- **Sources:** [docs](https://help.fullenrich.com/en/articles/14190120-mcp-server), [pricing](https://fullenrich.com/pricing)

```bash
claude mcp add --transport http fullenrich https://mcp.fullenrich.com/mcp
```

## Google Ads

Reports on campaigns and adds assets, labels and negative keywords. It cannot create campaigns or change budgets.

- **MCP server:** You install it
- **Connection:** A technical person installs it with the maker’s guide. Sign-in: your account or an API key.
- **Reads:** campaign reports, search terms, keywords, accounts
- **Writes:** text and image assets, labels, negative keywords
- **Plan you need:** Any account, plus a Google Cloud project
- **Price:** You pay for the ads only. No subscription. The server is open source.
- **Before you connect:** Google does not host this server. A technical person installs it, and Google must approve API access first.
- **Sources:** [docs](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server), [pricing](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server), [LeverCrew’s Google Ads guide](https://www.levercrew.com/ai-tools/google-ads/)

## Google Analytics

Answers questions about website visitors, traffic sources and conversions.

- **MCP server:** You install it
- **Connection:** A technical person installs it with the maker’s guide. Sign-in: your account or an API key.
- **Reads:** traffic reports, live visitors, funnels, account settings
- **Writes:** notes on reports, custom dimensions, key events
- **Plan you need:** Any Google Analytics account, plus a Google Cloud project
- **Free:** Standard Google Analytics.
- **Price:** Free. The standard version. The server is open source.
- **Before you connect:** Google does not host this server, so a technical person installs it. It only reads until you turn on write mode.
- **Sources:** [docs](https://developers.google.com/analytics/devguides/MCP), [pricing](https://marketingplatform.google.com/about/analytics/compare/), [LeverCrew’s Google Analytics guide](https://www.levercrew.com/ai-tools/google-analytics/)

## Holded

Answers questions about invoices and payments, drafts quotes, adds contacts and moves CRM deals.

- **MCP server:** `https://mcp.holded.com/mcp`
- **Connection:** Add it by its address. Sign-in: your account.
- **Reads:** invoices and quotes, payments, contacts and deals, stock
- **Writes:** quotes and invoices, contacts and deals, notes, payment records
- **Plan you need:** Every paid plan. The free Light plan has no access.
- **Price:** €19 a month. Starter, for one freelancer
- **Before you connect:** Plans for companies start at €34 a month before tax. You choose read only or read and write when you connect.
- **Sources:** [docs](https://www.holded.com/es/desarrolladores/mcp), [pricing](https://www.holded.com/pricing), [LeverCrew’s Holded guide](https://www.levercrew.com/ai-tools/holded/)

```bash
claude mcp add --transport http holded https://mcp.holded.com/mcp
```

## HubSpot

Finds and updates CRM records, logs notes and tasks, reports on campaigns and drafts marketing emails.

- **MCP server:** `https://mcp.hubspot.com/anthropic`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/hubspot). Sign-in: your account.
- **Reads:** contacts and deals, tickets, email results, page traffic
- **Writes:** contacts and deals, notes and tasks, email drafts, landing pages
- **Plan you need:** Every plan, including the free tools
- **Free:** The free CRM, with no end date.
- **Price:** $20 per user a month. Starter, for one user
- **Before you connect:** A HubSpot admin must approve the connector before other users can connect it.
- **Sources:** [docs](https://knowledge.hubspot.com/integrations/set-up-and-use-the-hubspot-connector-for-claude), [pricing](https://www.hubspot.com/products/crm/starter), [LeverCrew’s HubSpot guide](https://www.levercrew.com/ai-tools/hubspot/)

```bash
claude mcp add --transport http hubspot https://mcp.hubspot.com/anthropic
```

## Hunter

Finds and checks work email addresses, saves leads and starts email sequences.

- **MCP server:** `https://mcp.hunter.io/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/hunter). Sign-in: your account or an API key.
- **Reads:** work emails, email checks, companies, sequence results
- **Writes:** leads and lists, email sequences, CRM leads
- **Plan you need:** Every plan, including Free
- **Free:** 50 credits a month and one email account.
- **Price:** €49 a month. Starter, with 2,000 credits
- **Before you connect:** Hunter’s pages give no price for phone numbers. Monthly credits do not move to the next month.
- **Sources:** [docs](https://hunter.io/mcp), [pricing](https://hunter.io/pricing)

```bash
claude mcp add --transport http hunter https://mcp.hunter.io/mcp
```

## Instantly

Creates email campaigns, adds leads, reads results and answers replies.

- **MCP server:** `https://mcp.instantly.ai`
- **Connection:** Add it by its address. Sign-in: your account or an API key.
- **Reads:** campaigns and results, leads, replies, sending accounts
- **Writes:** campaigns, leads, replies
- **Plan you need:** A paid Outreach plan with API access
- **Price:** $47 a month. Growth, with 5,000 emails a month
- **Before you connect:** Instantly’s pages disagree on Growth. The help centre says Growth includes the API. The price table does not say. Ask before you pay.
- **Sources:** [docs](https://developer.instantly.ai/mcp/introduction), [pricing](https://instantly.ai/pricing)

```bash
claude mcp add --transport http instantly https://mcp.instantly.ai
```

## Intercom

Searches customer conversations and contacts, writes help articles and adds internal notes.

- **MCP server:** `https://mcp.intercom.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/intercom-connector). Sign-in: your account or an API key.
- **Reads:** conversations and tickets, contacts, companies, help articles
- **Writes:** help articles, internal notes, conversation status
- **Plan you need:** Intercom’s docs name no plan
- **Price:** $39 per user a month. Essential, for one user
- **Before you connect:** The connector in Claude’s directory reaches US workspaces only. A workspace in the EU needs the EU address.
- **Sources:** [docs](https://developers.intercom.com/docs/guides/mcp), [pricing](https://www.intercom.com/pricing)

```bash
claude mcp add --transport http intercom https://mcp.intercom.com/mcp
```

## Klaviyo

Reports on campaigns and flows, looks up profiles and segments, and creates campaigns and templates.

- **MCP server:** `https://mcp.klaviyo.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/klaviyo). Sign-in: your account.
- **Reads:** campaign reports, customer profiles, lists and segments, catalogue items
- **Writes:** campaigns, email templates, flows, profiles
- **Plan you need:** Klaviyo’s docs name no plan limit
- **Free:** 250 active profiles and 500 emails a month.
- **Price:** $20 a month. Email plan, for 500 active profiles
- **Before you connect:** The server includes a tool that sends a campaign. Add read-only=true to the address if the assistant should only read.
- **Sources:** [docs](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server), [pricing](https://www.klaviyo.com/pricing), [LeverCrew’s Klaviyo guide](https://www.levercrew.com/ai-tools/klaviyo/)

```bash
claude mcp add --transport http klaviyo https://mcp.klaviyo.com/mcp
```

## lemlist

Builds outreach campaigns, finds leads and their emails, and starts or pauses a campaign.

- **MCP server:** `https://app.lemlist.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/lemlist). Sign-in: your account or an API key.
- **Reads:** campaign results, leads and status, people database
- **Writes:** campaigns, leads, campaign status
- **Plan you need:** Email plan or above
- **Price:** $69 a month. Email plan, with 50,000 emails a month
- **Before you connect:** Emails and phone numbers use credits that you buy separately, from $20 a month.
- **Sources:** [docs](https://developer.lemlist.com/mcp/setup), [pricing](https://www.lemlist.com/pricing)

```bash
claude mcp add --transport http lemlist https://app.lemlist.com/mcp
```

## Lusha

Finds contacts and companies, adds emails and phone numbers, and sends the list to your CRM.

- **MCP server:** `https://mcp.lusha.com`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/lusha-connector). Sign-in: your account or an API key.
- **Reads:** contacts, companies, buying signals, similar companies
- **Writes:** Lusha tables, CRM records, ideal customer profiles
- **Plan you need:** Every plan, with limits on Free and Starter
- **Free:** 40 credits a month.
- **Price:** $49.90 a month. Starter, with 400 credits for one user
- **Before you connect:** Starter credits do not move to the next month. Lusha’s pages disagree on whether an empty search uses a credit.
- **Sources:** [docs](https://docs.lusha.com/mcp/overview), [pricing](https://www.lusha.com/pricing/)

```bash
claude mcp add --transport http lusha https://mcp.lusha.com
```

## Mailchimp

Reads campaign results and audiences, builds segments, and drafts campaigns that you confirm.

- **MCP server:** `https://mcp.mailchimp.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/intuit-mailchimp). Sign-in: your account.
- **Reads:** campaign reports, audiences, segments, products sold
- **Writes:** campaign drafts, segments, test emails, scheduled campaigns
- **Plan you need:** Any plan, including Free
- **Free:** 250 contacts and 500 emails a month.
- **Price:** €12.18 a month. Essentials, for 500 contacts
- **Before you connect:** The connector in Claude’s directory only plans and drafts. Reports and scheduling need the server address below.
- **Sources:** [docs](https://mailchimp.com/developer/mcp/), [pricing](https://mailchimp.com/pricing/marketing/)

```bash
claude mcp add --transport http mailchimp https://mcp.mailchimp.com/mcp
```

## Make

Runs your Make automations from the chat. On paid plans it can also build, change and delete them.

- **MCP server:** `https://mcp.make.com`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/make-connector). Sign-in: your account or an API key.
- **Reads:** automations, run results, stored data
- **Writes:** automations, stored data, webhooks, teams
- **Plan you need:** Every plan runs automations. Paid plans also build them.
- **Free:** 1,000 credits a month. The assistant can only run automations.
- **Price:** $12 a month. Core, with 10,000 credits
- **Before you connect:** An automation must be active and set to run on demand before the assistant can start it.
- **Sources:** [docs](https://developers.make.com/mcp-server), [pricing](https://www.make.com/en/pricing)

```bash
claude mcp add --transport http make https://mcp.make.com
```

## Meta Ads

Reports on Facebook and Instagram ads, and creates or edits campaigns, ads, audiences and A/B tests.

- **MCP server:** `https://mcp.facebook.com/ads` (beta)
- **Connection:** Add it by its address. Sign-in: your account or an API key.
- **Reads:** campaign reports, pixel quality, catalogue errors, activity log
- **Writes:** campaigns and ads, audiences, product catalogues, A/B tests
- **Plan you need:** Any ad account, when Meta has given it access
- **Price:** You pay for the ads only. No subscription. Meta charges nothing extra to connect.
- **Before you connect:** Not every account has access yet. New campaigns start as drafts, and an admin can block budget changes.
- **Sources:** [docs](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview), [pricing](https://www.facebook.com/business/ads/pricing), [LeverCrew’s Meta Ads guide](https://www.levercrew.com/ai-tools/meta-ads/)

```bash
claude mcp add --transport http meta-ads https://mcp.facebook.com/ads
```

## More.You

Builds a link in bio page, one page with all your links for Instagram or TikTok, and reads its views and clicks.

- **MCP server:** `https://mcp.more.you/api`
- **Connection:** Add it by its address. Sign-in: your account.
- **Reads:** pages and links, page design, views and clicks, number of email signups
- **Writes:** pages, links, products and other blocks, page design, custom domain
- **Plan you need:** Every plan, including Free. The limits of your plan are the same as in the editor.
- **Free:** One page, with views and clicks for the last 7 and 30 days.
- **Price:** $7 a month. First paid plan. It adds your own domain and removes the More.You badge.
- **Before you connect:** New pages start unpublished. On a published page, visitors see each change at once.
- **Disclosure:** one of LeverCrew’s founders runs this tool.
- **Sources:** [docs](https://more.you/mcp/docs), [pricing](https://more.you/pricing)

```bash
claude mcp add --transport http moreyou https://mcp.more.you/api
```

## n8n

Finds, runs, tests and builds n8n workflows, such as sending a new lead to the right person.

- **MCP server:** Your own n8n address
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/n8n). Sign-in: your account or an API key.
- **Reads:** previews of all workflows, full workflows you turn on, run results, data tables
- **Writes:** workflows, workflow runs, data tables
- **Plan you need:** Every hosted plan, or n8n on your own server
- **Free:** The Community Edition on your own server.
- **Price:** €24 a month. Starter, with 2,500 workflow runs
- **Before you connect:** An owner or admin turns on MCP, then each workflow. Every n8n account has its own server address.
- **Sources:** [docs](https://docs.n8n.io/connect/connect-to-n8n-mcp-server), [pricing](https://n8n.io/pricing/), [LeverCrew’s n8n guide](https://www.levercrew.com/ai-tools/n8n/)

## Peec AI

Reports how AI assistants mention your brand and competitors, and edits the prompts you track.

- **MCP server:** `https://api.peec.ai/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/peec-ai). Sign-in: your account or an API key.
- **Reads:** brand visibility in AI, competitors, pages that AI cites, recommended actions
- **Writes:** tracked prompts, topics and tags, brands
- **Plan you need:** Every plan
- **Price:** $95 a month. Starter, with 50 prompts and 3 AI models
- **Before you connect:** Most changes need the Editor role in Peec AI.
- **Sources:** [docs](https://docs.peec.ai/mcp/introduction), [pricing](https://peec.ai/pricing)

```bash
claude mcp add --transport http peecai https://api.peec.ai/mcp
```

## Pipedrive

Finds deals and contacts, updates records, plans follow-up activities, and drafts or sends emails.

- **MCP server:** `https://mcp.pipedrive.ai/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/pipedrive-mcp). Sign-in: your account.
- **Reads:** deals and leads, contacts, activities and notes, emails
- **Writes:** deals and leads, activities and notes, emails, products, projects (paid add-on)
- **Plan you need:** All four paid plans
- **Price:** $14 per user a month, billed yearly. Lite, the first plan
- **Before you connect:** Each plan has a daily limit for connected tools. When it ends, requests stop until the next day.
- **Sources:** [docs](https://support.pipedrive.com/en/article/mcp), [pricing](https://www.pipedrive.com/en/pricing)

```bash
claude mcp add --transport http pipedrive https://mcp.pipedrive.ai/mcp
```

## PostNext

Writes and schedules posts for Instagram, TikTok, LinkedIn, X and Threads, and reads post results from Instagram and X.

- **MCP server:** `https://mcp.postnext.io/api`
- **Connection:** [Listed in Claude’s directory](https://claude.ai/directory/postnext). Sign-in: your account or an API key.
- **Reads:** social accounts, drafts, scheduled posts, Instagram and X results, brand profile
- **Writes:** drafts, scheduled posts, uploads of your own images and videos
- **Plan you need:** Every plan, including Free. Suggestions for the best time to post need a paid plan. From 1 January 2027, only businesses with a valid VAT number can buy a paid plan in the EU.
- **Free:** 1 social account and 10 posts a month. Drafts do not count.
- **Price:** €19 a month. First paid plan, for one person and 15 social accounts
- **Before you connect:** LinkedIn posts go to your personal profile, not to a company page. By default, TikTok posts go to your TikTok inbox, and you publish them there.
- **Disclosure:** one of LeverCrew’s founders runs this tool.
- **Sources:** [docs](https://postnext.io/docs/mcp), [pricing](https://postnext.io/pricing)

```bash
claude mcp add --transport http postnext https://mcp.postnext.io/api
```

## PrestaShop

Finds products, orders and customers, and updates products, images and order status.

- **MCP server:** You install it
- **Connection:** A technical person installs it with the maker’s guide. Sign-in: your account or an API key.
- **Reads:** products and stock, orders and delivery, customers, newsletter subscribers
- **Writes:** products, product images, orders, customers
- **Plan you need:** A store with PrestaShop’s MCP module
- **Price:** Free download. PrestaShop Classic. You pay for hosting. We found no public price for the MCP module.
- **Before you connect:** You install a module and get your own server address. A Viewer can only read, and an Editor can change data.
- **Sources:** [docs](https://prestashop.com/docs/mcp-server/), [pricing](https://prestashop.com/prestashop-offers/classic/)

## Reply.io

Builds outreach sequences, manages contacts, answers replies and approves AI drafts.

- **MCP server:** `https://mcp.reply.io/`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/reply-io-mcp-for-claude). Sign-in: your account or an API key.
- **Reads:** sequences and results, contacts, inbox, AI drafts
- **Writes:** sequences, contacts, replies, tasks
- **Plan you need:** Every plan and the free trial
- **Price:** $59 per user a month. Email Volume, with 1,000 active contacts
- **Before you connect:** When you sign in with your account, the assistant gets every tool. An API key can have fewer rights.
- **Sources:** [docs](https://docs.reply.io/mcp/overview), [pricing](https://reply.io/pricing/)

```bash
claude mcp add --transport http replyio https://mcp.reply.io/
```

## Salesforce

Answers questions about deals and accounts, sums up support cases, and creates, updates or deletes records.

- **MCP server:** `https://api.salesforce.com/platform/mcp/v1/platform/headless`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/salesforce-connector). Sign-in: your account.
- **Reads:** accounts, deals, support cases
- **Writes:** accounts and deals, campaigns
- **Plan you need:** Enterprise Edition or above, with Flex Credits. Core has replaced Enterprise. In Claude: Team or Enterprise.
- **Price:** €195 per user a month, billed yearly. Core, the plan that replaced Enterprise
- **Before you connect:** The address works only with a key and a secret from your Salesforce admin. An owner of your Claude organization adds the connector.
- **Sources:** [docs](https://support.claude.com/en/articles/16952184-set-up-salesforce-in-claude-for-your-organization), [pricing](https://www.salesforce.com/eu/sales/pricing/), [LeverCrew’s Salesforce guide](https://www.levercrew.com/ai-tools/salesforce/)

## SE Ranking

Looks up keywords, backlinks, rankings and AI mentions, and creates projects, tracked keywords and audits.

- **MCP server:** `https://api.seranking.com/mcp`
- **Connection:** Listed in Claude’s directory. Sign-in: your account or an API key.
- **Reads:** keywords, backlinks, rankings and audits, AI mentions
- **Writes:** projects, tracked keywords, site audits, sub-accounts
- **Plan you need:** Every subscription and every API plan
- **Price:** €45 in one payment. Pay as you go, for 250,000 API credits. The Core plan costs €109 a month.
- **Before you connect:** The assistant can delete projects, and you cannot undo that from Claude.
- **Sources:** [docs](https://seranking.com/api/integrations/mcp/), [pricing](https://seranking.com/api-pricing.html)

```bash
claude mcp add --transport http seranking https://api.seranking.com/mcp
```

## Semrush

Looks up keywords, competitors, backlinks, website traffic, tracked positions and site audits.

- **MCP server:** `https://mcp.semrush.com/v2/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/semrush). Sign-in: your account or an API key.
- **Reads:** keywords, backlinks, traffic estimates, rankings and audits
- **Writes:** Nothing: it only looks things up
- **Plan you need:** Starter or Pro+. Advanced needs extra API units.
- **Price:** €190 a month. Starter, with 50,000 API units
- **Before you connect:** Most reports use API units. The free plan does not include the connector.
- **Sources:** [docs](https://developer.semrush.com/api/v4/semrush-mcp/overview/), [pricing](https://www.semrush.com/pricing/), [LeverCrew’s Semrush guide](https://www.levercrew.com/ai-tools/semrush/)

```bash
claude mcp add --transport http semrush https://mcp.semrush.com/v2/mcp
```

## Shopify

Reads products, orders, customers and sales, and creates products, changes stock and makes discount codes.

- **MCP server:** `https://mcp.shopify.com`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/shopify). Sign-in: your account.
- **Reads:** products, orders and customers, stock, store reports
- **Writes:** products, stock, discount codes, product images
- **Plan you need:** Shopify’s pages that we read name no plan limit
- **Price:** €32 a month. Basic, for one online store
- **Before you connect:** For a store you already have, use the connector in Claude’s directory. The public address only starts new stores.
- **Sources:** [docs](https://help.shopify.com/en/manual/ai-powered-tools/connecting-ai-tools), [pricing](https://www.shopify.com/pricing), [LeverCrew’s Shopify guide](https://www.levercrew.com/ai-tools/shopify/)

## Similarweb

Looks up traffic, traffic sources, audience and similar sites for any website or app.

- **MCP server:** `https://mcp.similarweb.com`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/similarweb). Sign-in: your account.
- **Reads:** website traffic, traffic sources, audiences, app data
- **Writes:** Nothing: it only looks things up
- **Plan you need:** API-only, Business or Enterprise
- **Price:** Price on request. Only the sales team gives the price
- **Before you connect:** Plans with a public price start at $129 a month. The MCP guide does not say if they include the connector.
- **Sources:** [docs](https://docs.similarweb.com/api-v5/mcp/getting-started-2/overview), [pricing](https://www.similarweb.com/packages/sales/)

```bash
claude mcp add --transport http similarweb https://mcp.similarweb.com
```

## Smartlead

Builds email campaigns, adds leads, checks mailbox health and answers replies.

- **MCP server:** `https://mcp.smartlead.ai/mcp`
- **Connection:** Add it by its address. Sign-in: your account or an API key.
- **Reads:** campaigns and results, replies, leads, mailbox health
- **Writes:** campaigns, leads, replies, delivery tests
- **Plan you need:** Any paid plan, says the MCP guide
- **Price:** $39 a month. Base, with 6,000 emails a month
- **Before you connect:** Smartlead’s price file says that Base has no API, and Pro starts at $94 a month. Ask before you pay.
- **Sources:** [docs](https://api.smartlead.ai/mcp/overview), [pricing](https://www.smartlead.ai/pricing)

```bash
claude mcp add --transport http smartlead https://mcp.smartlead.ai/mcp
```

## Stripe

Reads customers, payments and subscription numbers, and creates payment links, coupons and invoices.

- **MCP server:** `https://mcp.stripe.com`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/stripe-connector). Sign-in: your account or an API key.
- **Reads:** customers, invoices and payments, balances, sales reports
- **Writes:** payment links, coupons, invoices, refunds
- **Plan you need:** Any Stripe account. The docs name no plan.
- **Price:** 1.5% + €0.25 for a payment with a standard European card. No monthly plan.
- **Before you connect:** It can change live payment data, refunds included. Keep your approval on for every change.
- **Sources:** [docs](https://docs.stripe.com/mcp), [pricing](https://stripe.com/en-es/pricing)

```bash
claude mcp add --transport http stripe https://mcp.stripe.com
```

## Supermetrics

Brings numbers from your ad, analytics, CRM and shop accounts into one chat, and can edit ad campaigns.

- **MCP server:** `https://mcp.supermetrics.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/supermetrics-connector). Sign-in: your account or an API key.
- **Reads:** Google, Meta and TikTok ads, Google Analytics, CRM and shop data, social media results
- **Writes:** ad campaigns, social media posts, dashboards, audiences
- **Plan you need:** Any subscription
- **Price:** €52 a month. Starter, with 2 data sources and 1 destination (where the data goes)
- **Before you connect:** On Starter, Claude uses the only destination. Google Sheets costs extra. Campaign changes stay off until you turn them on.
- **Sources:** [docs](https://docs.supermetrics.com/docs/supermetrics-mcp-server), [pricing](https://supermetrics.com/pricing)

```bash
claude mcp add --transport http supermetrics https://mcp.supermetrics.com/mcp
```

## Tavily

Searches the web, reads pages or whole sites, and returns researched answers with sources.

- **MCP server:** `https://mcp.tavily.com/mcp/`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/tavily-connector). Sign-in: your account or an API key.
- **Reads:** search results, web pages, whole sites, answers with sources
- **Writes:** Nothing: it only looks things up
- **Plan you need:** Any plan. Requests use the plan’s credits.
- **Free:** 1,000 credits a month, without a card.
- **Price:** $30 a month. Project, with 4,000 credits
- **Before you connect:** One long research request can use up to 250 credits. A basic search uses 1.
- **Sources:** [docs](https://docs.tavily.com/documentation/mcp), [pricing](https://www.tavily.com/pricing)

```bash
claude mcp add --transport http tavily https://mcp.tavily.com/mcp/
```

## TikTok Ads

Reports on TikTok ads, and creates or edits campaigns, budgets, audiences and product catalogues.

- **MCP server:** `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-layer`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/tiktok-for-business). Sign-in: your account.
- **Reads:** campaign reports, audiences, catalogues, conversions
- **Writes:** campaigns and ads, budgets, audiences, catalogues
- **Plan you need:** Any TikTok for Business account
- **Price:** You pay for the ads only. No subscription. TikTok publishes no fee for the server.
- **Before you connect:** The connection lasts 30 days. Then you approve it again with the same account.
- **Sources:** [docs](https://business-api.tiktok.com/portal/docs/how-to-connect-to-tiktok-for-business-mcp-server/v1.3), [pricing](https://ads.tiktok.com/help/article/budget)

```bash
claude mcp add --transport http tiktok-ads https://business-api.tiktok.com/open_mcp/tt-ads-mcp-layer
```

## Webflow

Edits pages, updates website content in bulk, changes SEO titles and reads form submissions.

- **MCP server:** `https://mcp.webflow.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/webflow). Sign-in: your account.
- **Reads:** pages, content lists (CMS), form submissions, comments
- **Writes:** pages, content lists (CMS), SEO titles, design styles
- **Plan you need:** Every site plan, including the free Starter
- **Free:** A webflow.io address, 2 pages and 50 form submissions.
- **Price:** $25 a month. Basic, for one site without a CMS
- **Before you connect:** It cannot create a new site, so make the site in Webflow first. Traffic data is a paid extra.
- **Sources:** [docs](https://developers.webflow.com/mcp/reference/overview), [pricing](https://webflow.com/pricing)

```bash
claude mcp add --transport http webflow https://mcp.webflow.com/mcp
```

## Windsor.ai

Brings numbers from your ad, analytics, social and shop accounts into one chat, and can change campaigns and posts.

- **MCP server:** `https://mcp.windsor.ai/`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/windsor-ai-connector). Sign-in: your account or an API key.
- **Reads:** Google, Meta and TikTok ads, Search Console, social media results, CRM and shop data
- **Writes:** campaigns and budgets, Instagram and Facebook posts, Google Business Profile, Salesforce records
- **Plan you need:** Every plan, including Free
- **Free:** 1 data source, 1 account and the last 30 days of data.
- **Price:** $23 a month. Basic, with 3 data sources
- **Before you connect:** Changes are on from the start, and some can run without a question. In Claude, set each one to Always ask.
- **Sources:** [docs](https://windsor.ai/documentation/mcp/), [pricing](https://windsor.ai/pricing/)

```bash
claude mcp add --transport http windsorai https://mcp.windsor.ai/
```

## WooCommerce

Finds products, orders and customers, creates products and coupons, and answers reviews.

- **MCP server:** `https://public-api.wordpress.com/wpcom/v2/mcp/v1` (beta)
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/wordpress-com). Sign-in: your account.
- **Reads:** products and reviews, orders and refunds, customers, coupons
- **Writes:** products, orders and refunds, coupons, review replies
- **Plan you need:** A store connected to WordPress.com
- **Free:** The WooCommerce plugin.
- **Price:** Free plugin. You pay for hosting, payment fees and paid extensions.
- **Before you connect:** WooCommerce calls this a developer preview. One tool can make a refund, so keep your approval on.
- **Sources:** [docs](https://developer.woocommerce.com/docs/features/mcp/), [pricing](https://woocommerce.com/pricing/)

```bash
claude mcp add --transport http woocommerce https://public-api.wordpress.com/wpcom/v2/mcp/v1
```

## WordPress.com

Writes and updates posts and pages, answers comments, and reports which pages get traffic.

- **MCP server:** `https://public-api.wordpress.com/wpcom/v2/mcp/v1`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/wordpress-com). Sign-in: your account.
- **Reads:** posts and pages, traffic, comments, site settings
- **Writes:** posts and pages, comments, categories and tags, image captions
- **Plan you need:** Every WordPress.com site, including free sites
- **Free:** A site that shows WordPress.com ads.
- **Price:** $9 a month. Personal, before tax
- **Before you connect:** A site on your own hosting needs the free Jetpack plugin. Deleted images and categories cannot come back.
- **Sources:** [docs](https://wordpress.com/support/mcp/mcp-server/), [pricing](https://wordpress.com/pricing/), [LeverCrew’s WordPress.com guide](https://www.levercrew.com/ai-tools/wordpress/)

```bash
claude mcp add --transport http wordpress https://public-api.wordpress.com/wpcom/v2/mcp/v1
```

## Zapier

Takes actions in more than 10,000 connected apps, such as CRM updates and emails, and builds automations.

- **MCP server:** `https://mcp.zapier.com/api/v1/connect`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/zapier-connector). Sign-in: your account.
- **Reads:** data in connected apps, CRM contacts, emails, run history
- **Writes:** messages and emails, CRM records, spreadsheet rows, automations
- **Plan you need:** Every plan, including Free
- **Free:** 100 tasks a month and automations of two steps.
- **Price:** $29.99 a month. Professional, with 750 tasks
- **Before you connect:** Requests from AI assistants are free until 5 January 2027. After that, each successful request uses 1 task from your plan.
- **Sources:** [docs](https://docs.zapier.com/mcp/home), [pricing](https://zapier.com/pricing), [LeverCrew’s Zapier guide](https://www.levercrew.com/ai-tools/zapier/)

```bash
claude mcp add --transport http zapier https://mcp.zapier.com/api/v1/connect
```

## Zoho CRM

Searches leads and deals, adds notes and tags, and changes CRM fields. It can also delete records.

- **MCP server:** `https://crm.zohomcp.com/mcp/message`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/zohocrm). Sign-in: your account.
- **Reads:** leads and deals, contacts, fields and layouts
- **Writes:** leads and deals, notes and tags, custom fields
- **Plan you need:** Every plan, at no extra cost
- **Free:** Up to 3 users.
- **Price:** $20 per user a month. Standard, for one user
- **Before you connect:** Each data region has its own server address, such as .com or .eu. Use the one of your Zoho account.
- **Sources:** [docs](https://www.zoho.com/crm/developer/docs/mcp/overview.html), [pricing](https://www.zoho.com/crm/zohocrm-pricing.html)

```bash
claude mcp add --transport http zohocrm https://crm.zohomcp.com/mcp/message
```

## ZoomInfo

Researches companies, finds and completes contact records, and builds audience lists.

- **MCP server:** `https://mcp.zoominfo.com/mcp`
- **Connection:** [Listed in Claude’s directory](https://claude.com/marketplace/plugins/zoominfo-connector). Sign-in: your account.
- **Reads:** contacts, companies, buying signals, company news
- **Writes:** audience lists, list rows, your sales context
- **Plan you need:** Pay as you go (access is free), Teams or Enterprise
- **Free:** A new account gets 1,000 ZoomInfo credits once.
- **Price:** $20 in one payment. Smallest credit purchase, for up to 10 users
- **Before you connect:** Pay as you go does not include mobile numbers. The Teams plan starts at $3,000 a year.
- **Sources:** [docs](https://docs.zoominfo.com/docs/connect-to-zoominfo-mcp), [pricing](https://www.zoominfo.com/pricing)

```bash
claude mcp add --transport http zoominfo https://mcp.zoominfo.com/mcp
```
