---
description: Every Kawa API endpoint, with request and response formats, error codes and the OpenAPI specification.
---

# API Reference

*Last updated: 2026-12-04*

This page serves as a reference for all endpoints available for Kawa services.

The parameter, field and status code tables are generated from the [OpenAPI specification](../openapi.json) (`openapi.json`) each time the site is built, so they always match it. The examples and guidance between them are written by hand.

Errors come in two kinds. A request that is refused gets an HTTP error at once; each endpoint's status codes below list them. A job that was accepted but then failed reports why in its `error`; every code is listed in [Job Errors](job-errors.md).

To try these endpoints without writing code, fork the [Kawa collection](https://www.postman.com/makimoto-ai/makimoto-kawa-api/collection/9muqmgc/makimoto-transcription-api) into your own Postman workspace. In your fork, set the `raw_api_key` collection variable to your API key; every request authenticates with it from there.

::: openapi POST /v1/transcriptions

### Example

Request:

```bash
curl -sS -X POST "${MAKIMOTO_API_URL}/v1/transcriptions" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}" \
  -F "file=@samples-audio/harvard.wav" \
  -F "language=en" \
  -F 'metadata={"call_id":"abc-123"}'
```

Success (`202`):

```json
{
  "job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
  "status": "processing",
  "received_at": "2026-07-01T09:15:23.412Z",
  "requestId": "a1b2c3d4-e5f6-4789-a0b1-c2d3e4f5a6b7"
}
```

Poll for the result:

```bash
curl -sS "${MAKIMOTO_API_URL}/v1/transcriptions/b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}"
```

Succeeded (`200`), once the transcript is ready:

```json
{
  "job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
  "status": "succeeded",
  "type": "transcription",
  "result": {
    "language": "en",
    "duration_seconds": 18,
    "words_count": 48,
    "transcript": [
      { "text": "The birch canoe slid on the smooth planks.", "time_start": 0.0, "time_end": 3.1, "speaker_id": 0, "speaker_alias": "User" },
      { "text": "Glue the sheet to the dark blue background.", "time_start": 3.4, "time_end": 6.6, "speaker_id": 0, "speaker_alias": "User" }
    ]
  },
  "requestId": "d4e5f6a7-b8c9-4012-d3e4-f5a6b7c8d9e0"
}
```

Failure (`415 UNSUPPORTED_AUDIO_FORMAT`), for example uploading an `.ogg` file:

```json
{
  "error": { "code": "UNSUPPORTED_AUDIO_FORMAT", "message": "Unsupported audio format. Accepted: MP3, WAV, M4A, FLAC." },
  "requestId": "b2c3d4e5-f6a7-4890-b1c2-d3e4f5a6b7c8"
}
```

Every error response carries this same envelope: a machine-readable `code` and `message`, plus the same top-level `requestId` as a successful one. `QUOTA_EXCEEDED` also carries `error.details`:

```json
{
  "error": { "code": "QUOTA_EXCEEDED", "message": "Transcription minute quota exceeded.", "details": { "limit_minutes": 1000, "used_minutes": 998.2, "file_minutes": 5.0 } },
  "requestId": "d4e5f6a7-b8c9-40d1-92e3-f4a5b6c7d8e9"
}
```

---

### Supported Audio and Limits

| Constraint | Value | Response if exceeded |
| --- | --- | --- |
| Formats | MP3, WAV, M4A and FLAC | `415 Unsupported Media Type` |
| Maximum file size | 15 MB through [`POST /v1/uploads`](#post-v1uploads); about 4 MB for a file sent in the request itself | `413 Payload Too Large` |
| Maximum duration | 60 minutes | `400 AUDIO_TOO_LONG` |
| Audio content | Must be decodable with a readable duration | `400 Bad Request` |
| Account quota | 1,000 minutes of audio per account on the free allowance, not reset monthly (failed jobs are not counted) | `429 Too Many Requests` |

Both single-channel (mono) and dual-channel (stereo) audio are accepted; see [Diarisation](#diarisation) below for how channel count affects speaker separation. 

!!! note 
    A supposed single-speaker mono audio file can actually be a stereo audio file, with mono audio duplicated in both channels (conversion could happen when downloading the audio, for instance). Therefore, the output may appear duplicated for both speakers, when there is only one speaker in the audio.

Recommended encoding: WAV, 16-bit PCM, at a sample rate between 8 kHz (telephone band) and 16 kHz, which is plenty for speech.

The 15 MB cap is reached at very different durations depending on encoding, so choose the format to fit the clip:

| Encoding | Approx. minutes in 15 MB |
| --- | --- |
| WAV PCM 16-bit, 8 kHz, stereo | ~8 |
| WAV PCM 16-bit, 8 kHz, mono | ~16 |
| MP3 128 kbps | ~16 |
| MP3 32 kbps | ~65 (over the 60-minute limit) |
| M4A (AAC) 64 kbps, as phones record | ~32 |

!!! tip
    For anything longer than a short clip, use M4A or MP3, or downmix WAV to mono, to stay under the cap. The repository's `samples-audio/` directory contains ready-to-use test files in the supported formats.

### Diarisation

Diarisation is currently stereo-only: the pipeline splits the two channels (left/right) and diarises by channel, rather than separating speakers within a single mixed signal. Each channel maps to a speaker index, labeled `speaker_id: 0` and `speaker_id: 1`.

### Processing Time After an Idle Period

After an hour with no traffic, the models shut down to save cost. The next job starts them again, which takes about 2 minutes for a transcription and about 4 for a summary or tags. The job is not lost: it stays `queued` or `processing` and finishes on its own, and later jobs run at normal speed. Keep polling for at least 20 minutes before treating a job as stuck (see the [polling guidance](walkthrough.md) and the [FAQ](../faq.md)).

---

::: openapi POST /v1/uploads

### Example

A file too large to send in the request itself (above about 4 MB) goes in three steps: start an upload, send the file straight to storage, then create the transcription from it.

**1. Start the upload.** Request:

```bash
curl -sS -X POST "${MAKIMOTO_API_URL}/v1/uploads" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"filename": "call.mp3", "content_type": "audio/mpeg"}' > upload.json
```

Success (`201`):

```json
{
  "upload_id": "5b0e7c2a-3f4d-4e8a-9b1c-2d3e4f5a6b7c",
  "upload": {
    "url": "https://example-audio-bucket.s3.ap-southeast-1.amazonaws.com/",
    "fields": {
      "Content-Type": "audio/mpeg",
      "key": "audio/.../5b0e7c2a-3f4d-4e8a-9b1c-2d3e4f5a6b7c.mp3",
      "Policy": "...",
      "X-Amz-Signature": "..."
    }
  },
  "expires_at": "2026-10-28T10:15:00.000Z",
  "max_bytes": 15728640
}
```

`fields` holds more entries than shown here; send them all, unchanged.

**2. Send the file to `upload.url`** before `expires_at`, as `multipart/form-data`: every entry of `upload.fields` first, then the file as `file`. No API key: the form itself is the permission.

```bash
form=()
while IFS= read -r field; do form+=(-F "$field"); done \
  < <(jq -r '.upload.fields | to_entries[] | "\(.key)=\(.value)"' upload.json)

curl -sS -X POST "$(jq -r .upload.url upload.json)" "${form[@]}" -F "file=@call.mp3"
```

Storage answers `204` with an empty body. It refuses an empty file, one larger than `max_bytes`, or a form whose fields were changed.

**3. Create the transcription** with the `upload_id`, as JSON instead of a file. `language` and `metadata` work as they do for a file sent in the request:

```bash
curl -sS -X POST "${MAKIMOTO_API_URL}/v1/transcriptions" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"upload_id\": \"$(jq -r .upload_id upload.json)\", \"language\": \"en\"}"
```

The response is the same `202` as [`POST /v1/transcriptions`](#post-v1transcriptions). One upload makes one job: sending this request again returns that job with `200`, so it is safe to retry if a response was lost. An upload that no transcription uses is deleted within a day.

---

::: openapi GET /v1/transcriptions

The cursor only encodes position, not which filters were active, so resend the same filter parameters on every paginated request, or the result set can shift partway through.

Example `200` Response (a single job, well within the default `limit` of 10):

```json
{
  "transcriptions": [
    {
      "job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
      "type": "transcription",
      "status": "succeeded",
      "original_filename": "harvard.wav",
      "language": "en",
      "audio_seconds": 18,
      "created_at": "2026-07-01T09:15:23.412Z",
      "updated_at": "2026-07-01T09:15:41.902Z"
    }
  ],
  "next_cursor": null,
  "requestId": "b2c3d4e5-f6a7-4890-b1c2-d3e4f5a6b7c8"
}
```

Example request for the next page of a larger list, filtered to succeeded transcriptions only:

```bash
curl -sS "${MAKIMOTO_API_URL}/v1/transcriptions?status=succeeded&type=transcription&limit=25&cursor=${NEXT_CURSOR}" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}" | jq
```

---

::: openapi GET /v1/transcriptions/{job_id}

Example `200` Response (`succeeded`, `type: transcription`):

```json
{
  "job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
  "status": "succeeded",
  "type": "transcription",
  "result": {
    "language": "en",
    "duration_seconds": 18,
    "words_count": 48,
    "transcript": [
      { "text": "The birch canoe slid on the smooth planks.", "time_start": 0.0, "time_end": 3.1, "speaker_id": 0, "speaker_alias": "User" },
      { "text": "Glue the sheet to the dark blue background.", "time_start": 3.4, "time_end": 6.6, "speaker_id": 0, "speaker_alias": "User" }
    ]
  },
  "requestId": "d4e5f6a7-b8c9-4012-d3e4-f5a6b7c8d9e0"
}
```

Example `200` Response (`succeeded`, `type: summary`):

```json
{
  "job_id": "7e2b1a3c-4f5d-4e6a-9b8c-1d2e3f4a5b6c",
  "status": "succeeded",
  "type": "summary",
  "source_job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
  "result": {
    "topic": "Billing dispute",
    "summary": "Customer called about a duplicate charge on their latest invoice; agent confirmed the refund and closed the ticket.",
    "meta_data": null
  },
  "requestId": "e5f6a7b8-c9d0-4123-e4f5-a6b7c8d9e0f1"
}
```

Example `200` Response (`succeeded`, `type: tags`):

```json
{
  "job_id": "9c8b7a6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
  "status": "succeeded",
  "type": "tags",
  "source_job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
  "result": {
    "tags": {
      "call_reason": ["billing_issue", "refund"],
      "call_outcome": ["issue_resolved"]
    },
    "meta_data": null
  },
  "requestId": "f6a7b8c9-d0e1-4234-f5a6-b7c8d9e0f1a2"
}
```

Example `200` Response (`failed`):

```json
{
  "job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
  "status": "failed",
  "type": "transcription",
  "error": {
    "code": "invalid_audio",
    "message": "The audio could not be decoded.",
    "next_step": "Check that the file is a complete recording in a supported audio format, then submit it again.",
    "docs_url": "https://docs.makimoto.ai/service/job-errors/#invalid_audio"
  },
  "requestId": "a7b8c9d0-e1f2-4345-a6b7-c8d9e0f1a2b3"
}
```

Every code a failed job can carry, with its cause and next step, is listed in [Job Errors](job-errors.md).

---

::: openapi POST /v1/summarize

### Current Behaviour and Limitations

The current summary feature has two caveats to take note of during use: 
1. Sufficient context has to be provided to the summary in order for a summary to be generated. If the transcript provided is too short, the service may return an empty summmary instead. 
2. The summary feature is optimised for a two-party telephony conversation; further behaviour customisation is in the works for a future release.

### Example

Request, using `transcript_text` directly (no transcription job involved):

```bash
curl -sS -X POST "${MAKIMOTO_API_URL}/v1/summarize" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"transcript_text":"Customer: I was charged twice for my last invoice.\nAgent: Let me pull that up and issue a refund."}'
```

Or, derived from an already-succeeded transcription job:

```bash
curl -sS -X POST "${MAKIMOTO_API_URL}/v1/summarize" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"transcription_job_id":"b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90"}'
```

Success (`202`):

```json
{
  "job_id": "7e2b1a3c-4f5d-4e6a-9b8c-1d2e3f4a5b6c",
  "type": "summary",
  "status": "queued",
  "received_at": "2026-09-15T03:00:00.000Z",
  "requestId": "c9d0e1f2-a3b4-4567-c8d9-e0f1a2b3c4d5"
}
```

Poll for the result:

```bash
curl -sS "${MAKIMOTO_API_URL}/v1/transcriptions/7e2b1a3c-4f5d-4e6a-9b8c-1d2e3f4a5b6c" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}"
```

Succeeded (`200`):

```json
{
  "job_id": "7e2b1a3c-4f5d-4e6a-9b8c-1d2e3f4a5b6c",
  "status": "succeeded",
  "type": "summary",
  "source_job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
  "result": {
    "topic": "Billing dispute",
    "summary": "Customer called about a duplicate charge on their latest invoice; agent confirmed the refund and closed the ticket.",
    "meta_data": null
  },
  "requestId": "e5f6a7b8-c9d0-4123-e4f5-a6b7c8d9e0f1"
}
```

Failure (`409 TRANSCRIPTION_NOT_READY`), if `transcription_job_id` points at a transcription still `queued` or `processing`:

```json
{
  "error": { "code": "TRANSCRIPTION_NOT_READY", "message": "The transcription has not succeeded yet.", "details": { "status": "processing" } },
  "requestId": "b8c9d0e1-f2a3-4456-b7c8-d9e0f1a2b3c4"
}
```

Every error response carries this same envelope: a machine-readable `code` and `message`, plus the same top-level `requestId` as a successful one.

---

::: openapi POST /v1/tag

### Current Behaviour and Limitations

The current tagging service is optimised for a two-party telephony conversation, in the context of a business-customer call. As such, the tags generated may reference terminology pertaining to this context. 

Tagging customisation is in the works for a future release.

### Example

Request, tagging an already-succeeded transcription job:

```bash
curl -sS -X POST "${MAKIMOTO_API_URL}/v1/tag" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"transcription_job_id":"b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90"}'
```

Success (`202`):

```json
{
  "job_id": "9c8b7a6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
  "type": "tags",
  "status": "queued",
  "received_at": "2026-09-15T03:00:05.000Z",
  "requestId": "d0e1f2a3-b4c5-4678-d9e0-f1a2b3c4d5e6"
}
```

Poll for the result:

```bash
curl -sS "${MAKIMOTO_API_URL}/v1/transcriptions/9c8b7a6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}"
```

Succeeded (`200`):

```json
{
  "job_id": "9c8b7a6d-5e4f-4a3b-8c2d-1e0f9a8b7c6d",
  "status": "succeeded",
  "type": "tags",
  "source_job_id": "b3f1c2a4-9d7e-4a1b-8c2f-1e5d6a7b8c90",
  "result": {
    "tags": {
      "call_reason": ["billing_issue", "refund"],
      "call_outcome": ["issue_resolved"]
    },
    "meta_data": null
  },
  "requestId": "f6a7b8c9-d0e1-4234-f5a6-b7c8d9e0f1a2"
}
```

Failure (`422 TRANSCRIPT_EMPTY`), if the source transcription succeeded but had no speech to tag:

```json
{
  "error": { "code": "TRANSCRIPT_EMPTY", "message": "The transcription contains no speech to postprocess." },
  "requestId": "f1a2b3c4-d5e6-4789-a0b1-c2d3e4f5a6b7"
}
```

Every error response carries this same envelope: a machine-readable `code` and `message`, plus the same top-level `requestId` as a successful one.

---

::: openapi POST /v1/redact

### Example

Request, redacting text sent directly:

```bash
curl -sS -X POST "${MAKIMOTO_API_URL}/v1/redact" \
  -H "Authorization: Bearer ${MAKIMOTO_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"transcript_text":"Customer: My name is Tan Wei Ming, NRIC S1234567D."}'
```

Success (`200`). There is no job to poll: the answer is the redacted text.

```json
{
  "redaction_id": "4e5f6a7b-8c9d-4e0f-a1b2-c3d4e5f6a7b8",
  "redacted_text": "Customer: My name is [PERSON], NRIC [NRIC].",
  "entities": [
    { "type": "PERSON", "start": 21, "end": 33, "score": 0.85 },
    { "type": "NRIC", "start": 40, "end": 49, "score": 0.9 }
  ],
  "trace_id": null,
  "requestId": "a7b8c9d0-e1f2-4345-a6b7-c8d9e0f1a2b3"
}
```

`start` and `end` index the transcript you sent, so `Tan Wei Ming` is characters 21 to 33. The values themselves are never returned. Redacting by `transcription_job_id` instead also returns `segments`: the transcription's segments, redacted, each keeping the time it was spoken.

Failure (`503 REDACTION_BUSY`), when detection is at its limit. Retry shortly:

```json
{
  "error": {
    "code": "REDACTION_BUSY",
    "message": "Redaction is at capacity. Retry shortly.",
    "details": { "redaction_id": "5f6a7b8c-9d0e-4f1a-b2c3-d4e5f6a7b8c9" }
  },
  "requestId": "b8c9d0e1-f2a3-4456-b7c8-d9e0f1a2b3c4"
}
```

### What is kept

The original transcript is never stored. Each call is recorded under its `redaction_id`, and a successful call's record keeps the redacted text, which you can read back with `GET /v1/redactions/{redaction_id}`. The redacted text is deleted 90 days after the call, or for a transcription, 90 days after its upload, and as soon as that transcription is deleted. The record itself stays, marked `content_expired`.

Detection is automatic and can miss items, particularly numbers and emails spoken aloud in raw speech-to-text. Check the output before relying on it, and treat redacted text with the same care as the original.

---

::: openapi GET /v1/redactions

Records only: the redacted text is left out so pages stay small. Read one record for it.

---

::: openapi GET /v1/redactions/{redaction_id}

Example `200` response for a successful call:

```json
{
  "redaction_id": "4e5f6a7b-8c9d-4e0f-a1b2-c3d4e5f6a7b8",
  "source": "text",
  "transcription_job_id": null,
  "status": "succeeded",
  "chars": 50,
  "entity_counts": { "PERSON": 1, "NRIC": 1 },
  "error": null,
  "duration_ms": 812,
  "request_id": "a7b8c9d0-e1f2-4345-a6b7-c8d9e0f1a2b3",
  "trace_id": null,
  "created_at": "2026-12-03T03:00:00.000Z",
  "redacted_text": "Customer: My name is [PERSON], NRIC [NRIC].",
  "redacted_segments": null,
  "requestId": "c9d0e1f2-a3b4-4567-c8d9-e0f1a2b3c4d5"
}
```

Once the redacted text has been deleted, `redacted_text` and `redacted_segments` are `null` and `content_expired` is `true`.

---

::: openapi DELETE /v1/redactions/{redaction_id}

Deletes the record and its redacted text at once. Example `202` response:

```json
{
  "requestId": "d0e1f2a3-b4c5-4678-d9e0-f1a2b3c4d5e6"
}
```

---

::: openapi DELETE /v1/transcriptions/{job_id}

Example `202` Response:

```json
{
  "requestId": "e1f2a3b4-c5d6-4789-e0f1-a2b3c4d5e6f7"
}
```

---

::: openapi GET /v1/health
