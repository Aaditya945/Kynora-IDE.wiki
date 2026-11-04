# AI Tutor and Privacy

## Overview

Kynora's AI Tutor is designed to guide a learner through a Java compiler or runtime error using a Socratic style. Its system prompt asks the model to explain the kind of problem, ask a useful guiding question, and offer a hint where useful instead of immediately dumping corrected code.

## Provider and model

- Provider endpoint: OpenRouter Chat Completions API (`https://openrouter.ai/api/v1/chat/completions`).
- Default model identifier in the source: `openrouter/free`.
- The API request is made by the frontend service in `src/services/aiTutor.ts`.

Availability and model routing are controlled by OpenRouter and may change independently of this archived project.

## Configure the API key

1. Open the AI Tutor tab.
2. Enter your own OpenRouter API key.
3. Select **Save Key**.
4. When a Java error is available, select **Ask AI Tutor**.

The key entered through the UI is stored in the application's WebView `localStorage` under the key `openrouter_api_key`. The source also checks for a build-time `VITE_OPENROUTER_API_KEY` value.

## What data is sent?

When the user asks the Tutor for help, Kynora sends the current Java error text in the user message to OpenRouter, together with the Tutor's system prompt. The API key is sent as a Bearer authorisation header.

Do not include passwords, API tokens, private keys, personal information, or other secrets in source code or error messages submitted to the Tutor. Do not commit API keys, `.env` files, or build-time secrets to the public repository.

## Storage and security notes

- The UI stores the supplied key in WebView `localStorage`; the code does not implement a dedicated encrypted credential vault.
- Treat the key as a credential and do not share the app profile with untrusted users while a key is saved.
- A `VITE_` build-time variable is frontend configuration and should not be treated as a secure server-side secret store.
- The Tutor requires network access to OpenRouter. The editor and local Java compile/run path use the local JDK; the AI Tutor is a separate online service.

## Troubleshooting

- If the Tutor reports that no key is configured, enter a valid OpenRouter key and save it.
- If OpenRouter rejects the request, check the key, provider account status, network connection, and the error message returned by OpenRouter.
- If there is no current Java error, the panel shows its empty state and has nothing to explain.
