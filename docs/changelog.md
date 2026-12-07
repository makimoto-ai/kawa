# Changelog

*Last updated: 2026-10-06*

*Notable changes to Kawa, most recent first.* 

For more info, (see the [FAQ](faq.md) and [ROADMAP.md](https://github.com/makimoto-ai/kawa/blob/main/ROADMAP.md) for where things are headed). 

For the Python SDK's own release history, see its [CHANGELOG.md](https://github.com/makimoto-ai/makimoto-python/blob/main/CHANGELOG.md).

## Unreleased

- New `POST /v1/redact` replaces personal data in a transcription or plain text with placeholders such as `[PERSON]`, synchronously; see the [API Reference](service/api-reference.md#post-v1redact). `GET /v1/redactions`, `GET /v1/redactions/{redaction_id}` and `DELETE /v1/redactions/{redaction_id}` list, read and delete the record of each call. The original text is never stored; the redacted text is kept for 90 days.
- The Gradio playground has a new **Redaction** tab for pasted transcripts, and a **Redact** action on an open transcription in Your Jobs.
- `KawaClient` (`demo/kawa_client.py`) gained `redact()`, `list_redactions()`, `get_redaction()` and `delete_redaction()`.
- `POST /v1/transcriptions` accepts M4A and FLAC as well as MP3 and WAV, takes an `audio_url` (with optional `audio_auth`) in place of an upload, and accepts an `Idempotency-Key` header so a request is safe to repeat.
- Recordings over 60 minutes are refused up front with `400 AUDIO_TOO_LONG`, rather than failing after upload.
- Content is deleted 90 days after upload: `GET /v1/transcriptions/{job_id}` then returns `content_expired: true`, and summarising, tagging or redacting an expired transcription answers `410`.
- A failed job's `error` now includes `next_step` (what to do about it) and `docs_url` (its entry in the new [Job Errors](service/job-errors.md) page).
- `GET /v1/transcriptions` returns `error` on each failed row, so a list shows why a job failed without fetching it.
- New error codes: `invalid_audio`, `transcription_timeout` and `unsupported_language`. Error messages are now written in plain words rather than passed on from the processing service.

## 2026-10-06

- The Gradio playground has new **Summary** and **Tagging** tabs for pasted transcripts.
- Your Jobs as a filterable list to see past jobs.
- Its Status filter (formerly Outcome) adds Queued and Processing, and each row shows its status as an icon rather than in words.
- Summary and tags rows name the transcription job_id they were made from, if relevant.

## 2026-09-16

- New `POST /v1/summarize` and `POST /v1/tag` endpoints derive a summary or a fixed-taxonomy tag set from a succeeded transcription; see the [API Reference](service/api-reference.md#post-v1summarize).
- `GET /v1/transcriptions/{job_id}` now returns `type` (`transcription`, `summary`, or `tags`) and, for a postprocessing job, `source_job_id`.
- `KawaClient` (`demo/kawa_client.py`) gained `create_summary()` and `create_tags()`, plus the `SummaryResult` and `TagsResult` accessors on `Job`; see [Using `KawaClient`](https://github.com/makimoto-ai/kawa/blob/main/demo/README.md#summarise-or-tag-a-transcription).
- The Gradio playground was updated to reflect the above API changes. 

## 2026-07-01 — Launch

- Post-conversation transcription API, hosted in Singapore
- Open-source interactive playground and Python reference client (`demo/`)
- Orchestration layer published under the MIT licence
- Developer portal and API documentation at makimoto.ai
