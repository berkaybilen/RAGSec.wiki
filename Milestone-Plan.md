# Implementation Roadmap

## Overview

The project is structured into 3 milestones across a 12-week timeline. Each milestone builds on the previous one, progressively adding functionality from core infrastructure to advanced features.

| Milestone | Focus | Weeks | Target |
|---|---|---|---|
| M1 | Research + Core Infrastructure | Weeks 1–4 | Working proxy with basic detection |
| M2 | Recommended Features + MVP | Weeks 5–8 | Functional security tool with layered defense |
| M3 | Optional Features + Final Delivery | Weeks 9–12 | Complete system with documentation |

---

## Milestone 1 — Research & Core Infrastructure (Weeks 1–4)

### Goal
Build the foundational proxy infrastructure and implement all CORE features. By the end of M1, the system should intercept MCP traffic, detect basic attacks via regex, and track tool call chains.

### Week 1–2: Research & Setup
- Literature review on MCP security, prompt injection attacks, and existing defenses
- Study MCP protocol specification (JSON-RPC, `initialize`, `tools/list`, `tools/call`)
- Set up development environment and project structure
- Set up `appsecco/vulnerable-mcp-servers-lab` for testing
- Design system architecture and module interfaces

### Week 3–4: Core Implementation
- Implement transparent proxy (stdio + SSE/HTTP transport)
- Implement multi-backend routing table (auto-built from `tools/list`)
- Implement session management (create on `initialize`, event trace, state machine)
- Implement basic tool discovery (schema collection, tokenization, validation)
- Implement regex filter (request + response patterns)
- Implement enforcement engine (block / alert / log modes)
- Implement SQLite event logger
- Implement Toxic Flow Analyzer (keyword labeling, U/S/E, risk matrix, dangerous paths)
- Implement chain tracking layer 1 (tool name sequence, subsequence matching, escalation)
- Implement predefined anomaly detection baselines (frequency threshold, sensitive paths, suspicious hours)

### Deliverables
- Working proxy that intercepts and forwards MCP traffic
- Regex-based attack detection on requests and responses
- Toxic Flow static analysis with JSON output
- Basic chain tracking with sliding window
- Predefined anomaly detection rules
- Session state machine (NORMAL/ALERT transitions)
- Test results against vulnerable MCP lab
- Technical documentation for all CORE modules

---

## Milestone 2 — Recommended Features & MVP (Weeks 5–8)

### Goal
Add recommended features to build a layered defense system. By the end of M2, the system should be a functional MVP that catches prompt injection via embeddings, tracks cross-server chains, and adjusts anomaly severity using Toxic Flow labels.

### Week 5–6: Embedding & Cross-Server
- Implement embedding semantic filter (`all-MiniLM-L6-v2`, reference set, cosine similarity)
- Build prompt injection reference dataset (50–100 multilingual phrases)
- Implement cross-server chain tracking (layer 2, leveraging unified routing table)
- Integrate embedding filter into both request and response pipelines

### Week 7–8: Anomaly Enrichment & Integration
- Implement parameter anomaly detection (unseen values, unknown domains)
- Implement time anomaly detection (suspicious hours, learned active hours)
- Implement Toxic Flow severity integration (multipliers based on tool labels)
- End-to-end integration testing with full pipeline
- Performance benchmarking (latency per pipeline layer)
- Threshold tuning (embedding similarity, z-score cutoffs)

### Deliverables
- Embedding-based prompt injection detection (multilingual)
- Cross-server dangerous path detection
- Parameter and time anomaly detection
- Toxic Flow severity adjustment for anomalies
- Full pipeline integration (regex → chain tracking → embedding)
- Performance benchmark report
- Updated documentation covering recommended features

---

## Milestone 3 — Optional Features & Final Delivery (Weeks 9–12)

### Goal
Add optional/advanced features based on remaining time, finalize documentation, and prepare for thesis defense. Not all optional features may be completed — prioritize by impact.

### Week 9–10: Optional Features (priority order)
1. **Data flow tracking** (chain tracking layer 3 — response fingerprinting, parameter matching)
2. **Adaptive learning** (EMA baseline updates, tool-agnostic stats, outlier exclusion)
3. **LLM evaluator** (Ollama integration, security analysis prompt, suspicious-only trigger)
4. **Advanced discovery** (schema probing, hidden tool detection, behavior fingerprinting)

### Week 11: Integration & Testing
- Full system integration testing
- Test all attack scenarios against vulnerable MCP lab
- Multi-user support (if time permits)
- Real-time dashboard feed (if time permits)
- Bug fixes and edge case handling

### Week 12: Documentation & Delivery
- Final thesis document
- System architecture diagrams
- API documentation
- Demo video / live demo preparation
- Defense presentation preparation

### Deliverables
- Optional features (as many as time permits)
- Complete test suite with attack scenario coverage
- Final thesis document
- Architecture and sequence diagrams
- Demo against vulnerable MCP servers
- Defense presentation

---

## Priority Matrix for Optional Features

If time is limited in M3, features should be prioritized by impact:

| Priority | Feature | Reason |
|---|---|---|
| 1 | Data flow tracking | Proves actual data exfiltration, strong for thesis |
| 2 | Adaptive learning | Shows ML-based approach, strong academic value |
| 3 | LLM evaluator | Catches context-aware attacks others miss |
| 4 | Advanced discovery | Nice-to-have, not critical for defense |
| 5 | Multi-user support | Deployment feature, low academic value |
| 6 | Real-time dashboard | Visual demo value but high effort |
