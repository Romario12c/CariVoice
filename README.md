# CariVoice

CariVoice records Caribbean stories, transcribes them with a fine-tuned Whisper
model, and creates an illustration from the resulting tale.

## Run locally

### 1. Add the speech model (optional)

Place the fine-tuned checkpoint at:

```text
backend/model/whisper_finetuned_best.pt
```

You can use another location by setting `CARIVOICE_MODEL_PATH` to the full path
of the checkpoint. If no fine-tuned checkpoint is present, CariVoice falls back
to the standard `openai/whisper-medium` model so transcription still works.

### 2. Start the backend

From the repository root:

```powershell
cd backend
python -m pip install -r requirements.txt
python app.py
```

The API runs at `http://127.0.0.1:5000`. The base Whisper model is downloaded
from Hugging Face the first time a transcription is requested.

### 3. Start the website

In a second terminal:

```powershell
cd frontend
npm ci
npm run dev
```

Open `http://localhost:3000`.

To use an API hosted somewhere else, create `frontend/.env.local`:

```text
NEXT_PUBLIC_BACKEND_URL=https://your-api.example.com
```

Microphone access requires `localhost` or an HTTPS deployment.

## Production checks

```powershell
cd frontend
npm run lint
npm run build
```

---

Made with ❤️ by [Overflow Analytics](https://github.com/OAOverflowAnalytics)
