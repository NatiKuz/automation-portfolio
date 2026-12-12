# Make automation: ActiveCampaign to HubSpot contact & deal sync

**Make (Integromat) · ActiveCampaign · HubSpot**

![Make automation: ActiveCampaign to HubSpot contact & deal sync](images/cover.png)

> 🧪 Test project. I built it to show the setup end to end. No client data.

---

## The problem

Contacts lived in ActiveCampaign while sales worked on deals in HubSpot, and the two systems drifted apart.

## How it works

- A Make scenario starts from a webhook for each contact in ActiveCampaign.
- It searches for the contact in HubSpot. A router creates a new contact or updates the existing one.
- It creates a deal for the contact and links them.
- It writes the HubSpot Contact ID back to ActiveCampaign, so both records stay linked.
- The same logic can also be built in n8n.

## The result

One linked record per contact in both CRMs (test project).

---

## Screenshots

**The Make scenario with a router for new and existing contacts**

![The Make scenario with a router for new and existing contacts](images/screen-01.png)

**A synced test contact in HubSpot with its deal**

![A synced test contact in HubSpot with its deal](images/screen-02.png)

---

## Skills shown

Make.com · HubSpot · ActiveCampaign · CRM Automation · Marketing Automation · API Integration

---

[← Back to portfolio](../../README.md)
