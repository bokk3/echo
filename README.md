# Echo: The Forever Memory

A local-first voice companion that records, transcribes, and remembers _everything_ you say to it, building a perfect memory of your life.

## Features

- **Always Listening**: Uses VAD (Voice Activity Detection) to detect when you speak
- **Perfect Recall**: "Echo, what did I say about the project deadline last Tuesday?"
- **Contextual Awareness**: It knows your history, preferences, and relationships
- **Privacy**: 100% local processing. No audio leaves your device

## Tech Stack

- **Audio Engine**: Python (PyAudio, WebRTC VAD)
- **STT/TTS**: Whisper.cpp (fast C++ inference) and Piper/Coqui TTS
- **Brain**: LangChain + ChromaDB (Vector Store)
- **Frontend**: Next.js (WebSocket connection to Python backend)

## Setup

### Frontend (Next.js)

```bash
npm install
npm run dev
```

### Python Backend

Create a Python virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

The Python backend will handle audio processing, transcription, and vector storage.

## Development

Run Next.js frontend and Python backend separately. They communicate via WebSocket.
