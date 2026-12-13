# Nataliya Kuziv — AI & n8n Automation Portfolio

![AI automation that works with people: n8n, AI agents, CRM and API integrations](assets/banner.png)

I build AI-powered automations that take repetitive work off your team: sales pipelines, CRM sync, data enrichment, and AI agents that run reliably in production.

**Background:** medical doctor → frontend developer (5+ years) → n8n & AI automation consultant.
I focus on business results first and technology second.

---

## Case studies

29 projects, grouped by type. Each page shows the problem, how the automation works, the result and screenshots where I can share them.

### Client projects

Real client work under NDA. Descriptions are generalized.

| Project | What it does | Stack |
|---|---|---|
| [AI-powered B2B sales pipeline & database migration](case-studies/ai-b2b-sales-pipeline/README.md) | Researches 75 companies and prepares up to 250 personalized emails every night, with human approval | n8n · PostgreSQL · OpenAI · SendGrid |
| [n8n automation: Stripe payment to SaaS account access & CRM automation](case-studies/stripe-payment-to-saas-access/README.md) | Creates, pauses, restores and suspends SaaS accounts automatically from Stripe payment events | n8n · Stripe webhooks · REST API · CRM · Slack |
| [n8n automation: two-way email automation & CRM sync (self-hosted)](case-studies/two-way-email-crm-sync/README.md) | Keeps contacts, tags and UTM data in sync between the email platform and the CRM, with no loops | n8n (self-hosted on Railway) · PostgreSQL · Email platform API · CRM API |
| [GoHighLevel automation: CRM audit & workflow fixes with n8n](case-studies/gohighlevel-crm-audit/README.md) | Found and fixed the root causes of CRM problems for an online education company, with SOPs | GoHighLevel · n8n · Kit · Booking tools · Conversational AI |
| [n8n & CRM automation: instant course access after payment](case-studies/course-access-after-payment/README.md) | Gives every buyer course access in seconds, and unlocks a bonus course on day 28 | GoHighLevel · Kajabi · n8n · Kit API · UTM tracking |
| [n8n automation: geo enrichment with PostgreSQL & Wikipedia data](case-studies/geo-enrichment-postgresql/README.md) | Adds a region and a map link to every company by postcode, with reference data refreshed weekly | n8n · PostgreSQL · MediaWiki API |

### AI agents, RAG and document AI

| Project | What it does | Stack |
|---|---|---|
| [AI patient intake agent with HubSpot](case-studies/ai-patient-intake-agent/README.md) | Sorts clinic intake requests by urgency and specialty with AI and syncs them to HubSpot, while the AI never sees patient identity | Claude Code · TypeScript · Anthropic Claude · HubSpot API · SQLite |
| [AI voice agent in n8n: Vapi booking with Google Calendar & NocoDB](case-studies/ai-voice-booking-agent/README.md) | Books and cancels barbershop appointments by phone, 24/7, with real-time staff availability | n8n · Vapi · MCP · OpenAI · Google Gemini · NocoDB · Google Calendar |
| [AI agent automation in n8n: Airtable database assistant with Gemini](case-studies/airtable-ai-agent-gemini/README.md) | Answers plain-language questions about live Airtable data, with its own filters and calculations | n8n · Google Gemini · Airtable · JavaScript · Vector store |
| [n8n RAG chatbot: AI automation for Q&A over Google Drive PDFs](case-studies/rag-chatbot-google-drive-pdfs/README.md) | Answers questions from PDF manuals and policies, only from what the documents say | n8n · Google Drive · Google Gemini · Vector store · RAG |
| [AI agent in n8n: Gemini with Postgres memory & Supabase vector store](case-studies/ai-agent-postgres-memory-supabase/README.md) | A chat assistant that remembers the conversation and finds content by meaning | n8n · Google Gemini · PostgreSQL · Supabase · OpenAI embeddings |
| [n8n automation: knowledge base sync to Supabase vector store](case-studies/kb-sync-supabase-vector-store/README.md) | Adds only new records to a RAG knowledge base, so nothing is embedded twice | n8n · NocoDB · Supabase · OpenAI embeddings |
| [AI automation in n8n: PDF purchase order parser, Claude to Google Sheets](case-studies/pdf-purchase-order-parser-claude/README.md) | Reads PDF purchase orders from Gmail with Claude and writes headers and line items to Google Sheets | n8n · Gmail · Anthropic Claude · Google Sheets · JavaScript |

### CRM and marketing automation

| Project | What it does | Stack |
|---|---|---|
| [Website contact form to HubSpot CRM: every message becomes a lead](case-studies/website-lead-form-hubspot/README.md) | Sends website messages straight to HubSpot as leads, with an email alert and no email app needed | HTML · JavaScript · HubSpot Forms API · HubSpot CRM |
| [HubSpot CRM setup: sales pipeline, deals & email sync](case-studies/hubspot-crm-setup/README.md) | One CRM where a small sales team sees every deal, its stage and its emails | HubSpot (pipelines, properties, workflows, email sync) |
| [Make automation: ActiveCampaign to HubSpot contact & deal sync](case-studies/activecampaign-hubspot-sync-make/README.md) | Passes each contact to HubSpot, creates a deal and links both records with IDs | Make (Integromat) · ActiveCampaign · HubSpot |
| [Zapier automation: ClickFunnels leads to a Google Sheets CRM](case-studies/zapier-clickfunnels-leads-sheets/README.md) | Adds new leads and updates existing ones, so the CRM sheet has no duplicates | Zapier · ClickFunnels · Google Sheets |
| [Make automation: ClickFunnels to Google Sheets CRM & ActiveCampaign](case-studies/clickfunnels-sheets-activecampaign-make/README.md) | Captures every form lead, sends the right emails and alerts sales on call requests | Make (Integromat) · ClickFunnels · Google Sheets · ActiveCampaign |
| [Webinar funnel: ActiveCampaign email automation & landing pages](case-studies/webinar-funnel-activecampaign/README.md) | A full webinar funnel from registration to sales: 9 pages and 12 automated emails | ActiveCampaign · Landing pages · Email automation |
| [AI ad creative analyzer: Google Sheets + OpenAI + Airtable](case-studies/ai-ad-creative-analyzer/README.md) | Analyzes competitor ad images with OpenAI vision and turns insights into design tasks, in one click | Google Sheets · Google Apps Script · OpenAI (vision) · Airtable API |

### Data pipelines, integrations and scraping

| Project | What it does | Stack |
|---|---|---|
| [n8n automation: e-commerce order routing to Airtable + Discord alerts](case-studies/ecommerce-order-routing-airtable/README.md) | Routes each store order by status to Airtable and alerts the team in Discord | n8n · Webhooks · Airtable · Discord |
| [n8n automation: merge 2 APIs, enrich & load 2,000 records to Airtable](case-studies/merge-apis-enrich-airtable/README.md) | Joins two API sources with different fields, adds country data and loads it to Airtable in batches | n8n · REST APIs · Airtable · JavaScript |
| [n8n automation: scheduled API sync with upsert to NocoDB](case-studies/scheduled-api-sync-upsert-nocodb/README.md) | Keeps a database current on a schedule: updates existing records and creates new ones, no duplicates | n8n · REST API · NocoDB |
| [n8n web scraping: HTTP Request + HTML parser for structured data](case-studies/web-scraping-http-html/README.md) | Pulls data from a web page into a structured list, ready for a sheet, CRM or AI step | n8n · HTTP Request · HTML node (CSS selectors) |
| [n8n advanced web scraping: headless Chrome for JavaScript sites](case-studies/headless-chrome-scraping/README.md) | Gets data from pages that render with JavaScript, where a simple HTTP request returns nothing | n8n · Browserless.io (headless Chrome) · HTML node |
| [n8n data transformation: clean CRM data with Edit Fields & Filter](case-studies/data-transformation-crm-data/README.md) | Turns messy CRM and API data into clean, CRM-ready records | n8n · Edit Fields · Rename Keys · Date & Time · Sort · Filter · JavaScript |
| [n8n automation: Code node vs Edit Fields, when to use each](case-studies/code-node-vs-edit-fields/README.md) | A small workflow I use to explain to clients when no-code is enough and when code pays off | n8n · Edit Fields · JavaScript Code node |

### Landing pages for automation funnels

| Project | What it does | Stack |
|---|---|---|
| [ClickFunnels landing page with lead capture form & thank-you page](case-studies/clickfunnels-lead-capture-page/README.md) | A lead capture page that hands every new lead to an automation | ClickFunnels · HTML |
| [Wix landing page: doctor appointment form + thank-you page](case-studies/wix-doctor-appointment-page/README.md) | An online appointment request page for a clinic, built as the front end of an automation | Wix |

---

## What I work with

**Automation:** n8n (self-hosted & cloud), Make.com, Zapier, webhooks, REST APIs
**AI:** OpenAI and Anthropic Claude / LLM integration, AI agents, prompt engineering, structured outputs, Claude Code
**Data:** PostgreSQL, SQLite, SQL, data enrichment, CRM automation (HubSpot), database migration
**Code:** JavaScript, TypeScript, Node.js, HTML/CSS

## How I work

- **Production-first** — I monitor real runs, fix issues at the root, and clean up affected data.
- **Transparent** — decisions and trade-offs are documented and shared, not assumed.
- **Documented** — every workflow ships with clear documentation.

---

## Work with me

💼 **[Hire me on Upwork](https://www.upwork.com/freelancers/~013dff18636d3b18cc)**

---

<sub>© Nataliya Kuziv. All rights reserved. Content in this repository is shared for portfolio review only. Client projects are presented in generalized form under NDA. Full workflows are available to clients on request.</sub>
