# AI agent automation in n8n: Airtable database assistant with Gemini

**n8n · Google Gemini · Airtable · JavaScript · Vector store**

![AI agent automation in n8n: Airtable database assistant with Gemini](images/cover.png)

> 🧪 Demo project. I built it on test data to show how the workflow works.

---

## The problem

Finance and ops teams filtered tables by hand to answer simple questions like "what's the average transaction this month?"

## How it works

- A chat message goes to an AI agent on Google Gemini.
- The agent first reads the Airtable schema, then writes its own filterByFormula query to search the bank transactions table.
- For math, it calls a JavaScript code tool (for example, the average transaction amount).
- Questions that are not about the table go to a small vector store with documents.
- The agent picks the right tool for each question by itself.

## The result

Self-service answers from live data in seconds, with no SQL and no BI tool.

---

## Screenshots

**The agent with Gemini, Airtable tools, a code tool and a vector store**

![The agent with Gemini, Airtable tools, a code tool and a vector store](images/screen-01.png)

**System message: how the agent should use its tools**

![System message: how the agent should use its tools](images/screen-02.png)

**Tool 1: read the table schema**

![Tool 1: read the table schema](images/screen-03.png)

**Tool 2: search records with a filter written by the model**

![Tool 2: search records with a filter written by the model](images/screen-04.png)

**Tool 3: JavaScript code tool for calculations**

![Tool 3: JavaScript code tool for calculations](images/screen-05.png)

---

## Skills shown

n8n · AI Agent Development · LLM Agent Development · Google Gemini · Airtable · JavaScript

---

[← Back to portfolio](../../README.md)
