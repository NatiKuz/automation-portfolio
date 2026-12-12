# n8n automation: scheduled API sync with upsert to NocoDB

**n8n · REST API · NocoDB**

![n8n automation: scheduled API sync with upsert to NocoDB](images/cover.png)

> 🧪 Demo project. I built it on test data to show how the workflow works.

---

## The problem

Pulling data from an API on a schedule creates duplicates when some records already exist.

## How it works

- A schedule trigger starts the workflow.
- n8n fetches fresh data from the API and all existing rows from NocoDB.
- It merges them on a shared ID.
- A Switch node routes each record: update it if it exists, create it if it is new.
- The same upsert pattern works for catalog sync, CRM sync and inventory updates.

## The result

A database that stays current and duplicate-free, with no one touching it.

---

## Screenshots

**Schedule trigger, API and NocoDB data, merge, switch: update or create**

![Schedule trigger, API and NocoDB data, merge, switch: update or create](images/screen-01.png)

---

## Skills shown

n8n · API Integration · Automated Workflow · Business Process Automation · NocoDB

---

[← Back to portfolio](../../README.md)
