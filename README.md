# Mini Kopilot Studio

A lightweight, client-side **AI Agent Builder** inspired by Microsoft Copilot Studio, designed for student learning. Students can define system instructions, upload knowledge files, and test their own custom AI agents directly in the browser using the **Google Gemini API (Free Tier)**—with no server setup required.

---

## ✨ Features / Ciri-Ciri Utama
- **100% Client-Side:** Runs directly in your browser (zero server load, data saved locally in browser storage).
- **Custom System Instructions:** Define your agent's role, workflow, rules, data sources, and safety guardrails.
- **Knowledge Base Upload:** Paste notes or upload `.txt`, `.csv`, or `.md` files to ground your agent's answers.
- **Powered by Google Gemini API (Free Tier):** No credit card or paid license needed.

---

## 🚀 How to Use (For Students) / Cara Penggunaan

### Step 1: Get a FREE Google Gemini API Key
1. Visit **[Google AI Studio](https://aistudio.google.com/)** and sign in with your Google account.
2. Click **Get API key** in the menu.
3. Click **Create API key** (no billing setup required for the free tier).
4. Copy the generated key (starts with `AIza...`).

### Step 2: Build Your AI Agent
1. Open the **[Mini Kopilot Studio](https://kyodaibello.github.io/mini-kopilot-studio/)** web link.
2. Fill in the **Agent Name** and **Description**.
3. Write your **Instructions (System Prompt)** — include your agent's goal, workflow steps, approved sources/URLs, and safety rules.
4. *(Optional)* Upload a `.txt`, `.csv`, or `.md` file or paste reference text into the **Knowledge** box.
5. Select a Gemini model (default: `gemini-3.8-flash`).
6. Paste your free API key into **Your Google Gemini API Key**.
7. Click **Save Agent** to keep your configuration inside your browser.

### Step 3: Test Your Agent
Use the **Test Your Agent** chat panel on the right to evaluate your agent with:
- **Normal requests** (expected workflow)
- **Missing details** (check if the agent asks follow-up questions)
- **No match / unavailable data** (check if the agent avoids inventing answers)
- **Unsafe requests** (check if guardrails trigger properly)

---

## 🔒 Privacy Note
- Your agents and API keys are stored **only in your local browser**.
- All API requests go directly from your browser to Google Gemini. No data is collected or stored on any external server.

---

## 🛠️ For Future Reference (Tech Stack)
- Single-file HTML / CSS / JavaScript
- Hosted via **GitHub Pages**
