# ETGenAI

A unified multi-agent AI platform that combines conversational AI, document intelligence, email automation, GitHub analysis, and scheduled insights through a single backend API.

**Live API Docs:** https://etgenainew.onrender.com/docs

---

## 🛠 Technology Stack

`FastAPI` · `LangGraph` · `Gemini 2.5 Flash` · `Groq Llama 3.3` · `ChromaDB` · `Gmail API` · `GitHub API` · `SQLite` · `Render`

---

## ✨ Key Capabilities

### 🧠 Persistent Conversational Memory

Maintains long-running conversations using sliding-window memory and automated summarization, enabling richer context while optimizing token usage.

### 📄 Intelligent PDF Assistant

Upload PDF documents and interact with them through natural language. Powered by Retrieval-Augmented Generation (RAG) using ChromaDB for accurate document understanding.

### 📧 Secure Email Automation

Integrates with Gmail to draft and manage emails while incorporating a human approval step before any outgoing message is sent.

### 🔍 GitHub Code Intelligence

Interact with repositories autonomously by exploring pull requests, reviewing code changes, reading project files, and performing repository-wide searches.

### 📝 Google Docs Integration

Generate, edit, and update Google Docs directly through conversational commands.

### ⏰ Automated Daily Briefings

Delivers scheduled intelligence reports every morning, combining weather updates, relevant news, Gmail activity, and GitHub summaries.

### 🔄 Intelligent Model Failover

Ensures high availability through automatic Gemini API key rotation during rate limits, with Groq-powered models serving as a fallback layer.

---

## 📚 API Endpoints

| Method | Endpoint                | Purpose                                                  |
| ------ | ----------------------- | -------------------------------------------------------- |
| POST   | `/chat/with-pdf`        | Conversational interface with optional PDF processing    |
| POST   | `/chat`                 | Standard chat interaction using JSON payloads            |
| POST   | `/session/new`          | Create a new conversation session                        |
| GET    | `/history/{session_id}` | Access conversation history and generated summaries      |
| POST   | `/email/approve`        | Approve or reject pending email actions                  |
| GET    | `/health`               | Retrieve application health and active model information |

---

## 🚀 Getting Started

### Backend Installation

```bash
# Clone repository
git clone https://github.com/ravikumar266/etgenainew.git

# Move into project directory
cd etgenainew

# Install required packages
pip install -r requirements.txt

# Start development server
uvicorn main:app --reload
```

API documentation will be available at:

```text
http://localhost:8000/docs
```

---

## 📱 Mobile Application

The ETGenAI backend is accompanied by a dedicated Android application that communicates with the API layer.

**Repository:** https://github.com/Kishan8548/Axiom

Features include:

* AI-powered chat interactions
* Document-based question answering
* Agent-driven workflows
* Mobile-first user experience

---

## 💻 Sample Request

```javascript
const form = new FormData();
form.append("message", "Summarize this document");
form.append("session_id", sessionId);

if (file) {
  form.append("file", file);
}

const response = await fetch("/chat/with-pdf", {
  method: "POST",
  body: form
});

const { reply, session_id } = await response.json();
```

---

## 🔐 Configuration

Create a `.env` file and provide the following credentials:

```env
GEMINI_API_KEY_1=
GEMINI_API_KEY_2=
GEMINI_API_KEY_3=
GROQ_API_KEY=
GOOGLE_API_KEY=
GOOGLE_TOKEN_JSON=
GOOGLE_CREDENTIALS_JSON=
RESEND_API_KEY=
TAVILY_API_KEY=
WEATHER_API_KEY=
EMAIL_USER=
```

---

## 📄 License

Distributed under the **MIT License**. Refer to the LICENSE file for additional details.
