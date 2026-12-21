# Leo the Lion

An AI powered health companion concept for children with chronic conditions, built with React, TypeScript, FastAPI, and Python.

Leo offers a kid friendly chat experience and a parent dashboard with simulated health metrics, medication tracking, child profiles, and safety focused responses.

## Features

- Child profiles with individual settings and chat memory
- Kid and parent views
- Voice and text chat interface
- Simulated health metrics and medication reminders
- Local RAG support and optional LLM integrations
- Fallback responses when an AI service is unavailable

## Requirements

- Python 3.10+
- Node.js 18+
- npm

## Setup

### Backend

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn backend.main:app --reload
```

The backend runs at `http://localhost:8000`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`.

## Optional AI configuration

Create a local `.env` file in the project root. Never commit this file.

```env
GEMMA_API_KEY=your_gemma_key
DEEPSEEK_API_KEY=your_deepseek_key
QWEN_API_KEY=your_qwen_key
```

The backend includes fallback behavior when optional model credentials are absent. `debug_url.py` is a diagnostic helper and requires `QWEN_API_KEY`.

## Project structure

```text
backend/       FastAPI backend, services, profiles, and simulation
frontend/      React and TypeScript application
app.py         Streamlit entry point
requirements.txt
```

## Team

- Syed Ahmed Jafri
- Omar Abbasi

## Note

This project is an educational companion concept. It does not provide medical advice; consult qualified healthcare professionals for medical decisions.
