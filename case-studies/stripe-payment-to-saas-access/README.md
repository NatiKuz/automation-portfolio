# n8n automation: Stripe payment to SaaS account access & CRM automation

**n8n · Stripe webhooks · REST API · CRM · Slack**

![n8n automation: Stripe payment to SaaS account access & CRM automation](images/cover.png)

> 🔒 Client project under NDA. Client name, data and internal details are left out. The description is generalized, and I don't show screenshots of the real workflows.

| | |
|---|---|
| **My role** | Marketing tech & automation specialist |

---

## The problem

Each new subscriber was set up by hand in a partner SaaS platform, and failed or cancelled payments changed nothing.

## How it works

- 4 n8n workflows listen to Stripe webhooks.
- Purchase: the account is created through the partner's REST API, and the price is mapped to the right plan.
- Failed payment pauses access, payment recovery restores it, and cancellation suspends it.
- Status and IDs are written back to the contact in the CRM.
- Slack alerts are sent only for real errors, so the team is not spammed.

## The result

0 manual setups. Access follows the payment status automatically.

---

## Skills shown

n8n · CRM Automation · API Integration · Stripe · Webhooks · Automated Workflow

---

[← Back to portfolio](../../README.md)
