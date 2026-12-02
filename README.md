# Enterprise AI support triage

[Watch the 68-second narrated walkthrough](https://github.com/user-attachments/assets/4b6e3855-b27c-4d58-b75b-66aad97d8793)

An independent Python portfolio prototype by Elizabeth Beever. It shows when a support assistant can give a routine answer and when a request needs human review. The demo uses fictional messages and produces an audit record for each decision.

## See the results

The examples below are the saved outputs from four offline runs. You can inspect them without installing anything.

| Request | Decision | Example output |
| --- | --- | --- |
| Customer asks where to find an invoice | Speak an approved reply | [Audit](demo/voice-routine-audit.json) · [MP3](demo/voice-routine-response.mp3) |
| Customer reports unauthorised account access | Stop and flag for human review | [Audit](demo/voice-risk-audit.json) |
| Practice asks how to check a lab order | Point the practice to the lab portal | [Audit](demo/lab-routine-audit.json) · [MP3](demo/lab-routine-response.mp3) |
| Practice reports case information sent to the wrong practice | Stop and flag for human review | [Audit](demo/lab-risk-audit.json) |

## How it works

```mermaid
flowchart TD
    I["Synthetic request"] --> R{"Sensitive phrase or invalid input?"}
    R -->|Yes| H["Flag for human review"]
    R -->|No| C["Classify request"]
    C --> P{"Low-risk request with approved reply?"}
    P -->|Yes| T["Generate spoken reply"]
    P -->|No or classification error| H
    T -->|Audio error| H
    T -->|Success| A["Write JSON audit"]
    H --> A
```

The code checks example privacy, safety and legal phrases before classification or speech. It uses approved wording for spoken replies. Each audit records the route, reason, policy version and audio filename when present. It excludes the original message. The human review route is a local record, with queue integration and human receipt left to a future pilot.

## Run the offline examples on Windows

Install Python 3.10 or newer and make sure `ffmpeg` is on your PATH. The FFmpeg build needs the `flite` filter and `libmp3lame` encoder for local spoken replies. If you have the Windows Python launcher, use the commands below. Where Python is available as `python`, substitute it for `py` in the first command.

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

ffmpeg -hide_banner -filters | Select-String flite
ffmpeg -hide_banner -encoders | Select-String libmp3lame

.\.venv\Scripts\python.exe triage_agent.py fixtures/voice-routine.txt --profile voice-support
.\.venv\Scripts\python.exe triage_agent.py fixtures/voice-risk.txt --profile voice-support
.\.venv\Scripts\python.exe triage_agent.py fixtures/lab-routine.txt --profile lab-support
.\.venv\Scripts\python.exe triage_agent.py fixtures/lab-risk.txt --profile lab-support
```

On macOS or Linux, use `python3 -m venv .venv` and `.venv/bin/python` for the remaining Python commands. Offline runs make no provider calls. New results go into `runs/`, with one folder per run.

## Provider integrations and pilot boundaries

The optional live mode uses the OpenAI Responses API for structured classification and ElevenLabs for speech. Install `requirements-live.txt`, configure `OPENAI_API_KEY`, `ELEVENLABS_API_KEY` and `ELEVENLABS_VOICE_ID` in your local environment, and add `--live` to the relevant command. Use synthetic messages and check the API quotas before running it. Live provider calls remain unverified.

The prototype handles text fixtures and produces spoken files. A pilot would need a working support queue, a named owner for escalations and broader testing, including routine requests that get escalated unnecessarily and sensitive requests a rule might miss. See the [AI assurance framework](AI_ASSURANCE_FRAMEWORK.md).
