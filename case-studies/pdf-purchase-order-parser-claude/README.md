# AI automation in n8n: PDF purchase order parser, Claude to Google Sheets

**n8n · Gmail · Anthropic Claude · Google Sheets · JavaScript**

![AI automation in n8n: PDF purchase order parser, Claude to Google Sheets](images/cover.png)

> 🧪 Demo project. I built it on test data to show how the workflow works.

---

## The problem

A US parts distributor typed every PDF purchase order into its ERP by hand, and each customer used a different format.

## How it works

- n8n watches Gmail and takes the PDF attachment from each new order email.
- The PDF goes to Claude, which returns clean JSON: the order header plus every line item.
- A Code node checks the response and splits the line items.
- Two linked Google Sheets tabs (headers and lines) follow the SAP Business One model, so the data is ready for ERP import.

## The result

4 different PO formats and 25 line items parsed correctly, in 11–19 seconds and for about $0.02 per PDF (demo project).

---

## Screenshots

**The workflow: Gmail, PDF extraction, Claude, two Google Sheets tabs**

![The workflow: Gmail, PDF extraction, Claude, two Google Sheets tabs](images/screen-01.png)

**Test inbox: 4 purchase orders from 4 different customers**

![Test inbox: 4 purchase orders from 4 different customers](images/screen-02.png)

**Claude node: PDF in, structured JSON out**

![Claude node: PDF in, structured JSON out](images/screen-03.png)

**Successful runs, 11–19 seconds each**

![Successful runs, 11–19 seconds each](images/screen-04.png)

**Google Sheets: one header row per order**

![Google Sheets: one header row per order](images/screen-05.png)

**Google Sheets: 25 line items linked to their orders**

![Google Sheets: 25 line items linked to their orders](images/screen-06.png)

---

## First version: orders written in the email body

Before the PDF version, I built a simpler parser for orders written as plain email text. I tested it on messy emails: one long paragraph, minimal info, a wrong format. When data is missing, Claude marks it as UNKNOWN and adds a note for human review, instead of guessing.

**Version 1: Gmail, Claude via HTTP Request, Google Sheets**

![Version 1: Gmail, Claude via HTTP Request, Google Sheets](images/screen-07.png)

**Test email: the whole order in one messy paragraph**

![Test email: the whole order in one messy paragraph](images/screen-08.png)

**Test email: very little information**

![Test email: very little information](images/screen-09.png)

**Result: unclear fields are marked UNKNOWN**

![Result: unclear fields are marked UNKNOWN](images/screen-10.png)

---

## Skills shown

n8n · Claude · AI Model Integration · Prompt Engineering · Data Extraction · Business Process Automation

---

[← Back to portfolio](../../README.md)
