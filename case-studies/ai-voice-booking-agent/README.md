# AI voice agent in n8n: Vapi booking with Google Calendar & NocoDB

**n8n · Vapi · MCP · OpenAI · Google Gemini · NocoDB · Google Calendar**

![AI voice agent in n8n: Vapi booking with Google Calendar & NocoDB](images/cover.png)

> 🧪 Test project. I built it to show the setup end to end. No client data.

---

## The problem

A barbershop booked appointments by phone. Calls after hours were lost, and the team spent hours on scheduling.

## How it works

- The caller talks to a Vapi voice assistant. It uses an OpenAI model and a system prompt for booking, and it always checks free slots before it books.
- Vapi connects to n8n as an MCP client. A main n8n agent with an MCP Server Trigger gives it tools: get availability, book an appointment, get services and cancel an appointment.
- Each tool is a separate n8n sub-workflow (6 in total, with a small one that returns the current date and time, so the agent understands "tomorrow at 3").
- Services, staff and their calendars live in NocoDB. Bookings and cancellations go to Google Calendar.

## The result

A working 24/7 voice booking system (test project).

---

## Screenshots

**Main agent with the MCP Server Trigger and 4 booking tools**

![Main agent with the MCP Server Trigger and 4 booking tools](images/screen-01.png)

**Vapi assistant: model and system prompt**

![Vapi assistant: model and system prompt](images/screen-02.png)

**Vapi tools: getNow and the MCP tool that connects to n8n**

![Vapi tools: getNow and the MCP tool that connects to n8n](images/screen-03.png)

**Sub-workflow: get free slots for a service and staff member**

![Sub-workflow: get free slots for a service and staff member](images/screen-04.png)

**Sub-workflow: book an appointment in Google Calendar**

![Sub-workflow: book an appointment in Google Calendar](images/screen-05.png)

**Sub-workflow: find and cancel an appointment**

![Sub-workflow: find and cancel an appointment](images/screen-06.png)

**NocoDB: services with price and duration**

![NocoDB: services with price and duration](images/screen-07.png)

---

## Skills shown

n8n · AI Voice Agent Development · AI Agent Development · Vapi · MCP · API Integration · Automated Workflow

---

[← Back to portfolio](../../README.md)
