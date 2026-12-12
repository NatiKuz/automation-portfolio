# n8n automation: two-way email automation & CRM sync (self-hosted)

**n8n (self-hosted on Railway) · PostgreSQL · Email platform API · CRM API**

![n8n automation: two-way email automation & CRM sync (self-hosted)](images/cover.png)

> 🔒 Client project under NDA. Client name, data and internal details are left out. The description is generalized, and I don't show screenshots of the real workflows.

| | |
|---|---|
| **My role** | Marketing tech & automation specialist |

---

## The problem

Contacts, tags and UTM data didn't match between the email platform and the CRM, so marketing segments and reports couldn't be trusted.

## How it works

- Self-hosted n8n on Railway with a Postgres database.
- New email subscribers create or update CRM contacts, with their UTM fields.
- Chatbot tags update the CRM, with phone number normalization and an SMS consent check.
- Webinar registrants get tagged for the email sequences.
- A sync-origin guard stops the two systems from updating each other in a loop.

## The result

Two-way sync, 0 overwrite loops, and attribution data is kept.

---

## Skills shown

n8n · Email Marketing · CRM Automation · Marketing Automation · API Integration

---

[← Back to portfolio](../../README.md)
