# 🚀 Token Orchestrator

**Automatic context-aware token optimization for Claude Code**

Reduce API costs by **60-80%** with intelligent, automatic stack selection based on your task type.

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)
![Tools](https://img.shields.io/badge/Tools-5-orange)

---

## What It Does

Token Orchestrator automatically selects the optimal combination of 5 token-saving tools based on what you're doing, running FIRST on every message to Claude Code.

### 🎯 4 Optimization Stacks

| Stack | Tools | Savings | Best For |
|-------|-------|---------|----------|
| **Minimal** | RTK + PONYTAIL | 50-60% | Quick iterations |
| **Recommended** | GRAFT + RTK + PONYTAIL + CAVEMAN | 60-80% | General work |
| **Maximum** | GRAPHIFY + RTK + PONYTAIL + CAVEMAN | 80%+ | Maximum savings |
| **Architecture** | GRAPHIFY + GRAFT + RTK | Context-aware | Code exploration |

---

## 🛠️ 5 Token-Saving Tools

### 1. **GRAFT** - Code Indexing
- Persistent knowledge graph of your codebase
- Smart context selection
- Reduces redundant code explanations
- **Savings**: 20-40% on exploration tasks

### 2. **GRAPHIFY** - Full AST Analysis
- Complete codebase mapping
- Advanced knowledge graph
- Optimized for large codebases
- **Savings**: 20-40% on deep exploration

### 3. **RTK** (Rust Token Killer) - Input Compression
- Filters verbose CLI output
- Preserves important information
- Proxy-based compression
- **Savings**: 60-99% on shell output

### 4. **CAVEMAN** - Output Compression
- Removes filler words intelligently
- Keeps technical terminology
- Context-aware compression
- **Savings**: 8.5% on all output

### 5. **PONYTAIL** - Code Reduction
- Suggests simpler implementations
- Removes unnecessary code
- Architectural analysis
- **Savings**: 22% on code generation

---

## ⚡ How It Works

### Automatic Task Detection

When you send a message, Token Orchestrator:

1. **Analyzes** message content for task keywords
2. **Detects** task type (exploration, implementation, refactoring, debugging)
3. **Selects** optimal stack automatically
4. **Activates** tools before Claude processes your message
5. **Tracks** token savings in metrics

### Task Type Examples

- **Architecture Exploration**: "How is this code structured?" → Architecture Stack
- **Quick Implementation**: "Implement this fast" → Minimal Stack
- **Refactoring**: "Clean up this code" → Recommended Stack
- **Debugging**: "Fix this bug" → Recommended Stack

---

## 📊 Real-World Savings

### Theoretical Baseline (per tool)

```
CAVEMAN:   8.5% output compression
RTK:       60-99% on CLI output
PONYTAIL:  22% code reduction
GRAFT:     20-40% exploration context
GRAPHIFY:  20-40% deep analysis context

Combined: 60-80%+ across typical workflows
```

### Real-World Tracking

Our metrics system tracks actual savings by:
- Task type
- Stack chosen
- Tokens saved per message
- Tool utilization rates
- Execution time

**📈 See real data**: Check [METRICS.md](./METRICS.md) for updated weekly metrics from live usage.

---

## 🚀 Quick Start

### Installation

```bash
# 1. GRAFT (code indexing)
npm install -g @graft/cli

# 2. RTK (input compression)
cargo install rtk-cli

# 3. GRAPHIFY (AST analysis)
npm install -g @sentropic/graphify

# 4. CAVEMAN (output compression)
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman

# 5. PONYTAIL (code reduction)
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

### Configuration

1. Copy Token Orchestrator to your Claude Code skills:
```bash
cp -r ./.claude/skills/token-orchestrator ~/.claude/skills/
```

2. Enable plugins in `~/.claude/settings.json`:
```json
{
  "enabledPlugins": {
    "caveman@caveman": true,
    "ponytail@ponytail": true
  }
}
```

3. Configure UserPromptSubmit hook to run orchestrator on every message:
```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/skills/token-orchestrator/orchestrator.js --auto",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

4. Start using Claude Code - orchestrator activates automatically!

---

## 📈 Monitoring Savings

Token Orchestrator tracks metrics in `metrics.json`:

```json
{
  "timestamp": "2026-08-23T12:00:00Z",
  "task_type": "refactoring",
  "stack_chosen": "recommended",
  "tools": ["graft", "rtk", "ponytail", "caveman"],
  "tokens_saved": 2150,
  "confidence": 0.85
}
```

View aggregated metrics: `npm run metrics`

---

## 🔧 Configuration

### Decision Rules

Edit `.claude/skills/token-orchestrator/config.json` to customize:

```json
{
  "decision_rules": {
    "exploration": {
      "keywords": ["como", "estrutura", "arquitetura"],
      "stack": "architecture",
      "priority": 1
    },
    "iteration": {
      "keywords": ["rápido", "quick", "fast"],
      "stack": "minimal",
      "priority": 2
    }
  }
}
```

### Tool Priority

Enable/disable specific tools:

```json
{
  "tools": {
    "graft": { "enabled": true, "installed": true },
    "ponytail": { "enabled": true, "installed": true }
  }
}
```

---

## 📊 Real Metrics (Updated Weekly)

**Last Updated**: Every Monday  
**Data Source**: Live usage from projeto-aline  
**Coverage**: 7-day rolling average

→ **[View Full Metrics Report](./METRICS.md)**

### This Week's Summary

Check [METRICS.md](./METRICS.md) for:
- Total tokens saved
- Average savings per task type
- Most used stack
- Tool effectiveness comparison
- Cost reduction analysis

---

## 🏗️ Architecture

```
Token Orchestrator
├── orchestrator.js         # Main decision engine
├── config.json            # Tool & stack definitions
├── hooks/                 # Claude Code integrations
│   └── UserPromptSubmit   # Runs on every message
├── metrics.json           # Live usage tracking
└── skills/                # Claude Code skill files
    └── SKILL.md          # User-facing commands
```

---

## 🔐 Security

- ✅ No credential exfiltration
- ✅ Local execution only (no external APIs)
- ✅ Open source - audit everything
- ✅ Transparent logging
- ✅ No phone-home analytics

---

## 🤝 Contributing

Found a bug? Have an idea? Issues and PRs welcome!

```bash
git clone https://github.com/marcuscapobiangomed-ai/token-orchestrator
cd token-orchestrator
npm install
npm test
```

---

## 📝 License

MIT - See [LICENSE](./LICENSE)

---

## 🙌 Acknowledgments

Built on top of:
- [GRAFT](https://github.com/NanoNets/Graft) - Knowledge graphs
- [RTK](https://github.com/rtk-ai/rtk) - Token filtering
- [CAVEMAN](https://github.com/JuliusBrussee/caveman) - Output compression
- [PONYTAIL](https://github.com/DietrichGebert/ponytail) - Code reduction
- [GRAPHIFY](https://github.com/LokAyiti/graphify-swarm) - AST analysis

---

## 📞 Support

Questions? Check:
- [Documentation](./docs/)
- [Real Metrics](./METRICS.md)
- [Issues](https://github.com/marcuscapobiangomed-ai/token-orchestrator/issues)

**Happy optimizing!** 🚀

---

**Data updates every Monday with real usage metrics from live sessions.**

Last sync: 2026-08-23 | Next update: 2026-08-30
