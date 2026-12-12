# n8n advanced web scraping: headless Chrome for JavaScript sites

**n8n · Browserless.io (headless Chrome) · HTML node**

![n8n advanced web scraping: headless Chrome for JavaScript sites](images/cover.png)

> 🧪 Demo project. I built it on test data to show how the workflow works.

---

## The problem

Modern sites render content with JavaScript, so a simple HTTP request returns an empty shell.

## How it works

- n8n sends the URL to Browserless.io.
- Browserless renders the page in headless Chrome and returns the full HTML.
- An HTML node extracts elements by CSS selector.
- The workflow gets fresh content every run and is ready for a schedule and the next step.

## The result

Data from JavaScript-rendered pages in about 2 seconds, where basic scrapers fail.

---

## Screenshots

**The workflow: Browserless request and HTML node**

![The workflow: Browserless request and HTML node](images/screen-01.png)

**Browserless request with cache control (token hidden)**

![Browserless request with cache control (token hidden)](images/screen-02.png)

**HTML node: elements extracted by CSS selector**

![HTML node: elements extracted by CSS selector](images/screen-03.png)

---

## Skills shown

n8n · Data Scraping · Browser Automation · API Integration · JavaScript

---

[← Back to portfolio](../../README.md)
