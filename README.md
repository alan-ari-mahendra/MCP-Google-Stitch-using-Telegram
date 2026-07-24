# MCP Google Stitch Agent via Telegram (n8n Workflow)

![Workflow Diagram](./assets/workflow-assets.png)

An intelligent, AI-powered automation workflow built with **n8n** that connects **Telegram** to **Google Stitch** using the **Model Context Protocol (MCP)**. This agent allows users to trigger design generation, UI/screen prototyping, and project management capabilities in Google Stitch directly from Telegram messages using simple commands.

---

## 🚀 Overview & Key Features

- **Telegram Interface:** Interact with the Google Stitch MCP tool directly via Telegram chat.
- **Security & Authorization:** Built-in Telegram User ID validation to ensure only authorized users can trigger actions.
- **Command Filter:** Responds specifically to queries starting with `/stitch` command.
- **AI Agent Capabilities (Powered by Google Gemini):**
  - **Project Management:** `create_project`, `get_project`, `list_projects`
  - **Screen & UI Generation:** `generate_screen_from_text`, `get_screen`, `list_screens`
  - **Web Search Integration:** Powered by Perplexity Tool for real-time web context retrieval when needed.
- **Smart Response Formatting:** Automatically parses Markdown responses into Telegram-compatible HTML tags (`<b>`, `<i>`, `<code>`, `<pre>`, `<a>`, etc.) for clean, beautiful formatting.

---

## 🛠️ Tech Stack & Requirements

- **n8n** (v1.x with LangChain & MCP node support)
- **Google Gemini API Key** (for LLM reasoning & agent capabilities)
- **Google Stitch API Key** (`X-Goog-Api-Key` header authentication)
- **Telegram Bot Token** (from `@BotFather`)
- **Perplexity API Key** (Optional, for web search capabilities)

---

## 📊 Workflow Architecture

```
[Telegram Trigger] ──> [Auth Check (Code)] ──> [Filter /stitch Command]
                                                       │
                                                       ▼
                                            [Clean Query & Session]
                                                       │
                                                       ▼
  [Memory] + [Gemini LLM] ──> [ Google Stitch Agent ] <── [MCP Tools: Stitch API]
                                                       │
                                                       ▼
                                           [Check Source (Is Telegram?)]
                                                       │
                                                       ▼
                                           [Markdown to HTML Chain]
                                                       │
                                                       ▼
                                            [Send Telegram Message]
```

---

## ⚙️ Setup & Installation Guide

Follow these steps to import and run this workflow in your n8n instance:

### Step 1: Clone or Download the Workflow
1. Download the `workflow.json` file from this repository.

### Step 2: Import into n8n
1. Open your n8n Dashboard.
2. Click on **Workflows** -> **Import from File**.
3. Select the `workflow.json` file.

### Step 3: Configure Credentials

1. **Telegram API:**
   - Create a bot via `@BotFather` on Telegram and copy your **Bot Token**.
   - In n8n, create a new **Telegram API** credential and paste your token.
   - Attach this credential to the **Telegram Trigger** and **Send a text message** nodes.

2. **Google Gemini API:**
   - Obtain an API Key from [Google AI Studio](https://aistudio.google.com/).
   - Set up the **Google Gemini Chat Model** credential in n8n and link it to the Gemini nodes.

3. **Google Stitch MCP Authentication:**
   - Get your API Key from the [Google Stitch MCP Setup Guide](https://stitch.withgoogle.com/docs/mcp/setup).
   - In the MCP Client Tool nodes (`https://stitch.googleapis.com/mcp`), configure Header Authentication:
     - **Header Name:** `X-Goog-Api-Key`
     - **Header Value:** `YOUR_GOOGLE_STITCH_API_KEY`

4. **User Authorization Code Node:**
   - Open the node named **`Code`** (Security check).
   - Replace `xxx` with your actual **Telegram User ID** (you can get your ID from `@userinfobot` on Telegram).
   ```javascript
   if ($input.first().json.message.from.id !== YOUR_TELEGRAM_USER_ID) {
       return { unauthorized: true };
   } else {
       return $input.all();
   }
   ```

---

## 🧪 How to Test & Use

1. Activate the n8n workflow.
2. Open your Telegram Bot chat.
3. Send a message starting with `/stitch` followed by your request.

### Example Prompts:
- `/stitch Create a new project called Mobile Dashboard`
- `/stitch Generate a mobile screen for a crypto wallet app with dark mode`
- `/stitch List all active screens in project 12345`

---

## 📩 Contact & Customization

Interested in custom AI Agent workflows or MCP integrations for your business?
- **Portfolio:** [alanari.com](https://alanari.com/)
- **GitHub:** [github.com/alanari](https://github.com/)
