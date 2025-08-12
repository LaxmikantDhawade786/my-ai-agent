# 🤖 My First AI Agent – Built with n8n

## 📸 Workflow Images

### 1️⃣ AI Agent Workflow
![AI Agent Workflow](./ai-agent-workflow.png.png)

### 2️⃣ Flow Diagram
![Flow Diagram](./flow.png.png)

---

## 📜 Project Overview

This is my **first AI Agent project**, created using the **[n8n](https://n8n.io)** automation platform.

With this setup, I’ve integrated various tools and services to build an AI-powered workflow that can:

- 📩 Receive messages from chat platforms (like WhatsApp, Telegram, etc.)
- 🧠 Respond using the **OpenAI Chat Model (GPT)**
- 💾 Store conversation context using **Simple Memory**
- 🧮 Perform calculations via the **Calculator tool**
- 🌐 Access live Google search results using **SerpAPI**

---

## ⚙️ How It Works

1. **Trigger** → Workflow starts when a message is received from a chat platform.
2. **AI Agent Node** → Handles the message and routes it to the right tool.
3. **OpenAI Chat Model** → Generates intelligent responses using GPT.
4. **Simple Memory** → Stores past conversation context for better replies.
5. **Tools**:
   - **Calculator** → Solves math problems in real time.
   - **SerpAPI** → Fetches fresh Google search results when GPT’s knowledge is outdated.

> 💡 **Note**: SerpAPI may require a valid API key and can fail if the key is invalid or rate limits are reached.

---

## 🛠️ Technologies Used

- **n8n** – No-code/low-code automation platform
- **OpenAI GPT API** – Natural language understanding & generation
- **Simple Memory** – Context storage
- **Calculator Tool** – Arithmetic operations
- **SerpAPI** – Real-time Google search data
- **Chat Platforms** – WhatsApp, Telegram (or other triggers)

---

## 🔁 Import the Workflow

To try it yourself:
1. Open **n8n**.
2. Go to the menu and select **Import Workflow**.
3. Upload the file: `My workflow.json`.

---

## 🚀 Future Plans

- Add more APIs (Weather, News, etc.)
- Improve error handling for SerpAPI
- Deploy on a cloud server with persistent storage

---

## 🙌 Connect

If you have ideas or improvements, feel free to fork the repo and create a pull request.

