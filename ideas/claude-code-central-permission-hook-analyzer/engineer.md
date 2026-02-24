# Engineering Analysis: Claude Code Central Permission Hook Analyzer — Expanded

## 1. Technical Feasibility Assessment

**Can this be built with current technology? Yes, but the expanded scope introduces significantly more surface area and several non-trivial integration challenges.**

The original core — webhook-based permission interception, rule engines, LLM-as-a-judge scoring, and audit logging — remains squarely within the capabilities of mature technology. The four new feature areas (Notification Hub, CLI Wrapper with Interaction Recording, Mobile Remote Control, Three-Tier Pricing) are all technically achievable, but they collectively multiply the engineering effort, broaden the platform to multiple form factors (web, CLI, iOS, Android), and introduce real-time communication requirements that substantially increase system complexity.

### Core Technical Challenges

1. **Latency in the permission decision path (unchanged, still critical).** The core decision engine must return approve/deny verdicts in the low hundreds of milliseconds for rule-based matches, and within 1-3 seconds when invoking a secondary Claude instance for risk scoring. The expanded scope does not change this constraint, but the Notification Hub and Mobile Remote Control features add downstream consumers that need to be notified without slowing down the critical path.

2. **Claude Code hook integration surface (unchanged).** The product depends on the stability of Claude Code's permission hook API. This is a platform coupling risk that Anthropic controls. The hook contract, authentication model, and supported response shapes must be tracked carefully. An adapter pattern is essential to absorb upstream changes.

3. **CLI Wrapper — Session Capture at Scale.** Recording full interaction sessions (prompts, responses, tool calls, file changes) requires intercepting and storing a large volume of structured data per session. A single active Claude Code session can generate hundreds of tool calls and thousands of lines of output. Key challenges:
   - **Data volume:** A single developer session could produce 1-10 MB of interaction data per hour. At 1,000 active developers, this is 1-10 GB/hour of raw session data that must be captured, transmitted, and stored.
   - **Capture fidelity:** The wrapper must faithfully capture all interactions without altering Claude Code's behavior. This means proxying stdin/stdout/stderr, intercepting API calls, and capturing file system changes. Any bugs in the wrapper that interfere with Claude Code will be blamed on the product and create churn.
   - **Session replay:** Storing data is one thing; making it replayable is another. The replay engine needs to reconstruct the temporal sequence of events, including timing, to be useful for compliance review. This requires a well-designed event schema with timestamps and causal ordering.

4. **Real-Time Notification Hub.** Aggregating events from all Claude Code sessions across an organization and pushing them to a web dashboard, mobile app, Slack, Teams, and email requires:
   - A real-time event streaming infrastructure (WebSockets or SSE for web/mobile, webhook dispatchers for Slack/Teams/email).
   - Fan-out at scale: a single permission event may need to be delivered to multiple channels simultaneously.
   - Deduplication and rate limiting to avoid notification fatigue.
   - Reliable delivery guarantees — missed security notifications are unacceptable for compliance use cases.

5. **Mobile Remote Control — Bidirectional Agent Interaction.** This is the most technically ambitious new feature. Allowing a user on a mobile device to remotely approve/reject permission requests and pause/resume agent execution requires:
   - **Low-latency bidirectional communication** between the mobile app and the running Claude Code session. When a permission request arrives, it must be pushed to the mobile device within seconds, and the user's response must be relayed back before the session times out.
   - **Session state management:** The system must maintain a live connection to the Claude Code session state, knowing whether it is active, paused, waiting for approval, or completed. This is a distributed state coordination problem.
   - **Offline/unreliable network handling:** Mobile networks are unreliable. What happens when the user's phone loses connectivity mid-approval? The system needs timeout policies, fallback behavior, and possibly delegation to another approver.
   - **Cross-platform mobile development:** Building and maintaining a quality mobile app for both iOS and Android is a substantial ongoing commitment (or requires a cross-platform framework like React Native or Flutter).

6. **Three-Tier Pricing and Feature Gating.** Implementing tiered pricing requires:
   - A feature flag / entitlement system that gates functionality based on subscription tier.
   - Usage metering and limits (e.g., 7-day history retention for Free, full history for Pro/Team).
   - Billing integration (Stripe or similar) with subscription management, upgrades/downgrades, and invoicing.
   - This is not technically difficult but adds meaningful product infrastructure complexity.

### Technical Showstoppers

None identified. However, the Mobile Remote Control feature comes closest to being a "scope trap" — it is technically feasible but requires disproportionate effort relative to its core value proposition. Building two native mobile apps (or a cross-platform app) with real-time bidirectional agent control is a product unto itself. If not carefully scoped, it will consume the majority of engineering resources.

The biggest external risk remains Anthropic changing or deprecating the permission hook interface, or building equivalent functionality natively into Claude Code's enterprise tier.

---

## 2. Recommended Tech Stack

### Backend — Core Decision Engine

- **Language/Framework:** Go for the core decision engine (latency-critical path). Go's concurrency model, low GC pauses, and fast startup make it ideal for the permission proxy. A secondary service in TypeScript (Node.js) for the management API, dashboard backend, and notification dispatch is acceptable and speeds up development.
- **Decision engine architecture:** A lightweight HTTP/gRPC service that receives permission requests, runs them through a rule engine (whitelist/blacklist pattern matching), fans out to the Claude API for risk scoring when needed, and emits events to the notification and recording systems.
- **Rule engine:** Custom pattern matcher using glob/regex rules stored in PostgreSQL. Libraries like `gobwas/glob` (Go) suffice. No need for heavyweight rules engines.
- **LLM integration:** Anthropic Claude API (Messages API) with a security-focused system prompt. Temperature 0, structured JSON output for deterministic scoring.

### Backend — Real-Time and Notifications

- **Event streaming:** NATS JetStream or Redis Streams as the internal event bus. All permission events, session events, and notification triggers flow through this bus.
- **WebSocket gateway:** A dedicated WebSocket/SSE server (can be built in Go or Node.js) for pushing real-time updates to the web dashboard and mobile app.
- **Notification dispatchers:** Worker services that consume events from the bus and dispatch to external channels:
  - Slack: Slack Incoming Webhooks or Slack App with Block Kit for interactive messages.
  - Microsoft Teams: Teams Incoming Webhooks or Adaptive Cards.
  - Email: SendGrid, AWS SES, or Postmark.
  - Mobile push: Firebase Cloud Messaging (FCM) for Android, Apple Push Notification Service (APNs) for iOS, or a unified service like OneSignal.

### CLI Wrapper

- **Language:** Go or Rust for the CLI wrapper. It needs to be a single distributable binary that wraps the `claude` CLI, captures all I/O, and streams session data to the backend.
- **Architecture:** A transparent proxy that spawns the real `claude` process as a child, intercepts stdin/stdout/stderr, and emits structured events to the backend over a persistent WebSocket or gRPC stream. File change detection can use filesystem watchers (fsnotify in Go, notify in Rust).
- **Session data format:** A structured JSON-based event log (similar to OpenTelemetry spans) with timestamps, event types, and payloads. Each event includes: session ID, timestamp, event type (prompt, response, tool_call, file_edit, permission_request, etc.), and the payload.

### Frontend — Web Dashboard

- **Framework:** Next.js (React) for the management dashboard and notification center.
- **Key views:** Rule management (CRUD), live permission log with filtering, notification center with real-time updates, session replay viewer, organization/team settings, billing/subscription management.
- **UI library:** shadcn/ui for rapid development. Recharts or Victory for analytics visualizations.
- **Real-time:** Socket.io or native WebSocket for live updates.

### Frontend — Mobile App

- **Framework:** React Native (to share code with the web dashboard team and reduce cross-platform cost) or Flutter (for better performance and smoother UI).
- **Recommendation:** React Native, because the team will already have React expertise from the web dashboard, and the mobile app's UI requirements are relatively straightforward (lists, detail views, action buttons).
- **Key views:** Notification feed, pending permission requests with approve/reject buttons, live session activity viewer, session history browser, settings.
- **Push notifications:** React Native Push Notification library with FCM/APNs backends.

### Infrastructure

- **Container orchestration:** Kubernetes (EKS/GKE) for production. Docker Compose for local development.
- **Database:**
  - PostgreSQL for rule configuration, tenant data, user accounts, subscription/billing state, and structured audit metadata.
  - ClickHouse or TimescaleDB for high-volume event storage (session recordings, permission logs). Session recordings in particular will generate large volumes of append-only data that benefit from columnar storage.
  - Redis for LLM score caching, rate limiting, ephemeral session state, and pub/sub for real-time event fan-out.
- **Object storage:** S3 or GCS for long-term archival of full session recordings (raw event logs). This is more cost-effective than keeping everything in a database.
- **Message queue / event bus:** NATS JetStream — lightweight, fast, supports both pub/sub and durable queues. Kafka is overkill for MVP but may be needed at true enterprise scale.
- **Observability:** OpenTelemetry for distributed tracing (critical with this many moving parts), Prometheus + Grafana for metrics, structured JSON logging to a central log aggregator.

### Key Third-Party Services

- **Anthropic Claude API** — risk-scoring LLM judge (core dependency).
- **Auth provider:** WorkOS (excellent for enterprise SSO — SAML, OIDC, SCIM directory sync).
- **Billing:** Stripe for subscription management, metered billing, and customer portal.
- **Push notifications:** Firebase Cloud Messaging / APNs (or OneSignal as a unified layer).
- **Communication integrations:** Slack API, Microsoft Teams API, email provider (SendGrid/SES).
- **Cloud provider:** AWS or GCP. No cloud-specific lock-in required.

### Data Storage Requirements

- **Rule configurations:** Low volume, relational. PostgreSQL.
- **Audit logs (permission events):** High volume, append-only. ~1 KB per event. At 10,000 developers generating 500 events/day = ~5 GB/month.
- **Session recordings:** Very high volume. ~5 MB per developer-hour of Claude Code usage. At 1,000 developers averaging 4 hours/day = ~600 GB/month. Must use object storage (S3/GCS) with metadata indexed in PostgreSQL or ClickHouse.
- **LLM score cache:** Key-value with TTL. Redis.
- **Notification state:** Delivery receipts, read status, preferences. PostgreSQL.
- **Total estimated storage (at scale):** 5-10 TB/year including session recordings, requiring a thoughtful retention and archival strategy.

---

## 3. Development Complexity

### Estimated Team Size

- **MVP:** 4-6 engineers (1 backend/decision engine, 1 backend/real-time infrastructure, 1 full-stack web dashboard, 1 CLI wrapper engineer, 0-1 mobile developer for a minimal mobile app, 1 flex/infra). The expanded scope nearly doubles the MVP team compared to the original idea.
- **Full product:** 8-12 engineers (add dedicated mobile team of 2, SRE/platform engineer, security engineer, additional backend engineer for scaling, and a dedicated billing/integrations engineer).

### Development Phases

#### Phase 1: Core MVP (10-14 weeks)
- Core decision engine (whitelist/blacklist matching, approve/deny response)
- Claude API integration for risk scoring
- PostgreSQL-backed audit log
- Basic web dashboard (rule CRUD, log viewer)
- Single-tenant deployment
- Claude Code hook integration and testing
- Basic authentication (API key for Claude Code, email/password for dashboard)
- Basic notification hub (web dashboard real-time updates only — no Slack/Teams/mobile yet)
- Feature gating framework (tier-based access control)

#### Phase 2: CLI Wrapper + Notifications (8-12 weeks after Phase 1)
- CLI wrapper with full session capture
- Session storage pipeline (event ingestion, S3 archival, metadata indexing)
- Basic session replay viewer in the web dashboard
- Slack and Teams notification integrations
- Email notifications for critical events
- Stripe billing integration for three-tier pricing
- Multi-tenancy with organization isolation

#### Phase 3: Mobile App + Enterprise Features (12-16 weeks after Phase 2)
- React Native mobile app (iOS + Android)
  - Push notifications for permission requests
  - Remote approve/reject from mobile
  - Session activity viewer
- SSO integration (SAML, OIDC via WorkOS)
- Role-based access control (admin, viewer, rule-editor, approver)
- Advanced rule engine (context-aware rules)
- Configurable fail-open / fail-closed policies
- Shared team sessions (Team tier feature)
- Policy engine with rule templates

#### Phase 4: Scale, Polish, and Compliance (ongoing)
- Analytics dashboard (risk trends, team activity, anomaly detection)
- Pause/resume agent execution from mobile
- Live session streaming to mobile
- Full session replay with timeline scrubbing
- SOC 2 Type II compliance
- On-premises deployment option
- Custom LLM prompt configuration per organization
- Support for additional AI coding tools beyond Claude Code

### Estimated Cost Range for MVP (Phase 1 + Phase 2)

- **Engineering labor:** $400K-$700K (5 engineers x 5-6 months at market rates, or $150K-$250K if built by founders/contractors)
- **Infrastructure:** $1,000-$5,000/month (cloud hosting, databases, Redis, object storage, event streaming)
- **Claude API costs:** $100-$500/month at moderate usage (risk scoring at ~$0.01-$0.05 per evaluation using Haiku or Sonnet)
- **Third-party services:** $500-$1,500/month (auth, billing, push notifications, email, monitoring)
- **App store costs:** $100/year (Apple Developer Program) + $25 one-time (Google Play)
- **Total through Phase 2 MVP:** $400K-$750K all-in, or $150K-$300K with a lean founding team

This is roughly 2-2.5x the cost of the original scope. The mobile app and CLI wrapper are the primary cost drivers.

---

## 4. Technical Risks & Challenges

### Scalability Concerns

- **Permission decision latency under load (unchanged):** The critical path must stay under 2 seconds p99. Aggressive LLM score caching and fast-path rule matching for whitelist/blacklist hits are essential.
- **Session recording data volume:** This is the new scalability concern. Full session recordings generate orders of magnitude more data than permission events alone. At enterprise scale, the system could be ingesting hundreds of gigabytes per month of session data. The storage pipeline must be designed for this from day one: stream to object storage, index metadata separately, implement configurable retention policies.
- **Real-time notification fan-out:** A single permission event may need to be pushed to a web dashboard, mobile app, Slack, Teams, and email simultaneously. At 10,000+ events per day with multiple notification channels, the fan-out system must be horizontally scalable and must not create backpressure on the core decision path.
- **WebSocket connection management:** Maintaining persistent WebSocket connections for the web dashboard and mobile app requires careful connection management, heartbeating, reconnection logic, and potentially a dedicated WebSocket gateway service.

### Security Considerations

- **This system is a crown-jewel target (amplified by expanded scope).** It now not only controls what an AI agent can do, but also stores complete records of everything the AI agent has done. Compromising this system gives an attacker:
  - The ability to modify permission rules (allow malicious actions)
  - Access to complete interaction histories (potentially containing proprietary code, credentials, internal discussions)
  - The ability to approve/reject actions remotely (impersonation risk via the mobile app)
- **Mobile app security:** The mobile app introduces a new attack surface. Must implement certificate pinning, secure token storage (Keychain/Keystore), biometric authentication for approval actions, and session timeout policies. A stolen or compromised phone should not be able to approve dangerous permission requests.
- **CLI wrapper security:** The wrapper runs on the developer's local machine with access to their full environment. It must not introduce vulnerabilities, must securely transmit session data (TLS), and must handle credential management carefully. The wrapper binary itself must be signed and distributed through secure channels.
- **Session recording data sensitivity:** Recorded sessions may contain API keys, passwords, database credentials, proprietary source code, and personal data that appear in Claude Code interactions. This data must be encrypted at rest and in transit, with access controls that are more restrictive than typical audit logs.
- **Prompt injection (unchanged):** The risk-scoring LLM must be hardened against injection from malicious permission request payloads.

### Data Privacy and Compliance

- **Session recordings dramatically increase the privacy surface.** Full interaction recordings capture everything a developer discusses with Claude Code, including potentially sensitive business logic, trade secrets, personal opinions, and incidental personal data.
- **GDPR implications:** Session recordings containing EU developer data are personal data under GDPR. Right to deletion becomes complex when recordings are archived in immutable storage. Must implement data subject access request (DSAR) workflows.
- **Data residency:** Even more critical with full session recordings. Enterprises will demand that session data stays in specific geographic regions.
- **Retention policies per tier:** Free tier (7 days), Pro/Team (configurable). Must implement automatic, reliable data deletion at retention boundaries. This is harder than it sounds with distributed storage across PostgreSQL, ClickHouse, and S3.
- **SOC 2 / HIPAA / FedRAMP:** Enterprise customers in regulated industries may require specific compliance certifications. The expanded data footprint makes achieving these certifications more expensive and time-consuming.

### Integration Challenges

- **Claude Code hook API stability (unchanged, still the primary integration risk).** Must use an adapter pattern to absorb upstream changes.
- **CLI wrapper compatibility:** The wrapper must work seamlessly with all Claude Code features, CLI flags, configuration options, and future updates. Any incompatibility will break the developer's workflow. This requires continuous testing against new Claude Code releases.
- **Mobile push notification reliability:** Push notifications through FCM/APNs are not guaranteed to be delivered instantly (or at all). For time-sensitive permission approvals, this is a problem. May need a fallback mechanism (SMS, in-app polling, or WebSocket-based push when the app is open).
- **Slack/Teams interactive messages:** If using interactive messages (buttons for approve/reject in Slack), the integration must handle Slack's 3-second response timeout, message expiration, and the complexity of Slack app distribution and review.
- **Network reliability for remote control:** The mobile remote control feature requires end-to-end connectivity: developer machine → backend → mobile device → backend → developer machine. Any link in this chain failing disrupts the workflow. Must design robust timeout and fallback behavior at every hop.

---

## 5. Technical Innovation

### How technically novel is this approach?

**The expanded scope pushes this from "moderately novel application" to "genuinely innovative product concept."**

The core permission hook analysis remains a known pattern (LLM-as-a-judge, rule engines, audit logging). However, the combination of:
- Full AI agent session recording and replay
- Mobile remote control of AI coding agents
- Real-time cross-platform notification hub for AI agent governance

...represents a novel product category. As of early 2026, no existing product provides a unified platform for monitoring, controlling, and auditing AI coding agent interactions across an organization, across multiple form factors (CLI, web, mobile), with real-time remote control capabilities.

The session recording and replay feature in particular is innovative in the AI agent space. While screen recording tools exist, a structured, semantic recording of AI agent interactions (where each tool call, file edit, and decision point is captured as a discrete event) enables analysis and compliance review capabilities that raw screen recordings cannot match.

### Existing Open-Source Solutions to Leverage

- **No direct open-source competitor** provides this combined functionality.
- **OPA (Open Policy Agent):** Could power the rule evaluation engine in the policy engine component.
- **Temporal or Inngest:** Could be used for orchestrating the multi-step notification and recording workflows.
- **tview/bubbletea (Go TUI libraries):** Useful for the CLI wrapper's own UI if needed.
- **Rrweb:** Open-source web session replay library — concepts and potentially code could be adapted for the session replay viewer.
- **Novu:** Open-source notification infrastructure that could accelerate the notification hub development.
- **OpenTelemetry:** The session recording format could be modeled after OTel's span/event model, leveraging existing tooling for visualization.

### Technical Moat

- **Moderate technical moat, stronger than the original scope.** The moat comes from:
  - **CLI wrapper integration depth:** A well-built CLI wrapper that transparently captures all Claude Code interactions without interference is difficult to replicate quickly. The edge cases and compatibility issues create "scar tissue" knowledge that takes months to accumulate.
  - **Session recording schema and replay engine:** A well-designed event schema for AI agent interactions, plus a polished replay viewer, becomes an asset that competitors must reverse-engineer.
  - **Accumulated security prompt engineering:** The risk-scoring prompt improves with real-world data. This is know-how and proprietary training data, not just code.
  - **Multi-platform integration surface:** Building and maintaining integrations across CLI, web, iOS, Android, Slack, Teams, and email creates a compounding maintenance burden that raises the barrier for competitors.
  - **Enterprise trust and compliance certifications:** SOC 2, penetration test results, and established enterprise sales relationships are slow to replicate.

- **Primary risk remains platform risk.** Anthropic could build native enterprise governance, session recording, and mobile approval features directly into Claude Code or the Anthropic API. The product must move fast to establish itself before this happens, and ideally position itself as multi-agent-platform (supporting other AI coding assistants) to reduce single-platform dependency.

---

## 6. Scores

```
SCORES:
- Technical Feasibility: 8/10
- Complexity: 4/10
- Innovation: 6/10
```

**Rationale:**

- **Technical Feasibility (8/10):** Everything is buildable with current technology. Dropped from 9 to 8 compared to the original scope because the expanded surface area (CLI wrapper, mobile app with real-time bidirectional control, multi-channel notifications) introduces more integration points that can fail, more platforms to maintain, and more edge cases to handle. No showstoppers, but the risk of "death by a thousand paper cuts" is real.

- **Complexity (4/10):** The expanded scope is significantly more complex than the original idea. The product now spans five form factors (CLI tool, web dashboard, iOS app, Android app, third-party integrations), requires real-time bidirectional communication across all of them, must handle large-scale session recording data, and needs a billing/subscription system. This is not a weekend project or even a 3-month sprint — it is a multi-phase, multi-quarter effort requiring a diverse engineering team. The 4 reflects that this is a complex but well-understood type of engineering problem (not research-level complexity, but significant execution complexity).

- **Innovation (6/10):** The expanded scope is meaningfully more innovative than the original. The combination of AI agent session recording with structured replay, mobile remote control of AI coding agents, and real-time cross-platform governance notifications is novel as a product category. No one else is doing this specific combination as of early 2026. However, the underlying technologies are all established — the innovation is in the product vision and integration, not in any single technical breakthrough.
