# Mac Studio LLM Server Setup with Claude Code

> **Read our full blog article for more details and lessons learned:** [GenAI Secret Sauce for Building a Private AI Server](https://genaisecretsauce.com/genai-secret-sauce-for-building-a-private-ai-server/)

This repository contains an automated setup guide for configuring your Mac Studio as a local LLM inference server. The setup is designed to be executed by [Claude Code](https://claude.com/claude-code), Anthropic's AI-powered command-line tool.

## What This Sets Up

- **Ollama** - CLI-based LLM runtime (port 11434)
- **LM Studio** - GUI/API LLM runtime with model management (port 1234)
- **AnythingLLM** - RAG interface with web UI via Docker (port 3001)
- **Security** - All services bound to localhost only, accessible via SSH tunnel
- **Auto-start** - All services configured to start on boot

## Prerequisites

### Hardware
- Mac Studio with M1 Ultra or M2 Ultra chip
- 128GB RAM minimum (192GB recommended)
- 2TB+ free storage for models

### Software
- macOS 13.0+ (Ventura or later)
- Admin access

## Installing Claude Code

Claude Code is a command-line tool that lets Claude interact with your computer to execute commands, edit files, and automate complex tasks.

### Installation Steps

1. **Ensure Node.js is installed** (version 18 or higher):
   ```bash
   node --version
   ```
   If not installed, download from [nodejs.org](https://nodejs.org/) or install via Homebrew:
   ```bash
   brew install node
   ```

2. **Install Claude Code globally via npm**:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

3. **Launch Claude Code**:
   ```bash
   claude
   ```

4. **Authenticate**: On first launch, Claude Code will prompt you to authenticate with your Anthropic account. Follow the on-screen instructions to complete authentication.

For more information, visit:
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Claude Code on npm](https://www.npmjs.com/package/@anthropic-ai/claude-code)

## Running the Setup

Once Claude Code is installed and authenticated:


1. **Launch Claude Code**:
   ```bash
   claude
   ```

2. **Copy and paste the entire contents of `mac-studio-llm-server-setup-guide.md`** into Claude Code. The guide contains detailed instructions that Claude will follow step-by-step to configure your Mac Studio.

3. **Follow along with Claude**: The setup is divided into 9 phases. Claude will:
   - Ask for confirmation before starting each phase
   - Check if dependencies are already installed before installing
   - Verify success after each critical step
   - Stop and ask if any step fails

## Setup Phases

| Phase | Description |
|-------|-------------|
| 1 | System Preparation (disable sleep, GPU memory allocation) |
| 2 | Package Manager Setup (Homebrew) |
| 3 | LLM Runtime Installation (Ollama, LM Studio, Docker) |
| 4 | Model Downloads |
| 5 | RAG Interface Setup (AnythingLLM) |
| 6 | Security Configuration (firewall, localhost binding) |
| 7 | Remote Access Setup (SSH, VNC, File Sharing) |
| 8 | Auto-Start Configuration (LaunchAgents/LaunchDaemons) |
| 9 | Final Verification |

## After Setup

Once complete, access your LLM server from a client machine via SSH tunnel:

```bash
ssh -L 11234:localhost:1234 \
    -L 21434:localhost:11434 \
    -L 13001:localhost:3001 \
    username@Mac-Studio.local
```

Then access services at:
- **LM Studio**: http://localhost:11234/v1
- **Ollama**: http://localhost:21434/api
- **AnythingLLM**: http://localhost:13001

## Troubleshooting

If you encounter issues during setup, Claude Code will help troubleshoot. The setup guide includes a comprehensive troubleshooting section covering common issues with:
- Ollama service
- LM Studio configuration
- AnythingLLM Docker container
- SSH tunnel connections
- Memory allocation

## Resources

- [Claude Code](https://claude.com/claude-code) - Anthropic's CLI tool
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Ollama](https://ollama.ai/)
- [LM Studio](https://lmstudio.ai/)
- [AnythingLLM](https://anythingllm.com/)
