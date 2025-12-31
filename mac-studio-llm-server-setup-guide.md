# Mac Studio M1 Ultra LLM Server Setup

## Agent Instructions

You are acting as my expert **Senior Sysadmin and AI Infrastructure Architect**. I have a Mac Studio with an M1 Ultra chip (128GB RAM) running macOS. I am deploying a **Local LLM Server** (Headless, Localhost-only, SSH Tunnel access).

Your goal is to execute the implementation plan below **step-by-step**. Do not rush. We will proceed **one section at a time**.

**Read the entire plan first**, then ask me to confirm before starting Phase 1.

When executing, you will:

1. **Check if a dependency is already installed** before trying to install it.
2. **Use the EXACT configuration values, commands, and XML/plist content provided below** — do not summarize, simplify, or paraphrase them.
3. **Verify success after each critical step** using the provided verification commands.
4. **Stop and ask me** if any step fails or produces unexpected output.
5. **Wait for my confirmation** before proceeding to the next phase.

---

## Detailed Implementation Plan

> **Purpose**: Configure a Mac Studio M1 Ultra as a secure, headless LLM inference server with remote access capabilities.

## Table of Contents

1. [Overview](#1-overview)
2. [Prerequisites Checklist](#2-prerequisites)
3. [Phase 1: System Preparation](#3-phase-1-system-preparation)
4. [Phase 2: Package Manager Setup](#4-phase-2-package-manager-setup)
5. [Phase 3: LLM Runtime Installation](#5-phase-3-llm-runtime-installation)
6. [Phase 4: Model Downloads](#6-phase-4-model-downloads)
7. [Phase 5: RAG Interface Setup (AnythingLLM)](#7-phase-5-rag-interface-setup)
8. [Phase 6: Security Configuration](#8-phase-6-security-configuration)
9. [Phase 7: Remote Access Setup](#9-phase-7-remote-access-setup)
10. [Phase 8: Auto-Start Configuration](#10-phase-8-auto-start-configuration)
11. [Phase 9: Final Verification](#11-phase-9-verification)
12. [Troubleshooting Reference](#12-troubleshooting)
13. [Quick Reference](#13-quick-reference)
14. [Critical Warnings and Gotchas](#14-critical-warnings-and-gotchas)

---

## 1. Overview

### What This Guide Creates

A Mac Studio M1 Ultra configured as a secure, headless LLM inference server with:

| Component | Purpose | Port |
|-----------|---------|------|
| **Ollama** | CLI-based LLM runtime | 11434 |
| **LM Studio** | GUI/API LLM runtime with model management | 1234 |
| **AnythingLLM** (Docker) | RAG interface with web UI | 3001 |

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Mac Studio (Server)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Ollama    │  │  LM Studio  │  │  AnythingLLM (Docker)   │  │
│  │ :11434      │  │  :1234      │  │  :3001                  │  │
│  │ localhost   │  │  localhost  │  │  localhost              │  │
│  └─────────────┘  └─────────────┘  └─────────────────────────┘  │
│         │                │                     │                 │
│         └────────────────┴─────────────────────┘                 │
│                          │                                       │
│                    SSH Tunnel Only                               │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                    ┌──────┴──────┐
                    │   SSH :22   │
                    └──────┬──────┘
                           │
┌──────────────────────────┴──────────────────────────────────────┐
│                     MacBook Pro (Client)                         │
│  Access via SSH tunnel:                                          │
│  - localhost:11234 → LM Studio                                   │
│  - localhost:21434 → Ollama                                      │
│  - localhost:13001 → AnythingLLM                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Security Model

All LLM services bind to `localhost` only. Access is exclusively via SSH tunnel, providing:
- Encrypted traffic
- Authentication required
- No direct LAN exposure

---

## 2. Prerequisites

### Hardware Requirements

| Requirement | Specification |
|-------------|---------------|
| Machine | Mac Studio with M1 Ultra or M2 Ultra |
| Chip | M1 Ultra minimum (not M1 Max — the "Ultra" variant is required) |
| RAM | 128GB minimum (192GB recommended for 100B+ parameter models) |
| Storage | 2TB minimum free space for models |
| Network | Ethernet or stable WiFi connection |

> ⚠️ **Note**: The chip is called "M1 Ultra" or "M2 Ultra" — not "M1 Studio". The "Mac Studio" is the machine; the "Ultra" is the chip variant. The M1/M2 Max variants have less memory bandwidth and maximum RAM, making them unsuitable for large model inference.

### Software Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| macOS | 13.0+ (Ventura or later) | Required for Metal GPU support |
| Admin access | Required | For system configuration |

### Network Requirements

- Static IP or reliable `.local` hostname resolution
- SSH access from client machine
- Same local network for initial setup

---

## 3. Phase 1: System Preparation

### 3.1 Disable Sleep Mode

The server must stay awake to respond to requests.

```bash
# Disable all sleep modes
sudo pmset -a sleep 0
sudo pmset -a displaysleep 0
sudo pmset -a disksleep 0

# Verify settings
pmset -g
```

**Expected output should show**:
```
sleep            0
displaysleep     0
disksleep        0
```

### 3.2 Increase GPU Memory Allocation

The M1/M2 Ultra has unified memory. Increase the GPU allocation for large models.

```bash
# Set GPU memory to 120GB (for 128GB machines)
# For 192GB machines, use 184320 (180GB)
sudo sysctl iogpu.wired_limit_mb=122880

# Verify
sysctl iogpu.wired_limit_mb
```

### 3.3 Make GPU Memory Persistent

Create a LaunchDaemon to apply GPU settings on boot.

```bash
# Create the LaunchDaemon
sudo tee /Library/LaunchDaemons/gpu.memory.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>gpu.memory</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/sbin/sysctl</string>
        <string>iogpu.wired_limit_mb=122880</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
EOF

# Set permissions
sudo chown root:wheel /Library/LaunchDaemons/gpu.memory.plist
sudo chmod 644 /Library/LaunchDaemons/gpu.memory.plist

# Load immediately
sudo launchctl load /Library/LaunchDaemons/gpu.memory.plist
```

### ✅ Phase 1 Checkpoint

Before proceeding, verify:
```bash
# All should return 0
pmset -g | grep -E "^\s*(sleep|displaysleep|disksleep)" | grep -v " 0"

# Should return 122880
sysctl iogpu.wired_limit_mb

# Should show the plist exists
ls -la /Library/LaunchDaemons/gpu.memory.plist
```

**Ask the user**: "Phase 1 complete. All system preparations verified. Ready to proceed to Phase 2 (Homebrew installation)?"

---

## 4. Phase 2: Package Manager Setup

### 4.1 Install Homebrew

First, check if Homebrew is already installed:

```bash
# Check if brew exists
which brew
```

If not installed, install it:

```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add to PATH (for Apple Silicon)
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Verify installation:

```bash
brew --version
```

**Expected**: `Homebrew 4.x.x` or later

### ✅ Phase 2 Checkpoint

```bash
# Should return a version number
brew --version

# Should return /opt/homebrew/bin/brew
which brew
```

**Ask the user**: "Phase 2 complete. Homebrew installed and configured. Ready to proceed to Phase 3 (LLM Runtime Installation)?"

---

## 5. Phase 3: LLM Runtime Installation

### 5.1 Install Ollama

First, check if Ollama is already installed:

```bash
which ollama
```

If not installed:

```bash
# Install via Homebrew
brew install ollama

# Start as background service
brew services start ollama
```

Verify installation:

```bash
ollama --version
curl http://localhost:11434/api/tags
```

**Expected**: JSON response with `{"models":[]}` (empty initially)

### 5.2 Install LM Studio

First, check if LM Studio is already installed:

```bash
ls -la "/Applications/LM Studio.app"
```

If not installed:

```bash
# Download and install LM Studio
brew install --cask lm-studio

# Launch for initial setup
open -a "LM Studio"
```

**Manual Configuration Required** (in LM Studio GUI):

1. Go to **Settings** → **Server**
2. Configure:
   - Port: `1234`
   - Enable CORS: `ON`
   - JIT Model Loading: `ON` (loads models on demand)
   - **Serve on Local Network: `OFF`** (critical for security)
3. Start the server within LM Studio

**Verify**:
```bash
curl http://localhost:1234/v1/models
```

### 5.3 Install Docker Desktop

First, check if Docker is already installed:

```bash
which docker
```

If not installed:

```bash
# Install Docker Desktop
brew install --cask docker

# Launch Docker Desktop
open -a Docker
```

Wait for Docker to fully start (watch for the whale icon in menu bar to stop animating), then verify:

```bash
docker --version
docker ps
```

**Manual Configuration** (in Docker Desktop):
1. Go to **Settings** → **General**
2. Enable: **Start Docker Desktop when you sign in**

### ✅ Phase 3 Checkpoint

```bash
echo "=== Ollama ===" && ollama --version && curl -s http://localhost:11434/api/tags | head -c 50
echo ""
echo "=== LM Studio ===" && ls "/Applications/LM Studio.app" > /dev/null && echo "Installed" && curl -s http://localhost:1234/v1/models | head -c 50
echo ""
echo "=== Docker ===" && docker --version && docker ps > /dev/null && echo "Running"
```

**Ask the user**: "Phase 3 complete. All LLM runtimes installed. Ready to proceed to Phase 4 (Model Downloads)?"

---

## 6. Phase 4: Model Downloads

### 6.1 Download Models via LM Studio

Open LM Studio and download models from the **Discover** tab.

**Recommended Models**:

| Model | Size | Use Case |
|-------|------|----------|
| GPT-OSS-120B | ~63GB | Reasoning, analysis, summarization |
| Qwen2.5-VL-7B | ~6GB | Vision, OCR, document scanning |
| Llama 3.1 8B | ~5GB | Fast general-purpose |

### 6.2 Download Models via Ollama

```bash
# Example: Download Gemma 3 27B (abliterated/uncensored version)
ollama pull huihui_ai/gemma3-abliterated:27b

# List downloaded models
ollama list

# Test a model
ollama run huihui_ai/gemma3-abliterated:27b "Hello, how are you?"
```

### 6.3 Model Selection Guidelines

| RAM Available | Maximum Model Size | Recommended |
|---------------|-------------------|-------------|
| 128GB | ~90B parameters | 70B-90B models |
| 192GB | ~140B parameters | 100B-120B models |

**Rule of thumb**: Model file size ≈ 50-70% of required RAM for inference.

### ✅ Phase 4 Checkpoint

```bash
echo "=== Ollama Models ===" && ollama list
echo ""
echo "=== LM Studio Models ===" && curl -s http://localhost:1234/v1/models | grep -o '"id":"[^"]*"' | head -10
```

**Ask the user**: "Phase 4 complete. Please confirm which models have been downloaded. Ready to proceed to Phase 5 (AnythingLLM RAG Interface)?"

---

## 7. Phase 5: RAG Interface Setup

### 7.1 Why Docker for AnythingLLM

| Feature | Desktop App | Docker Version |
|---------|-------------|----------------|
| Web UI via HTTP | ❌ No | ✅ Yes |
| API access | ✅ Yes | ✅ Yes |
| SSH tunnel access | API only | Full UI + API |
| Remote browser access | ❌ No | ✅ Yes |

### 7.2 Deploy AnythingLLM Docker

```bash
# Create persistent storage directory
mkdir -p ~/anythingllm-docker/storage

# Run container (localhost-only binding for security)
docker run -d \
  --name anythingllm \
  --restart unless-stopped \
  -p 127.0.0.1:3001:3001 \
  -e STORAGE_DIR=/app/server/storage \
  -v ~/anythingllm-docker/storage:/app/server/storage \
  mintplexlabs/anythingllm
```

> ⚠️ **CRITICAL**: The `STORAGE_DIR` environment variable is **required**. Without it, the container will crash on startup.

> ⚠️ **CRITICAL**: Use `127.0.0.1:3001:3001` NOT `3001:3001` to bind to localhost only.

### 7.3 Verify AnythingLLM

```bash
# Check container status
docker ps | grep anythingllm

# Check logs for errors
docker logs anythingllm

# Test HTTP response
curl -s http://localhost:3001 -o /dev/null -w "%{http_code}\n"
```

**Expected**: HTTP status `200`

### 7.4 Configure AnythingLLM

Access the web UI locally on the Mac Studio: `http://localhost:3001`

**First-time setup**:

1. **LLM Provider**:
   - Select: **LM Studio**
   - Base URL: `http://host.docker.internal:1234/v1`
   - Select your preferred model

2. **Embedder**:
   - Select: **AnythingLLM Embedder** (built-in, no setup required)

3. **Vector Database**:
   - Select: **LanceDB** (built-in, no setup required)

4. **Generate API Key** (for programmatic access):
   - Go to **Settings** → **API Keys**
   - Generate and save the key securely

### ✅ Phase 5 Checkpoint

```bash
echo "=== AnythingLLM Container ===" 
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}" | grep anythingllm
echo ""
echo "=== HTTP Response ===" 
curl -s http://localhost:3001 -o /dev/null -w "Status: %{http_code}\n"
echo ""
echo "=== Restart Policy ==="
docker inspect anythingllm --format='Restart Policy: {{.HostConfig.RestartPolicy.Name}}'
```

**Ask the user**: "Phase 5 complete. AnythingLLM is running. Have you configured the LLM provider (LM Studio) and generated an API key? Ready to proceed to Phase 6 (Security Configuration)?"

---

## 8. Phase 6: Security Configuration

### 8.1 Service Binding Summary

All LLM services must be bound to localhost only:

| Service | Binding | How to Verify |
|---------|---------|---------------|
| Ollama | localhost:11434 | Default behavior |
| LM Studio | localhost:1234 | Settings → Server → "Serve on Local Network" = OFF |
| AnythingLLM | localhost:3001 | Docker `-p 127.0.0.1:3001:3001` |

### 8.2 Enable macOS Firewall

```bash
# Enable firewall
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on

# Verify status
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate

# List allowed applications
/usr/libexec/ApplicationFirewall/socketfilterfw --listapps
```

### 8.3 Security Verification

Run this script to verify all services are localhost-only:

```bash
#!/bin/bash
echo "=== Security Check ==="

# Check LM Studio binding
echo -n "LM Studio (should fail from external): "
curl -s --connect-timeout 2 http://$(hostname):1234/v1/models > /dev/null 2>&1 && echo "⚠️ EXPOSED" || echo "✅ Protected"

# Check Ollama binding
echo -n "Ollama (should fail from external): "
curl -s --connect-timeout 2 http://$(hostname):11434/api/tags > /dev/null 2>&1 && echo "⚠️ EXPOSED" || echo "✅ Protected"

# Check AnythingLLM binding
echo -n "AnythingLLM (should fail from external): "
curl -s --connect-timeout 2 http://$(hostname):3001 > /dev/null 2>&1 && echo "⚠️ EXPOSED" || echo "✅ Protected"

# Check localhost access works
echo ""
echo "=== Localhost Access ==="
echo -n "LM Studio: "
curl -s http://localhost:1234/v1/models > /dev/null && echo "✅ OK" || echo "❌ Failed"
echo -n "Ollama: "
curl -s http://localhost:11434/api/tags > /dev/null && echo "✅ OK" || echo "❌ Failed"
echo -n "AnythingLLM: "
curl -s http://localhost:3001 > /dev/null && echo "✅ OK" || echo "❌ Failed"
```

### ✅ Phase 6 Checkpoint

Run the full security verification script above. All services should show:
- "Protected" for external access attempts
- "OK" for localhost access

```bash
# Quick firewall check
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
```

**Expected**: `Firewall is enabled`

**Ask the user**: "Phase 6 complete. Security configuration verified — all LLM services are localhost-only and firewall is enabled. Ready to proceed to Phase 7 (Remote Access Setup)?"

---

## 9. Phase 7: Remote Access Setup

### 9.1 Enable SSH (Remote Login)

**Via System Settings**:
1. **System Settings** → **General** → **Sharing**
2. Enable **Remote Login**
3. Allow access for: **Administrators** or specific users

**Verify**:
```bash
# From the Mac Studio itself
sudo systemsetup -getremotelogin
```

### 9.2 Enable Screen Sharing (VNC)

**Via System Settings**:
1. **System Settings** → **General** → **Sharing**
2. Enable **Screen Sharing** or **Remote Management**
3. Click the **(i)** info button:
   - "Anyone may request permission to control screen": **OFF**
   - "VNC viewers may control screen with password": **ON**
   - Set a VNC password

### 9.3 Enable File Sharing (SMB)

**Via System Settings**:
1. **System Settings** → **General** → **Sharing**
2. Enable **File Sharing**
3. Click the **(i)** info button:
   - "Allow full disk access for all users": **ON** (required for Desktop/Documents access)
   - Add shared folders as needed

### 9.4 SSH Key Authentication (Recommended)

On the **client machine** (e.g., MacBook Pro):

```bash
# Generate SSH key if you don't have one
ssh-keygen -t ed25519 -C "your_email@example.com"

# Copy public key to Mac Studio
ssh-copy-id username@Mac-Studio.local

# Test passwordless login
ssh username@Mac-Studio.local
```

### 9.5 SSH Tunnel Commands

**Connect with all tunnels** (from client machine):

```bash
# Using alternate ports to avoid conflicts with local services
ssh -L 11234:localhost:1234 \
    -L 21434:localhost:11434 \
    -L 13001:localhost:3001 \
    username@Mac-Studio.local
```

**Background tunnel** (no shell):

```bash
ssh -f -N \
    -L 11234:localhost:1234 \
    -L 21434:localhost:11434 \
    -L 13001:localhost:3001 \
    username@Mac-Studio.local
```

**Kill background tunnel**:
```bash
pkill -f "ssh -f -N -L"
```

### 9.6 Port Mapping Reference

| Service | Mac Studio Port | Client Tunnel Port | Client URL |
|---------|-----------------|-------------------|------------|
| LM Studio | 1234 | 11234 | http://localhost:11234/v1 |
| Ollama | 11434 | 21434 | http://localhost:21434/api |
| AnythingLLM | 3001 | 13001 | http://localhost:13001 |

### ✅ Phase 7 Checkpoint

On the Mac Studio, verify remote services are enabled:

```bash
echo "=== Remote Login (SSH) ==="
sudo systemsetup -getremotelogin

echo ""
echo "=== Screen Sharing ==="
sudo launchctl list | grep -E "screensharing|ARDAgent" | head -1 && echo "Enabled" || echo "Check System Settings"
```

**Test from client machine** (e.g., MacBook Pro):
```bash
# Test SSH connection
ssh username@Mac-Studio.local echo "SSH connection successful"

# Test SSH tunnel (run this, then test URLs in browser)
ssh -L 11234:localhost:1234 -L 21434:localhost:11434 -L 13001:localhost:3001 username@Mac-Studio.local
```

**Ask the user**: "Phase 7 complete. Can you confirm SSH access works from your client machine? Ready to proceed to Phase 8 (Auto-Start Configuration)?"

---

## 10. Phase 8: Auto-Start Configuration

### 10.1 Overview

| Service | Auto-Start Method | Config Location |
|---------|------------------|-----------------|
| Ollama | Homebrew service | Managed by `brew services` |
| LM Studio | LaunchAgent | `~/Library/LaunchAgents/com.lmstudio.service.plist` |
| Docker Desktop | Login Item | Docker Settings |
| AnythingLLM | Docker restart policy | `--restart unless-stopped` |

### 10.2 Ollama (Already Configured)

Ollama auto-starts via Homebrew services:

```bash
# Verify service is enabled
brew services list | grep ollama

# If not running, start it
brew services start ollama
```

### 10.3 LM Studio LaunchAgent

Create the LaunchAgent plist:

```bash
cat > ~/Library/LaunchAgents/com.lmstudio.service.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.lmstudio.service</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Applications/LM Studio.app/Contents/MacOS/LM Studio</string>
        <string>--run-as-service</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key>
        <false/>
    </dict>
    <key>ThrottleInterval</key>
    <integer>60</integer>
    <key>StandardOutPath</key>
    <string>/Users/YOUR_USERNAME/Library/Logs/lmstudio-service.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/YOUR_USERNAME/Library/Logs/lmstudio-service-error.log</string>
</dict>
</plist>
EOF
```

> ⚠️ **IMPORTANT**: Replace `YOUR_USERNAME` with the actual username.

> ⚠️ **CRITICAL**: Do **NOT** use `<key>KeepAlive</key><true/>`. This causes LM Studio to spawn every 30 seconds if it detects another instance. The `SuccessfulExit: false` pattern only restarts on crashes.

**Load the LaunchAgent**:

```bash
# Load and start
launchctl load ~/Library/LaunchAgents/com.lmstudio.service.plist

# Verify it's running
launchctl list | grep lmstudio
curl http://localhost:1234/v1/models
```

### 10.4 Docker Desktop Auto-Start

1. Open **Docker Desktop**
2. Go to **Settings** → **General**
3. Enable: **Start Docker Desktop when you sign in**

### 10.5 AnythingLLM Auto-Start

Already configured via Docker `--restart unless-stopped` flag. Verify:

```bash
docker inspect anythingllm --format='{{.HostConfig.RestartPolicy.Name}}'
```

**Expected**: `unless-stopped`

### ✅ Phase 8 Checkpoint

```bash
echo "=== Auto-Start Configuration ==="
echo ""
echo "Ollama (brew service):"
brew services list | grep ollama

echo ""
echo "LM Studio (LaunchAgent):"
launchctl list | grep lmstudio

echo ""
echo "Docker Desktop:"
echo "Verify manually: Docker Settings → General → 'Start Docker Desktop when you sign in' should be ON"

echo ""
echo "AnythingLLM (Docker restart policy):"
docker inspect anythingllm --format='{{.HostConfig.RestartPolicy.Name}}'
```

**Ask the user**: "Phase 8 complete. All auto-start configurations are in place. Ready to proceed to Phase 9 (Final Verification) and reboot test?"

---

## 11. Phase 9: Verification

### 11.1 Post-Reboot Verification Script

Run this after every reboot to verify all services:

```bash
#!/bin/bash
echo "=== Mac Studio LLM Server Status ==="
echo ""

echo "1. GPU Memory:"
sysctl iogpu.wired_limit_mb

echo ""
echo "2. Ollama:"
if curl -s http://localhost:11434/api/tags > /dev/null 2>&1; then
    echo "   ✅ Running"
    echo "   Models: $(curl -s http://localhost:11434/api/tags | grep -o '"name":"[^"]*"' | wc -l | tr -d ' ') installed"
else
    echo "   ❌ Not running"
fi

echo ""
echo "3. LM Studio:"
if curl -s http://localhost:1234/v1/models > /dev/null 2>&1; then
    echo "   ✅ Running"
    echo "   Models: $(curl -s http://localhost:1234/v1/models | grep -o '"id"' | wc -l | tr -d ' ') loaded"
else
    echo "   ❌ Not running"
fi

echo ""
echo "4. Docker:"
if docker ps > /dev/null 2>&1; then
    echo "   ✅ Running"
else
    echo "   ❌ Not running"
fi

echo ""
echo "5. AnythingLLM:"
if curl -s http://localhost:3001 > /dev/null 2>&1; then
    echo "   ✅ Running"
    docker ps --format "   Container: {{.Names}} - {{.Status}}" | grep anythingllm
else
    echo "   ❌ Not running"
fi

echo ""
echo "6. LaunchAgents:"
launchctl list | grep -E "(ollama|lmstudio)" | awk '{print "   " $0}'

echo ""
echo "=== Service URLs (localhost) ==="
echo "   LM Studio:    http://localhost:1234/v1"
echo "   Ollama:       http://localhost:11434/api"
echo "   AnythingLLM:  http://localhost:3001"
```

### 11.2 Service Recovery Commands

| Service | Issue | Fix Command |
|---------|-------|-------------|
| Ollama | Not running | `brew services restart ollama` |
| LM Studio | Not running | `launchctl load ~/Library/LaunchAgents/com.lmstudio.service.plist` |
| Docker | Not running | `open -a Docker` |
| AnythingLLM | Container stopped | `docker start anythingllm` |

### ✅ Phase 9 Checkpoint — FINAL VERIFICATION

**Recommended: Perform a full reboot test.**

```bash
sudo reboot
```

After reboot, wait 2-3 minutes for all services to start, then run the full verification script from section 11.1.

**All services should show ✅.**

### 🎉 Setup Complete

If all Phase 9 checks pass, the Mac Studio LLM Server is fully configured and operational.

**Summary of what was deployed:**

| Component | Status | Access Method |
|-----------|--------|---------------|
| Ollama | Running on :11434 | SSH tunnel → localhost:21434 |
| LM Studio | Running on :1234 | SSH tunnel → localhost:11234 |
| AnythingLLM | Running on :3001 | SSH tunnel → localhost:13001 |
| Auto-start | Configured | All services survive reboot |
| Security | Localhost-only | Firewall enabled, no LAN exposure |

**Ask the user**: "🎉 Setup complete! All services are running and configured for auto-start. Would you like me to document any custom configurations or help with anything else?"

---

## 12. Troubleshooting

### 12.1 Ollama Issues

**Ollama not responding**:
```bash
brew services restart ollama
# Wait 10 seconds
curl http://localhost:11434/api/tags
```

**Model download fails**:
```bash
# Check disk space
df -h /

# Retry with verbose output
ollama pull model_name --verbose
```

### 12.2 LM Studio Issues

**Port already in use**:
```bash
# Find what's using port 1234
lsof -i :1234

# If it's another LM Studio instance, kill it
pkill -f "LM Studio"

# Restart service
launchctl unload ~/Library/LaunchAgents/com.lmstudio.service.plist
launchctl load ~/Library/LaunchAgents/com.lmstudio.service.plist
```

**Service keeps restarting (every 30 seconds)**:
- This is caused by `KeepAlive: true` in the plist
- Fix: Use the `SuccessfulExit: false` pattern as shown in Phase 8

**Check logs**:
```bash
tail -f ~/Library/Logs/lmstudio-service.log
tail -f ~/Library/Logs/lmstudio-service-error.log
```

### 12.3 AnythingLLM Issues

**Container crashes on startup**:
```bash
# Check logs
docker logs anythingllm

# Most common cause: missing STORAGE_DIR
# Recreate with correct environment variable
docker rm -f anythingllm
docker run -d \
  --name anythingllm \
  --restart unless-stopped \
  -p 127.0.0.1:3001:3001 \
  -e STORAGE_DIR=/app/server/storage \
  -v ~/anythingllm-docker/storage:/app/server/storage \
  mintplexlabs/anythingllm
```

**Can't connect to LM Studio from AnythingLLM**:
- Ensure LM Studio server is running
- Use `http://host.docker.internal:1234/v1` (not `localhost`)
- Docker on macOS uses `host.docker.internal` to reach host services

### 12.4 SSH Tunnel Issues

**Connection refused**:
```bash
# Verify SSH is enabled on Mac Studio
sudo systemsetup -getremotelogin

# Test basic SSH connection
ssh username@Mac-Studio.local echo "SSH works"
```

**Port conflicts on client**:
```bash
# Check if local ports are in use
lsof -i :11234
lsof -i :21434
lsof -i :13001

# Use different local ports if needed
ssh -L 12234:localhost:1234 username@Mac-Studio.local
```

### 12.5 Memory Issues

**Model fails to load (out of memory)**:
```bash
# Check current GPU memory allocation
sysctl iogpu.wired_limit_mb

# Check model size vs available memory
# If model is too large, try quantized versions (Q4, Q5)
```

---

## 13. Quick Reference

### 13.1 Service URLs

**On Mac Studio (localhost)**:
| Service | URL |
|---------|-----|
| LM Studio API | http://localhost:1234/v1 |
| Ollama API | http://localhost:11434/api |
| AnythingLLM | http://localhost:3001 |
| AnythingLLM API | http://localhost:3001/api/v1 |

**From Client (via SSH tunnel)**:
| Service | URL |
|---------|-----|
| LM Studio API | http://localhost:11234/v1 |
| Ollama API | http://localhost:21434/api |
| AnythingLLM | http://localhost:13001 |

### 13.2 Essential Commands

```bash
# === Status Checks ===
sysctl iogpu.wired_limit_mb                    # GPU memory
brew services list | grep ollama               # Ollama status
launchctl list | grep lmstudio                 # LM Studio status
docker ps | grep anythingllm                   # AnythingLLM status

# === Service Management ===
brew services restart ollama                   # Restart Ollama
launchctl unload ~/Library/LaunchAgents/com.lmstudio.service.plist  # Stop LM Studio
launchctl load ~/Library/LaunchAgents/com.lmstudio.service.plist    # Start LM Studio
docker restart anythingllm                     # Restart AnythingLLM

# === API Tests ===
curl http://localhost:1234/v1/models           # LM Studio models
curl http://localhost:11434/api/tags           # Ollama models
curl -s http://localhost:3001 -o /dev/null -w "%{http_code}\n"  # AnythingLLM

# === Model Management ===
ollama list                                    # List Ollama models
ollama pull <model>                            # Download model
ollama rm <model>                              # Remove model

# === SSH Tunnel (from client) ===
ssh -L 11234:localhost:1234 -L 21434:localhost:11434 -L 13001:localhost:3001 user@Mac-Studio.local
```

### 13.3 File Locations

| Item | Path |
|------|------|
| Ollama models | `~/.ollama/models/` |
| LM Studio models | `~/.cache/lm-studio/models/` |
| AnythingLLM data | `~/anythingllm-docker/storage/` |
| LM Studio logs | `~/Library/Logs/lmstudio-service*.log` |
| LM Studio LaunchAgent | `~/Library/LaunchAgents/com.lmstudio.service.plist` |
| GPU memory daemon | `/Library/LaunchDaemons/gpu.memory.plist` |

---

## 14. Critical Warnings and Gotchas

### 14.1 Port Conflicts

**Problem**: GUI apps and headless services share the same ports.

| GUI App | Headless Service | Shared Port |
|---------|------------------|-------------|
| LM Studio app | LM Studio LaunchAgent | 1234 |
| AnythingLLM desktop | AnythingLLM Docker | 3001 |

**Solution**: Never run GUI and headless versions simultaneously.

```bash
# To use LM Studio GUI temporarily:
launchctl unload ~/Library/LaunchAgents/com.lmstudio.service.plist
open -a "LM Studio"
# When done:
# Quit LM Studio GUI
launchctl load ~/Library/LaunchAgents/com.lmstudio.service.plist

# To use AnythingLLM desktop temporarily:
docker stop anythingllm
open -a "AnythingLLM"
# When done:
# Quit AnythingLLM
docker start anythingllm
```

### 14.2 LaunchAgent KeepAlive Pitfall

**NEVER** use this pattern:
```xml
<key>KeepAlive</key>
<true/>
```

This causes LM Studio to spawn every 30 seconds if it detects another instance is running (it exits cleanly, triggering a restart).

**ALWAYS** use this pattern instead:
```xml
<key>KeepAlive</key>
<dict>
    <key>SuccessfulExit</key>
    <false/>
</dict>
```

This only restarts on crashes (non-zero exit code), not clean exits.

### 14.3 AnythingLLM STORAGE_DIR

The `STORAGE_DIR=/app/server/storage` environment variable is **mandatory**. Without it:
- Container starts
- Immediately crashes
- Logs show storage initialization error

### 14.4 Docker Network: host.docker.internal

When configuring AnythingLLM to connect to LM Studio:
- ❌ `http://localhost:1234/v1` - Won't work (localhost inside container)
- ✅ `http://host.docker.internal:1234/v1` - Correct (reaches host machine)

### 14.5 VNC/Screen Sharing Approval Prompts

If you get approval prompts when connecting via VNC:
1. On Mac Studio: **System Settings** → **General** → **Sharing** → **Screen Sharing** → **(i)**
2. Disable: "Anyone may request permission to control screen"
3. Enable: "VNC viewers may control screen with password"

### 14.6 File Sharing Privacy Restrictions

Remote access to Desktop, Documents, and Downloads folders requires:
1. **System Settings** → **General** → **Sharing** → **File Sharing** → **(i)**
2. Enable: "Allow full disk access for all users"

Without this, these folders appear empty over SMB.

### 14.7 Firewall Prompts

First connection to a service may trigger a firewall prompt. Click **Allow** when prompted for:
- LM Studio
- Ollama
- Docker

### 14.8 Model Loading Time

Large models (70B+) can take 30-60 seconds to load. LM Studio's **JIT Model Loading** helps by:
- Loading models on first request
- Keeping them in memory for subsequent requests
- Unloading when memory is needed

---

## Appendix A: Complete Setup Script (Reference Only)

> ⚠️ **Note for Agents**: This script is provided for reference. When executing the plan, proceed phase-by-phase with user confirmation rather than running this script all at once.

This script automates most of the setup process. Run on a fresh Mac Studio:

```bash
#!/bin/bash
set -e

echo "=== Mac Studio LLM Server Setup ==="
echo "Username: $(whoami)"
echo ""

# Phase 1: System Preparation
echo ">>> Phase 1: System Preparation"
sudo pmset -a sleep 0 displaysleep 0 disksleep 0
sudo sysctl iogpu.wired_limit_mb=122880

# Create GPU memory LaunchDaemon (check if exists first)
if [ ! -f /Library/LaunchDaemons/gpu.memory.plist ]; then
    sudo tee /Library/LaunchDaemons/gpu.memory.plist > /dev/null << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>gpu.memory</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/sbin/sysctl</string>
        <string>iogpu.wired_limit_mb=122880</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
EOF
    sudo chown root:wheel /Library/LaunchDaemons/gpu.memory.plist
    sudo chmod 644 /Library/LaunchDaemons/gpu.memory.plist
else
    echo "GPU memory plist already exists, skipping..."
fi

# Phase 2: Homebrew (check if installed)
echo ">>> Phase 2: Installing Homebrew"
if ! command -v brew &> /dev/null; then
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
    eval "$(/opt/homebrew/bin/brew shellenv)"
else
    echo "Homebrew already installed, skipping..."
fi

# Phase 3: LLM Runtimes (check each before installing)
echo ">>> Phase 3: Installing LLM Runtimes"

if ! command -v ollama &> /dev/null; then
    brew install ollama
    brew services start ollama
else
    echo "Ollama already installed"
    brew services start ollama 2>/dev/null || true
fi

if [ ! -d "/Applications/LM Studio.app" ]; then
    brew install --cask lm-studio
else
    echo "LM Studio already installed"
fi

if ! command -v docker &> /dev/null; then
    brew install --cask docker
else
    echo "Docker already installed"
fi

# Phase 4: Security
echo ">>> Phase 4: Enabling Firewall"
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setglobalstate on

# Phase 5: AnythingLLM Docker (requires Docker to be running)
echo ">>> Phase 5: AnythingLLM Setup"
echo "Please open Docker Desktop and wait for it to start, then press Enter..."
read -r

if ! docker ps | grep -q anythingllm; then
    mkdir -p ~/anythingllm-docker/storage
    docker run -d \
      --name anythingllm \
      --restart unless-stopped \
      -p 127.0.0.1:3001:3001 \
      -e STORAGE_DIR=/app/server/storage \
      -v ~/anythingllm-docker/storage:/app/server/storage \
      mintplexlabs/anythingllm
else
    echo "AnythingLLM container already running"
fi

# Phase 6: LM Studio LaunchAgent (check if exists)
echo ">>> Phase 6: LM Studio Auto-Start"
if [ ! -f ~/Library/LaunchAgents/com.lmstudio.service.plist ]; then
    cat > ~/Library/LaunchAgents/com.lmstudio.service.plist << EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.lmstudio.service</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Applications/LM Studio.app/Contents/MacOS/LM Studio</string>
        <string>--run-as-service</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <dict>
        <key>SuccessfulExit</key>
        <false/>
    </dict>
    <key>ThrottleInterval</key>
    <integer>60</integer>
    <key>StandardOutPath</key>
    <string>$HOME/Library/Logs/lmstudio-service.log</string>
    <key>StandardErrorPath</key>
    <string>$HOME/Library/Logs/lmstudio-service-error.log</string>
</dict>
</plist>
EOF
else
    echo "LM Studio LaunchAgent already exists"
fi

echo ""
echo "=== Setup Complete ==="
echo ""
echo "Manual steps required:"
echo "1. Open LM Studio, configure server settings (port 1234, CORS on, Serve on Local Network OFF), then quit"
echo "2. Run: launchctl load ~/Library/LaunchAgents/com.lmstudio.service.plist"
echo "3. Enable Remote Login, Screen Sharing, and File Sharing in System Settings"
echo "4. Download models via LM Studio or Ollama"
echo "5. Configure AnythingLLM at http://localhost:3001"
```

---

## Appendix B: API Usage Examples

### LM Studio Chat Completion

```bash
curl http://localhost:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-oss-120b",
    "messages": [
      {"role": "user", "content": "Explain quantum computing in simple terms."}
    ],
    "temperature": 0.7
  }'
```

### Ollama Generate

```bash
curl http://localhost:11434/api/generate \
  -d '{
    "model": "huihui_ai/gemma3-abliterated:27b",
    "prompt": "Write a haiku about coding.",
    "stream": false
  }'
```

### AnythingLLM Workspace Chat

```bash
curl -X POST "http://localhost:3001/api/v1/workspace/my-workspace/chat" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "What does this document say about pricing?"}'
```

---

*Document Version: 1.0*
*Last Updated: 2025*
*Tested on: Mac Studio with M1 Ultra chip (128GB RAM), macOS Sonoma 14.x*
