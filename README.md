<div align="center">

#  Mithran — Voice AI Agent

<p align="center">
  <img src="https://img.shields.io/badge/LiveKit-Agents-FF6B35?style=for-the-badge&logo=livekit&logoColor=white" alt="LiveKit Agents" />
  <img src="https://img.shields.io/badge/OpenAI-Realtime%20API-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Status-Active-22C55E?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="License" />
</p>

<p align="center">
  <b>Mithran</b> is a real-world, production-grade voice AI agent built with <a href="https://livekit.io/">LiveKit Agents</a> and <a href="https://platform.openai.com/docs/guides/realtime">OpenAI Realtime API</a>.<br/>
  It listens, understands, and speaks — in real time, with near-human latency.
</p>

<br/>

</div>

---

##  Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Project Structure](#-project-structure)
- [Environment Setup](#-environment-setup)
- [Installation](#-installation)
- [Running the Agent](#-running-the-agent)
- [Talking to Mithran](#-talking-to-mithran)
- [AI Pipeline](#-ai-pipeline)
- [Deployment](#-deployment)
- [Testing](#-testing)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

##  Overview

**Mithran** is a fully conversational voice AI agent capable of real-time, bidirectional voice communication. Built on top of [LiveKit's open-source media infrastructure](https://github.com/livekit/livekit) and powered by [OpenAI's Realtime API](https://platform.openai.com/docs/guides/realtime), Mithran can engage users naturally through speech — no typing required.

Whether accessed via browser, terminal, telephone, or mobile app, Mithran delivers a consistent, low-latency voice experience suitable for real-world deployment.

###  Key Features

-  **Real-time speech-to-speech** conversation using OpenAI Realtime API
-  **AI-powered noise cancellation** via [ai|coustics](https://ai-coustics.com/) audio enhancement
-  **Multilingual turn detection** for natural conversation flow
-  **Sub-second latency** powered by LiveKit's WebRTC infrastructure
-  **Multi-platform** — terminal, browser, phone, and native app
-  **Cloud-native** deployment via [LiveKit Cloud](https://cloud.livekit.io/)

---

##  Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Interface                          │
│          (Browser / Terminal / Phone / Native App)              │
└─────────────────────┬───────────────────────────────────────────┘
                      │  WebRTC (Audio Stream)
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                      LiveKit Cloud / Server                     │
│              (Real-time Media Transport Layer)                  │
└─────────────────────┬───────────────────────────────────────────┘
                      │  Job Dispatch
                      ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                        Mithran — Agent Server                                            │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│   ┌────────────────┐          ┌──────────────────┐               ┌────────────────┐      │
│   │  Noise Cancel  │          │   Silero VAD     │               │ OpenAI Realtime│      │
│   │  (ai|coustics) │ ─────▶  │   (Voice Detect) │     ──────▶   │    API (LLM)   │      │
│   └────────────────┘          └──────────────────┘               └────────────────┘      │
│                                                                                          │
│                 AgentSession · AgentServer · room_io                                     │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

---

##  Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Agent Framework** | [LiveKit Agents](https://docs.livekit.io/agents/) | Orchestration & session management |
| **Language Model** | [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime) | Speech-to-speech LLM |
| **Voice Activity Detection** | [Silero VAD](https://github.com/snakers4/silero-vad) | Detect when the user is speaking |
| **Noise Cancellation** | [ai\|coustics](https://ai-coustics.com/) | Audio enhancement & noise removal |
| **Turn Detection** | [LiveKit MultilingualModel](https://docs.livekit.io/agents/models/) | Natural conversation turn-taking |
| **Media Transport** | [LiveKit WebRTC](https://github.com/livekit/livekit) | Real-time audio transmission |
| **Cloud Platform** | [LiveKit Cloud](https://cloud.livekit.io/) | Hosting, scaling & deployment |
| **Language** | Python 3.10+ | Agent runtime |
| **Package Manager** | [uv](https://docs.astral.sh/uv/) | Fast Python dependency management |

---

##  Prerequisites

Before you begin, make sure you have the following:

- **Python** >= 3.10 → [Download Python](https://www.python.org/downloads/)
- **uv** package manager → [Install uv](https://docs.astral.sh/uv/getting-started/installation/)
- **LiveKit Cloud account** (free) → [Sign up here](https://cloud.livekit.io/)
- **OpenAI API key** → [Get your key](https://platform.openai.com/api-keys)
- **LiveKit CLI** → See [installation steps below](#livekit-cli-setup)

---

##  Project Structure

```
mithran/
├── src/
│   └── agent.py          # Core agent definition and session logic
├── tests/
│   └── test_agent.py     # Behavioral tests for the agent
├── .env.local            # Environment variables (not committed)
├── .env.example          # Template for environment variables
├── pyproject.toml        # Project metadata and dependencies
├── AGENTS.md             # Coding agent context (for Claude Code / Cursor)
└── README.md             # This file
```

---

##  Environment Setup

Create a `.env.local` file in the project root (the LiveKit CLI can generate this automatically):

```env
# LiveKit Configuration
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret

# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key
```

>  **Tip:** The LiveKit CLI can auto-populate these values when you run `lk agent init`. See the [CLI docs](https://docs.livekit.io/reference/developer-tools/livekit-cli/) for details.

---

##  Installation

### 1. LiveKit CLI Setup

Install the [LiveKit CLI](https://docs.livekit.io/reference/developer-tools/livekit-cli/) for your platform:

**macOS (Homebrew)**
```bash
brew install livekit-cli
```

**Linux**
```bash
curl -sSL https://get.livekit.io/cli | bash
```

**Windows (winget)**
```bash
winget install LiveKit.LiveKitCLI
```

### 2. Authenticate with LiveKit Cloud

```bash
lk cloud auth
```

This opens a browser window to authenticate and link your LiveKit Cloud project to the CLI.

### 3. Initialize the Project

```bash
lk agent init mithran --template agent-starter-python
cd mithran
```

The CLI clones the starter template, creates `.env.local` with your credentials, and prints the next steps.

### 4. Install Dependencies

```bash
uv sync
```

### 5. Download Model Files

Required for Silero VAD, multilingual turn detection, and noise cancellation:

```bash
uv run src/agent.py download-files
```

---

##  Running the Agent

### Development Mode

Runs the agent locally with hot reload and debug output:

```bash
uv run src/agent.py dev
```

### Production Mode

Runs the agent in production-ready mode:

```bash
uv run src/agent.py start
```

### Console Mode *(terminal-only)*

Run and interact with the agent entirely in your terminal:

```bash
uv run src/agent.py console
```

>  Learn more about startup modes in the [LiveKit Agent Server docs](https://docs.livekit.io/agents/server/startup-modes/).

---

##  Talking to Mithran

Once the agent is running in `dev` mode:

1. Open your LiveKit Cloud project's [**Agent Console**](https://cloud.livekit.io/projects/p_/agents)
2. Click **Start a session**
3. Set the **Agent name** to `mithran`
4. Use the microphone button to speak — Mithran will respond in real time
5. Explore the tool panes to monitor performance and transcription live

> 💡 The CLI prints a direct Console link after `lk agent init` — save it for quick access.

---

##  AI Pipeline

Mithran uses the **OpenAI Realtime API** for direct speech-to-speech interaction — no intermediate STT/TTS steps required.

```python
session = AgentSession(
    llm=openai.realtime.RealtimeModel(
        voice="coral"           # OpenAI Realtime voice
    )
)
```

The full agent session also includes:

- **[Silero VAD](https://github.com/snakers4/silero-vad)** — detects voice activity to trigger processing
- **[ai|coustics noise cancellation](https://ai-coustics.com/)** — cleans audio input in real time
- **[Multilingual turn detection](https://docs.livekit.io/agents/models/)** — knows when the user has finished speaking

### Agent Personality

Mithran is configured with a focused system prompt:

```python
class Assistant(Agent):
    def __init__(self) -> None:
        super().__init__(
            instructions=(
                "You are Mithran, a helpful and friendly voice AI assistant. "
                "You respond concisely and conversationally, without complex formatting, "
                "emojis, or symbols. You are curious, warm, and occasionally witty."
            )
        )
```

---

##  Deployment

### Deploy to LiveKit Cloud

From the project root, run:

```bash
lk agent create
```

This registers and deploys Mithran to LiveKit Cloud. After deployment:

- Access the agent from the **LiveKit Cloud Playground**
- Scale automatically with LiveKit's managed infrastructure
- Monitor jobs and sessions from the [Agents Dashboard](https://cloud.livekit.io/projects/p_/agents)

>  Full deployment guide: [Deploying to LiveKit Cloud](https://docs.livekit.io/agents/ops/deployment/)

### Self-Hosting

To self-host the LiveKit server instead of using LiveKit Cloud:

1. Follow the [self-hosting guide](https://docs.livekit.io/transport/self-hosting/local/)
2. Set up a [custom deployment environment](https://docs.livekit.io/deploy/custom/deployments/)
3. Remove the `ai_coustics` noise cancellation plugin (not available for self-hosted)
4. Configure your own AI provider plugins

---

##  Testing

Run the agent's behavioral test suite:

```bash
uv run pytest tests/
```

>  See the [LiveKit Test Framework docs](https://docs.livekit.io/agents/start/testing/test-framework/) for guidance on writing agent tests and evaluating turn-taking behavior.

---

## Roadmap

- [x] Real-time voice conversation via OpenAI Realtime API
- [x] Noise cancellation and VAD integration
- [x] LiveKit Cloud deployment
- [ ] Web frontend (React / Next.js)
- [ ] Telephony support via [LiveKit SIP](https://docs.livekit.io/agents/start/telephony/)
- [ ] RAG integration for knowledge-grounded responses
- [ ] Multi-agent handoffs
- [ ] Mobile app (iOS / Android)

---

##  Contributing

Contributions are welcome! To contribute:

1. Fork this repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

Please follow [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.

---

## 📚 Resources

| Resource | Link |
|---|---|
| LiveKit Agents Docs | [docs.livekit.io/agents](https://docs.livekit.io/agents/) |
| Voice AI Quickstart | [docs.livekit.io/agents/start/voice-ai](https://docs.livekit.io/agents/start/voice-ai/) |
| OpenAI Realtime API | [platform.openai.com/docs/guides/realtime](https://platform.openai.com/docs/guides/realtime) |
| LiveKit Cloud Console | [cloud.livekit.io](https://cloud.livekit.io/) |
| LiveKit GitHub | [github.com/livekit/livekit](https://github.com/livekit/livekit) |
| AI Models Overview | [docs.livekit.io/agents/models](https://docs.livekit.io/agents/models/) |
| Agent Server Docs | [docs.livekit.io/agents/server](https://docs.livekit.io/agents/server/) |
| Recipes & Examples | [docs.livekit.io/reference/recipes](https://docs.livekit.io/reference/recipes/) |

---

##  License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

Built with  using [LiveKit](https://livekit.io/) · [OpenAI](https://openai.com/) · [Python](https://python.org/)

</div>
