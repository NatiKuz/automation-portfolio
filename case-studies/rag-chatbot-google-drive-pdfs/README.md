# n8n RAG chatbot: AI automation for Q&A over Google Drive PDFs

**n8n · Google Drive · Google Gemini · Vector store · RAG**

![n8n RAG chatbot: AI automation for Q&A over Google Drive PDFs](images/cover.png)

> 🧪 Demo project. I built it on test data to show how the workflow works.

---

## The problem

Teams lost time searching manuals, policies and contracts stored as PDFs.

## How it works

- Part 1, ingestion: n8n downloads a PDF from Google Drive, splits the text into chunks, makes Gemini embeddings and saves them to a vector store.
- Part 2, chat: a question-and-answer chain finds the most relevant chunks, and Gemini answers only from them. This way the answers stay grounded in the document.
- The same knowledge base can also be a tool for a bigger AI agent (second screenshot).

## The result

A 24/7 AI chatbot for any PDF knowledge base, built with RAG instead of a generic ChatGPT prompt.

---

## Screenshots

**Part 1: Google Drive PDF, text splitter, Gemini embeddings, vector store**

![Part 1: Google Drive PDF, text splitter, Gemini embeddings, vector store](images/screen-01.png)

**Part 2: Q&A chain with a vector store retriever and Gemini**

![Part 2: Q&A chain with a vector store retriever and Gemini](images/screen-02.png)

**The same pipeline used as a tool for an AI agent**

![The same pipeline used as a tool for an AI agent](images/screen-03.png)

---

## Skills shown

n8n · Retrieval Augmented Generation · AI Chatbot · LLM Agent Development · Google Gemini

---

[← Back to portfolio](../../README.md)
