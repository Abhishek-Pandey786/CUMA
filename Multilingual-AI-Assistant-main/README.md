# Christ University Multilingual AI Assistant
A microservices-based AI assistant for academic context providing multilingual translation, OCR document processing, and voice interactions.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white)

## Project Overview
This project serves as a specialized AI microservice for the Christ University ecosystem, orchestrating text-to-speech, speech-to-text, and document translation capabilities. It acts as an integration layer between a primary frontend and Google's Generative AI (Gemini 1.5 Pro). The architecture utilizes a Flask server to dynamically launch independent Streamlit sub-applications as separate processes. This design enables scalable, isolated execution of computationally heavy AI workloads like OCR PDF parsing and chunked multilingual translation.

## Architecture Diagram
```mermaid
graph TD
    A[Primary Frontend / Client] -->|REST API - Port 5001| B[Flask Server]
    B -->|Subprocess Launch| C[Streamlit App: Voice Assistant]
    B -->|Subprocess Launch| D[Streamlit App: PDF Translator]
    C -->|gRPC/HTTP| E[Google Gemini API]
    C -->|HTTP| F[Google Speech Recognition]
    D -->|gRPC/HTTP| E
    D -->|Tesseract OCR| G[PDF/Image Parsing]
```

## Key Features
* **Microservice App Launcher** — Flask-based API layer that safely provisions isolated Python subprocesses with injected environment paths (`sys.executable`, `PYTHONPATH`) to run Streamlit sub-applications dynamically.
* **Multilingual PDF Pipeline** — Chunk-based translation system using `concurrent.futures.ThreadPoolExecutor` to parallelize API requests to `gemini-1.5-pro` for 1000-character segments, handling massive documents efficiently.
* **Resilient OCR Fallback** — Document extraction engine utilizing `PyPDF2` that programmatically falls back to `pdf2image` and `pytesseract` when parsed pages contain minimal text, ensuring accurate parsing of scanned documents.
* **Context-Aware Academic LLM** — Customized Gemini prompt wrapper maintaining interaction context for academic queries, incorporating text-to-speech (`gTTS`) and voice recognition (`speech_recognition`) with ambient noise adjustment.
* **Automatic File Cleanup** — Built-in session management job that evaluates file creation times (`os.path.getctime`) and automatically purges generated `.mp3` cache files older than 3600 seconds to prevent disk bloat.

## Tech Stack
| Category | Technology |
|----------|------------|
| Language | Python 3 |
| Orchestration | Flask, Subprocess, Flask-CORS |
| Frontend (Micro-apps) | Streamlit |
| AI / LLM | Google Generative AI (Gemini 1.5 Pro) |
| Speech Processing | SpeechRecognition, gTTS (Google Text-to-Speech) |
| Document Parsing | PyPDF2, pdf2image, pytesseract (OCR) |
| Language Utils | langdetect |

## Project Structure
```text
.
├── app.py                   # Voice Assistant Streamlit app
├── flask_server.py          # Flask orchestration server (Port 5001)
├── pdf_translator_app.py    # Document Translator Streamlit app
├── src/
│   ├── __init__.py
│   └── helper.py            # AI wrapper, Speech-to-Text & Text-to-Speech logic
├── requirements.txt         # Project dependencies
├── .env                     # Environment variables configuration
└── christ.png               # University branding asset
```

## API Reference
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/launch-translator` | Provisions and launches the Voice Assistant Streamlit app via subprocess | No |
| GET | `/launch-pdf-translator` | Provisions and launches the PDF Translator Streamlit app via subprocess | No |

## Database Schema
*This project currently operates as a stateless AI processing layer. No persistent database is used. Session states are managed entirely in-memory via Streamlit's `st.session_state` and local temporary files.*

## ML Pipeline
| Task | Details |
|------|---------|
| **Core Model** | `gemini-1.5-pro` (Google Generative AI) |
| **Tasks** | Natural Language Processing, Zero-shot Translation, Contextual Q&A |
| **Input Modalities** | Text, Audio (via SpeechRecognition), PDF/Images (via OCR) |
| **Output Modalities** | Text, Audio (via gTTS) |
| **Translation Engine** | Chunk-based processing (1000 chars) with ThreadPoolExecutor (max_workers=3) and exponential backoff retry logic. |
| **Language Detection** | Multi-sampled polling strategy across text segments using `langdetect`. |

## Environment Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `GOOGLE_API_KEY` | API key required for Gemini API access | `AIzaSyB...` |

## Getting Started

### Prerequisites
* Python 3.8+
* Tesseract OCR installed on the host machine (required for scanned PDFs)
* Poppler installed on the host machine (required for `pdf2image`)

### Installation
1. Clone the repository and navigate to the project directory.
2. Create and activate a virtual environment:
   ```bash
   python -m venv llmapp
   # Windows:
   .\llmapp\Scripts\activate
   # Unix:
   source llmapp/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a `.env` file in the root directory and add your Google API key:
   ```env
   GOOGLE_API_KEY=your_google_api_key_here
   ```

### Running Locally
1. Start the Flask orchestration server:
   ```bash
   python flask_server.py
   ```
   *The server will run on `http://0.0.0.0:5001`.*
2. To manually run the sub-applications without the Flask launcher:
   ```bash
   streamlit run app.py
   # OR
   streamlit run pdf_translator_app.py
   ```

## Screenshots / Demo
*(Placeholder for actual application screenshots and demo GIFs)*

## Known Limitations
* **Statelessness** — Conversation history is lost upon page refresh as it relies entirely on Streamlit's session state without DB persistence.
* **Process Management** — The Flask server launches Streamlit apps via `subprocess.Popen` but does not actively track, manage, or terminate these orphan processes, which could lead to memory leaks over time.
* **Security** — No authentication is implemented on the Flask endpoints, meaning anyone can trigger a subprocess launch.
* **Rate Limiting** — No API rate limiting is enforced, which could quickly exhaust the Google Gemini API quota under heavy load.

## Future Improvements
* **Process Lifecycle Management** — Implement a supervisor or robust PID tracking in `flask_server.py` to elegantly start, stop, and monitor Streamlit subprocesses.
* **Persistent Storage** — Integrate a lightweight database (e.g., PostgreSQL or SQLite) to persist chat histories and user preferences across sessions.
* **Containerization** — Add a `Dockerfile` and `docker-compose.yml` to package Tesseract, Poppler, and the Python environments together, eliminating OS-specific setup hurdles.
* **Authentication Middleware** — Secure the Flask `/launch-*` endpoints with JWT validation to ensure only authorized frontend clients can trigger AI workloads.

## Author
* Christ University Development Team
