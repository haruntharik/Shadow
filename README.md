# Shadow

> Show it once. Let AI do it forever.

Shadow is an open-source tool that learns a workflow by watching you do it, then repeats it for you. Do a task once in your browser while narrating what you're doing, and Shadow turns it into a reusable workflow that an AI agent can replay. When it hits something it doesn't understand, it asks you, and your answer makes it better.

Everything runs **locally on your machine** by default. Your screen, your data and your workflows never leave your computer unless you choose otherwise.

> **Status:** early development. Not ready for production use. Expect breaking changes.

*"Shadow" is a working name and may change.*

---

## How it works

1. **Record:** a browser extension captures your actions (clicks, typing, page structure) and your narration.
2. **Understand:** a local language model converts the recording into a structured workflow with named parameters, for example `{customer_name}`.
3. **Replay:** an agent runs the workflow through Playwright, with a confidence score on each step.
4. **Human in the loop:** low-confidence steps are sent to you for approval, and approvals are saved.
5. **Reuse:** finished workflows are stored as shareable "skills".

```
Browser extension  ->  Event JSON  ->  Local LLM  ->  Workflow JSON  ->  Playwright replay
   (record)                          (understand)                          (execute)
```

## Features (planned)

- [ ] Browser recorder (Chrome / Edge, Manifest V3)
- [ ] Voice narration with local speech-to-text (whisper.cpp)
- [ ] Recording-to-workflow conversion with schema-constrained JSON output
- [ ] Playwright replay engine with multiple fallback selectors per element
- [ ] Approval flow for low-confidence steps
- [ ] Workflow library with run history
- [ ] Self-healing when a website changes
- [ ] Swappable model backend (local by default, optional cloud)

## Privacy

- Runs fully offline with local models (GGUF via Ollama or llama.cpp).
- Password fields are never recorded. Other fields can be masked.
- No telemetry.
- Cloud models are optional, off by default, and only used with your explicit consent.

## Tech stack

| Part | Tool |
|---|---|
| Recorder | Chrome extension (Manifest V3, JavaScript) |
| Local LLM | Qwen-family instruct model (GGUF, Q4_K_M) via Ollama / llama.cpp |
| Speech-to-text | whisper.cpp |
| Replay | Playwright (Python) |
| Workflow format | JSON, validated by a schema |

## Getting started

### Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com) (or LM Studio / llama.cpp)
- A machine with 16 GB RAM or more recommended (GPU or Apple Silicon helps)

### Setup

```bash
git clone https://github.com/<your-username>/shadow.git
cd shadow

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
playwright install
```

### Run a local model

```bash
ollama pull qwen2.5:7b-instruct
ollama serve
```

The model is then available at `http://localhost:11434/v1`.

### Try it

```bash
python -m shadow.convert examples/sample_events.json
python -m shadow.replay workflows/sample_workflow.json
```

*(These commands are placeholders and will work once the core loop is built.)*

## Project structure

```
shadow/
├── extension/        # Browser recorder
├── shadow/           # Core Python package (convert, replay)
├── schemas/          # Workflow JSON schema
├── examples/         # Fake sample recordings (no real data)
├── workflows/        # Saved workflows
├── docs/
├── README.md
└── LICENSE
```

## Roadmap

1. Prove the core loop: events -> workflow JSON -> Playwright replay
2. Build the Chrome extension recorder
3. Add voice narration
4. Add approval flow and workflow library
5. Self-healing and cloud fallback
6. Hosted version for teams (paid)

## Open source and the paid version

The core of Shadow (recorder, local replay engine and workflow format) is open source and free to use locally.

A separate hosted version is planned for teams and businesses, with shared workflows, a workflow marketplace, managed models and support. It will live outside this repository.

## Contributing

Contributions are welcome once the core loop is stable. Until then, feel free to open issues with ideas and bug reports. Contribution guidelines will be added in `CONTRIBUTING.md`.

**Please never commit real recordings, credentials or customer data.** Use fake data in all examples and tests.

## License

Shadow is released under the [MIT License](LICENSE).

Copyright (c) 2026 <Harun Tharik>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
