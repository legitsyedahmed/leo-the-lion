<p align="center">
  <img src="https://em-content.zobj.net/source/apple/391/lion_1f981.png" width="120" alt="Leo the Lion"/>
</p>

<h1 align="center">🦁 Leo the Lion</h1>
<h3 align="center">AI-Powered Health Companion for Children with Chronic Conditions</h3>

<p align="center">
  <em>Helping kids feel brave, understood, and in charge of their health.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react" alt="React"/>
  <img src="https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript" alt="TypeScript"/>
</p>

---

## 🌟 The Challenge

Managing a chronic condition can feel like a lot for a child. Health information is often clinical, routines can be repetitive, and parents need a clearer way to stay involved.

Leo turns everyday health check-ins into a friendly, encouraging experience for kids, while giving parents a practical dashboard to follow along.

---

## 💡 Meet Leo

**Leo the Lion** is a warm AI companion concept designed to make health management feel approachable and engaging.

### For Kids 🧒
- 🎮 **A Little Progress Goes a Long Way** — XP, levels, streaks, and achievements make routines feel rewarding
- 🗣️ **Talk Naturally** — Chat with Leo by voice or text
- 🌈 **Friendly Language** — Clear, reassuring messages designed for young users
- 💭 **Daily Encouragement** — A fresh thought to brighten the day
- 🆘 **Safety at Hand** — One-tap access to emergency contacts

### For Parents 👨‍👩‍👧
- 📊 **At-a-Glance Dashboard** — Follow simulated health metrics and activity
- 💊 **Medication Tracking** — Keep a record of medicines and reminders
- 🔒 **Parent Mode** — Access parent focused tools
- 🧠 **Personalized Rules** — Give Leo guidance that can be remembered
- 📝 **Chat Summaries** — Review recent conversations with Leo

---

## 🏗️ How It Fits Together

```text
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND (React + TS)                │
│   Kid Mode   ·   Parent Dashboard   ·   Leo Chat   ·   Voice │
└───────────────────────────┬─────────────────────────────┘
                            │ HTTP / streaming
┌───────────────────────────▼─────────────────────────────┐
│                    BACKEND (FastAPI)                    │
│ Profiles · Chat Memory · Health Simulation · Safety RAG │
│                                                         │
│        Optional model integrations and fallback logic  │
└─────────────────────────────────────────────────────────┘
```

---

## 🤖 AI and Interaction

| Component | Technology | Role |
|---|---|---|
| Response generation | Optional Gemma integration | Friendly conversational responses |
| Health analysis | Optional DeepSeek integration | Analyze simulated health patterns |
| Retrieval | Custom RAG with scikit-learn | Bring relevant safety context into responses |
| Voice input | Web Speech API | Voice interaction in the browser |
| Streaming | Server-Sent Events | Deliver chat responses as they arrive |
| Fallback responses | Local Python logic | Keep Leo responsive when a model is unavailable |

### Designed for a Supportive Experience
- **Context-aware conversations:** Leo can adapt its tone for kid and parent experiences.
- **Per-child memory:** Chat history and parent guidance are organized by child profile.
- **Graceful fallback:** Local responses remain available when an optional AI service is offline or unconfigured.

---

## ✨ What You Can Explore

| Feature | Description |
|---|---|
| 🎤 **Voice Input** | Speak with Leo using the browser’s speech recognition support |
| 👶 **Child Profiles** | Keep separate profile settings and conversation history |
| 🔐 **Parent Mode** | Open parent focused controls and dashboard tools |
| 📱 **Responsive Layout** | Use the interface on desktop, tablet, or mobile |
| 🌴 **Jungle Theme** | Explore a colorful, kid-friendly visual design |
| 💬 **Streaming Chat** | See AI responses arrive progressively |
| 📊 **Live Metrics** | View simulated heart rate, glucose, and oxygen readings |
| 💊 **Medication Reminders** | Track simulated medication events |
| 🆘 **Emergency Contacts** | Keep emergency contact access close at hand |

---

## 🚀 Get Started

### Requirements
- Python 3.10+
- Node.js 18+
- npm

### 1. Get the code

```bash
git clone https://github.com/legitsyedahmed/leo-the-lion.git
cd leo-the-lion
```

### 2. Configure optional model keys

Create a `.env` file in the project root if you want to enable model integrations:

```env
GEMMA_API_KEY=your_gemma_key
DEEPSEEK_API_KEY=your_deepseek_key
QWEN_API_KEY=your_qwen_key
```

Keep `.env` private. The application has fallback behavior when optional model credentials are not configured. `debug_url.py` is a diagnostic helper and requires `QWEN_API_KEY`.

### 3. Start the backend

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn backend.main:app --reload
```

Backend: `http://localhost:8000`

### 4. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:5173`

Open the frontend URL in your browser to explore Leo.

---

## 🎮 Explore the App

1. Choose a child profile from the profile selector.
2. Chat with Leo by typing or using the microphone button.
3. Check in with the mood tracker.
4. Open Parent Mode to view the dashboard and medication tools.
5. Add a profile or try a guided activity.

---

## 📁 Project Layout

```text
leo-the-lion/
├── backend/
│   ├── main.py                 # FastAPI routes
│   ├── models.py               # API schemas
│   ├── brain.py                # Fallback and response logic
│   ├── chat_memory.py          # Per-child chat memory
│   ├── child_profiles.py       # Profile management
│   ├── data_simulator.py       # Simulated health data
│   ├── scenarios.py            # Health scenarios
│   ├── rag_engine.py           # Retrieval and safety context
│   └── services/
│       └── brain_service.py    # Optional LLM integration
├── frontend/
│   ├── src/
│   │   ├── App.tsx             # Main application
│   │   ├── App.css             # Global app styles
│   │   ├── components/         # Chat, dashboard, profiles, activities
│   │   └── hooks/              # Reusable browser hooks
│   └── package.json
├── app.py                      # Streamlit entry point
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🛡️ Safety and Privacy

- **Not medical advice:** Leo is an educational companion concept, not a clinician.
- **Simulated readings:** Health metrics shown by the demo are simulated and must not guide care.
- **Local data:** Runtime data is stored locally by the application.
- **Parent focused controls:** Adult features are separated into Parent Mode.
- **Emergency support:** Use real emergency services and care teams when help is needed.

---

## 👥 Team

- **Syed Ahmed Jafri**
- **Omar Abbasi**

---

## 📄 License

MIT License — feel free to build upon Leo.

---

<p align="center">
  <strong>🦁 Leo the Lion — because every cub deserves a friend.</strong>
</p>
