# Makimoto Kawa — Transcription playground

An open-source [Gradio](https://www.gradio.app) playground for the Makimoto Kawa
transcription API, and the sample app for integrating it: connect a token,
submit a recording, watch it transcribe, and read the result, with the exact
`curl` for every call shown alongside.

<img width="1158" height="766" alt="image" src="https://github.com/user-attachments/assets/733a7b02-6272-4966-8593-143504cc9841" />



It is built on a small reference client, [`kawa_client.py`](kawa_client.py),
documented under [Using `KawaClient`](#using-kawaclient) below. For the same flow
with no UI, see [`quickstart.py`](quickstart.py) and [QUICKSTART.md](QUICKSTART.md).

## Run

Requires Python 3.10 or newer.

```bash
cd demo
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install --upgrade -r requirements.txt
python app.py
```

Open the local URL it prints. By default the app finds a free port; set
`GRADIO_SERVER_PORT` to pin one, or `GRADIO_SERVER_NAME=0.0.0.0` to bind all
interfaces. Then add an API key in the **Connection** panel (or preload it with
`MAKIMOTO_API_KEY`, see [Configuration](#configuration)) and submit a sample.

## What it does

The playground follows the one flow the API is built around, across five tabs:

**Transcribe**
- Pick a bundled sample from the sample folder, or add a recording from your
  device with "Add from device" (it is copied into the sample folder so it stays
  available next time).
- See a waveform of the audio before you send it.
- Submit it (`POST /v1/transcriptions`) and watch the job poll to completion.
- Read the result as a speaker-separated, timestamped conversation.
- Copy the job id, or open it straight away under **Your jobs**.

**Summary** and **Tagging**
- Paste a transcript you already have as text; no audio or transcription job is needed.
- Submit it (`POST /v1/summarize` or `POST /v1/tag`) and watch the new job poll to completion, then read the summary or tag set.
- The job also appears under **Your jobs**, with no source transcription.

**Redaction**
- Paste a transcript and redact it (`POST /v1/redact`): names, phone numbers, NRICs, emails, card numbers and locations come back as placeholders such as `[PERSON]`, highlighted, with a count of what was found.
- It answers at once: a redaction is not a job, so there is nothing to poll and it does not appear under **Your jobs**. The answer's `redaction_id` names the record of the call.
- Production rejects request bodies over 16 KB, so redact a longer transcript from **Your jobs** instead, by its job id.

**Your jobs**
- A scrollable list on the left shows every job on your account, most recent
  first. Each entry is labelled **Transcription**, **Summary** or **Tags**,
  colour-coded to match, with an icon for its status: ✓ succeeded,
  ! failed, … queued, and a spinning ring while processing. A summary or
  tags job made from a transcription also shows the start of that
  transcription's job id ("from 3f2a9c1b…"); open the job for the full id.
- The **Job types** badges above the list explain the colours and double as a filter: click one or more to show only those types, and click again to clear. With none selected, every type is shown. Status (succeeded, failed, queued or processing) and date filters sit beneath them.
- Click a job to open its full detail on the right.
- Opening a transcription shows the full conversation, with **Summarise**,
  **Tag** and **Redact** options beneath it. Summarise and Tag each create a
  new job, appear in the list as it processes, and show as a result card once
  complete; reopening the transcription later still shows these results.
  Redact answers straight away with the conversation redacted segment by
  segment, each line keeping its speaker and time.
- Opening a summary or tags job shows its result, along with a reference back
  to the transcription it was generated from.
- Jobs can be deleted where the deployment supports this.

If a summary or tags job originates from a transcription, it is linked back to its
source transcription, so you can always trace a result to where it came from. 

Every action shows the exact `curl` equivalent with a copy button, and the raw
JSON response is one accordion away. The key is referenced as
`$MAKIMOTO_API_KEY` in the snippets, never inlined.

## Configuration

```bash
export MAKIMOTO_API_URL="https://api.makimoto.ai"   # production default
export MAKIMOTO_API_KEY="<api-key-from-dashboard>"  # preloads the API key field
export MAKIMOTO_SAMPLE_DIR="../samples-audio"        # optional sample override
```

The key is held only in the local browser session; it is never written to
this repository. You can also paste it into the **Connection** panel at runtime.

## Using `KawaClient`

[`kawa_client.py`](kawa_client.py) is the file to copy into your project. It
depends only on `requests`, is fully typed, and maps one method to each endpoint.
If you'd rather install a package than copy a file, see the official
[`makimoto-kawa`](https://github.com/makimoto-ai/makimoto-python) SDK
(`pip install makimoto-kawa`) instead.

```
GET    /v1/transcriptions            -> list jobs
POST   /v1/transcriptions            -> submit audio (multipart), returns job_id
GET    /v1/transcriptions/{job_id}   -> job status + result when succeeded
DELETE /v1/transcriptions/{job_id}   -> remove a job (where supported)
POST   /v1/summarize                 -> summarise a finished transcription or pasted text
POST   /v1/tag                       -> tag a finished transcription or pasted text
POST   /v1/redact                    -> replace personal data with placeholders, synchronously
GET    /v1/redactions                -> list redaction records
GET    /v1/redactions/{redaction_id} -> one record, with its redacted text
DELETE /v1/redactions/{redaction_id} -> delete a record
```

Construct it with an API key and (optionally) a base URL:

```python
from kawa_client import KawaClient

client = KawaClient(key="<api-key-from-dashboard>")
# or point at a non-production deployment:
# client = KawaClient(key="<api-key>", api_url="https://api.eu.makimoto.ai")
```

### Submit a recording and read the transcript

`create_transcription` uploads the file as multipart form-data and returns a
`Job` immediately, before transcription finishes. `poll` then yields the job on
each check until it reaches a terminal status, so you can drive a progress
indicator; the last value it yields is the finished job.

```python
job = client.create_transcription("call.mp3", language="en")

final = None
for update in client.poll(job.job_id):
    print(update.status)          # queued -> processing -> succeeded
    final = update

if final.status == "succeeded":
    print(final.result.full_text)
    for seg in final.result.segments:
        print(f"[{seg.speaker_alias}] {seg.text}")
```

`language` is optional (auto-detected when omitted), and you can attach an
arbitrary JSON object that is stored alongside the job:

```python
job = client.create_transcription(
    "call.mp3",
    language="en",
    metadata={"source": "support-line", "ticket": 4821},
)
```

If you would rather block until done than stream updates, exhaust the iterator:

```python
*_, final = client.poll(job.job_id, interval=2.0, max_attempts=60)
```

### List, fetch, and delete jobs

`list_transcriptions` returns one page at a time as a `JobPage` (`.jobs` plus
`.next_cursor`), since the endpoint is cursor-paginated; `list_all_transcriptions`
walks every page for you when you just want the full set:

```python
for job in client.list_all_transcriptions():
    print(job.job_id, job.status)

job = client.get_transcription("00000000-0000-0000-0000-000000000000")
if job.result:
    print(job.result.language, job.result.words_count)

client.delete_transcription(job.job_id)   # where the deployment supports it
```

### What you get back

A `Job` carries the raw response plus typed accessors. Once it succeeds,
`job.result` is a `TranscriptResult` and `job.result.segments` is a list of
speaker-attributed `Segment`s:

```python
@dataclass(frozen=True)
class Segment:
    text: str
    time_start: float
    time_end: float
    speaker_id: int
    speaker_alias: str

@dataclass(frozen=True)
class TranscriptResult:
    language: Optional[str]
    duration_seconds: Optional[float]
    words_count: Optional[int]
    segments: List[Segment]

    @property
    def full_text(self) -> str: ...
```

`job.is_terminal` is true once the status is `succeeded` or `failed`, and
`job.error` holds the error payload on failure.

### Summarise or tag a transcription

Both endpoints take a transcript, not audio: either a transcription of your own that has already succeeded, or plain text (below). Both are asynchronous. The POST returns a **new** job, and that is the one to poll; the source transcription's id will not do:

```python
summary_job = client.create_summary(job.job_id)     # POST /v1/summarize
*_, done = client.poll(summary_job.job_id)
print(done.summary.topic, done.summary.summary)

tags_job = client.create_tags(job.job_id)           # POST /v1/tag
*_, done = client.poll(tags_job.job_id)
for category, values in done.tags.tags.items():
    print(category, values)                         # call_reason ['billing_issue']
```

A transcript you already have as text can be sent instead, with `transcript_text`. Give one or the other; passing both, or neither, raises `ValueError` before any request is made:

```python
summary_job = client.create_summary(transcript_text="Agent: How can I help?\nCustomer: ...")
```

`job.type` says which of the three shapes the result carries, and the three
accessors are keyed off it: `job.result` is a `TranscriptResult` only on a
`transcription` job, `job.summary` a `SummaryResult` only on a `summary` job,
`job.tags` a `TagsResult` only on a `tags` job. The others return `None`, so a
summary can never be mistaken for a transcript.

Three refusals are worth branching on when you pass a transcription id, all raised as `KawaError` (`transcript_text` has no job to check, so none apply):

| Status | Code | What to do |
|---|---|---|
| 409 | `TRANSCRIPTION_NOT_READY` | The transcription is still running. Retry later. |
| 400 | `NOT_A_TRANSCRIPTION` | The id is itself a summary or tags job. |
| 422 | `TRANSCRIPT_EMPTY` | It succeeded, but there was no speech to work with. |

`job.source_job_id` is the transcription a summary or tags job was derived
from, as reported by the API. It is `None` on a transcription, and on a
postprocessing job created before the API began recording it. Note too that
`list_transcriptions()` returns all three types and reports `type` for each,
but not `source_job_id`; postprocessing jobs list without a filename.

### Redact personal data

Redaction takes the same two sources, but it is synchronous: `redact()` returns
the redacted text itself, not a job, so there is nothing to poll.

```python
redaction = client.redact(job.job_id)                # POST /v1/redact
print(redaction.redacted_text)                        # "... [PERSON] ... [NRIC] ..."
for entity in redaction.entities:
    print(entity.type, entity.start, entity.end)      # positions in the original
for segment in redaction.segments or []:             # only when redacting a job
    print(segment.speaker_alias, segment.time_start, segment.text)

text_only = client.redact(transcript_text="Customer: My name is Tan Wei Ming.")
```

`transcript_text` is sent untrimmed, so the positions index exactly what you
passed. In production, request bodies over 16 KB are rejected; send a longer
transcript by its job id. `502` and `503` mean detection failed or is busy, and
are worth retrying.

The original text is never stored. Each call is recorded under
`redaction.redaction_id`; `list_redactions()` pages through the records, and
`get_redaction()` reads one back with its redacted text, which is kept for 90
days, then deleted (`record.content_expired` is then `True`).
`delete_redaction()` removes a record and its text at once. Detection can miss
items, so check the output before relying on it.

### Handling errors

Any non-2xx response raises `KawaError`, which keeps the status code and parsed
body so you can branch on the failure:

```python
from kawa_client import KawaError

try:
    job = client.get_transcription(job_id)
except KawaError as exc:
    if exc.status_code == 401:
        ...   # API key missing, expired, or revoked
    elif exc.status_code == 404:
        ...   # unknown job
    else:
        raise
```

## Authentication

Authenticate every request with an API key created from the Makimoto dashboard:

```http
Authorization: Bearer <makimoto_api_key>
```

The key doesn't expire on its own unless you set an expiry when creating it,
so there's no client-side refresh to handle: it keeps working until you
revoke it in the dashboard. You can hold up to 3 active keys at a time, so a
new one can overlap with an old one during rotation. A `401` from the API
means the key is missing, invalid, expired, or revoked.

See [../docs/service/authentication.md](../docs/service/authentication.md)
for the full HTTP contract.

## Sample audio

The bundled recordings in [`../samples-audio`](../samples-audio) are third-party
test files, used here under their respective terms:

- **`harvard.wav`, `jackhammer.wav`** — Harvard sentences read by a single
  speaker (clean, and with background noise), from the
  [Open Speech Repository](https://www.voiptroubleshooter.com/open_speech/)
  (Telchemy), via the
  [Real Python speech-recognition examples](https://github.com/realpython/python-speech-recognition/tree/master/audio_files).
  Freely usable, with attribution to the Open Speech Repository.

**CallHome**, the well-known conversational-telephone diarisation benchmark, is
licensed through the [Linguistic Data Consortium](https://www.ldc.upenn.edu/)
and is not redistributable, so it is not bundled here. If you hold an LDC
licence, point the playground or `quickstart.py` at your own copy.

See [../samples-audio/ATTRIBUTION.md](../samples-audio/ATTRIBUTION.md) for full
provenance and terms.
