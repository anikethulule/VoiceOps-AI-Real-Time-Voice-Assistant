# VoiceOps AI - Real-Time AI Voice Assistant

A real-time AI assistant for DevOps learning, troubleshooting guidance, and read-only local diagnostics. Use it through the Quick Actions panel, text chat, or voice.

The browser sends microphone audio or chat text over WebSocket to a FastAPI backend. The backend keeps a Gemini Live session open, streams the assistant's voice and transcript back to the browser, and exposes read-only DevOps tools.

## Project structure

```text
VoiceOps-AI-Real-Time-Voice-Assistant/
│
├── app/
│   ├── __init__.py
│   ├── server.py
│   ├── persona.py
│   └── tools.py
│
├── frontend/
│   ├── index.html
│   ├── main-enhanced.js
│   └── pcm-processor.js
│
├── assets/
│   └── README.md
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── LOCAL_SETUP.md
│   ├── DOCKER_COMPOSE.md
│   └── TOOLS.md
│
├── AWS_EC2_DEPLOYMENT_GUIDE.md
├── DEVELOPER_GUIDE.md
├── TOOL_EXAMPLES.md
├── Dockerfile
├── compose.yaml
├── compose.safe.yaml
│
├── pyproject.toml
├── uv.lock
├── requirements.txt
│
├── .python-version
├── .env.example
├── .gitignore
├── .dockerignore
│
├── run-local.sh
├── run-local.ps1
│
└── README.md
```

## What the demo can do

- Answer DevOps learning and troubleshooting questions in a text chat
- Stream microphone audio to Gemini Live and play spoken responses
- Offer a **Quick Actions** panel for common diagnostics
- Keep multiple conversations in browser-local history
- Explain Linux, Docker, Kubernetes, Jenkins, CI/CD, networking, and troubleshooting concepts
- Run read-only host, network, endpoint, and Docker diagnostics (see [Tool capabilities](#tool-capabilities))
- Show conversation transcripts and diagnostic activity in the chat

The Quick Actions panel is a set of prompt shortcuts, not a separate chat mode. You can also type a prompt or ask it by voice; all three options use the same assistant conversation. The project does not expose arbitrary shell execution or tools that change or delete infrastructure.

## Architecture

```text
Browser UI
      |
      | WebSocket: 16 kHz PCM audio or chat/Quick Actions text
      v
FastAPI / Uvicorn
      |
      +---------------------> Read-only DevOps tools
      |
      v
Google GenAI SDK
      |
      v
Gemini Live API
      |
      | streamed voice and transcript
      v
Browser UI
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the detailed flow.

## Prerequisites

### Native local execution

- Python 3.11
- Internet connection
- Gemini API key
- Modern browser with microphone access
- `uv` recommended

### Docker Compose execution

- Docker Engine or Docker Desktop
- Docker Compose v2 (`docker compose`)
- Internet connection
- Gemini API key

No Node.js, database, Kubernetes cluster, or cloud account is required for the local demo.

## Configure the application

Copy the environment template:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and set your Gemini API key:

```env
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=YOUR_GEMINI_API_KEY
LIVE_MODEL=gemini-3.8-live
LIVE_VOICE=Aoede
LOG_LEVEL=INFO
OTEL_SDK_DISABLED=true
DOCKER_SOCKET=/var/run/docker.sock
```

Never commit `.env`.

# Option A — Run locally with `uv`

Install the locked dependencies:

```bash
uv sync --frozen
```

Start the application:

```bash
uv run uvicorn app.server:app --host 0.0.0.0 --port 8000
```

Or on Linux/macOS/WSL:

```bash
./run-local.sh
```

On PowerShell:

```powershell
.\run-local.ps1
```

Open:

```text
http://localhost:8000
```

Health endpoint:

```text
http://localhost:8000/api/health
```

Detailed native setup: [`docs/LOCAL_SETUP.md`](docs/LOCAL_SETUP.md).

# Option B — Run locally with Python `venv` + pip

Linux/macOS/WSL:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app.server:app --host 0.0.0.0 --port 8000
```

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.server:app --host 0.0.0.0 --port 8000
```

# Option C — Run with Docker Compose

Standard demo, including Docker-container visibility:

```bash
docker compose up --build
```

Open:

```text
http://localhost:8000
```

Useful commands:

```bash
docker compose ps
docker compose logs -f voiceops
docker compose down
```

The standard `compose.yaml` mounts `/var/run/docker.sock` so the read-only Docker tool can list running containers through the Docker Engine API.

**Security note:** Docker socket access is highly privileged even when bind-mounted with `:ro`. Use this only on a trusted local demo machine.

For a Compose run without Docker socket access:

```bash
docker compose -f compose.safe.yaml up --build
```

Detailed Compose setup: [`docs/DOCKER_COMPOSE.md`](docs/DOCKER_COMPOSE.md).

## Important `localhost` behavior in Docker

When the application runs natively:

```text
localhost -> your host machine
```

When the application runs in Docker:

```text
localhost -> the VoiceOps container
```

To reach a service running on your host from the Compose version, use:

```text
host.docker.internal
```

Examples:

```text
Check port 8080 on host.docker.internal.
Check http://host.docker.internal:8080/health.
```

## Using the assistant

Start the app and open `http://localhost:8000`. Then choose one of the following:

- **Quick Actions:** Select an item in the right-hand Quick Actions panel to send its prompt.
- **Chat:** Type a question and press Enter to send it. Use Shift+Enter for a new line.
- **Voice:** Select the microphone button and speak. Your browser will ask for microphone permission.

Try these prompts in chat or by voice:

```text
What's my CPU usage?
Check memory usage.
Check disk space.
List the top running processes.
Check network status.
Check system uptime.
Run a basic security status check.
Show all Docker containers, including stopped ones.
Show the last 50 log lines for container <name>.
Check CPU and memory stats for container <name>.
List Docker images, volumes, networks, or system information.
Check port 8080 on localhost.
Check http://localhost:8080/health.
Explain CrashLoopBackOff.
What's the difference between a Docker image and a container?
How would you troubleshoot a failed Jenkins pipeline?
```

For conceptual DevOps questions, Gemini responds conversationally. For supported diagnostics, it can call a tool and show a summary in the chat. The diagnostics describe the environment where the backend runs. When using Docker Compose, `localhost` refers to the VoiceOps container; use `host.docker.internal` to reach a service on the host.

## Tool capabilities

The assistant provides read-only diagnostics for CPU, memory, disk, running processes, network status, system uptime, and a basic security status check. It can also test TCP port reachability and HTTP/HTTPS endpoints.

When the Docker Engine socket is available, Docker tools can list running or all containers, retrieve container logs and resource stats, inspect container details and status, and list images, volumes, networks, and Docker system information. Docker tools require the socket mount described in the [Docker Compose guide](docs/DOCKER_COMPOSE.md); the safe Compose configuration does not enable them.

These are diagnostics, not a complete security audit. The assistant cannot run arbitrary commands, restart or delete containers, modify files, deploy infrastructure, or change Kubernetes, Jenkins, or cloud resources. Host metrics describe the backend's runtime environment (the container when running in Docker). Some host checks read Linux `/proc` files and may not be available in every native environment.

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — application and runtime architecture
- [`docs/LOCAL_SETUP.md`](docs/LOCAL_SETUP.md) — native local execution
- [`docs/DOCKER_COMPOSE.md`](docs/DOCKER_COMPOSE.md) — Docker Compose execution
- [`docs/TOOLS.md`](docs/TOOLS.md) — read-only tool behavior and boundaries
- [`AWS_EC2_DEPLOYMENT_GUIDE.md`](AWS_EC2_DEPLOYMENT_GUIDE.md) — deployment instructions for AWS EC2
- [`DEVELOPER_GUIDE.md`](DEVELOPER_GUIDE.md) — project development notes
- [`TOOL_EXAMPLES.md`](TOOL_EXAMPLES.md) — examples for developing additional tools
