

# MoM (Minutes of Meeting) from Audio — LLM + ASR + Summarization

Generate clean, well‑structured meeting minutes directly from audio recordings. This project transcribes audio, (optionally) diarizes speakers, and uses an LLM to produce a polished **Summary, Key Decisions, Action Items (owner & due date), Risks/Issues, and Next Steps**, with references back to timestamps.

## Why this exists
Typing minutes is slow and error‑prone. This workflow gives you accurate transcripts and consistent minutes you can share with your team in minutes.

## Features
- **Automatic Speech Recognition (ASR)**: `faster-whisper` (CPU/GPU), supports MP3/WAV/M4A.
- **(Optional) Speaker Diarization**: tag segments by speaker (e.g., Speaker 1, Speaker 2).
- **Chunking + Timestamping**: long audio is split safely with overlap for better context.
- **LLM Summaries**: OpenAI / Anthropic / Gemini (choose any subset you have keys for).
- **Structured Outputs**: Markdown & JSON minutes; include action items with owners/dates.
- **Reproducible**: env‑driven configuration; notebooks document each step.

## Project structure (recommended)
```
notebooks/
  5_Meeting_Minutes_product.ipynb   # end‑to‑end pipeline (ASR → LLM → outputs)

audio/                              # place your .mp3/.wav/.m4a files here (git‑ignored)
outputs/                            # generated minutes (.md/.json) + transcript (git‑ignored)
models/                             # optional local models (git‑ignored)
```
> Your repository may not include all folders yet; create them as needed.

## Setup
**Requirements:** Python 3.10+, macOS (Homebrew) or Linux. On macOS, first install ffmpeg:
```bash
# macOS
brew install ffmpeg
# Ubuntu/Debian
sudo apt-get update && sudo apt-get install -y ffmpeg
```
Create a virtual environment and install packages:
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -U pip
# Core deps
pip install faster-whisper pydub tqdm python-dotenv
# Choose at least one LLM provider
pip install openai anthropic google-generativeai
# (Optional) diarization (advanced; heavy deps)
# pip install pyannote.audio
```

## Configure API keys
Create a local `.env` file (do **not** commit it) in the project root:
```
OPENAI_API_KEY=your_openai_key        # if using OpenAI
ANTHROPIC_API_KEY=your_anthropic_key  # if using Anthropic
GOOGLE_API_KEY=your_gemini_key        # if using Gemini

# Optional knobs
MOM_PROVIDER=openai                   # one of: openai|anthropic|google
MOM_MODEL=gpt-4o-mini                 # or claude-3-5-sonnet-latest, gemini-1.5-flash
ASR_MODEL=medium                      # faster-whisper size: tiny/base/small/medium/large-v3
DIARIZATION=false                     # set true if you install and enable diarization
```

## Quickstart (Notebook)
1. Launch Jupyter: `jupyter lab` (or `jupyter notebook`).
2. Open `notebooks/5_Meeting_Minutes_product.ipynb`.
3. Set the input audio path (e.g., `audio/meeting_2025-08-16.m4a`).
4. Run cells in order: **ASR → (Diarization) → Chunking → LLM Summaries → Exports**.
5. Find outputs in `outputs/` as `meeting_YYYY-MM-DD.md` and `meeting_YYYY-MM-DD.json`.

### Output schema (JSON)
```json
{
  "meta": {"source": "audio/meeting_2025-08-16.m4a", "duration_sec": 3720},
  "summary": "...",
  "key_decisions": ["..."],
  "action_items": [
    {"task": "Email revised scope", "owner": "Alice", "due": "2025-08-20", "evidence_ts": "00:14:22"}
  ],
  "risks": ["..."],
  "next_steps": ["..."],
  "highlights": ["..."],
  "transcript_segments": [
    {"start": 2.1, "end": 8.5, "speaker": "S1", "text": "..."}
  ]
}
```

## Tips for best results
- Prefer **clear recordings** (close mic, quiet room). Phone speaker mode lowers accuracy.
- For long meetings (> 60–90 min), use **medium/large** ASR models and keep **overlap** between chunks.
- If diarization is too slow or fails on laptop, turn it **off**; you still get accurate minutes.
- Tune the LLM prompt to your org style; enforce bullet points and ISO dates for action items.

## Evaluating quality (optional)
- Create a tiny `eval_pairs.jsonl` with 5–10 Q/A about the meeting (e.g., “deadline?”, “owner?”).
- Ask the minutes JSON to answer; compute simple accuracy (substring match) to catch regressions.

## Troubleshooting
- **`ffmpeg` not found**: install via `brew install ffmpeg` (macOS) or your package manager.
- **CUDA/MPS issues**: run on CPU first (`faster-whisper` auto‑selects); speed is still OK for short files.
- **Provider errors**: check API key, quota, and model names in `.env`.
- **Weird speaker labels**: disable diarization or post‑edit speaker names in the final Markdown.

## Safety & Privacy
- Do **not** commit raw audio or sensitive transcripts.
- Review minutes before sharing; the model may omit context or mis‑assign owners without diarization.


