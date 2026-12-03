---
description: Create a Makimoto account, generate an API key and submit your first transcription with the Kawa API.
---

# Getting Started

*Last updated: 2026-10-01*

This page gets you from no account to a finished transcript. Use this as a quickstart to get familiar with the API and services. 

## 1. Create an account

To begin, create an account at [makimoto.ai](https://makimoto.ai). Every account includes 1,000 free minutes of audio.

## 2. Generate an API key

Create an API key from the developer/API section of the dashboard. See [Authentication](service/authentication.md) for how API keys work and how to rotate one.

## 3. Try it

There are three ways to make your first call:

- **In your browser**, with the [playground](https://github.com/makimoto-ai/kawa/tree/main/demo): pick a sample recording, submit it, and read the transcript, with the exact `curl` shown for every call.

- **In code**, with the [`quickstart.py`](https://github.com/makimoto-ai/kawa/blob/main/demo/quickstart.py) script or the [`KawaClient`](https://github.com/makimoto-ai/kawa/blob/main/demo/kawa_client.py) reference client, a small, fully typed client that depends only on `requests`.

- **In Postman**, fork the [Kawa collection](https://www.postman.com/makimoto-ai/makimoto-kawa-api/collection/9muqmgc/makimoto-transcription-api) into your own workspace and choose **Fork** (you will need to sign in to Postman). 

    - In your fork, open the collection's **Variables** tab, paste your API key into the *Current value* of `raw_api_key`. 
    - Send **Transcriptions > List the caller's transcription jobs**. 
    - To submit audio, choose a file for the `file` field in **Create a transcription job**.

## 4. Submit, poll, and read a transcript

The full request and response flow, including supported audio formats and size limits, is in [Walkthrough](service/walkthrough.md).

In short:

1. `POST /v1/transcriptions` with the audio file, to get a `job_id`.
2. `GET /v1/transcriptions/{job_id}` every few seconds until `status` is `succeeded` or `failed`.
3. Read the transcript from `result`, with speaker labels and segment-level timestamps.

Once a transcription has succeeded, you can derive a summary or a tag set from it the same way: `POST /v1/summarize` or `POST /v1/tag`, then poll the job it returns. See [Summarise or Tag the Transcript](service/walkthrough.md#6-summarise-or-tag-the-transcript) in the Walkthrough. To remove personal data from it instead, `POST /v1/redact` answers at once with the redacted text; see [Redact Personal Data](service/walkthrough.md#7-redact-personal-data).

For every endpoint's full request/response detail, see the [API Reference](service/api-reference.md).

## Need more?

For higher volume, or a regulated-sector or APAC-language use case, reach out to the team via [contact@makimoto.ai](mailto:contact@makimoto.ai) and we will help size a plan.
