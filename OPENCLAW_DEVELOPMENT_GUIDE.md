# Complete OpenClaw Framework Development Guide

A comprehensive step-by-step guide for building with OpenClaw, including real-world use cases and implementation examples.

---

## Table of Contents

1. [What is OpenClaw?](#what-is-openclaw)
2. [System Architecture Overview](#system-architecture-overview)
3. [Getting Started: Installation & Setup](#getting-started-installation--setup)
4. [Core Concepts Explained](#core-concepts-explained)
5. [Step-by-Step Development Workflow](#step-by-step-development-workflow)
6. [Building Your First Application](#building-your-first-application)
7. [Real-Life Use Cases & Implementations](#real-life-use-cases--implementations)
8. [Advanced Topics](#advanced-topics)
9. [Best Practices & Security](#best-practices--security)
10. [Troubleshooting](#troubleshooting)
11. [Resources & Learning Path](#resources--learning-path)

---

## What is OpenClaw?

### The Big Picture

**OpenClaw** is an open-source, self-hosted personal AI assistant framework that:

- Runs AI agents on your own infrastructure (not reliant on proprietary platforms)
- Connects to your favorite messaging apps (WhatsApp, Telegram, Discord, Slack, Teams, iMessage, Signal, Google Chat)
- Automates complex digital tasks on your computer or VPS
- Maintains full privacy and control over your data
- Can coordinate multiple specialized agents for complex workflows

Think of it as building a personal AI coworker that you can talk to through any chat app you already use, and who can actually do things on your computer.

### Key Advantages

✅ **Self-Hosted**: Run on your own machine or VPS (no vendor lock-in)
✅ **Privacy-First**: Your data stays on your infrastructure
✅ **Multi-Channel**: Access via WhatsApp, Telegram, Discord, Slack, etc.
✅ **Extensible**: Add capabilities through skills and plugins
✅ **Cost-Effective**: Can run on $6/month VPS with minimal resources
✅ **Open Source**: Transparent, auditable codebase

### Who Should Use OpenClaw?

- Developers who want to build AI-powered automation systems
- People seeking AI assistance while maintaining data privacy
- Teams needing custom AI agents for specific workflows
- Anyone wanting to learn AI agent development

---

## System Architecture Overview

### The Hub-and-Spoke Model

OpenClaw uses a centralized **Gateway** architecture that acts as the control plane:

```
┌─────────────────────────────────────────────────────┐
│                    MESSAGING CHANNELS                │
│  (WhatsApp, Telegram, Discord, Slack, Teams, etc.)  │
└──────────────────┬──────────────────────────────────┘
                   │
                   │ Messages
                   ▼
┌─────────────────────────────────────────────────────┐
│          GATEWAY (Central Control Plane)             │
│  ┌────────────────────────────────────────────────┐ │
│  │ • Routes messages between channels and agents   │ │
│  │ • Manages conversation sessions                 │ │
│  │ • Serves Control UI dashboard                   │ │
│  │ • Runs plugins and orchestrates tools           │ │
│  └────────────────────────────────────────────────┘ │
└────────┬─────────────────┬──────────────────┬────────┘
         │                 │                  │
         ▼                 ▼                  ▼
    ┌────────┐        ┌──────┐          ┌─────────┐
    │ BRAIN  │        │HANDS │          │ MEMORY  │
    │(LLM)  │        │(Tools)│          │ System  │
    └────────┘        └──────┘          └─────────┘
    • Claude         • Terminal         • MEMORY.md
    • GPT-4         • Browser          • Daily notes
    • Llama         • File ops         • Markdown
    • Local         • APIs             │ files
```

**Key Components:**

| Component | Role | Examples |
|-----------|------|----------|
| **Brain** | Language model powering agent intelligence | Claude, GPT-4, local Llama |
| **Hands** | Tools to execute actions | Terminal, browser, files, APIs |
| **Memory** | Persistent conversation & learned information | MEMORY.md, daily notes in Markdown |
| **Gateway** | Central orchestrator handling all routing | Manages sessions, serves UI, runs plugins |
| **Channels** | User communication interfaces | WhatsApp, Telegram, Discord, Slack |

### Message Flow

1. User sends message via Telegram/Discord/WhatsApp
2. Gateway receives and routes to correct session
3. Agent loads relevant memory and context
4. LLM processes conversation
5. If needed, agent executes tools (browser, terminal, APIs)
6. Response streamed back through channel
7. Conversation and any learned facts persisted to disk

---

## Getting Started: Installation & Setup

### Prerequisites

- **Node.js**: 22 or newer
- **OS**: macOS, Linux, or Windows (via WSL2)
- **RAM**: 2GB minimum (4GB recommended)
- **Disk**: 5GB for installation and basic use
- **Network**: Internet connection for cloud LLM providers (or local model capability)

### Step 1: Install OpenClaw

**macOS/Linux:**
```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows (using WSL2):**
```bash
# Ensure WSL2 is installed and set as default
wsl --set-default-version 2

# Then run the bash installer in WSL2 terminal
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Verify Installation:**
```bash
openclaw --version
```

### Step 2: Run the Onboarding Wizard

The onboarding wizard guides you through essential setup:

```bash
openclaw onboard
```

During onboarding, you'll configure:
- **LLM Provider**: Which AI model to use (OpenAI, Anthropic, Google Gemini, local Ollama, etc.)
- **Authentication**: API keys for chosen provider
- **Gateway Settings**: Port (default: 18789), security settings
- **Optional Channels**: Connect WhatsApp, Telegram, Discord if desired now

### Step 3: Access the Control Dashboard

Start the Gateway:
```bash
openclaw start
```

Open your browser to: **http://127.0.0.1:18789/**

You should see:
- **Control Dashboard**: Create sessions, manage skills, view logs
- **Settings Panel**: Configure channels, memory, security
- **Memory Browser**: View and search conversations and learned facts

### Step 4: Quick Test (No Channels Needed)

In the Control Dashboard, create a test session:

1. Click "New Session" or "New Chat"
2. Type: "What's your name and what can you do?"
3. See the agent respond

Congratulations! OpenClaw is working. The agent can now:
- Have conversations
- Answer questions
- Reason about problems
- Execute tools (once you connect them)

### Configuration Files Location

```
~/.openclaw/
├── openclaw.json          # Main configuration
├── workspace/             # Your application data
│   ├── AGENTS.md         # Agent definitions
│   ├── SOUL.md          # System prompt/personality
│   ├── TOOLS.md         # Tool definitions
│   ├── SHIELD.md        # Security policies
│   ├── MEMORY.md        # Long-term memory
│   ├── skills/          # Installed skills directory
│   └── memory/          # Daily note files (YYYY-MM-DD.md)
└── openclaw.log         # Activity log
```

---

## Core Concepts Explained

### 1. Skills

**What**: Reusable packages that connect external APIs to your agent

**How it works**:
- Defined as a `SKILL.md` file with YAML frontmatter
- Contains instructions on when/how to use the API
- Over 700+ skills available in ClawHub marketplace

**Example Skill Structure**:
```yaml
---
name: Weather API
version: 1.0.0
description: Get current weather for any location
author: community
tags: [weather, api, public]
cost: free
---

## Setup Instructions

Get a free API key from openweathermap.org

## Usage

You can fetch weather data using the weather API:
- Current: `/weather?location=London`
- Forecast: `/weather/forecast?location=London&days=5`

## Examples

User: "What's the weather in Paris?"
You: "I'll check the weather API for Paris..."
```

**Installing Skills**:
```bash
# List available skills
openclaw skills list

# Install a skill
openclaw skills install weather-api

# Check if skills are working
openclaw skills check
```

### 2. Tools

**What**: Functions that perform actions (execute commands, open browsers, manipulate files)

**Built-in First-Class Tools**:

| Tool | What It Does | Example |
|------|-----------|---------|
| **Browser** | Control Chrome, scrape websites | Open Google, fill forms, extract data |
| **Terminal** | Run bash/shell commands | Execute code, run tests, git operations |
| **File Ops** | Read/write/delete files | Create reports, process data |
| **Canvas** | Display interactive UI | Dashboard, real-time visualization |
| **Cron** | Schedule recurring tasks | Daily digest at 9am, check email every hour |
| **Sessions** | Coordinate multiple agents | Supervisor assigns work to workers |

**Requesting a Tool**:

When you add a skill that needs a tool, the agent can request it:
```
User: "Check my Gmail inbox"
Agent: I'll use the Gmail tool to fetch your recent emails...
[Executes terminal command or API call]
```

### 3. Memory System

**What**: Where agents store and retrieve information between conversations

**How it works**:

- **MEMORY.md**: Long-term storage. Durable facts, decisions, preferences agent has learned
- **memory/YYYY-MM-DD.md**: Daily notes. Running context for today's conversations

**Memory Example**:

**MEMORY.md** (persistent):
```markdown
# OpenClaw Agent Memory

## User Preferences
- Prefers email summaries at 9am EST
- Likes concise bullet points (max 3 per topic)
- Privacy-conscious (don't store browsing history)

## Learned Facts
- User's timezone: EST
- Primary email: user@example.com
- Team size: 5 people
```

**memory/2026-02-22.md** (daily):
```markdown
# Daily Notes - Feb 22, 2026

## Morning Tasks Completed
- Generated email digest (47 new emails, 3 urgent)
- Scheduled team meeting for 2pm
- Reviewed PR #1243 (approved)

## Pending
- Waiting for API response from Stripe
- User promised to send budget numbers
```

**Why This Matters**:

1. **Persistence**: Information stored to disk, not just RAM
2. **Context Continuity**: Agent remembers previous conversations and decisions
3. **Learning**: Agent improves over time as it gathers information about user preferences
4. **Searchable**: You can browse all your memories via Control Dashboard

### 4. Agents

**What**: Individual AI personalities configured to handle specific roles

**Agent Attributes**:

```yaml
---
model: claude-opus
temperature: 0.7
context_window: 200k
system_prompt: "You are a helpful assistant..."
tools:
  - browser
  - terminal
  - memory
```

**Multi-Agent Patterns**:

- **Coordinator Agent**: Receives high-level instructions, delegates to specialists
- **Worker Agents**: Focused on specific domains (email, code, research)
- **Supervisor Agent**: Monitors worker agents, quality checks results
- **Aggregator Agent**: Combines outputs from multiple workers

Example workflow:
```
User (via WhatsApp): "Write a report on Q1 financials"
  ↓
Coordinator Agent: "Breaking this into tasks..."
  ├─→ Research Agent: "Fetch financial data from Stripe API"
  ├─→ Analysis Agent: "Calculate growth metrics"
  └─→ Writing Agent: "Compile into report format"
  ↓
Aggregator: "Combining all sections..."
  ↓
User receives: Complete Q1 financial report
```

### 5. Plugins

**What**: Deep extensions to OpenClaw that run inside the Gateway process

**When to Use**:

- When a skill isn't powerful enough
- Need real-time data streaming
- Building custom channel integrations
- Creating new agent capabilities

**Types of Plugins**:

| Type | Purpose | Example |
|------|---------|---------|
| **Channel Plugin** | New messaging platform integration | WhatsApp, custom internal chat |
| **Tool Plugin** | New agent capability | Image generation, database client |
| **Provider Plugin** | Custom LLM provider | Local Ollama integration |
| **Memory Plugin** | Alternative storage backend | PostgreSQL, Redis instead of files |

---

## Step-by-Step Development Workflow

### The Development Lifecycle

```
1. PLAN          2. CREATE        3. TEST           4. DEPLOY
   ↓                ↓                ↓                 ↓
Define what    Implement skill  Test with      Enable on
you want to    or plugin        Control UI    production
build                                         channels
```

### Detailed Workflow

#### Phase 1: Planning (5-10 minutes)

**Questions to answer**:
- What external service/capability do I need? (API, tool, data source)
- When will the agent use this? (specific tasks, always available)
- What information does the agent need to provide?
- What information will come back?

**Example**:
- **Need**: Weather data
- **When**: When user asks "What's the weather?"
- **Inputs**: Location name
- **Outputs**: Temperature, conditions, forecast

#### Phase 2: Create Skill or Plugin (15-60 minutes)

**Decision Tree**:

```
Does it connect to a REST API?
  ├─ YES → Create a SKILL (easier, recommended)
  └─ NO → Does it need runtime features?
           ├─ YES → Create a PLUGIN
           └─ NO → Maybe it's a TOOL request
```

**For Skills** (REST API Integration):

1. Create directory: `~/.openclaw/workspace/skills/my-skill/`
2. Write `SKILL.md` with instructions
3. Test in Control UI
4. Install: `openclaw skills install my-skill`

**For Plugins** (Deep Integration):

1. Create TypeScript project in `~/.openclaw/plugins/my-plugin/`
2. Implement required hooks
3. Build and test locally
4. Restart Gateway to load

#### Phase 3: Test (5-30 minutes)

In Control Dashboard:
1. Create a test session
2. Tell agent to use your new skill/tool
3. Verify it works correctly
4. Check memory for errors

#### Phase 4: Deploy (1-5 minutes)

```bash
# Ensure skill/plugin is installed
openclaw skills check

# Restart Gateway to load changes
openclaw start

# Connect to production channels
# (via Control UI: Settings → Channels)
```

---

## Building Your First Application

### Simple Example: Weather Agent

A practical first project - an agent that checks weather via API.

#### Step 1: Create the Skill

**Create directory**:
```bash
mkdir -p ~/.openclaw/workspace/skills/weather-checker
cd ~/.openclaw/workspace/skills/weather-checker
```

**Create `SKILL.md`**:
```yaml
---
name: Simple Weather Checker
version: 1.0.0
description: Check current weather for any location
author: your-name
tags: [weather, api]
cost: free
api_endpoint: https://api.open-meteo.com/v1/forecast
---

## Setup Instructions

This skill uses the free Open-Meteo API (no API key required).

## When to Use

When the user asks about weather, temperature, or forecast.

## How to Use

Call the weather API with a location's latitude and longitude:

1. First, get coordinates for the location (e.g., London: 51.5074, -0.1278)
2. Call: `https://api.open-meteo.com/v1/forecast?latitude=51.5074&longitude=-0.1278&current=temperature_2m,relative_humidity_2m,weather_code`
3. Parse the response

## Location Reference

- London: 51.5074, -0.1278
- New York: 40.7128, -74.0060
- San Francisco: 37.7749, -122.4194
- Sydney: -33.8688, 151.2093
- Tokyo: 35.6762, 139.6503

## Response Format

```json
{
  "current": {
    "temperature_2m": 12.5,
    "relative_humidity_2m": 72,
    "weather_code": 2
  }
}
```

## Weather Code Meanings

- 0: Clear sky
- 1-3: Partly cloudy
- 45, 48: Foggy
- 51-67: Drizzle/rain
- 71-77: Snow
- 80-82: Rain showers
- 85-86: Snow showers
- 95+: Thunderstorm
```

#### Step 2: Test in Control UI

1. Start OpenClaw: `openclaw start`
2. Open: http://127.0.0.1:18789/
3. Create a test session
4. Ask: "What's the weather in London?"

**Expected Response**:
```
I'll check the weather for London using the Open-Meteo API.
Current conditions in London:
- Temperature: 12.5°C
- Humidity: 72%
- Conditions: Partly cloudy
```

#### Step 3: Enable for Multiple Channels

Once working in Control UI, connect to channels:

**Via Control Dashboard**:
1. Click "Settings"
2. Go to "Channels"
3. Connect Telegram, Discord, or WhatsApp
4. Enable the weather skill for those channels

**Now you can ask for weather via WhatsApp, Telegram, or Discord!**

### Next Project: Email Summarizer

Build on your first success:

1. Create skill that connects to Gmail API
2. Fetch recent emails (last 24 hours)
3. Summarize important ones
4. Send digest to user via Discord

This requires:
- Gmail API authentication
- Email parsing
- NLP summarization (agent's built-in capability)
- Scheduled execution (cron)

---

## Real-Life Use Cases & Implementations

### Use Case 1: Morning Briefing Agent

**What it does**: Generates a personalized morning briefing with news, weather, calendar, and top tasks.

**Architecture**:
```
Cron Job (9am daily)
  ↓
Coordinator Agent
  ├─→ Weather Skill: Get weather for your city
  ├─→ Calendar Tool: Fetch today's meetings
  ├─→ News API Skill: Get top news headlines
  └─→ Task Tool: Get today's tasks
  ↓
Aggregator Agent: Combine all info into readable briefing
  ↓
Send to Telegram/Discord/Email
```

**Implementation Steps**:

1. **Setup Skills**:
```bash
openclaw skills install weather-api
openclaw skills install news-headlines
openclaw skills install google-calendar
```

2. **Create `AGENTS.md`**:
```yaml
---
agents:
  - name: morning-briefing
    model: claude-opus
    trigger: "cron: 0 9 * * *"  # 9am daily
    tools:
      - browser
      - file-operations
    memory: true
```

3. **Create Skill: Briefing Generator**:

**`~/.openclaw/workspace/skills/briefing/SKILL.md`**:
```yaml
---
name: Morning Briefing
version: 1.0.0
description: Generate personalized morning briefing
tags: [scheduling, productivity]
---

## When to Use

Every morning at 9am, generate a briefing with:
1. Today's weather
2. Current date and day of week
3. Today's calendar events
4. Top 3 priority tasks
5. News summary (3-5 headlines)

## Output Format

Generate as a nicely formatted message suitable for Telegram/Discord:

```
📅 Good Morning! Here's your briefing for Monday, Feb 22

🌤️ WEATHER
Tomorrow's forecast for New York:
- High 42°F / Low 35°F
- Partly Cloudy
- 10% chance of rain

📋 TODAY'S SCHEDULE
- 10:00am: Team standup (Engineering)
- 1:00pm: Lunch with Alex
- 3:00pm: Product review meeting

✅ TOP PRIORITIES
1. Review PR #1243 (code)
2. Update quarterly goals doc
3. Prepare presentation for Thursday

📰 HEADLINES
- Tech: AI regulation moves forward in EU
- Business: Market closes up 2.3%
- Science: New quantum computer milestone
```

## Examples

User: (automatic at 9am)
System: Fetches all data and sends formatted briefing
```

4. **Connect to Channels**:
- Via Control UI → Settings → Channels
- Enable for Telegram, Discord, Email
- Test by manually triggering first

5. **Monitor and Refine**:
- Check daily briefings in memory
- Adjust the time if needed
- Add/remove news sources based on preference

**Result**: Every morning you automatically get a personalized briefing without lifting a finger!

---

### Use Case 2: Autonomous Code Reviewer

**What it does**: Reviews GitHub Pull Requests, checks for bugs, and posts feedback without human intervention.

**Architecture**:
```
GitHub Webhook
  ↓
Code Reviewer Agent
  ├─→ Clone repository
  ├─→ Analyze changes (diff)
  ├─→ Check for common issues:
  │   ├─ Security vulnerabilities
  │   ├─ Performance problems
  │   ├─ Code style violations
  │   └─ Missing tests
  └─→ Post review as GitHub comment
```

**Implementation Steps**:

1. **Setup Skills**:
```bash
openclaw skills install github-api
openclaw skills install code-analyzer
```

2. **Create `~/.openclaw/workspace/skills/code-reviewer/SKILL.md`**:
```yaml
---
name: Code Reviewer
version: 1.0.0
description: Autonomous GitHub PR reviewer
tags: [development, automation, github]
cost: free (uses GitHub API)
---

## Setup Instructions

1. Generate GitHub Personal Access Token:
   - GitHub Settings → Developer Settings → Personal Access Tokens
   - Scopes needed: repo (full), read:org
   - Token: ghp_xxxxxxxxxxxxxxxxxxxx

2. Configure in OpenClaw:
   - Store token in environment or config
   - Add webhook to GitHub repos

## When to Use

When a PR is opened on GitHub, automatically review:
- Code quality
- Security issues
- Performance concerns
- Test coverage
- Documentation

## How to Use

1. Set up GitHub webhook pointing to Gateway
2. Agent receives webhook payload
3. Clones PR branch
4. Analyzes changes
5. Posts detailed review as GitHub comment

## Review Criteria

Check for:
- **Security**: Hardcoded secrets, SQL injection, XSS
- **Performance**: N+1 queries, memory leaks, inefficient algorithms
- **Style**: Consistent formatting, naming conventions
- **Testing**: Test coverage for new code
- **Documentation**: Updated comments/docs for changes

## Example Output

```
## Code Review - PR #1243

### ✅ Strengths
- Good test coverage (92%)
- Clear variable names
- No security issues detected

### ⚠️ Issues to Address
1. **Performance**: N+1 query in user fetch loop
   - Line 145: Consider batching queries
   - Impact: Could slow down with 1000+ users

2. **Style**: Missing docstring for `process_payment()`
   - Add description of parameters and return value

3. **Testing**: Missing test for error case
   - What happens if API returns 500?

### Recommendations
1. Batch the user queries
2. Add docstring to process_payment()
3. Add test for API error handling

**Status**: Request Changes
```

## Examples

(Automatic when PR is opened)
```

3. **Enable Webhook**:
```bash
# In GitHub repo settings:
# Webhooks → Add webhook
# Payload URL: https://your-openclaw-instance:18789/webhooks/github
# Content type: application/json
# Events: Pull requests
```

4. **Test**:
   - Open a test PR in a repository
   - Watch the agent post a review automatically
   - Refine the review criteria based on feedback

**Result**: All PRs get reviewed automatically 24/7, catching issues before human review!

---

### Use Case 3: Smart Home Automation Manager

**What it does**: Manage your smart home (lights, temperature, devices) via conversational chat and automate based on context.

**Architecture**:
```
User: "It's getting cold, turn on the heat"
  ↓
Smart Home Manager Agent
  ├─→ Check current temperature (via sensor)
  ├─→ Understand intent (user comfort)
  ├─→ Check time of day, occupancy
  ├─→ Set thermostat to 72°F
  └─→ Log action to memory
  ↓
User (via WhatsApp): "Heat is set to 72°F"
  ↓
(Later) Cron Job checks conditions:
  - If nobody home for 2 hours → Lower temp to 60°F
  - If sunset approaching → Turn on lights
  - If motion detected after midnight → Security alert
```

**Implementation Steps**:

1. **Setup Home Assistant Integration**:
```bash
# Home Assistant is the bridge to your smart home devices
# Installation: https://www.home-assistant.io/installation/
# Runs on Raspberry Pi, NUC, Docker, etc.
```

2. **Create Skill: Smart Home Controller**:

**`~/.openclaw/workspace/skills/smart-home/SKILL.md`**:
```yaml
---
name: Smart Home Controller
version: 1.0.0
description: Manage lights, temperature, devices
tags: [home-automation, iot, smart-home]
requires: Home Assistant integration
---

## Setup Instructions

1. Install Home Assistant: https://www.home-assistant.io/
2. Configure devices (lights, thermostat, sensors)
3. Generate API token
4. Add Home Assistant API endpoint to OpenClaw config

## Commands You Can Use

**Lighting**:
- Turn on/off lights in [room]
- Set light brightness to [percentage]
- Change light color to [color]

**Temperature**:
- Set thermostat to [temperature]
- Enable/disable heating
- Show current temperature

**Devices**:
- Turn on/off [device name]
- Lock/unlock [door name]
- Check [sensor name] status

## Examples

User (via Telegram): "It's cold, turn up the heat"
Agent: "I'll increase the temperature for you..."
[Calls Home Assistant API to set thermostat to 72°F]
Agent: "Done! Thermostat set to 72°F"

User: "What's the current temperature?"
Agent: [Checks sensor]
Agent: "It's currently 68°F inside"

User: "Turn off all lights in the bedroom"
Agent: [Sends command to lights]
Agent: "Bedroom lights are now off"
```

3. **Create Automation Rules**:

**`AGENTS.md`** automation section:
```yaml
automations:
  - name: "Evening security"
    trigger: "sun_event: sunset"
    actions:
      - Lock front door
      - Turn on entrance lights
      - Set thermostat to night mode

  - name: "Good morning"
    trigger: "cron: 0 7 * * 1-5"  # Weekdays at 7am
    actions:
      - Turn on bedroom lights (50% brightness)
      - Set temperature to 72°F
      - Fetch morning briefing

  - name: "Away mode"
    trigger: "person_away: 30 minutes"
    actions:
      - Turn off all lights
      - Set temperature to 60°F
      - Enable door sensors
      - Send notification to phone
```

4. **Enable for Mobile Access**:
   - Connect Telegram bot
   - Connect WhatsApp (if available in your region)
   - Now control home from anywhere!

5. **Monitor and Learn**:
   - Log all interactions to memory
   - Agent learns your preferences
   - Over time, automations become more intelligent

**Result**: Your smart home becomes truly smart - learning your preferences and anticipating your needs!

---

### Use Case 4: Personal Finance Assistant

**What it does**: Track spending, categorize transactions, generate reports, and alert on unusual activity.

**Architecture**:
```
Cron Job (daily)
  ↓
Finance Agent
  ├─→ Fetch transactions from bank (Plaid API)
  ├─→ Fetch crypto portfolio (CoinGecko API)
  ├─→ Analyze spending patterns
  └─→ Generate categorized report
  ↓
Alerts if:
  - Unusual spending detected
  - Budget limit exceeded
  - Investment threshold hit
  ↓
Send summary via Telegram
```

**Implementation Steps**:

1. **Setup Skills**:
```bash
openclaw skills install plaid-banking  # Bank transactions
openclaw skills install coingecko-crypto  # Crypto prices
openclaw skills install stripe-payments  # Business income
```

2. **Create Main Skill: Finance Analyzer**:

**`~/.openclaw/workspace/skills/finance/SKILL.md`**:
```yaml
---
name: Personal Finance Assistant
version: 1.0.0
description: Track spending and provide financial insights
tags: [finance, budgeting, analytics]
requires: Plaid API token
---

## Setup Instructions

1. Get Plaid account (free tier available)
2. Link your bank accounts via Plaid
3. Get Plaid API key and add to config

## Financial Analysis

The agent can:
- **Summarize spending** by category this month
- **Compare** spending vs. previous month
- **Alert** on unusual transactions
- **Track goals** (savings target, budget limits)
- **Generate reports** for taxes

## Commands

- "How much did I spend this month?"
- "What's my biggest expense category?"
- "Did I go over budget on groceries?"
- "Show my spending last quarter"
- "Analyze my investment portfolio"
- "Alert me if any transaction is over $500"

## Example Spending Report

```
📊 February Spending Summary

Total Spent: $2,847
Budget: $3,000
Status: ✅ On Track (-$153)

Top Categories:
1. 🏠 Housing: $1,200 (42%)
2. 🍔 Food & Dining: $450 (16%)
3. 🚗 Transportation: $380 (13%)
4. 🎮 Entertainment: $220 (8%)
5. 💳 Shopping: $180 (6%)
Other: $417 (15%)

💡 Insights:
- Food spending up 8% vs last month
- No unusual transactions detected
- On track for savings goal
```

## Alerts

Configure alerts for:
- Unusual transactions (amount, merchant, time)
- Budget overages
- Large single purchases
- Recurring subscriptions you forgot about
- Investment price movements
```

3. **Create Cron Jobs for Reports**:

**`AGENTS.md`**:
```yaml
agents:
  - name: finance-reporter
    schedule: "0 21 * * *"  # Daily at 9pm
    actions:
      - Fetch today's transactions
      - Categorize and analyze
      - Compare to budget
      - Send summary via Telegram

  - name: weekly-finance-review
    schedule: "0 20 * * 0"  # Sunday at 8pm
    actions:
      - Generate week summary
      - Year-to-date comparison
      - Investment performance
      - Send detailed report
```

4. **Security Considerations**:
   - Use Plaid (industry standard)
   - Never store raw bank credentials
   - Encrypt API keys
   - Audit all financial data access

5. **Test**:
   - Manually trigger agent to generate report
   - Verify transactions are categorized correctly
   - Check alert sensitivity (adjust if too many false alarms)

**Result**: Complete financial visibility without hiring an accountant!

---

### Use Case 5: Multi-Agent Research Team

**What it does**: Coordinate multiple AI agents to research a topic deeply, each taking a different angle.

**Architecture**:
```
User: "Research the market for AI-powered productivity apps"
  ↓
Coordinator Agent: "Breaking into research tasks..."
  ├─→ Market Analyst Agent:
  │   - Finds TAM/SAM/SOM
  │   - Analyzes growth rates
  │   - Lists competitors
  │
  ├─→ Technical Researcher Agent:
  │   - Researches AI/ML technologies used
  │   - Analyzes technical architecture
  │   - Finds patents and innovations
  │
  └─→ Business Development Agent:
      - Finds pricing models
      - Analyzes use cases
      - Researches investor interest
  ↓
Aggregator Agent: "Combining all research..."
  ↓
Generates: Comprehensive market research report
```

**Implementation Steps**:

1. **Create Multiple Specialized Agents**:

**`~/.openclaw/workspace/AGENTS.md`**:
```yaml
---
agents:
  - name: coordinator
    model: claude-opus
    description: "Receives research requests, delegates to specialists"
    tools: [sessions, memory]

  - name: market-analyst
    model: claude-opus
    description: "Analyzes markets, TAM/SAM, competitors"
    tools: [browser, terminal]
    memory: true

  - name: tech-researcher
    model: claude-opus
    description: "Deep dives into technology and technical details"
    tools: [browser, terminal]
    memory: true

  - name: biz-dev-researcher
    model: claude-sonnet-4-6
    description: "Finds business models and investment opportunities"
    tools: [browser]
    memory: true

  - name: aggregator
    model: claude-opus
    description: "Combines findings into cohesive report"
    tools: [file-operations]
```

2. **Create Research Skill**:

**`~/.openclaw/workspace/skills/research-coordinator/SKILL.md`**:
```yaml
---
name: Multi-Agent Research
version: 1.0.0
description: Coordinate multiple agents for deep research
tags: [research, analysis, multi-agent]
---

## How Research Works

When user requests research:

1. **Coordinator** breaks request into 3 research angles:
   - Market Analysis (size, growth, competition)
   - Technical Analysis (technology, architecture, innovations)
   - Business Analysis (models, opportunities, valuations)

2. **Specialists** research their area:
   - Use browser to find articles, whitepapers, reports
   - Extract key data points
   - Store findings in memory

3. **Aggregator** synthesizes findings:
   - Combines all data
   - Creates executive summary
   - Lists sources
   - Provides recommendations

## Example: Research "AI-powered writing assistants"

### Market Analysis Found:
- TAM: $20B (all writing tools)
- SAM: $5B (AI writing tools)
- Growth: 35% YoY
- Main competitors: Grammarly ($5B), Copy.ai, Jasper.ai

### Technical Analysis Found:
- Primary tech: LLM fine-tuning (GPT-4, Claude)
- Architectures: Prompt engineering, RAG, fine-tuning
- Patents: 127 (writing + AI)

### Business Analysis Found:
- Models: Freemium (80%), B2B ($), Enterprise
- Funding: $2.1B invested in AI writing (2023)
- Trends: Enterprise adoption increasing 40% YoY

### Final Report:
```
MARKET REPORT: AI-Powered Writing Assistants

Executive Summary:
Rapidly growing market with strong VC interest and clear market demand.
Estimated 35% YoY growth through 2026.

Market Size:
- SAM: $5B (with $20B TAM)
- Top players: Grammarly ($5B valuation), Jasper, Copy.ai
- Emerging: 47 new entrants in past year

Technology:
- Primary: LLM fine-tuning
- Key approaches: RAG, prompt optimization, domain-specific models
- Barrier to entry: Access to quality data + compute

Opportunities:
- Vertical-specific solutions (legal, technical, creative)
- Enterprise integration (Slack, Google Workspace)
- Offline-capable models
- Multi-language tools

Sources:
- PitchBook (investment data)
- CB Insights (market research)
- Patent database (USPTO)
- Product hunt (competitive landscape)
```

## Usage

User: "Research [topic] for me"
System: Automatically dispatches to specialists, aggregates findings
Result: Comprehensive market/tech/business report
```

3. **Enable Inter-Agent Communication**:
   - Agents stored in separate sessions
   - Coordinator sends tasks to each
   - Each stores findings to shared memory
   - Aggregator reads all findings

4. **Test**:
   ```bash
   # Trigger manually first
   In Control UI:
   - Create session
   - Type: "Research the market for autonomous vehicles"
   - Watch as coordinator dispatches work to 3 specialists
   - Get back comprehensive report in 5-10 minutes
   ```

**Result**: Get weeks of research completed in minutes by specialized AI agents working in parallel!

---

## Advanced Topics

### Multi-Agent Coordination Patterns

#### Pattern 1: Supervisor-Worker

```
SUPERVISOR AGENT
  ├─→ Monitor worker progress
  ├─→ Adjust assignments
  ├─→ Quality check outputs
  └─→ Aggregate results

WORKER AGENTS (5-20)
  ├─→ Worker 1: Email processing
  ├─→ Worker 2: Data entry
  ├─→ Worker 3: Research
  └─→ ...more workers...
```

**Use Cases**:
- Process thousands of support tickets
- Data entry at scale
- Parallel research across topics

#### Pattern 2: Pipeline (Sequential Processing)

```
Raw Data → Stage 1 → Stage 2 → Stage 3 → Output
         (Extract) (Transform) (Analyze)
```

**Use Cases**:
- Document processing pipelines
- Data transformation workflows
- Multi-step analysis

#### Pattern 3: Consensus (Voting)

```
Task → Agent 1 ┐
        Agent 2 ├→ Vote/Consensus → Final Decision
        Agent 3 ┘
```

**Use Cases**:
- Risk assessment (multiple perspectives)
- Content moderation
- Financial decisions

### Building Custom Plugins

For deeper integration, you can build TypeScript plugins.

**Plugin Structure**:
```
my-plugin/
├── plugin.json
├── src/
│   ├── index.ts
│   ├── commands/
│   │   └── my-command.ts
│   ├── agents/
│   │   └── my-agent.ts
│   └── hooks/
│       └── my-hook.ts
└── package.json
```

**Basic Plugin** (Channel Integration):
```typescript
// plugin.json
{
  "name": "my-custom-channel",
  "version": "1.0.0",
  "description": "Custom messaging channel"
}

// src/index.ts
export interface Plugin {
  name: string;
  version: string;

  onLoad?: (gateway: Gateway) => Promise<void>;
  onUnload?: () => Promise<void>;

  channels?: ChannelPlugin[];
  tools?: ToolPlugin[];
}

export default {
  name: "my-custom-channel",
  version: "1.0.0",
  channels: [
    {
      name: "my-channel",
      connect: async (config) => {
        // Custom connection logic
      },
      send: async (message) => {
        // Custom send logic
      }
    }
  ]
} as Plugin;
```

### Memory Search and Optimization

**Semantic Memory Search**:

OpenClaw uses hybrid search across Markdown files:
- **Semantic**: Finds conceptually related information
- **Lexical**: Finds exact keyword matches

**Memory Size Management**:

```bash
# Monitor memory growth
du -sh ~/.openclaw/workspace/memory/

# Archive old daily notes
# (OpenClaw does this automatically after 90 days)

# Optimize MEMORY.md
# Keep only high-value durable facts
```

**Memory Best Practices**:

1. **Keep MEMORY.md concise** - Only durable facts
2. **Use consistent structure** - Helps semantic search
3. **Tag information** - Makes finding easier
4. **Archive regularly** - OpenClaw does this automatically
5. **Review monthly** - Update preferences, remove stale info

### Scheduling and Cron Jobs

**Cron Expression Format**:
```
minute (0-59) | hour (0-23) | day (1-31) | month (1-12) | weekday (0-7)

Examples:
0 9 * * *        → 9:00 AM every day
0 9 * * 1-5      → 9:00 AM weekdays only
0 */6 * * *      → Every 6 hours
0 18 * * 0       → 6:00 PM every Sunday
0 9 1 * *        → 9:00 AM first day of month
*/15 * * * *     → Every 15 minutes
```

**Setting Up Scheduled Tasks**:

```yaml
# AGENTS.md
agents:
  - name: hourly-email-check
    schedule: "0 * * * *"  # Every hour
    tools: [gmail, memory]

  - name: daily-backup
    schedule: "0 2 * * *"  # 2am daily
    tools: [file-operations, memory]

  - name: weekly-report
    schedule: "0 9 * * 1"  # 9am Monday
    tools: [browser, file-operations]
```

### Rate Limiting and Costs

**Managing LLM Costs**:

- **Claude 3 (Anthropic)**: ~$0.003 per 1K input tokens
- **GPT-4 (OpenAI)**: ~$0.03 per 1K input tokens
- **Local Models (Ollama)**: Free (but slower)

**Cost Optimization**:

```yaml
# Use cheaper models for simple tasks
agents:
  - name: summarizer
    model: claude-sonnet  # Faster, cheaper

  - name: complex-reasoner
    model: claude-opus  # More capable, costs more
```

**Rate Limiting**:

```bash
# Prevent runaway costs
# Configure in openclaw.json
{
  "rateLimit": {
    "tokensPerMinute": 100000,
    "requestsPerMinute": 100
  }
}
```

---

## Best Practices & Security

### Security Checklist

- [ ] **Gateway Isolation**: Only expose Gateway on 127.0.0.1 by default (not public internet)
- [ ] **Skill Vetting**: Review all community skills before installing
- [ ] **Credential Management**: Never commit API keys to git; use environment variables
- [ ] **Memory Privacy**: Audit what gets stored in MEMORY.md (no sensitive data)
- [ ] **Tool Permissions**: Restrict tools to only what's needed
- [ ] **Channel Security**: Use strong authentication for chat platforms
- [ ] **Regular Updates**: Keep OpenClaw updated (weekly releases available)
- [ ] **Monitoring**: Check logs for unexpected agent behavior
- [ ] **Execution Sandbox**: Use sandbox context for untrusted skills
- [ ] **Rate Limiting**: Prevent runaway costs or abuse

### Development Best Practices

#### 1. Start Simple
- Begin with skills (REST API integrations)
- Graduate to plugins only when needed
- Test thoroughly before deploying

#### 2. Memory-First Development
- Treat Markdown files as source of truth
- Write to memory before context fills up
- Design skills to persist findings

#### 3. Version Control
- Version your workspace structure
- Don't commit API keys or credentials
- Document custom skills thoroughly

#### 4. Testing Strategy
- Test skills in Control UI first
- Use test sessions for each feature
- Gradually enable on production channels

#### 5. Error Handling
- Log errors to memory
- Set up alerts for failures
- Design retry logic for flaky services

#### 6. Documentation
- Document every custom skill
- Include usage examples
- List API requirements upfront

### Performance Optimization

1. **Reduce Context Window for Simple Tasks**:
   ```yaml
   agents:
     - name: quick-summarizer
       context_window: 8000  # Cheaper than 200k
   ```

2. **Use Cheaper Models for Simpler Tasks**:
   - Summarization: Haiku
   - Classification: Sonnet
   - Complex reasoning: Opus

3. **Cache Frequently Accessed Data**:
   - Store user preferences in MEMORY.md
   - Cache API responses (with TTL)
   - Reuse computed results

4. **Batch Operations**:
   - Process emails in batches
   - Fetch data once, analyze many times
   - Use cron jobs instead of polling

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "Skill not found" error

**Problem**: Agent can't use an installed skill

**Solutions**:
```bash
# Verify skill is installed
openclaw skills list

# Check skill directory structure
ls ~/.openclaw/workspace/skills/

# Restart Gateway to reload skills
openclaw stop
openclaw start

# Check logs for errors
tail -f ~/.openclaw/openclaw.log
```

#### Issue 2: Memory grows too large

**Problem**: MEMORY.md becomes very large, slowing searches

**Solutions**:
```bash
# Archive old daily notes (automatic every 90 days)
# Or manually remove from memory/2025-01-*.md

# Trim MEMORY.md to essentials only
# Keep only truly durable facts

# Monitor size
du -h ~/.openclaw/workspace/memory/
```

#### Issue 3: Agent is slow or timing out

**Problem**: Requests take too long or fail

**Solutions**:
1. Check if LLM provider is having issues
2. Reduce context window: `"context_window": 64000`
3. Switch to faster model: use Sonnet instead of Opus
4. Use local model (Ollama) instead of cloud provider
5. Check system resources: `top` or Task Manager

#### Issue 4: Skills can't access external APIs

**Problem**: API calls are failing

**Solutions**:
```bash
# Verify API keys are set
echo $OPENAI_API_KEY

# Test API manually
curl https://api.example.com/test

# Check if Gateway can reach internet
ping 8.8.8.8

# Check firewall rules (especially on VPS)
sudo ufw status

# Test specific skill
openclaw skills test weather-api
```

#### Issue 5: Channel not receiving messages

**Problem**: Telegram/Discord/WhatsApp not connected

**Solutions**:
1. Check channel configuration in Control UI
2. Verify bot token is correct
3. Ensure Gateway is running: `openclaw start`
4. Check firewall allows incoming connections
5. Review logs: `tail ~/.openclaw/openclaw.log`

#### Issue 6: "Out of memory" errors

**Problem**: Gateway process crashes with OOM

**Solutions**:
- Reduce concurrent agents
- Use smaller context windows
- Lower `memory_buffer_size` in config
- Monitor with: `free -h` (Linux) or Task Manager (Windows)
- Consider upgrading host machine

#### Issue 7: Local model (Ollama) is too slow

**Problem**: Ollama responses take minutes

**Solutions**:
1. Use quantized models (Q4_K_M instead of full precision)
2. Allocate more GPU memory
3. Reduce context window
4. Switch to cloud provider for important tasks
5. Use smaller model (Mistral 7B instead of Llama 70B)

### Debug Mode

Enable detailed logging:

```bash
# Set debug environment variable
export OPENCLAW_DEBUG=true

# Run Gateway
openclaw start

# Or in config:
# "debug": true
```

---

## Resources & Learning Path

### Recommended Learning Order

#### Week 1: Foundations (5 hours)
1. **Watch** official 20-minute tutorial (Codecademy)
2. **Follow** quick start setup (installation + first chat)
3. **Explore** Control Dashboard UI
4. **Build** Weather Agent (Use Case 1)
5. **Connect** first channel (Telegram or Discord)

#### Week 2: Skills Development (5 hours)
1. **Read** Skills documentation
2. **Study** 2-3 example skills from ClawHub
3. **Build** Email Summarizer skill
4. **Test** in Control UI
5. **Enable** on production channel

#### Week 3: Advanced Topics (5 hours)
1. **Learn** about agents and memory
2. **Build** Morning Briefing (Use Case 2)
3. **Experiment** with scheduling
4. **Monitor** performance and costs
5. **Optimize** based on usage

#### Month 2-3: Multi-Agent Systems (10 hours)
1. **Study** multi-agent patterns
2. **Build** Autonomous Code Reviewer (Use Case 4)
3. **Create** research team (Use Case 5)
4. **Deploy** to production
5. **Monitor** and refine

#### Month 4+: Production Operations
- Maintain and optimize systems
- Build additional custom agents
- Share learnings with community

### Official Documentation

- **Main Docs**: https://docs.openclaw.ai/
- **GitHub**: https://github.com/openclaw/openclaw
- **Skill Marketplace**: https://clawhub.com
- **Blog**: Official announcements and features

### Community Resources

- **Awesome OpenClaw**: https://github.com/SamurAIGPT/awesome-openclaw
- **Use Cases Collection**: https://github.com/hesamsheikh/awesome-openclaw-usecases
- **Open Source Hub**: https://openclaw-hub.com/

### Video Tutorials

1. **Codecademy**: "Setup and chat in 20 minutes" (recommended first)
2. **FreeCodeCamp**: Full beginner tutorial (1-2 hours)
3. **YouTube**: Community tutorials (various lengths)

### Deployment Guides

- **DigitalOcean**: Deploy on $6/month droplet
- **AWS**: Production-grade deployment
- **Home Server**: Run on Raspberry Pi
- **Docker**: Containerized deployment

### Cost Calculators

**Estimate your monthly costs**:

```
Token usage calculator:
- Average daily conversations: 100
- Tokens per conversation: 2000
- Cost per 1K tokens: $0.003 (Claude 3)
- Monthly: 100 * 30 * 2000 * $0.003 / 1000 = ~$18
```

Common costs:
- **Free tier**: Mostly free skills + local Ollama (~$0)
- **Hobby**: Small-scale automation + Claude ($5-20/month)
- **Production**: Heavy usage, multiple agents ($50-200+/month)

### Getting Help

1. **Documentation**: Check docs.openclaw.ai first
2. **GitHub Issues**: Search existing issues or create new one
3. **Community**: Ask in Discord/Telegram groups
4. **Stack Overflow**: Tag with `openclaw`
5. **Blog Posts**: Many community tutorials

---

## Next Steps: Your First Project

### Build This Week: Weather Agent

1. **Day 1**: Installation and setup
2. **Day 2**: Create weather skill (following Use Case 1)
3. **Day 3**: Test in Control UI
4. **Day 4**: Connect first channel (Discord or Telegram)
5. **Day 5**: Monitor and refine

### Estimated Time: 2-3 hours

### Success Criteria

- [ ] OpenClaw installed and running
- [ ] Can chat with agent in Control UI
- [ ] Weather skill working
- [ ] Receiving messages via Telegram/Discord
- [ ] Agent responds to "What's the weather?" appropriately

---

## Quick Reference: Essential Commands

```bash
# Installation & Setup
curl -fsSL https://openclaw.ai/install.sh | bash  # Install
openclaw onboard                                    # Initial setup
openclaw start                                      # Start Gateway
openclaw stop                                       # Stop Gateway

# Skills Management
openclaw skills list                                # List available skills
openclaw skills install <name>                      # Install skill
openclaw skills remove <name>                       # Uninstall skill
openclaw skills check                               # Verify skills work

# Configuration
openclaw config show                                # Show current config
openclaw config edit                                # Edit configuration
openclaw onboard --auth-choice openai-api-key     # Change LLM provider

# Monitoring
openclaw logs                                       # View logs
openclaw dashboard                                  # Open web UI
openclaw health                                     # Check system health

# Development
openclaw dev                                        # Enable dev mode
openclaw plugin create <name>                       # Create plugin
openclaw workspace init                             # Initialize workspace
```

---

## Appendix: Sample Configurations

### Basic Configuration

**~/.openclaw/openclaw.json**:
```json
{
  "version": "1.0",
  "gateway": {
    "host": "127.0.0.1",
    "port": 18789,
    "ssl": false
  },
  "brain": {
    "provider": "anthropic",
    "model": "claude-opus",
    "apiKey": "${ANTHROPIC_API_KEY}"
  },
  "memory": {
    "type": "file",
    "location": "~/.openclaw/workspace/memory"
  },
  "channels": {
    "telegram": {
      "enabled": false
    }
  }
}
```

### Production Configuration

```json
{
  "version": "1.0",
  "gateway": {
    "host": "0.0.0.0",
    "port": 443,
    "ssl": true,
    "cert": "/etc/openclaw/cert.pem"
  },
  "brain": {
    "provider": "anthropic",
    "model": "claude-opus",
    "apiKey": "${ANTHROPIC_API_KEY}",
    "rateLimit": {
      "tokensPerMinute": 1000000,
      "requestsPerMinute": 10000
    }
  },
  "memory": {
    "type": "postgresql",
    "connection": "postgresql://user:pass@db.example.com/openclaw"
  },
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "${TELEGRAM_BOT_TOKEN}"
    },
    "discord": {
      "enabled": true,
      "token": "${DISCORD_BOT_TOKEN}"
    }
  },
  "security": {
    "shieldEnabled": true,
    "auditLog": true
  }
}
```

---

## Conclusion

OpenClaw enables you to build sophisticated AI systems that:

- ✅ Run on your own infrastructure
- ✅ Maintain complete privacy
- ✅ Automate complex tasks
- ✅ Learn from your behavior
- ✅ Cost significantly less than proprietary solutions

Start with a simple skill, gradually expand capabilities, and build your own AI assistant empire!

**Your next step**: Follow the Weather Agent tutorial above. You'll have a working system in under 1 hour.

---

**Last Updated**: February 2026
**OpenClaw Version**: 1.0 (pre-release)
**Guide Version**: 1.0
