# OpenClaw Agent System Architecture

## System Overview

This is a personal AI assistant system built on the OpenClaw platform, designed to provide intelligent automation, multi-channel communication, and knowledge management for daily productivity.

## Core Components

### 1. Gateway (Core Runtime)
- **Technology**: Node.js / OpenClaw
- **Function**: Agent orchestration, plugin management, cron scheduling
- **Port**: 18789 (local)
- **Startup**: macOS LaunchAgent (auto-start on boot)

### 2. Model Routing
- **Primary Model**: Qwen3.5-Plus (1M context window)
- **Backup Models**: 11+ models via AtomGit AI
- **Privacy Router**: ClawXRouter (edge-cloud collaboration)
  - S1: Safe → Cloud model
  - S2: Sensitive → Sanitize → Cloud model
  - S3: Confidential → Local model only

### 3. Communication Channels
| Channel | Protocol | Use Case |
|---------|----------|----------|
| Feishu | WebSocket | Primary chat interface |
| iMessage | Apple Push | Weather alerts, reminders |
| Email | SMTP (QQ/VTPRO) | Report delivery |

### 4. Memory System
```
Layer 1: Journal (Raw conversation logs)
    ↓ (topic clustering)
Layer 2: memory/YYYY-MM-DD.md (Daily summaries)
    ↓ (curation)
Layer 3: MEMORY.md (Long-term knowledge)
```

- **Vector Storage**: LanceDB (semantic search)
- **Topic Clustering**: >30% keyword overlap = same topic
- **Auto-Organization**: Daily at 2:30 AM (cron)

### 5. Automation Engine
- **Weather Monitor**: Dual-district (Longhua + Yantian)
  - 50+ weather segments checked daily
  - Rain or temp >28°C → iMessage alert
- **Stock Monitor**: QQQ, BABA, GRAL
  - A-share: 9:30-15:00 CST
  - HK: 9:30-16:00 HKT
  - US: 21:30-4:00 CST (DST adjusted)
- **Journal Organizer**: Topic-based conversation summarization
- **Skill Stats**: Auto-update every 4 hours

### 6. Security Layer
- **Dual Audit Policy**: Every skill passes 2 security checks
- **Credential Vault**: Gateway env field (not plaintext)
- **File Permissions**: 600 (config), 700 (directories)
- **Risk Classification**:
  - 0-20: SAFE (auto-install)
  - 21-40: LOW (user confirmation)
  - 41-60: MEDIUM (manual review)
  - 61+: HIGH (blocked)

## Data Flow

```
User Message (Feishu/iMessage)
    │
    ▼
OpenClaw Gateway
    │
    ├─→ Memory Search (semantic recall)
    ├─→ Skill Execution (51+ skills)
    ├─→ Model Routing (ClawXRouter)
    │
    ▼
Response Generation
    │
    ▼
Channel Delivery (auto-route to source)
```

## Deployment

- **Platform**: macOS (Apple Silicon M4)
- **Runtime**: Node.js v24.13.0
- **Docker**: OrbStack (for plugin services)
- **Storage**: Local SSD (32GB RAM)

## Monitoring

- **Daily Security Report**: 20:30 CST
- **Risk Assessment**: CRITICAL/HIGH/MEDIUM/LOW
- **Uptime Tracking**: LaunchAgent auto-restart

---

*Last updated: 2026-04-29*
