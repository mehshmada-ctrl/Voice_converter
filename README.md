# Male → Female Voice Conversion Pipeline

Fully automated. Batch-capable. Runs 100% locally.  
No manual steps. No cloud API calls for conversion. No robotic output.

---

## What It Does

1. **Ingests** any male audio file(s) — WAV, MP3, FLAC, OGG, M4A
2. **Converts** voice to female using RVC (Retrieval-based Voice Conversion)
   - Preserves ALL original emotions, intonations, breaths, and timing
   - Only the speaker's timbre/identity changes — nothing else
3. **Outputs** converted WAV file(s) to the `output/` folder
4. **Uploads** results to Google Drive automatically
5. **Returns** a shareable link for each file

---

## Software & Tools Used

| Tool | Purpose |
|------|---------|
| **RVC (Retrieval-based Voice Conversion)** | Core voice conversion engine — state of the art for natural-sounding speaker identity transfer |
| **RMVPE** (F0 estimator, built into RVC) | Pitch tracking — captures emotion curves, intonation rises/falls with high accuracy |
| **FFmpeg** | Minimal audio prep: resample to 40kHz mono only — no EQ, no noise gate, no compression |
| **Python 3.10+** | Automation glue: batch discovery, subprocess orchestration, result reporting |
| **Hugging Face Hub** | Auto-download pre-trained female voice model on first run |
| **Google Drive API v3** | Authenticated upload + public link generation |

---

## Why RVC (Not XTTS or So-VITS-SVC)

| Method | Emotion Preservation | Natural Sound | Speed |
|--------|---------------------|---------------|-------|
| **RVC** ✅ | Excellent — works at F0/feature level | Very natural | Fast |
| So-VITS-SVC | Good | Natural | Slower |
| XTTS | Re-synthesizes (loses emotion) | Can sound TTS-like | Slow |

RVC converts at the **feature embedding level**, not by re-synthesizing speech.  
This means every breath, pause, whisper, shout, and emotional inflection from the original is carried into the female output naturally.

---

## Quick Start

### 1. Install dependencies

```bash
cd pipeline/
pip install -r requirements.txt
```

FFmpeg must also be installed on your system:
- **Windows**: Download from https://ffmpeg.org/download.html and add to PATH
- **macOS**: `brew install ffmpeg`
- **Linux**: `apt install ffmpeg`

### 2. Download a female voice model

```bash
python setup_model.py
```

This downloads a pre-trained female RVC model from Hugging Face and updates `config.yaml` automatically.

To list available models:
```bash
python setup_model.py --list
```

To use your own model (e.g., from [weights.gg](https://weights.gg) or [Hugging Face](https://huggingface.co)):
```bash
python setup_model.py --repo username/repo-name --pth model.pth --index model.index
```

### 3. (Optional) Set up Google Drive upload

```bash
python setup_gdrive.py
```

This opens a browser, logs in to your Google account, creates the output folder, and saves `token.json` for all future runs (no repeated logins).

**Prerequisites:**
1. Go to https://console.cloud.google.com/
2. Create a project → Enable "Google Drive API"
3. Create OAuth credentials (type: Desktop App) → Download as `credentials.json`
4. Place `credentials.json` in this `pipeline/` folder

### 4. Run the pipeline

**Single file:**
```bash
python main.py --input input/Test_IA.wav
```

**Entire folder (batch):**
```bash
python main.py --input input/
```

**Without Google Drive upload:**
```bash
python main.py --input input/ --no-upload
```

**Custom model:**
```bash
python main.py --input input/ --model models/my_voice.pth --index models/my_voice.index
```

---

## Output

```
output/
  Test_IA_female.wav         ← converted audio
  conversion_report.json     ← links + timing report
logs/
  pipeline.log               ← full run log
```

`conversion_report.json` example:
```json
{
  "converted": [
    {
      "input": "input/Test_IA.wav",
      "output": "output/Test_IA_female.wav",
      "drive_link": "https://drive.google.com/file/d/ABC123/view"
    }
  ],
  "failed": [],
  "total_time_seconds": 12.4
}
```

---

## Folder Structure

```
pipeline/
├── main.py              ← Entry point (run this)
├── voice_converter.py   ← RVC conversion engine
├── gdrive_uploader.py   ← Google Drive upload
├── setup_model.py       ← One-time model download helper
├── setup_gdrive.py      ← One-time Google Drive auth helper
├── config.yaml          ← All settings
├── requirements.txt     ← Python dependencies
├── input/               ← Place your audio files here
├── output/              ← Converted files appear here
├── models/              ← Downloaded voice models stored here
├── logs/                ← Run logs
└── rvc_infer/           ← RVC cloned here automatically on first run
```

---

## Configuration (config.yaml)

```yaml
rvc:
  f0_up_key: 12          # Semitones to shift pitch (12 = one octave up, typical male→female)
  f0_method: rmvpe       # Best F0 method for emotion/intonation preservation
  index_rate: 0.75       # How strongly the voice model index influences timbre
  protect: 0.33          # Protects consonants/unvoiced sounds from over-conversion
  filter_radius: 3       # Median filter on F0 curve (smooths tracking artifacts)
  rms_mix_rate: 0.25     # Blends original vs converted loudness envelope

audio:
  ffmpeg_normalize: false  # KEEP false — do not alter original dynamics
```

Key tuning tip: If the female voice sounds unnatural, try `f0_up_key: 6` (half octave) instead of 12. Different voices respond differently.

---

## How Automation Works (End to End)

```
[Input audio files]
       │
       ▼
[FFmpeg: resample to 40kHz, mono only — no other changes]
       │
       ▼
[RVC: extract HuBERT speech features from audio]
       │
       ▼
[RVC: estimate F0 pitch curve via RMVPE]
       │
       ▼
[RVC: shift F0 up by f0_up_key semitones, apply female voice model]
       │
       ▼
[RVC: decode back to waveform]
       │
       ▼
[Output WAV written to output/]
       │
       ▼
[Google Drive API: upload file to Voice_Conversions folder]
       │
       ▼
[Shareable link returned + saved to conversion_report.json]
```

No manual step exists anywhere in this chain.  
Running `python main.py --input input/` triggers the entire pipeline and exits when done.

---

## Using Your Own Female Voice Model

For best results, use a model trained on a specific target female voice:

1. Find a model at [weights.gg](https://weights.gg) or [Hugging Face](https://huggingface.co/search/full-text?q=rvc+female)
2. Download the `.pth` model file and (optionally) the `.index` file
3. Place both in `models/`
4. Update `config.yaml`:
   ```yaml
   rvc:
     model_path: "models/YourModel.pth"
     index_path: "models/YourModel.index"
   ```
5. Run normally

---

## Requirements

- Python 3.10 or higher
- FFmpeg installed and in system PATH
- NVIDIA GPU strongly recommended (CUDA) for faster inference
  - CPU mode works but is 5-10× slower
- ~4GB disk space (for RVC and model files)
- Internet connection for first-run setup only (model download + Google auth)

---

## Source Files

| File | Description |
|------|-------------|
| `main.py` | Entry point, CLI, batch orchestration, result reporting |
| `voice_converter.py` | Full RVC pipeline: FFmpeg prep, RVC inference, output writing |
| `gdrive_uploader.py` | Google Drive auth, folder management, upload, public link |
| `setup_model.py` | Guided model downloader from Hugging Face |
| `setup_gdrive.py` | Google OAuth setup wizard |
| `config.yaml` | All configurable parameters |
| `requirements.txt` | Python package list |
