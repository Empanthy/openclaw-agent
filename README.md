# OpenClaw Personal AI Agent System

> A comprehensive personal AI assistant integration system built on OpenClaw platform, featuring multi-channel communication, automated workflows, and intelligent task management.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    OpenClaw Gateway                      │
│              (Core Agent Runtime)                        │
└──────────────┬──────────────────────────────────────────┘
               │
    ┌──────────┼──────────┬──────────────┬──────────────┐
    │          │          │              │              │
┌───▼───┐ ┌───▼───┐ ┌───▼────┐ ┌─────▼───┐ ┌────▼────┐
│Feishu │ │iMessage│ │Email  │ │Browser  │ │Memory   │
│Channel│ │Channel │ │Channel│ │Automation│ │System   │
└───────┘ └───────┘ └────────┘ └─────────┘ └─────────┘
```

## 🎯 Core Features

### 1. Multi-Channel Communication
- **Feishu (Lark)**: Real-time chat integration for team collaboration
- **iMessage**: SMS-style notifications for weather alerts and reminders
- **Email**: Automated email sending via QQ Mail and VTPRO

### 2. Intelligent Automation
- **Weather Alerts**: Dual-district monitoring (Longhua & Yantian, Shenzhen)
  - Checks 50+ weather segments daily
  - Sends proactive alerts for rain/temperature >28°C
- **Stock Monitoring**: Real-time tracking of QQQ, BABA, GRAL
  - A-share, HK, US market coverage
  - RSI-based trading signals
- **Journal System**: Three-layer memory architecture
  - Raw conversation logs → Daily memory → Long-term curated memory
  - Topic clustering with >30% keyword overlap detection

### 3. Knowledge Management
- **Obsidian Integration**: Local markdown vault for structured notes
- **Feishu Docs**: Cloud document creation and editing
- **Memory System**: Active memory with LanceDB vector storage
- **Daily Journal**: Automated conversation summarization at 2:30 AM

### 4. Security & Compliance
- **Skill Security Auditor**: Automated vulnerability scanning for all plugins
- **Dual Audit Policy**: Every skill must pass 2 independent security checks
- **Credential Management**: API keys stored in Gateway env (not plaintext config)
- **Risk Classification**: 0-20 SAFE, 21-40 LOW, 41-60 MEDIUM, 61+ HIGH

### 5. Plugin Ecosystem
- **51+ Skills**: Browser automation, web scraping, TTS, search, etc.
- **ClawXRouter**: Privacy-aware model routing (edge-cloud collaboration)
- **AnyCrawl**: Web content extraction with Cheerio engine
- **Browser-Use**: AI-driven browser automation

## 🔧 Technical Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Core Runtime | OpenClaw (Node.js) | Agent orchestration |
| Primary Model | Qwen3.5-Plus (1M context) | Main reasoning engine |
| Backup Models | 11+ models via AtomGit | Fallback and cost optimization |
| Memory | Active Memory / LanceDB | Vector-based conversation recall |
| Scheduler | Cron (OpenClaw built-in) | Automated task execution |
| Browser | Browser-Use / Chrome | Web automation |
| Storage | Obsidian + Feishu Docs | Knowledge management |

## 📊 Usage Statistics

- **Active Skills**: 51
- **API Integrations**: 15+ (Qveris, Tavily, Jina, Noiz, Longbridge, etc.)
- **Daily Automation**: 8+ cron jobs
- **Memory Entries**: 700+ conversation fragments
- **Uptime**: 99.5% (macOS LaunchAgent)

## 🚀 Quick Start

```bash
# Install OpenClaw
npm install -g openclaw

# Initialize configuration
openclaw gateway init

# Install skills
openclaw plugins install @openclaw/browser-use
openclaw plugins install @openbmb/clawxrouter

# Start gateway
openclaw gateway start
```

## 📝 Configuration

Environment variables are managed via Gateway `env` field:

```bash
openclaw gateway action=config.patch raw='{"env": {"API_KEY": "value"}}'
```

**Never store API keys in plaintext config files.**

## 🔐 Security

- All skills undergo dual security audit before installation
- API keys stored in Gateway environment (encrypted at rest)
- File permissions: 600 for config, 700 for directories
- Regular security audits via automated cron jobs

## 📄 License

MIT

## 👤 Author

Empanthy (Personal AI Assistant Integration)

---

*Built with OpenClaw • Powered by Qwen • Secured by Dual Audit*
