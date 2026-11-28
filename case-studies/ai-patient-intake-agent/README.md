# AI Patient Intake Agent with HubSpot (patient data kept safe)

**Claude Code · TypeScript · Node.js · Anthropic Claude · HubSpot API · SQLite**

> 🔒 This is a private demo project. The code is not public. I show it live on calls. The description below explains the design.

| | |
|---|---|
| **Built for** | US medical clinics and the marketing agencies that serve them |
| **My role** | Design and build: architecture, data-safety design, AI classification, HubSpot integration, tests |
| **Type** | Demo project, November 2026 |
| **Built with** | Claude Code (Plan mode, module-by-module review) |

---

## The problem

Clinics get many requests through website forms. Someone has to read each one to see if it's urgent, which doctor it needs, and if it's a real patient lead. AI can do this sorting fast. But a normal AI setup sends the full message to the model, with the patient's name, phone, date of birth and health details inside. US clinics can't send patient data around like that.

**Goal:** sort every intake request with AI and put it into HubSpot, while the AI model never sees who the patient is.

## The result

| | |
|---|---|
| 🛡️ **Patient data and AI are separated** | The model gets only an ID and a masked message, never name, email, phone or date of birth |
| 🗂️ **One place for personal data** | A separate "identity vault" table is the only place where personal data is stored |
| 🚑 **Emergencies are safe** | An emergency request gets a "call 911" answer and no booking, even if the AI step fails |
| 🧾 **Clean logs** | Logs and errors contain only the ID |
| 📇 **Ready for the clinic team** | Every request lands in HubSpot with AI urgency, specialty, lead status and a short summary |
| ✅ **Tested** | Unit tests for each module (masking, classification, HubSpot sync) |
| 🖥️ **Live demo** | A simple web form shows the full flow on a call, from the patient's message to the HubSpot contact |

**Business impact:** the front desk sees requests already sorted in the CRM, urgent cases first. And the clinic can use AI without giving patient identity to the AI provider.

---

## How it works

```mermaid
flowchart LR
    A[Patient intake form] --> B[POST /intake]
    B --> C[New UUID]
    C --> D[(Identity vault<br/>name, email, phone, DOB)]
    C --> E[Mask personal data<br/>in the message text]
    E --> F[Claude: urgency, specialty,<br/>qualified lead, summary]
    F --> G{Valid JSON?}
    G -- no, after 1 retry --> H[Needs human review]
    G -- yes --> I{Emergency?}
    H --> I
    I -- yes --> J[Answer: call 911<br/>no booking]
    I -- no --> K[HubSpot: create or<br/>update contact]
    D --> K
```

### 1. Pseudonymization
Every request gets a UUID first. The name, email, phone and date of birth go into a separate SQLite table (the identity vault). The rest of the system works only with the UUID.

### 2. Masking the free text
Patients often write their name or phone number inside the message too. Before the text goes to the AI, the agent masks names from the form, emails, phone numbers, dates and addresses. This module has its own unit tests, with real-looking test messages.

### 3. AI classification
Claude gets only three things: the UUID, the masked message and the source of the request. It returns structured JSON: urgency (emergency / urgent / routine), specialty, qualified lead yes or no, the reason, and a short summary. The JSON is checked with zod. If it's wrong, the agent tries once more, then marks the request for a person to review.

### 4. HubSpot sync
The agent searches HubSpot by email and creates or updates the contact. It fills custom properties: patient UUID, AI urgency, AI specialty, AI qualified, AI summary. A setup script creates these properties if they don't exist yet.

### 5. Demo form and test patients
A simple HTML form sends a request to the agent and shows the result, so I can run the whole flow live. A seed script adds 5 fake test patients. One of them is an emergency, and one has personal data written inside the message, so both safety rules are easy to show.

---

## Decisions I made

**An emergency must never get lost.**
I worked as a doctor before I moved to tech, so this rule came first. If the AI step fails or returns bad data, the request still gets the emergency check, and a patient in an emergency gets the "call 911" message. A broken AI answer can't turn an emergency into a normal booking.

**Personal data hides inside the message text.**
Taking the name and phone out of the form fields is not enough, because people repeat them in the message. That's why the masking step exists, and why its tests use messages with personal data inside.

**Small modules, reviewed one by one.**
I built the project with Claude Code in Plan mode. Each module (vault, masking, classifier, HubSpot) was planned, built, tested and reviewed by me before the next one started. Project rules for the AI coding agent were written down from day one: no personal data to the model or the logs, API keys only in `.env`.

---

## For a real clinic (production notes)

This demo shows the design. A live clinic setup also needs: a signed BAA with the AI provider and the CRM, encryption at rest, access control for the vault, an audit log, and a data retention policy.

---

## Skills shown

AI Agent Development · Anthropic Claude API · Claude Code · LLM Integration · Structured Outputs · Prompt Engineering · TypeScript · Node.js · Express · HubSpot API · CRM Automation · SQLite · Data Privacy (PII / PHI) · Unit Testing (Vitest) · REST APIs & Webhooks

---

[← Back to portfolio](../../README.md)
