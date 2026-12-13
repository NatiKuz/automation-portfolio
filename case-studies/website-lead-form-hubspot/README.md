# Website contact form to HubSpot CRM: every message becomes a lead

**HTML · JavaScript · HubSpot Forms API · HubSpot CRM · GitHub Pages**

![Website contact form to HubSpot CRM: every message becomes a lead](images/cover.png)

> 🌐 My own project, live since December 2026. Tested end to end with test submissions.

| | |
|---|---|
| **My role** | Design, front end, HubSpot setup and testing |
| **Type** | Own project, December 2026 |
| **Built with** | Claude (design and code), checked and tested by me |

---

## The problem

My website had a simple contact form that opened the visitor's email app. When I tested it, nothing happened: many people use Gmail in the browser and have no email app set up. So a real client could press "Send" and the message would never leave their computer. The page also showed my email address.

And even when a message did arrive, it lived only in my inbox, not in my CRM.

**Goal:** the visitor presses "Send" and sees a thank-you message. The lead goes straight into HubSpot, and I get an email alert. It should work without an email app and without paid tools.

## How it works

- The form has 4 required fields: first name, last name, email and "What takes your team the most time?".
- The page sends the data directly to the HubSpot Forms API. There is no server in the middle. The site is static and runs on GitHub Pages.
- HubSpot creates or updates the contact, saves the message, sets the lifecycle stage to Lead and records the source page.
- A HubSpot segment collects everyone who sent the form, so website leads are in one list.
- HubSpot emails me a notification for every new submission.
- The visitor sees "Thank you! Your message is on its way." If sending ever fails, a backup "email me" link appears, so no lead is lost.
- My email address is not written anywhere on the page or in its code.

## Problems I found and fixed

- **Messages went to spam.** The first test landed in HubSpot's spam folder with the reason "Unregistered Site Domain". HubSpot didn't know the website was mine. I added the domain to the tracked site domains and released the test message. After that, new messages came straight through.
- **First and last name.** I first used one "Your name" field and split it in code. Then I saw the risk: "Smith Anna" would save Smith as the first name, and automatic emails would start with "Hi Smith". I changed it to two separate fields, so the data in the CRM is always right.

## The result

| | |
|---|---|
| 📇 **Every message is a CRM lead** | Name, email, message and source page are in HubSpot automatically |
| 📬 **Email alert** | HubSpot emails me about each new submission |
| 🖱️ **Works for every visitor** | No email app needed, one click on "Send" |
| 🔒 **Email address hidden** | Not shown on the page or in the code |
| 💸 **No paid tools** | HubSpot free CRM and GitHub Pages hosting |

**Business impact:** leads from the website don't get lost in an inbox. They are in the CRM right away, ready for follow-up or automation, for example an n8n step that writes an AI summary or a reply draft.

---

## Screenshots

**The website: services, case studies, my path and the contact form**

![The website: services, case studies, my path and the contact form](images/screen-01.jpg)

**The contact form**

![The contact form](images/screen-02.png)

**What the visitor sees after sending**

![What the visitor sees after sending](images/screen-03.png)

**The email alert from HubSpot**

![The email alert from HubSpot](images/screen-04.png)

**The new contact in HubSpot: stage Lead, form data and source page**

![The new contact in HubSpot: stage Lead, form data and source page](images/screen-05.png)

**The form in HubSpot: submissions come through, 0 in spam**

![The form in HubSpot: submissions come through, 0 in spam](images/screen-06.png)

**Email notifications set up in the HubSpot form**

![Email notifications set up in the HubSpot form](images/screen-07.png)

---

## Skills shown

HubSpot · CRM Automation · API Integration · Lead Generation · JavaScript

---

[← Back to portfolio](../../README.md)
