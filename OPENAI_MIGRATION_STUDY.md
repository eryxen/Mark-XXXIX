# OpenAI Migration Study

Repository fork: https://github.com/eryxen/Mark-XXXIX

Branch: `codex/openai-codex-adapter-study`

## Short answer

Replacing Gemini is feasible, but it is not a one-line model rename.

The project has two different Gemini dependency layers:

1. Realtime voice loop: `main.py` and `actions/screen_processor.py` use Gemini Live sessions for audio-in/audio-out, transcripts, image input, and tool calls.
2. Request/response helper calls: many action modules use `google.generativeai.GenerativeModel(...).generate_content(...)` for planning, code generation, translation, file analysis, date parsing, search summaries, and repair loops.

The lowest-risk OpenAI path is:

1. Replace request/response Gemini calls with an internal OpenAI Responses wrapper.
2. Replace Gemini Live in `main.py` with OpenAI Realtime over WebSocket for the existing Python desktop app.
3. Replace `screen_processor.py` either with OpenAI Realtime image events or a simpler Responses + text-to-speech path.
4. Treat Codex as a coding-task backend for `dev_agent` / `code_helper`, not as the main voice assistant brain.

## Not recommended

Do not try to replace everything directly with Codex.

Codex is a coding agent product/client surface. It is a good fit for repository edits, review, debugging, and code-generation workflows. It is not the best fit as the always-on speech-to-speech runtime for this PyQt desktop assistant.

## Suggested model mapping

| Existing Gemini use | Current files | OpenAI replacement |
| --- | --- | --- |
| Live speech-to-speech assistant | `main.py` | Realtime API, likely `gpt-realtime-2` |
| Screen/camera visual answer with spoken response | `actions/screen_processor.py` | Realtime API with image input, or Responses API plus TTS |
| Plain text generation | `actions/*`, `agent/*` | Responses API with a text/vision model such as `gpt-5.4-mini` or stronger |
| Planning and JSON generation | `agent/planner.py`, `actions/dev_agent.py` | Responses API with structured output or strict JSON validation |
| Code writing, debugging, project creation | `actions/code_helper.py`, `actions/dev_agent.py`, `agent/executor.py` | Responses API for direct calls; optional Codex CLI/SDK integration for repository-scale jobs |
| Web search summaries | `actions/web_search.py` | Responses API built-in web search, or existing DDG fallback |

## Main code hotspots

### `main.py`

This is the hardest migration point.

Current Gemini-specific pieces:

- `from google import genai`
- `from google.genai import types`
- `LIVE_MODEL = "models/gemini-2.5-flash-native-audio-preview-12-2025"`
- `types.LiveConnectConfig(...)`
- `client.aio.live.connect(...)`
- `session.send_realtime_input(...)`
- `session.receive()`
- `types.FunctionResponse(...)`
- `session.send_tool_response(...)`

OpenAI Realtime will need a different event loop:

- Connect via WebSocket or WebRTC.
- Send audio buffer events instead of Gemini `send_realtime_input`.
- Listen for OpenAI Realtime response/audio/transcript/function-call events.
- Convert the existing `TOOL_DECLARATIONS` schema to OpenAI `tools` format.
- Execute tools with the existing `_execute_tool` dispatcher.
- Return function outputs as `function_call_output` conversation items.

### `actions/screen_processor.py`

Also Gemini Live-specific. It keeps a separate live session for image analysis and spoken output.

OpenAI options:

- Simple path: send compressed screenshot/camera frame to Responses API, then speak text with OpenAI speech generation.
- More native path: send image input into a Realtime session and let the Realtime model answer with audio.

The simple path is easier to stabilize.

### Request/response action modules

These are easier. They mostly do:

```python
import google.generativeai as genai
genai.configure(api_key=_get_api_key())
model = genai.GenerativeModel("gemini-...")
response = model.generate_content(prompt)
text = response.text.strip()
```

These should move behind one local wrapper, for example:

- `llm/providers.py`
- `llm/openai_provider.py`
- `llm/gemini_provider.py` if fallback is kept

That wrapper should expose small methods:

- `generate_text(prompt, model=None)`
- `generate_json(prompt, schema=None, model=None)`
- `analyze_image(prompt, image_path_or_bytes, model=None)`
- `generate_code(prompt, model=None)`

Then action modules can stop importing provider SDKs directly.

## Config changes needed

Current config only stores:

```json
{
  "gemini_api_key": "...",
  "os_system": "windows"
}
```

Recommended target:

```json
{
  "provider": "openai",
  "openai_api_key": "...",
  "openai_text_model": "gpt-5.4-mini",
  "openai_realtime_model": "gpt-realtime-2",
  "os_system": "windows"
}
```

The setup UI in `ui.py` needs label and validation changes:

- Replace `GEMINI API KEY` with provider-aware API key text.
- Accept `openai_api_key`.
- Keep backward compatibility with `gemini_api_key` while migrating.

## Requirements changes

Add:

```text
openai
websockets
```

Potentially remove later:

```text
google-genai
google-generativeai
```

Do not remove Gemini packages until the OpenAI path is tested end to end.

## Security notes before migration

This repository already executes model-chosen actions:

- file reads/writes/moves/deletes
- desktop keyboard and mouse operations
- browser automation
- generated code execution
- dependency installation
- message sending

Before switching to stronger OpenAI models, add a permission gate around destructive or external side-effect tools. Provider migration will not solve that by itself.

Recommended gates:

1. Read-only tools can run directly.
2. Local write tools require visible confirmation unless under a sandbox folder.
3. External messaging, generated-code execution, pip install, browser form submission, shutdown, restart, and file deletion require explicit confirmation.
4. `agent/executor.py` should not silently fall back to generated code for unknown tools.

## Feasibility verdict

Feasible in stages.

Recommended first milestone:

- Keep the existing PyQt UI and existing action tools.
- Add OpenAI config keys.
- Create a small OpenAI Responses provider.
- Port `agent/planner.py`, `agent/error_handler.py`, `actions/desktop.py`, and one low-risk action to the provider.
- Run smoke tests without touching live audio.

Recommended second milestone:

- Port `main.py` to OpenAI Realtime WebSocket.
- Keep `TOOL_DECLARATIONS` and `_execute_tool` as the core compatibility layer.
- Verify microphone input, audio output, transcript logging, and one harmless tool call.

Recommended third milestone:

- Port `screen_processor.py`.
- Port file/code helpers.
- Add confirmation gates and provider selection UI.

## Decision

Use OpenAI Responses + Realtime as the replacement for Gemini.

Use Codex only as an optional coding-task executor for project/code workflows, not as the core Jarvis runtime.
