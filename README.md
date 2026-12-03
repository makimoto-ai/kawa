# 🌊 Kawa

> Open-source, Singapore-hosted transcription for conversational AI in Asia-Pacific.

<!-- Previous Version for Reference
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-blue.svg)](LICENSE)
[![Status: Live](https://img.shields.io/badge/Status-Live-brightgreen.svg)](https://makimoto.ai)
[![API docs](https://img.shields.io/badge/API-docs-6200EB.svg)](https://docs.makimoto.ai/)
[![Made in Singapore](https://img.shields.io/badge/Made%20in-Singapore-red.svg)](#-data-residency-and-sovereignty)
-->
<p align="center">
   <a href="https://github.com/makimoto-ai/kawa"><img src="https://img.shields.io/badge/Status-Live-brightgreen.svg" alt="Status: LIVE"/></a>
   <a href="docs/service/authentication.md"><img src="https://img.shields.io/badge/API-docs-6200EB.svg" alt="API Docs" /></a>
   <a href="https://www.makimoto.ai/?utm_source=github&utm_medium=kawa&utm_id=g002"><img src="https://img.shields.io/badge/Website-Makimoto-blue?logo=googlechrome&logoColor=white" alt="Website" /></a>
   <a href="https://discord.gg/rdFVTa8SmX"><img src="https://img.shields.io/discord/1352140878650540062?logo=discord&logoColor=white&label=Discord&color=5865F2" alt="Discord" /></a>
   <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-orange.svg" alt="MIT license" /></a>
   <a href="#-data-residency-and-sovereignty"><img src="https://img.shields.io/badge/Made%20in-Singapore-red.svg" alt="Made in Singapore" /></a>
</p>

**Kawa is live.** Makimoto Kawa is the first open-source conversational AI infrastructure built and hosted in Singapore, for teams working under APAC data-residency and regulatory requirements. The post-conversation transcription API and an interactive playground are available now.

**Quick links:** [Get an account](https://makimoto.ai) · [Playground](demo) · [Postman](#-try-it-in-postman) · [Quickstart](demo/QUICKSTART.md) · [Python SDK](https://github.com/makimoto-ai/makimoto-python) · [API docs](https://docs.makimoto.ai/) · [Roadmap](ROADMAP.md)

## 🚀 Get started

1. **Create an account** at [makimoto.ai](https://makimoto.ai). Every account includes **1,000 free minutes** of audio.
2. **Generate an API key** from the dashboard.
3. **Try it**, three ways:
   - 🖥️ **In your browser** with the [playground](demo): pick a sample, submit, read the transcript.
   - 🐍 **In code** with the [Python SDK](https://github.com/makimoto-ai/makimoto-python) (`pip install makimoto-kawa`), the [`quickstart.py`](demo/quickstart.py) script, or the bundled [`KawaClient`](demo/kawa_client.py) reference client.
   - 🧪 **In Postman**: fork the collection from our [public Postman workspace](#-try-it-in-postman).

Need more minutes, or have a regulated-sector or APAC-language use case? Email [contact@makimoto.ai](mailto:contact@makimoto.ai) and we will help size a plan.

## 🐍 Python SDK

The [official Python SDK](https://github.com/makimoto-ai/makimoto-python) wraps the API in a typed client with polling, error handling, and quota checks built in:

```bash
pip install makimoto-kawa
```

```python
from makimoto import kawa

client = kawa.KawaClient(api_key="<your api key>")   # or set MAKIMOTO_API_KEY instead

job = client.transcribe("call.mp3", language="en")

if job.status == "succeeded":
    print(job.result.full_text)
else:
    print(job.error)
```

See its [documentation](https://docs.makimoto.ai/sdks/python/) for installation, usage, and the full API reference.

## 🧪 Try it in Postman

Open the [Kawa Collection](https://www.postman.com/makimoto-ai/makimoto-kawa-api/collection/9muqmgc/makimoto-transcription-api) in our public Postman workspace and choose **Fork** to copy it into your own. In your fork, open the collection's **Variables** tab, paste your API key into the *Current value* of `raw_api_key`, save, then send **Transcriptions > List the caller's transcription jobs**; nothing else needs editing. The fork tracks the published collection, so you can pull new endpoints as they ship.

## 🎛️ Playground and reference client

<img width="1158" height="766" alt="image" src="https://github.com/user-attachments/assets/ff99d002-d987-4193-9aaa-2b661d4452fd" />

The [`demo/`](demo) directory is the sample app for the transcription API:

| File | What it is |
| --- | --- |
| [`app.py`](demo/app.py) | **Playground** — a [Gradio](https://www.gradio.app) UI that submits audio and shows the transcript, with the exact `curl` for every call. |
| [`kawa_client.py`](demo/kawa_client.py) | **Reference client** — a small, fully typed `KawaClient` that depends only on `requests`. Copy it into your project. |
| [`quickstart.py`](demo/quickstart.py) | **Quickstart** — a no-UI script that transcribes a file end to end. |

Run instructions in [demo/README.md](demo/README.md), the [`KawaClient` reference](demo/README.md#using-kawaclient), and a no-UI walkthrough in [demo/QUICKSTART.md](demo/QUICKSTART.md). Bundled test audio lives in [`samples-audio/`](samples-audio) ([attribution](samples-audio/ATTRIBUTION.md)).

## 📡 The API

Submit a recording, poll the job, then read the transcript with speaker separation and segment-level timestamps. A succeeded transcription can also be summarised, tagged or redacted, or you can skip transcription entirely and post plain text straight to any of them.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/v1/transcriptions` | Submit audio (multipart); returns a job id |
| `GET` | `/v1/transcriptions` | List your jobs, paginated and filterable |
| `GET` | `/v1/transcriptions/{job_id}` | Job status, and the result once done |
| `DELETE` | `/v1/transcriptions/{job_id}` | Remove a job (where supported) |
| `POST` | `/v1/summarize` | Summarise a transcription or plain text; returns a new job id |
| `POST` | `/v1/tag` | Tag a transcription or plain text; returns a new job id |
| `POST` | `/v1/redact` | Replace personal data with placeholders such as `[PERSON]`; answers at once, no job |
| `GET` | `/v1/redactions` | List the record of each redaction call |
| `GET` | `/v1/redactions/{redaction_id}` | One record, with its redacted text (kept for 90 days) |
| `DELETE` | `/v1/redactions/{redaction_id}` | Delete a record and its redacted text |

Authenticate every request with `Authorization: Bearer <api-key>`. Full HTTP contract in [docs/service/authentication.md](docs/service/authentication.md); OpenAPI spec in [docs/openapi.json](docs/openapi.json).

## 🧩 How it works

Kawa is a composable transcription pipeline. The first managed API, available now, handles post-conversation workloads: recorded calls, voicemail, and large-scale analysis of archived customer interactions. A real-time API for live captioning, voice agents, and in-conversation analytics will follow.

Both run the same five stages, each replaceable so you can tune for your language, domain, or latency budget:

1. Audio resampling
2. Voice activity detection with speaker diarisation
3. Noise filtering and audio enhancement
4. Speech-to-text inference
5. Post-processing (normalisation, temporal ordering, speaker labelling, structured output)

## 🔒 Data residency and sovereignty

Hosted in Singapore, Kawa keeps customer audio and transcripts in-country, supporting organisations under Singapore's Personal Data Protection Act (PDPA) and sector frameworks including Monetary Authority of Singapore (MAS) guidelines. The architecture established for Singapore is the foundation for future deployments in markets with similar data-residency and compliance requirements.

## 🗺️ Roadmap

- **H2 2026:** real-time transcription API, a self-hostable pipeline, and more Asia-Pacific jurisdictions.
- **2027:** progressive opening of all internal pipeline components.

Full detail in [ROADMAP.md](ROADMAP.md). We will not introduce source-available carve-outs or Business Source License terms; the orchestration layer is and will remain MIT-licensed.

## 🤝 Contributing

Issues and pull requests are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). All participants follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## 💬 Community

- 📧 **Email:** [contact@makimoto.ai](mailto:contact@makimoto.ai)
- 🐛 **Issues:** [GitHub Issues](https://github.com/makimoto-ai/kawa/issues) for bugs and feature requests
- 🔒 **Security:** see [SECURITY.md](SECURITY.md); please do not open public issues for vulnerabilities
- 💬 **Discord:** https://discord.gg/rdFVTa8SmX

## 📄 Licence

Released under the [MIT Licence](LICENSE). Internal pipeline components, when opened, will be published under MIT or another OSI-approved permissive licence.

---

Kawa is developed in the open as part of [Makimoto](https://makimoto.ai), operated by Makimoto Technology Pte Ltd, a wholly-owned subsidiary of the [Toku](https://toku.co) Group.
