# n8n automation: knowledge base sync to Supabase vector store

**n8n · NocoDB · Supabase · OpenAI embeddings**

![n8n automation: knowledge base sync to Supabase vector store](images/cover.png)

> 🧪 Demo project. I built it on test data to show how the workflow works.

---

## The problem

A RAG chatbot goes stale when new content isn't embedded, and embedding everything again wastes API credits.

## How it works

- n8n reads all rows from NocoDB and all records that are already in Supabase.
- It merges the two lists on the record ID. A Switch node skips records that are already indexed.
- New records are split into chunks, embedded with OpenAI and inserted in batches of 200.
- Each chunk keeps the workflow name, ID and URL as metadata, so the AI agent can show links in its answers.
- This is part 1 of the RAG system that feeds the [AI agent with Postgres memory](../ai-agent-postgres-memory-supabase/README.md).

## The result

A self-updating knowledge base with no duplicates.

---

## Screenshots

**The sync workflow: NocoDB and Supabase, merge, switch, vector store**

![The sync workflow: NocoDB and Supabase, merge, switch, vector store](images/screen-01.png)

**Switch: is the record already in Supabase?**

![Switch: is the record already in Supabase?](images/screen-02.png)

**Insert into the vector store in batches of 200**

![Insert into the vector store in batches of 200](images/screen-03.png)

**Metadata: workflow name, ID and URL**

![Metadata: workflow name, ID and URL](images/screen-04.png)

---

## Skills shown

n8n · Supabase · Retrieval Augmented Generation · OpenAI API · Automated Workflow

---

[← Back to portfolio](../../README.md)
