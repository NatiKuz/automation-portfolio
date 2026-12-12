# AI agent in n8n: Gemini with Postgres memory & Supabase vector store

**n8n · Google Gemini · PostgreSQL · Supabase · OpenAI embeddings**

![AI agent in n8n: Gemini with Postgres memory & Supabase vector store](images/cover.png)

> 🧪 Demo project. I built it on test data to show how the workflow works.

---

## The problem

Typical chatbots forget the conversation and match keywords instead of meaning.

## How it works

- An AI agent on Gemini gets each chat message.
- Postgres chat memory keeps the last 5 turns for each session, so the agent remembers what the user said before.
- A Supabase vector store tool, searched with OpenAI embeddings, finds the right n8n workflows by meaning.
- A structured system prompt makes the answer either a list of matching workflows with links, or step-by-step instructions.
- This is part 2 of the system. Part 1 keeps the knowledge base up to date: see [knowledge base sync](../kb-sync-supabase-vector-store/README.md).

## The result

A context-aware assistant that remembers users across sessions and finds content by meaning.

---

## Screenshots

**AI agent with Gemini, Postgres chat memory and a Supabase vector store**

![AI agent with Gemini, Postgres chat memory and a Supabase vector store](images/screen-01.png)

**System prompt with 2 answer formats**

![System prompt with 2 answer formats](images/screen-02.png)

**Postgres chat memory: 5 last turns per session**

![Postgres chat memory: 5 last turns per session](images/screen-03.png)

**Supabase vector store as a tool for the agent**

![Supabase vector store as a tool for the agent](images/screen-04.png)

---

## Skills shown

n8n · AI Agent Development · Supabase · PostgreSQL · OpenAI API · Google Gemini

---

[← Back to portfolio](../../README.md)
