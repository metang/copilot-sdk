# GitHub Copilot SDK - Architecture Analysis

**Last Updated:** February 3, 2026  
**Repository:** github.com/anomalyco/copilot-sdk  
**SDK Version:** Node.js v0.1.8, Python v0.1.0, Go, .NET (all in technical preview)

---

## 1. Project Overview

### Goal
The **GitHub Copilot SDK** is a multi-language, production-tested agent runtime that exposes GitHub Copilot's agentic orchestration engine as a programmatic SDK. It enables developers to:

- Embed AI-powered agent workflows directly into applications
- Control Copilot CLI through standardized APIs across Node.js, Python, Go, and .NET
- Leverage the same capabilities powering GitHub Copilot CLI without building custom orchestration
- Support both standard authentication (GitHub Copilot subscription) and BYOK (Bring Your Own Key) scenarios

### Current Status
- **Maturity Level:** Technical Preview (breaking changes possible)
- **Production Readiness:** Recommended for dev/test environments
- **Active Development:** Ongoing maintenance and feature additions

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────┐
│      Your Application Layer              │
│  (Node.js, Python, Go, or .NET)          │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│   SDK Client Layer (Language-Specific)   │
│  ├─ CopilotClient                        │
│  ├─ CopilotSession                       │
│  ├─ Event System                         │
│  └─ Tool Management                      │
└──────────────┬──────────────────────────┘
               │
               ▼
        JSON-RPC Protocol
        (stdio or TCP)
               │
               ▼
┌─────────────────────────────────────────┐
│     GitHub Copilot CLI (Server Mode)     │
│  ├─ Agent Orchestration Engine           │
│  ├─ LLM Integration                      │
│  ├─ Tool Invocation                      │
│  └─ File & Workspace Management          │
└─────────────────────────────────────────┘
```

### Core Principle: Language Parity
All SDKs maintain consistent APIs and behavior patterns across languages, enabling developers to:
- Migrate code between languages with minimal changes
- Share common patterns and best practices
- Expect consistent event types and message formats

---

## 3. Architecture Components

### 3.1 Client Layer (`CopilotClient`)

**Responsibilities:**
- Process lifecycle management (spawn, start, stop, restart on crash)
- JSON-RPC connection establishment and maintenance
- Authentication handling (GitHub token or logged-in user detection)
- Session lifecycle management
- External server connection support

**Key Capabilities:**
| Capability | Purpose |
|-----------|---------|
| **Auto-Start** | Automatically spawn CLI process on first use |
| **Auto-Restart** | Recover from crashes with automatic process restart |
| **Port Management** | Random or custom port allocation for CLI communication |
| **Transport Modes** | Support both stdio (default) and TCP transports |
| **External Servers** | Connect to already-running CLI servers via URL (containerization support) |
| **Authentication Discovery** | GitHub token > Logged-in user > BYOK configuration |
| **Model Discovery** | Query available models and their capabilities |

**Configuration:**
```typescript
// Node.js Example
const client = new CopilotClient({
  serverUrl: "http://localhost:8000",  // External server (optional)
  cliPath: "/usr/local/bin/copilot",   // Custom CLI path
  port: 3000,                           // Custom port
  auth: {
    github_token: process.env.GH_TOKEN,
    api_endpoint: "https://api.github.com"
  }
});
```

---

### 3.2 Session Layer (`CopilotSession`)

**Responsibilities:**
- Represent individual conversation threads with the agent
- Manage message history and streaming responses
- Handle tool definitions and invocation requests
- Emit typed events for application subscribers
- Manage workspace for infinite sessions (checkpoints, plans, output files)

**Key Capabilities:**

| Capability | Description |
|-----------|-------------|
| **Message Management** | Send prompts with file/image attachments; retrieve conversation history |
| **Streaming Responses** | Real-time event streaming with delta updates for response chunks |
| **Tool System** | Define custom tools; automatically generate JSON schemas; handle tool invocation |
| **Event Subscription** | Generic handlers for all events; typed handlers for specific event types |
| **Infinite Sessions** | Automatic context compaction with checkpoint management |
| **Workspace Access** | Access session workspace for file artifacts and checkpoints |
| **Session Metadata** | Track session creation time, message count, workspace path |

**Event System:**
The session emits a comprehensive set of events that applications can subscribe to:

```
Core Events:
├─ assistant.message              (Full response received)
├─ assistant.message.delta        (Streaming response chunk)
├─ session.idle                   (Ready for new input)
├─ session.error                  (Error occurred)
├─ tool.call.request              (Agent requesting tool execution)
├─ tool.call.response             (Tool execution result)
├─ tool.call.success/failure      (Tool outcome)
├─ user.input.request             (Agent requesting user input)
├─ permission.request             (Permission required for operation)
├─ checkpoint.created             (Infinite session checkpoint)
└─ [20+ specialized events]       (See session-events.ts for full list)
```

**Usage Pattern:**
```typescript
// Generic handler - receives all events
session.on((event) => {
  console.log("Event received:", event.type);
});

// Typed handler - receives specific events
session.on("assistant.message", (event) => {
  console.log("Response:", event.text);
});

// Send message with attachments
await session.send({
  prompt: "Analyze this code",
  attachments: [
    { type: "file", path: "./src/app.ts" },
    { type: "image", data: imageBuffer }
  ]
});
```

---

### 3.3 Protocol Layer (JSON-RPC)

**Transport Mechanism:**
- **Primary:** Stdio-based communication (default)
- **Secondary:** TCP sockets (for external servers or containerization)
- **Upgrade:** HTTP/WebSocket support planned

**Protocol Version:** v2 (defined in `sdk-protocol-version.json`)

**Implementation Details:**
- **Node.js:** Uses `vscode-jsonrpc` library
- **Python:** Custom JSON-RPC implementation in `jsonrpc.py`
- **Go:** Custom JSON-RPC2 implementation in `internal/jsonrpc2`
- **.NET:** Custom JSON-RPC implementation

**Request/Response Pattern:**
```json
// Request
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session/send",
  "params": {
    "sessionId": "sess-123",
    "prompt": "Hello"
  }
}

// Response
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": { "eventId": "evt-456" }
}

// Event (server-to-client)
{
  "jsonrpc": "2.0",
  "method": "session/event",
  "params": {
    "sessionId": "sess-123",
    "event": {
      "type": "assistant.message",
      "text": "Response..."
    }
  }
}
```

---

### 3.4 Tool System

**Architecture:**

```
┌──────────────────────────────────┐
│  Application Defines Tool        │
│  (with Zod/Pydantic schema)      │
└────────────┬─────────────────────┘
             │
             ▼
┌──────────────────────────────────┐
│  Tool Registration               │
│  - Auto schema generation        │
│  - Parameter validation          │
└────────────┬─────────────────────┘
             │
             ▼
┌──────────────────────────────────┐
│  Agent Discovers Tool via Schema │
└────────────┬─────────────────────┘
             │
             ▼
┌──────────────────────────────────┐
│  Tool Invocation Request         │
│  - Session emits tool.call       │
│  - App executes tool             │
└────────────┬─────────────────────┘
             │
             ▼
┌──────────────────────────────────┐
│  Tool Response Handling          │
│  - Success/Failure/Denial        │
│  - Post-tool hooks               │
└──────────────────────────────────┘
```

**Tool Definition Example:**
```typescript
// Node.js with Zod
const myTool = {
  name: "calculate",
  description: "Perform calculations",
  parameters: z.object({
    operation: z.enum(["add", "subtract"]),
    a: z.number(),
    b: z.number()
  })
};

session.defineTool(myTool, async (params) => {
  return params.a + params.b;
});
```

**Tool Result Types:**
- `success(data)` - Tool executed successfully
- `failure(error)` - Tool execution failed
- `denial(reason)` - Tool invocation denied by app
- `rejection(reason)` - Tool cannot be executed

---

### 3.5 Advanced Features Architecture

#### Infinite Sessions (Context Compaction)
```
┌─────────────────────────────────────┐
│  Session Workspace                  │
├─────────────────────────────────────┤
│  ├─ Latest Messages                  │
│  ├─ Checkpoints (compressed context) │
│  ├─ Plans & Artifacts                │
│  └─ File Changes                     │
└─────────────────────────────────────┘

When context fills:
  1. Create checkpoint
  2. Compress context to summary
  3. Continue with new context window
  4. Ensure continuous agent reasoning
```

#### Permission & User Input System
```
session.on("permission.request", async (event) => {
  const approved = await getUserApproval(event.operation);
  return approved ? "approved" : "denied";
});

session.on("user.input.request", async (event) => {
  const input = await getUserInput(event.prompt);
  return input;
});
```

#### Model Configuration
```typescript
// Per-session model selection
const session = await client.createSession({
  model: "gpt-4o",
  reasoningEffort: "high"  // low/medium/high/xhigh
});
```

---

## 4. Code Organization

### 4.1 Repository Structure

```
copilot-sdk/
│
├─ nodejs/                        TypeScript/Node.js SDK
│  ├─ src/
│  │  ├─ client.ts               (1,255 lines) Main CopilotClient
│  │  ├─ session.ts              (536 lines)   Session management
│  │  ├─ types.ts                (939 lines)   Type definitions
│  │  ├─ index.ts                (48 lines)    Public exports
│  │  └─ generated/
│  │     └─ session-events.ts    (12,275 lines) Auto-generated
│  ├─ test/                       Vitest test suite
│  ├─ examples/                   Usage examples
│  └─ package.json
│
├─ python/                        Python SDK
│  ├─ copilot/
│  │  ├─ client.py               (1,317 lines) Main CopilotClient
│  │  ├─ session.py              (510 lines)   Session management
│  │  ├─ types.py                (914 lines)   Type definitions
│  │  ├─ jsonrpc.py              (307 lines)   JSON-RPC protocol
│  │  ├─ tools.py                (212 lines)   Tool utilities
│  │  └─ generated/
│  │     └─ session_events.py    (41,184 lines) Auto-generated
│  ├─ tests/                      pytest suite
│  └─ pyproject.toml
│
├─ go/                            Go SDK
│  ├─ client.go                  (1,455 lines) Main CopilotClient
│  ├─ session.go                 (705 lines)   Session management
│  ├─ types.go                   (593 lines)   Type definitions
│  ├─ definetool.go              (132 lines)   Tool helpers
│  ├─ internal/
│  │  ├─ jsonrpc2/               JSON-RPC implementation
│  │  └─ e2e/                    End-to-end tests
│  └─ go.mod
│
├─ dotnet/                        .NET SDK
│  ├─ src/
│  │  ├─ Client.cs               (1,276 lines) Main CopilotClient
│  │  ├─ Session.cs              (637 lines)   Session management
│  │  ├─ Types.cs                (1,062 lines) Type definitions
│  │  └─ Generated/              Auto-generated types
│  ├─ test/                       xUnit tests
│  └─ *.csproj
│
├─ docs/                          Documentation
│  ├─ getting-started.md
│  └─ mcp.md
│
├─ test/                          Cross-SDK test infrastructure
│  ├─ harness/                   Shared test harness
│  └─ snapshots/                 Protocol snapshots
│
└─ CONTRIBUTING.md
```

### 4.2 Key Files by Language

| File | LOC | Purpose |
|------|-----|---------|
| `client.ts/py/go/cs` | ~1,200-1,500 | Main SDK entry point; process/connection management |
| `session.ts/py/go/cs` | ~500-700 | Session implementation; event routing; message handling |
| `types.ts/py/go/cs` | ~900-1,100 | Core type definitions; interfaces; enums |
| `generated/session-events.*` | ~400-41k | Auto-generated session event types (language-dependent) |

### 4.3 Code Generation Strategy

**Why Generated Code?**
- Ensure cross-language consistency in event types and protocol definitions
- Reduce manual maintenance burden
- Enable rapid protocol evolution

**Generation Targets:**
- Session event type definitions
- Model capability schemas
- TypeScript, Python, Go, C# outputs

**Process:**
```
Protocol Definition (shared)
         ↓
  Generation Scripts
  ├─ quicktype-core
  ├─ Python dataclass generators
  ├─ Go struct generators
  └─ C# class generators
         ↓
Language-Specific Generated Files
```

---

## 5. Technology Stack

### 5.1 Shared Technologies

| Technology | Purpose | Language |
|-----------|---------|----------|
| JSON-RPC 2.0 | RPC protocol for CLI communication | All |
| UUID | Session identification | All |
| JSON Schema | Tool parameter validation | All |
| Zod/Pydantic | Schema validation & inference | TS/Python |
| Async/Await | Concurrent operations | All |

### 5.2 Language-Specific Stack

**Node.js/TypeScript:**
- Framework: TypeScript 5.0+
- JSON-RPC: `vscode-jsonrpc` ^8.2.1
- Schema Validation: `zod` ^4.3.5
- Process Management: Node.js `child_process`
- Testing: Vitest 4.0+
- Linting: ESLint 9.0+, Prettier 3.4+
- Build: esbuild
- Requires: Node.js 18.0+

**Python:**
- Version: Python 3.9+
- Schema Validation: `pydantic` >=2.0
- Process Management: `asyncio`, `subprocess`
- Testing: `pytest`, `pytest-asyncio`
- Package Manager: `uv`
- Linting: `ruff`
- Date/Time: `python-dateutil` >=2.9.0.post0
- Build: `setuptools`, `pyproject.toml`

**Go:**
- Version: Go 1.24+
- JSON Handling: `github.com/google/jsonschema-go` ^0.4.2
- Process Management: `os/exec`
- Testing: Standard Go testing + internal e2e tests
- Linting: golangci-lint
- No external dependencies for core functionality

**.NET:**
- Version: .NET 8.0+
- Language: C# 11+
- Process Management: `System.Diagnostics`
- Testing: xUnit
- JSON Handling: Built-in `System.Text.Json`
- Serialization: `System.Text.Json`

---

## 6. Data Flow Diagrams

### 6.1 Typical Agent Execution Flow

```
┌─────────────────┐
│  Application    │
│  Sends Prompt   │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────────┐
│  Session.send({prompt, attachments}) │
└────────┬─────────────────────────────┘
         │ (JSON-RPC)
         ▼
┌──────────────────────────────────────┐
│  Copilot CLI                         │
│  - Route to LLM                      │
│  - LLM generates reasoning/response  │
└────────┬─────────────────────────────┘
         │ Events streamed back
         ▼
┌────────────────────────────────┐
│  event: assistant.message      │ ← Streamed via JSON-RPC
│         .delta (chunks)        │
│  or tool.call.request          │
└────────┬───────────────────────┘
         │
         ▼
┌────────────────────────────────┐
│  Application Event Handlers    │
│  ├─ Update UI                  │
│  ├─ Execute tools              │
│  └─ Request permissions        │
└────────┬───────────────────────┘
         │ Tool results back
         ▼
┌────────────────────────────────┐
│  Session.send(toolResult)      │
└────────┬───────────────────────┘
         │
         ▼
┌──────────────────────────────────────┐
│  Agent continues reasoning           │
└────────┬─────────────────────────────┘
         │
         ▼ (Repeat or finish)
┌────────────────────────────────┐
│  session.idle event emitted    │
│  (Ready for next message)      │
└────────────────────────────────┘
```

### 6.2 Tool Invocation Flow

```
1. Agent generates tool call
         │
         ▼
2. tool.call.request event emitted
         │
         ▼
3. Application handler receives:
   {
     toolName: "calculate",
     toolId: "tool-123",
     args: { a: 5, b: 3 }
   }
         │
         ▼
4. App executes tool function
         │
         ├─ Success ──→ session.sendToolResult(success)
         │
         ├─ Failure ──→ session.sendToolResult(failure)
         │
         └─ Denied  ──→ session.sendToolResult(denial)
         │
         ▼
5. Agent receives result
         │
         ▼
6. Continues reasoning or completes
```

### 6.3 Session Lifecycle

```
Client Created
    │
    ▼
Client.start()
    │ (Spawn CLI process, establish JSON-RPC)
    ▼
Session.create()
    │
    ├─ Generate UUID or use custom ID
    ├─ Create workspace directory
    └─ Initialize event system
    │
    ▼
Session.send(prompt)
    │ ├─ Enqueue or immediate delivery
    │ ├─ Stream events
    │ └─ Emit to subscribers
    │
    ▼
Session.destroy()
    │ (Optional: delete workspace)
    │
    ▼
Client.stop()
    │ (Kill CLI process, cleanup)
    ▼
Done
```

---

## 7. Authentication and Authorization

### 7.1 Authentication Flow

```
┌─────────────────────────────────────┐
│  CopilotClient Created              │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│  Authentication Priority:           │
│  1. GitHub Token (env/config)       │
│  2. Logged-in User (~/.config)      │
│  3. BYOK Configuration              │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│  Pass to CLI via:                   │
│  - Environment variables            │
│  - Config file                      │
│  - Command-line arguments           │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│  CLI Validates & Caches             │
│  - Check subscription status        │
│  - Verify API endpoint              │
└─────────────────────────────────────┘
```

### 7.2 Authorization Models

**Standard Model:**
- Requires active GitHub Copilot subscription
- Free tier available with request limits
- Each prompt counts toward quota

**BYOK (Bring Your Own Key):**
- Use personal API keys (OpenAI, Azure, Anthropic)
- No GitHub subscription required
- Subject to provider's rate limits

---

## 8. Limitations and Constraints

### 8.1 Licensing & Subscription Constraints

| Constraint | Impact | Workaround |
|-----------|--------|-----------|
| GitHub Copilot subscription required | Cannot use without active subscription (except free tier) | BYOK authentication |
| Free tier has request limits | Limited daily requests | Upgrade to premium |
| Per-prompt billing | Each interaction counts against quota | Batch prompts; reuse sessions |

### 8.2 Operational Constraints

| Constraint | Impact | Details |
|-----------|--------|---------|
| CLI dependency | Must install separate Copilot CLI | Not bundled with SDK |
| Single process per client | Resource overhead per client instance | Reuse client/sessions |
| Language support limited | Only Node.js, Python, Go, .NET official | Community SDKs exist |
| Transport limited | Stdio or TCP only | WebSocket support planned |

### 8.3 Feature Constraints

| Constraint | Impact | Workaround |
|-----------|--------|-----------|
| Tool schema serialization | Tool params must be JSON-serializable | Use primitives, avoid circular refs |
| Context window limit | Bounded by model limits (~100k tokens typical) | Infinite sessions with checkpoints |
| Single model per session | Cannot switch models mid-conversation | Create new session |
| Async-only APIs | No synchronous execution paths | Use async/await wrappers |
| No real-time co-editing | Cannot handle concurrent edits | Sequence operations |

### 8.4 Stability Constraints

| Constraint | Level | Note |
|-----------|-------|------|
| Technical Preview | High | Breaking changes possible without notice |
| Production Ready | Low | Recommended for dev/test only |
| Protocol Stability | Medium | v2 protocol may evolve |
| Error Recovery | Partial | Auto-restart helps; some errors cascade |

### 8.5 Integration Constraints

| Constraint | Implication |
|-----------|------------|
| MCP server support evolving | Limited HTTP remote server support; local servers fully supported |
| Generated code tight coupling | Breaking protocol changes require regeneration of all SDKs |
| Cross-language parity gaps | Minor differences may exist between language implementations |
| No plugin system | Fixed set of built-in tools; extensibility via custom tools only |

---

## 9. Performance Characteristics

### 9.1 Latency Profile

| Operation | Typical Latency | Notes |
|-----------|-----------------|-------|
| Client.start() | 1-3 seconds | CLI process spawn |
| Session.create() | 100-300ms | Workspace initialization |
| Session.send() | 2-30 seconds | Depends on LLM inference + tool execution |
| Event streaming | <100ms per chunk | Real-time streaming over JSON-RPC |
| Tool invocation | 100ms-many seconds | Depends on tool implementation |

### 9.2 Resource Usage

| Resource | Typical Usage |
|----------|---------------|
| Memory (CLI) | 50-150 MB per client |
| Memory (SDK) | 5-20 MB per SDK instance |
| Network | Minimal (local JSON-RPC) unless external server |
| Disk | Session checkpoints; workspace files |

### 9.3 Scalability Considerations

```
Single Machine:
- ~10 concurrent clients reasonable
- Each client = separate CLI process
- Memory and CPU scale linearly

Multi-Machine:
- Use external CLI server mode
- Multiple SDK clients → single CLI server
- Network latency: 50-200ms typical
```

---

## 10. Extension and Customization Points

### 10.1 Pluggable Components

```
┌─────────────────────────────────┐
│  Custom Application              │
├─────────────────────────────────┤
│
│  ├─ Custom Tools                 ← Define domain-specific tools
│  │   • Parameters (Zod/Pydantic)
│  │   • Handlers (async functions)
│  │   • Result types
│  │
│  ├─ Event Handlers               ← React to agent events
│  │   • permission.request
│  │   • user.input.request
│  │   • tool.call.request
│  │   • Generic handlers
│  │
│  ├─ System Messages              ← Customize agent behavior
│  │   • Override default system prompt
│  │   • Append custom instructions
│  │
│  ├─ Session Configuration        ← Per-session customization
│  │   • Model selection
│  │   • Reasoning effort
│  │   • Custom workspace path
│  │
│  └─ MCP Servers                  ← External tool providers
│      • Local filesystem servers
│      • Remote HTTP servers
│
└─────────────────────────────────┘
```

### 10.2 Extensibility Limitations

| Extension Point | Available | Limitation |
|-----------------|-----------|-----------|
| Custom tools | Yes | Parameters must be JSON-serializable |
| Event handlers | Yes | Handlers must be fast; long-running = timeout |
| System messages | Partial | Cannot fully replace; append/override only |
| Transport layer | Limited | Stdio/TCP only (unless forking SDK) |
| Protocol | No | Generated code; not directly extensible |
| Agent behavior | Limited | Via system messages and tools |

---

## 11. Development and Testing

### 11.1 Testing Strategy

**Unit Testing:**
- **Node.js:** Vitest framework
- **Python:** pytest + pytest-asyncio
- **Go:** Standard testing + e2e suite
- **.NET:** xUnit

**Integration Testing:**
- Cross-SDK test harness (Node.js-based)
- Snapshot testing for protocol compatibility
- CLI communication testing

**Test Coverage:**
- Client lifecycle
- Session management
- JSON-RPC message handling
- Tool invocation
- Event streaming
- Error scenarios

### 11.2 Development Workflow

```
1. Make code changes in one or more SDKs
2. Run per-language tests:
   - nodejs: npm test
   - python: pytest
   - go: go test ./...
   - dotnet: dotnet test
3. Run cross-SDK test harness
4. Regenerate protocol/event types if needed
5. Update snapshots for any breaking changes
6. Create commit with language-specific changes
```

### 11.3 CI/CD Pipeline

- GitHub Actions workflows
- Per-SDK test execution
- Protocol snapshot validation
- Dependency scanning
- Type checking for all languages

---

## 12. Deployment and Usage Patterns

### 12.1 Single Process Pattern (Most Common)

```typescript
// Create client, start, use, cleanup
const client = new CopilotClient();
await client.start();
const session = await client.createSession({model: "gpt-4o"});
await session.send({prompt: "..."});
await session.destroy();
await client.stop();
```

**Best For:** Standalone scripts, CLI tools, simple applications

### 12.2 Multi-Session Pattern

```typescript
// Single client, multiple concurrent sessions
const client = new CopilotClient();
await client.start();

const session1 = await client.createSession({model: "gpt-4o"});
const session2 = await client.createSession({model: "gpt-4o"});

// Handle multiple conversations in parallel
await Promise.all([
  session1.send({prompt: "Task 1"}),
  session2.send({prompt: "Task 2"})
]);

await client.stop();
```

**Best For:** Applications with multiple concurrent user sessions

### 12.3 Long-Lived Client Pattern

```typescript
// Client runs as long-lived service
const client = new CopilotClient();
await client.start();

// Reuse for many operations
for (const request of incomingRequests) {
  const session = await client.createSession({model: "gpt-4o"});
  await session.send({prompt: request.prompt});
  // Sessions cleaned up; client remains
}

// Eventually
await client.stop();
```

**Best For:** Web servers, long-running applications, chatbots

### 12.4 External Server Pattern (Containerized)

```yaml
# Docker Compose: shared CLI server
services:
  copilot-cli:
    image: ghcr.io/github/copilot-cli:latest
    ports:
      - "8000:8000"

  app1:
    image: my-app:latest
    environment:
      COPILOT_SERVER_URL: http://copilot-cli:8000

  app2:
    image: my-app:latest
    environment:
      COPILOT_SERVER_URL: http://copilot-cli:8000
```

**Best For:** Containerized deployments, microservices, multi-tenant systems

---

## 13. Security Considerations

### 13.1 Authentication Security

- GitHub tokens stored in environment variables
- Logged-in user credentials via OS secure storage
- BYOK keys managed by user application
- No credentials logged or cached insecurely

### 13.2 Network Security

- JSON-RPC over stdio (local, not network exposed)
- TCP mode for network (no built-in encryption; assume VPN/mTLS)
- External server connections should use HTTPS (future enhancement)
- No authentication between SDK and external CLI server (assumes trusted network)

### 13.3 Tool Invocation Security

- Permission handlers allow user approval before tool execution
- Custom tools under application control
- File operations bounded by workspace directory
- No arbitrary command execution by default

### 13.4 Data Privacy

- Session data stored locally in workspace directory
- No automatic telemetry (user controls via CLI)
- Prompts sent to Copilot API (respect GitHub privacy policy)
- Long-lived client should clean up sessions to avoid disk bloat

---

## 14. Comparison with Alternatives

### 14.1 Why Not Direct LLM APIs?

| Aspect | Copilot SDK | Direct LLM (OpenAI/Anthropic) |
|--------|------------|------|
| Agent Orchestration | Built-in (planning, tool use, iteration) | Manual (must implement) |
| GitHub Integration | Native (PR analysis, code context) | Manual integration |
| Tool Use | Automatic JSON schema, type validation | Manual schema management |
| Streaming | Event-based (typed events) | Token-by-token only |
| Agentic Reasoning | Advanced multi-step reasoning | Basic token generation |
| Complexity | Low (SDK handles orchestration) | High (build orchestration layer) |
| Cost | GitHub subscription OR BYOK | Per-token billing |

### 14.2 Why Not Direct CLI?

| Aspect | SDK | Direct CLI |
|--------|-----|-----------|
| Programmatic Control | Full API | Limited CLI interface |
| Language Support | Polyglot | Shell only |
| Type Safety | Strong types (Zod/Pydantic) | String-based |
| Error Handling | Structured | Text parsing required |
| Integration | Clean library | Process wrapping + parsing |
| Maintenance | Version-aligned | CLI version dependency |

---

## 15. Future Roadmap (Inferred)

Based on current code and issues:

### Planned/Proposed Enhancements

1. **MCP Server Support (Issue #36)**
   - Broader ecosystem of tools via Model Context Protocol
   - HTTP remote server support
   - Standardized tool discovery

2. **Transport Improvements**
   - WebSocket support for browser/client-side usage
   - HTTPS for external servers
   - Multiplexing over single connection

3. **Protocol Evolution**
   - Structured reasoning/planning output
   - Token usage tracking
   - Fine-grained streaming chunks

4. **Developer Experience**
   - Better error messages
   - Example applications
   - Debugging/logging tools

5. **Performance Optimizations**
   - Connection pooling
   - Session reuse patterns
   - Resource monitoring

---

## 16. Conclusion

### Summary

The **GitHub Copilot SDK** is a well-architected, polyglot framework for embedding AI agent capabilities into applications. It abstracts away CLI complexity while maintaining powerful, low-level control over agent behavior through a consistent event-driven model.

### Key Strengths

1. **Language Parity:** Consistent APIs across Node.js, Python, Go, and .NET
2. **Abstraction Level:** High enough to be simple; low enough to be powerful
3. **Event System:** Type-safe, comprehensive event handling
4. **Tool System:** Automatic schema generation; seamless integration
5. **Architecture:** Clean separation of concerns; extensible design
6. **Testing:** Robust test infrastructure across all SDKs

### Key Challenges

1. **CLI Dependency:** Requires separate Copilot CLI installation
2. **Preview Status:** Technical preview may have breaking changes
3. **Subscription Required:** Standard usage needs GitHub Copilot subscription (BYOK alternative)
4. **Generated Code:** Large generated files; tight protocol coupling
5. **Single Model Per Session:** No mid-conversation model switching

### Ideal Use Cases

✅ **Good Fit:**
- Building AI-powered agents for code/documentation tasks
- Embedding Copilot into IDEs or code editors
- Automating development workflows
- Creating multi-step agentic systems

❌ **Poor Fit:**
- General-purpose LLM chat applications (use OpenAI API directly)
- Offline/no-internet scenarios
- Sub-millisecond latency requirements
- Fully custom orchestration workflows

---

## 17. Competitive Landscape Analysis

### 17.1 Market Overview

The AI agent SDK and orchestration framework market has grown significantly, with multiple approaches and positioning strategies. The Copilot SDK occupies a unique niche: **a production-tested, polyglot agent runtime from a major platform company (GitHub) that abstracts CLI complexity while maintaining powerful agent control**.

### 17.2 Key Competitors & Alternatives

#### **Category 1: General-Purpose Agent Frameworks**

**LangChain** (Industry Leader)
- **Position:** The de facto standard for LLM application development
- **Architecture:** High-level abstraction + LangGraph (lower-level orchestration)
- **Language Support:** Python (primary), TypeScript (secondary)
- **Key Strength:** Broad model provider support, flexible composition, massive ecosystem
- **Key Weakness:** Steeper learning curve for complex workflows
- **Best For:** General-purpose LLM apps, prototyping, complex workflows
- **License:** MIT (open source)
- **vs. Copilot SDK:** LangChain is more general-purpose and provider-agnostic; Copilot SDK is GitHub-centric but production-proven

**LlamaIndex** (Specialized Competitor)
- **Position:** Specializes in document intelligence and RAG systems
- **Key Strength:** Best-in-class document parsing; LlamaParse for 90+ file types
- **Key Weakness:** More specialized; doesn't cover full agent orchestration range
- **Best For:** Document-heavy workflows, RAG pipelines, invoice/form processing
- **vs. Copilot SDK:** LlamaIndex focused on documents; Copilot SDK for code-centric tasks

**AutoGPT** (Open-Source Autonomous Agents)
- **Position:** Accessible autonomous agent platform with marketplace
- **Key Strength:** Community-driven, benchmarking framework, agent marketplace
- **Key Weakness:** Less optimized than specialized frameworks
- **Best For:** Autonomous agent experimentation, complex multi-step automation
- **vs. Copilot SDK:** AutoGPT more autonomous/exploratory; Copilot SDK more controlled/deterministic

**Dify** (No-Code/Low-Code Leader)
- **Position:** Visual workflow builder for AI apps (disrupting with no-code accessibility)
- **Key Strength:** Lowest barrier to entry; drag-and-drop workflows; 200K+ teams
- **Key Weakness:** Less flexible for complex custom logic
- **Best For:** Rapid prototyping, business automation, non-technical teams
- **vs. Copilot SDK:** Dify for no-code; Copilot SDK for programmatic/SDK-based control

---

#### **Category 2: Model-Specific or Managed APIs**

**Anthropic Claude SDK** (Direct Model Access)
- **Position:** Official SDK for Claude models with tool use
- **Key Strength:** Direct access to Anthropic's best-in-class models; computer use capability
- **Key Weakness:** No orchestration framework; vendor lock-in to Claude
- **Best For:** Projects specifically using Claude models
- **License:** Proprietary (API access required)
- **vs. Copilot SDK:** Claude SDK is lower-level; Copilot SDK adds orchestration/planning on top

**OpenAI Responses API** (Successor to Assistants)
- **Position:** Managed agent infrastructure from OpenAI (transitioning from Assistants)
- **Key Strength:** Fully managed execution; no operational overhead
- **Key Weakness:** Deprecating Assistants API (sunsetting Aug 26, 2026); vendor lock-in
- **Best For:** Quick OpenAI agent prototyping
- **License:** Proprietary (API access required)
- **vs. Copilot SDK:** OpenAI API is managed; Copilot SDK is self-contained CLI-based

**AWS Bedrock Agents** (Enterprise Multi-Agent)
- **Position:** AWS-managed multi-agent orchestration with guardrails
- **Key Strength:** Multi-agent collaboration, RAG, memory management, compliance guardrails
- **Key Weakness:** AWS vendor lock-in; complexity for simple cases
- **Best For:** Enterprise multi-agent workflows, AWS deployments
- **License:** Proprietary (AWS pricing)
- **vs. Copilot SDK:** Bedrock for enterprise multi-agent; Copilot SDK for developer-centric workflows

---

#### **Category 3: Frontend/JavaScript-First**

**Vercel AI SDK** (JavaScript/Next.js Optimized)
- **Position:** TypeScript toolkit emphasizing frontend AI features
- **Key Strength:** Excellent TypeScript DX; streaming primitives for frontend
- **Key Weakness:** Limited backend orchestration; more frontend-focused
- **Best For:** Next.js applications, rapid JavaScript prototyping
- **License:** Apache 2.0 (open source)
- **vs. Copilot SDK:** Vercel AI for frontend; Copilot SDK for backend agent logic

---

#### **Category 4: Model Provider Aggregation**

**Hugging Face Inference API** (Provider Aggregation)
- **Position:** Unified interface to 15+ inference providers
- **Key Strength:** Largest model selection; provider flexibility; cost optimization
- **Key Weakness:** Not an agent framework; requires external orchestration
- **Best For:** Provider-agnostic model selection and cost optimization
- **License:** Proprietary (HF platform)
- **vs. Copilot SDK:** HF Inference for model selection; Copilot SDK includes complete agent stack

---

#### **Category 5: Privacy/On-Premise**

**LocalAI** (Private, On-Premise)
- **Position:** OpenAI API-compatible local alternative for privacy-first deployments
- **Key Strength:** Complete privacy (on-premise); zero cloud costs; consumer hardware support
- **Key Weakness:** Requires local resources; limited to locally-runnable models
- **Best For:** Privacy-critical systems, offline deployments, development/testing
- **License:** MIT (open source)
- **vs. Copilot SDK:** LocalAI for privacy; Copilot SDK requires GitHub/cloud

---

### 17.3 Comprehensive Feature Comparison Matrix

| **Feature** | **Copilot SDK** | **LangChain** | **LlamaIndex** | **Claude SDK** | **Bedrock** | **Vercel AI** | **Dify** | **AutoGPT** | **LocalAI** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Multi-Language Support** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **Agent Orchestration** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Tool/Function Calling** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Streaming Support** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **Typed Event System** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ |
| **Built-in Integrations** | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **Self-Hosted/On-Premise** | ✗ | ✓ | ✓ | ✗ | ✗ | Partial | ✓ | ✓ | ✓✓✓ |
| **Code-First/Programmatic** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **No-Code Support** | ✗ | ✗ | ✗ | ✗ | Limited | ✗ | ✓✓✓ | Limited | ✗ |
| **License Type** | Proprietary | MIT | MIT | Proprietary | Proprietary | Apache 2.0 | AGPLv3 | MIT | MIT |
| **Maturity Level** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Model Provider Flexibility** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Managed Service** | ✓ (CLI) | ✗ | Partial | ✗ | ✓ | Partial | Partial | ✓ | ✗ |
| **GitHub-Native Integration** | ⭐⭐⭐⭐⭐ | ⭐ | ⭐ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |

---

### 17.4 Detailed Competitive Positioning

#### **Copilot SDK Unique Advantages**

1. **Production-Proven Agent Engine**
   - Same engine powering GitHub Copilot CLI
   - Battle-tested in production environments
   - vs. LangChain: LangChain is framework; Copilot SDK is proven runtime

2. **GitHub-Native Integration**
   - Direct access to GitHub Copilot models
   - Built for code-centric workflows
   - Seamless GitHub ecosystem integration
   - vs. All others: Only Copilot SDK has GitHub DNA

3. **Polyglot Support with Consistency**
   - Node.js, Python, Go, .NET with identical APIs
   - vs. LangChain: Python-first with TS as secondary
   - vs. Vercel AI: JavaScript-only
   - vs. LocalAI: REST API only

4. **Typed Event System**
   - Comprehensive, type-safe events
   - Automatic schema generation across languages
   - vs. LangChain: More ad-hoc callbacks
   - vs. OpenAI: Limited event types

5. **Streaming First Design**
   - Optimized for real-time response streaming
   - Delta updates for efficient UI rendering
   - vs. Many competitors: Streaming as afterthought

6. **No External Dependencies (CLI Bundled)**
   - Copilot CLI managed by SDK
   - Auto-start/restart/lifecycle
   - vs. LangChain: Requires external resource management
   - vs. Bedrock: No infrastructure overhead (locally)

#### **Copilot SDK Limitations vs. Competitors**

1. **Limited Model Provider Support**
   - Only Copilot models (GitHub subscription required)
   - vs. LangChain: 50+ model providers
   - vs. Vercel AI: 50+ via routing
   - vs. Dify: 50+ LLM integrations
   - **Workaround:** BYOK mode for Anthropic/OpenAI/Azure

2. **No Built-in Integrations**
   - Minimal pre-built tools/plugins
   - vs. LangChain: Extensive integrations (tools, chains, agents)
   - vs. LlamaIndex: Document parsing, vector DB integration
   - vs. Bedrock: AWS service ecosystem
   - **Workaround:** Define custom tools

3. **Early Stage/Preview Status**
   - Technical preview (breaking changes possible)
   - vs. LangChain/Vercel AI: Production-stable
   - vs. OpenAI/Bedrock: Enterprise-grade
   - **Risk:** May not be suitable for some enterprise use cases

4. **GitHub Subscription Dependency**
   - Requires GitHub Copilot subscription (or BYOK)
   - vs. LangChain: No subscription required
   - vs. LocalAI: Complete freedom
   - **Cost Factor:** Ongoing subscription expense

5. **Single Model Per Session**
   - Cannot switch models mid-conversation
   - vs. Many competitors: Multi-model support in same session
   - **Workaround:** Create new session

6. **CLI Process Overhead**
   - One CLI process per client
   - vs. LangChain: Pure library (no process)
   - vs. Bedrock: Managed service
   - **Scalability:** Resource usage scales with client count

---

### 17.5 Market Positioning Matrix

```
                          Developer Control
                                 ↑
                                 │
        ┌─────────────────────────┼─────────────────────────┐
        │                         │                         │
High    │                    LangChain                      │
        │                  (Flexible)          Copilot SDK  │
        │              LocalAI  │                (Powerful)│
        │            AutoGPT    │         Claude SDK        │
        │                       │                           │
Abstraction      ────────────────┼────────────────────────────
        │                       │                           │
        │               LlamaIndex                          │
        │                Vercel AI                          │
Low     │                  Dify                    Bedrock   │
        │            (No-Code)         (Enterprise Managed) │
        │                               OpenAI API          │
        └─────────────────────────┼─────────────────────────┘
                                   │
                           ← Open Source    Proprietary →
                                   
     Copilot SDK Position: High Control + Proprietary + Production-Proven
```

---

### 17.6 When to Choose Copilot SDK vs. Alternatives

#### **Choose Copilot SDK if:**

✅ **You need:**
- GitHub-integrated agent workflows (PRs, code analysis, etc.)
- Production-tested agent runtime with proven reliability
- Polyglot support (Node.js, Python, Go, .NET with consistent APIs)
- Type-safe event system for complex agent interactions
- Built-in streaming for real-time UI updates
- Powerful agentic reasoning from GitHub Copilot models

**Example Use Cases:**
- GitHub Copilot integration layer for applications
- Code generation and analysis agents
- Developer tool embedding
- AI-powered IDE extensions

---

#### **Choose LangChain if:**

✅ **You need:**
- Maximum flexibility with any LLM provider
- Largest ecosystem of pre-built chains/agents
- Best-in-class documentation and community
- No vendor lock-in
- Multi-model support in same workflow

**Example Use Cases:**
- General-purpose LLM applications
- Rapid prototyping with flexibility
- Complex multi-step workflows with custom logic

---

#### **Choose LlamaIndex if:**

✅ **You need:**
- Document intelligence and RAG specialization
- Enterprise document parsing (90+ file types)
- Structured data extraction
- Production RAG pipelines

**Example Use Cases:**
- Invoice/form processing
- Financial document analysis
- Large-scale document ingestion and retrieval

---

#### **Choose Dify if:**

✅ **You need:**
- No-code/low-code rapid development
- Visual workflow builder
- Non-technical team adoption
- Quick MVPs and prototyping

**Example Use Cases:**
- Business process automation
- Citizen developer workflows
- Rapid experimentation

---

#### **Choose Bedrock Agents if:**

✅ **You need:**
- Enterprise multi-agent orchestration
- AWS ecosystem integration
- Compliance and guardrails
- Managed infrastructure

**Example Use Cases:**
- Large-scale enterprise automation
- AWS-native deployments
- Multi-agent coordination

---

#### **Choose LocalAI if:**

✅ **You need:**
- Complete privacy and on-premise control
- Offline operation capability
- Zero cloud costs
- Consumer hardware deployment

**Example Use Cases:**
- Privacy-sensitive applications
- Offline-first systems
- Resource-constrained environments

---

### 17.7 Total Cost of Ownership (TCO) Comparison

#### **Per 1,000 AI Interactions (Estimated)**

| Solution | Model Cost | Infrastructure | Setup | Maintenance | **Total** |
|----------|-----------|-----------------|-------|-------------|----------|
| **Copilot SDK** | $50-200* | $0 (CLI local) | Low | Low | **$50-200** |
| **LangChain + OpenAI** | $100-500 | $0-100 | Low | Low-Med | **$100-600** |
| **LangChain + Anthropic** | $50-300 | $0-100 | Low | Low-Med | **$50-400** |
| **Bedrock Agents** | $100-400 | $200-500 | High | Med-High | **$300-900** |
| **Vercel AI + OpenAI** | $100-500 | $100-500 | Low | Low-Med | **$200-1000** |
| **Dify Cloud** | $50-200 | $100-200 (SaaS) | Very Low | Low | **$150-400** |
| **LocalAI** | $0 | $500-2000 (hardware) | High | Med-High | **$500-2000** |

*Copilot SDK cost varies: GitHub Copilot subscription (~$10-20/month) + BYOK key usage if configured

---

### 17.8 Evolution Trajectory

**Short-term (6-12 months):**
- LangChain: Consolidating dominance; expanding integrations
- Dify: Rapid growth in no-code space; enterprise push
- Copilot SDK: Expanding MCP server support; exiting preview
- Bedrock: Multi-agent capabilities maturing

**Medium-term (1-2 years):**
- Consolidation: Market will settle into 3-5 major players
- Specialization: Deeper focus on specific domains (documents, code, enterprise)
- Integration: Closer integration between frameworks and model providers
- Standards: MCP (Model Context Protocol) becoming standard tool ecosystem

**Long-term (2+ years):**
- Multi-agent becomes standard (not differentiator)
- Focus shifts to reliability, cost, and specific domain capabilities
- Copilot SDK potentially becomes industry standard for GitHub-integrated workflows
- Open-source alternatives (LangChain, LocalAI) strengthen

---

### 17.9 Conclusion: Copilot SDK Competitive Positioning

**Market Position:** Emerging specialist + Growing general-purpose contender

**Unique Value Proposition:**
- Only production-proven agent runtime from GitHub
- Code-centric AI capabilities (PRs, analysis, generation)
- Polyglot consistency (4 major languages)
- Powerful streaming and event system
- Lower operational overhead than alternatives

**Strategic Fit:**
- **Strong:** GitHub ecosystem, developer tools, code-centric AI
- **Growing:** General LLM applications, multi-step agents
- **Limited:** Non-code domains, privacy-first, unlimited model choice

**Competitive Trajectory:**
- Moving from niche (GitHub-only) to general-purpose (with BYOK)
- Early-stage maturity → Production-grade (exiting preview)
- Emerging as strong alternative to LangChain for code/GitHub workflows
- Unlikely to displace LangChain in general-purpose space (different positioning)
- Will own GitHub-integrated agent development category

---

---

## 18. Deep-Dive: LLM Integration Architecture

### 18.1 Overview: The Complete LLM Integration Flow

The Copilot SDK implements a sophisticated LLM integration architecture that sits between your application and the GitHub Copilot CLI. This section explains the complete journey of a prompt through the system, model configuration, reasoning effort control, and provider flexibility.

```
┌──────────────────────────────────────────────────────────────┐
│  Application Layer                                            │
│  (Node.js, Python, Go, .NET)                                 │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│  SDK Layer                                                     │
│  ├─ Session Creation (Model Selection)                       │
│  ├─ Message Preparation (Prompt + Attachments)              │
│  ├─ Provider Configuration (Standard/BYOK)                  │
│  └─ Event Streaming (Typed Events)                          │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
      JSON-RPC 2.0 Protocol
      (stdio or TCP transport)
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│  Copilot CLI Server                                           │
│  ├─ Session Management                                        │
│  ├─ Model Discovery & Selection                              │
│  ├─ Authentication (GitHub Copilot or BYOK)                │
│  ├─ Request Routing (to LLM Provider)                       │
│  └─ Response Processing & Event Emission                    │
└────────────────┬─────────────────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────────────────┐
│  LLM Provider Layer                                            │
│  ├─ GitHub Copilot API (Standard)                           │
│  │  └─ Backed by Claude/GPT models                          │
│  ├─ BYOK Providers (Bring Your Own Key)                     │
│  │  ├─ Anthropic Claude (direct API)                        │
│  │  ├─ OpenAI/Azure OpenAI (GPT models)                     │
│  │  └─ Other OpenAI-compatible endpoints                    │
│  └─ Model Context Protocol (MCP) Servers                    │
│      └─ Local/Remote tool providers                          │
└──────────────────────────────────────────────────────────────┘
```

---

### 18.2 Model Discovery and Selection

#### **Model Discovery API**

The SDK provides a `listModels()` method to discover available models and their capabilities:

```typescript
// Node.js Example
const client = new CopilotClient();
await client.start();

const models = await client.listModels();
// Returns: ModelInfo[]
models.forEach(model => {
  console.log(`Model: ${model.id} (${model.name})`);
  console.log(`  Vision: ${model.capabilities.supports.vision}`);
  console.log(`  Reasoning: ${model.capabilities.supports.reasoningEffort}`);
  console.log(`  Context: ${model.capabilities.limits.max_context_window_tokens} tokens`);
  console.log(`  Reasoning Effort Levels: ${model.supportedReasoningEfforts?.join(', ')}`);
});
```

#### **ModelInfo Structure**

```typescript
interface ModelInfo {
  // Unique identifier (e.g., "claude-sonnet-4.5", "gpt-4o")
  id: string;
  
  // Human-readable name
  name: string;
  
  // Capabilities and limits
  capabilities: {
    supports: {
      vision: boolean;
      reasoningEffort: boolean;
    };
    limits: {
      max_prompt_tokens?: number;
      max_context_window_tokens: number;
      vision?: {
        supported_media_types: string[];
        max_prompt_images: number;
        max_prompt_image_size: number;
      };
    };
  };
  
  // Policy state (enabled/disabled/unconfigured)
  policy?: ModelPolicy;
  
  // Billing multiplier
  billing?: ModelBilling;
  
  // Reasoning effort support
  supportedReasoningEfforts?: ("low" | "medium" | "high" | "xhigh")[];
  defaultReasoningEffort?: ReasoningEffort;
}
```

#### **Caching Strategy**

The SDK implements smart model caching with locking to prevent thundering herd:

```typescript
// Internal implementation (Node.js)
private modelsCache: ModelInfo[] | null = null;
private modelsCacheLock: Promise<void> = Promise.resolve();

async listModels(): Promise<ModelInfo[]> {
  // Wait for any in-flight cache operation
  await this.modelsCacheLock;
  
  // If cache exists, return immediately
  if (this.modelsCache !== null) {
    return [...this.modelsCache]; // Return copy to prevent mutation
  }
  
  // Create lock for this operation
  this.modelsCacheLock = new Promise((resolve) => {
    // Only one listModels request at a time
    (async () => {
      const result = await this.connection.sendRequest("models.list", {});
      this.modelsCache = result.models;
      resolve();
    })();
  });
  
  await this.modelsCacheLock;
  return [...this.modelsCache];
}
```

**Why Caching?**
- Model list is relatively stable (changes infrequently)
- Reduces CLI communication overhead
- Prevents multiple concurrent requests to list models
- Cache is cleared when authentication changes

---

### 18.3 Session Creation and Model Selection

#### **Session Creation Flow**

When you create a session, you specify the model and related LLM configuration:

```typescript
const session = await client.createSession({
  // LLM Configuration
  model: "claude-sonnet-4.5",           // Optional; CLI picks default if not specified
  reasoningEffort: "high",               // Optional; only for models that support it
  
  // Provider Configuration (BYOK)
  provider: {
    type: "anthropic",                   // or "openai", "azure"
    baseUrl: "https://api.anthropic.com",
    apiKey: process.env.ANTHROPIC_API_KEY
  },
  
  // Tool Definitions (for LLM function calling)
  tools: [
    {
      name: "get_weather",
      description: "Get weather for a location",
      parameters: z.object({
        location: z.string()
      }),
      handler: async (args) => ({ temp: 72 })
    }
  ],
  
  // System Message Customization
  systemMessage: {
    type: "override",  // or "append"
    content: "You are a code expert..."
  },
  
  // Streaming Configuration
  streaming: true,                       // Enable real-time response streaming
  
  // Context Management
  infiniteSessions: { enabled: true }   // Auto-compaction at context limits
});
```

#### **JSON-RPC Request Sent to CLI**

Under the hood, the SDK sends a `session.create` JSON-RPC request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session.create",
  "params": {
    "sessionId": "uuid-123",
    "model": "claude-sonnet-4.5",
    "reasoningEffort": "high",
    "tools": [
      {
        "name": "get_weather",
        "description": "Get weather for a location",
        "parameters": {
          "type": "object",
          "properties": {
            "location": { "type": "string" }
          },
          "required": ["location"]
        }
      }
    ],
    "systemMessage": {
      "type": "override",
      "content": "You are a code expert..."
    },
    "provider": {
      "type": "anthropic",
      "baseUrl": "https://api.anthropic.com",
      "apiKey": "sk-ant-..."
    },
    "streaming": true,
    "infiniteSessions": { "enabled": true }
  }
}
```

#### **CLI Processing**

The CLI server:
1. Validates the session configuration
2. Resolves the model (uses default if not specified)
3. Checks model capabilities against requested features (reasoning, vision, etc.)
4. Initializes provider authentication
5. Creates workspace directory for infinite sessions
6. Returns session ID and workspace path

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "sessionId": "uuid-123",
    "workspacePath": "/path/to/.copilot/sessions/uuid-123"
  }
}
```

---

### 18.4 Provider Configuration (BYOK - Bring Your Own Key)

#### **Standard Mode vs. BYOK**

**Standard Mode (No Provider Config):**
- Uses GitHub Copilot API authentication
- Requires GitHub Copilot subscription (or free tier)
- Requires GitHub token (`gh auth` or `GITHUB_TOKEN` env var)
- Access to Copilot's configured models (Claude, GPT, etc.)

```typescript
const session = await client.createSession({
  model: "claude-sonnet-4.5"  // Uses GitHub Copilot's default models
  // No provider: uses GitHub auth automatically
});
```

**BYOK Mode (Custom Provider):**
- Use your own API keys and endpoints
- Supports Anthropic, OpenAI, Azure OpenAI, and OpenAI-compatible endpoints
- No GitHub subscription required
- Full control over model selection and configuration

```typescript
const session = await client.createSession({
  provider: {
    type: "anthropic",
    baseUrl: "https://api.anthropic.com",
    apiKey: process.env.ANTHROPIC_API_KEY
  },
  model: "claude-opus-4" // Your own models
});
```

#### **ProviderConfig Structure**

```typescript
interface ProviderConfig {
  // Provider type
  type: "openai" | "azure" | "anthropic";
  
  // API format (OpenAI/Azure only)
  wireApi?: "completions" | "responses";
  
  // Base URL for API endpoint
  baseUrl: string;
  
  // Authentication: either apiKey OR bearerToken
  apiKey?: string;
  bearerToken?: string;
  
  // Azure-specific options
  azure?: {
    apiVersion?: string;  // Defaults to "2024-10-21"
  };
}
```

#### **Provider Routing Logic**

```
┌─ Determine Authentication ─┐
│                            │
├─ GitHub Token present? ──→ Use GitHub Copilot API
│  (gh auth or GITHUB_TOKEN) │
│                            │
├─ provider config? ────────→ Use Custom Provider
│  (config.provider)         │
│                            │
├─ Neither? ────────────────→ Try automatic detection
│  - Try gh CLI auth         │
│  - Fall back to default    │
│                            │
└────────────────────────────┘

For Custom Providers:
┌─ Construct API Request ─┐
│                         │
├─ Type: "openai"? ──────→ Use OpenAI API format
│  (GPT models)           │
│                         │
├─ Type: "azure"? ──────→ Use Azure OpenAI format
│  (GPT models via Azure)  │
│                         │
├─ Type: "anthropic"? ──→ Use Anthropic API format
│  (Claude models)        │
│                         │
├─ wireApi override? ───→ Use specified format
│  (for compatibility)     │
│                         │
└─────────────────────────┘
```

#### **Authentication Headers**

```
Standard GitHub Copilot:
  Authorization: Bearer <github-token>
  X-Copilot-Client-Version: <version>

BYOK with API Key:
  Authorization: Bearer <api-key>
  (or provider-specific header)

BYOK with Bearer Token:
  Authorization: Bearer <bearer-token>

Azure OpenAI:
  api-key: <api-key>
  (OR Authorization: Bearer <token> depending on auth method)
```

---

### 18.5 Reasoning Effort Control

#### **Reasoning Effort Configuration**

For models that support extended reasoning (like Claude models):

```typescript
type ReasoningEffort = "low" | "medium" | "high" | "xhigh";

const session = await client.createSession({
  model: "claude-opus-4",
  reasoningEffort: "high"
  // or "low", "medium", "xhigh"
});
```

#### **Reasoning Effort Capabilities**

Check which models support reasoning effort:

```typescript
const models = await client.listModels();

models.forEach(model => {
  if (model.capabilities.supports.reasoningEffort) {
    console.log(`${model.name}:`);
    console.log(`  Supported: ${model.supportedReasoningEfforts?.join(', ')}`);
    console.log(`  Default: ${model.defaultReasoningEffort}`);
  }
});

// Output example:
// claude-opus-4:
//   Supported: low,medium,high,xhigh
//   Default: high
```

#### **Reasoning Effort Effects**

| Level | Characteristics | Use Case |
|-------|-----------------|----------|
| **low** | Fast, minimal reasoning | Simple queries, brainstorming |
| **medium** | Balanced (default) | General-purpose tasks |
| **high** | More thorough analysis | Complex problem-solving |
| **xhigh** | Maximum reasoning depth | Very complex multi-step problems |

**Impact:**
- **Latency:** Increases with effort level (low < medium < high < xhigh)
- **Cost:** May increase with effort level (depends on provider)
- **Quality:** Generally improves with higher effort (better reasoning)
- **Token Usage:** Higher effort = more tokens consumed

#### **Implementation in Request**

```json
{
  "jsonrpc": "2.0",
  "method": "session.send",
  "params": {
    "sessionId": "uuid-123",
    "prompt": "Solve this complex optimization problem...",
    "reasoning_effort": "xhigh"
  }
}
```

**Events Emitted:**
```
assistant.reasoning           (Full reasoning block)
  └─ reasoningId: "reason-123"
  └─ content: "Let me think about this step by step..."

assistant.reasoning_delta     (Streaming reasoning chunks)
  └─ deltaContent: "First, I need to..."

assistant.message             (Final response)
  └─ content: "The answer is..."
```

---

### 18.6 Message Transmission and Streaming

#### **Message Sending**

```typescript
// Simple message
await session.send({
  prompt: "Explain this code"
});

// Message with attachments
await session.send({
  prompt: "Analyze this code",
  attachments: [
    { type: "file", path: "./src/index.ts" },
    { type: "image", data: imageBuffer }
  ],
  mode: "enqueue"  // or "immediate"
});
```

#### **JSON-RPC Request Format**

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "session.send",
  "params": {
    "sessionId": "uuid-123",
    "prompt": "Analyze this code",
    "attachments": [
      {
        "type": "file",
        "path": "./src/index.ts"
      },
      {
        "type": "image",
        "data": "base64-encoded-image-data"
      }
    ],
    "mode": "enqueue"
  }
}
```

#### **Streaming Response Flow**

When `streaming: true` in session config:

```
Client                           CLI                    LLM Provider
  │                             │                            │
  ├─ session.send() ───────────→ │                            │
  │                             ├─ Route to LLM ────────────→ │
  │                             │                            │
  │                             │ ← Token 1, Token 2, ... ── │
  │                             │                            │
  │← assistant.message_delta ── │ (streaming enabled)        │
  │   (content chunk 1)         │                            │
  │                             │                            │
  │← assistant.message_delta ── │                            │
  │   (content chunk 2)         │                            │
  │                             │                            │
  │← assistant.message_delta ── │                            │
  │   (content chunk 3)         │                            │
  │                             │                            │
  │← assistant.message ────────  │ (full response)           │
  │   (complete response)       │                            │
  │                             │                            │
  │← session.idle ──────────────│ (ready for next message)   │
  │                             │                            │
```

#### **Event Types During Streaming**

```typescript
// Streaming chunks
session.on("assistant.message_delta", (event) => {
  console.log("Chunk:", event.data.deltaContent);
  // Accumulate: fullResponse += event.data.deltaContent
});

// Reasoning (if reasoning_effort enabled)
session.on("assistant.reasoning", (event) => {
  console.log("Full reasoning:", event.data.content);
});

session.on("assistant.reasoning_delta", (event) => {
  console.log("Reasoning chunk:", event.data.deltaContent);
});

// Final message
session.on("assistant.message", (event) => {
  console.log("Complete response:", event.data.content);
});

// Session ready for next message
session.on("session.idle", (event) => {
  console.log("Session ready for next prompt");
});
```

#### **Delta Accumulation Pattern**

```typescript
let fullResponse = "";

session.on("assistant.message_delta", (event) => {
  fullResponse += event.data.deltaContent;
  // Update UI in real-time
  updateUIWithPartialResponse(fullResponse);
});

session.on("assistant.message", (event) => {
  // Final response available
  fullResponse = event.data.content; // Use final version
  console.log("Final:", fullResponse);
});
```

---

### 18.7 Token Management and Context Handling

#### **Token Limits**

Each model has token constraints:

```typescript
const model = await client.listModels()
  .then(m => m.find(m => m.id === "claude-opus-4"));

console.log(`Max prompt tokens: ${model.capabilities.limits.max_prompt_tokens}`);
console.log(`Context window: ${model.capabilities.limits.max_context_window_tokens}`);
```

#### **Context Compaction (Infinite Sessions)**

When context approaches limits, the SDK automatically compacts:

```typescript
const session = await client.createSession({
  infiniteSessions: {
    enabled: true,
    bufferExhaustionThreshold: 0.95  // Compact at 95% capacity
  }
});

// Workspace structure:
// .copilot/sessions/<sessionId>/
//   ├─ checkpoints/           (Compressed context snapshots)
//   │  ├─ checkpoint_1.md
//   │  ├─ checkpoint_2.md
//   │  └─ ...
//   ├─ plan.md                (Current plan/reasoning)
//   ├─ files/                 (Generated files)
//   │  ├─ output.txt
//   │  └─ ...
//   └─ messages.log           (Message history)
```

#### **Context Truncation Events**

```typescript
session.on("session.context_truncation", (event) => {
  console.log(`Truncated ${event.data.tokensRemovedDuringTruncation} tokens`);
  console.log(`Kept: ${event.data.keptTokens} tokens`);
  console.log(`Reason: ${event.data.truncationReason}`);
});
```

**Truncation Reasons:**
- `context_window_overflow` - Hit context limit
- `budget_exhaustion` - Hit buffer threshold
- `manual_compaction` - User-initiated

---

### 18.8 Tool Integration with LLM

#### **Tool Definition and Registration**

```typescript
const weatherTool = defineTool(
  {
    name: "get_weather",
    description: "Get weather for a location",
    parameters: z.object({
      location: z.string().describe("City name"),
      units: z.enum(["celsius", "fahrenheit"]).optional()
    })
  },
  async (params) => {
    // Your implementation
    return { temp: 72, condition: "sunny" };
  }
);

const session = await client.createSession({
  tools: [weatherTool]
});
```

#### **JSON Schema Auto-Generation**

Zod/Pydantic schemas are automatically converted to JSON Schema:

```typescript
// Zod definition
z.object({
  location: z.string().describe("City name"),
  units: z.enum(["celsius", "fahrenheit"]).optional(),
  precision: z.number().min(0).max(2)
})

// Converted to JSON Schema
{
  "type": "object",
  "properties": {
    "location": {
      "type": "string",
      "description": "City name"
    },
    "units": {
      "type": "string",
      "enum": ["celsius", "fahrenheit"]
    },
    "precision": {
      "type": "number",
      "minimum": 0,
      "maximum": 2
    }
  },
  "required": ["location"]
}
```

#### **Tool Invocation Flow**

```
1. LLM decides to use tool
         ↓
2. tool.call.request event emitted
   {
     toolName: "get_weather",
     toolId: "call-123",
     args: { location: "San Francisco" }
   }
         ↓
3. Application handler receives request
         ↓
4. Execute tool or handle specially
   - Success: sendToolResult(success, { temp: 72 })
   - Failure: sendToolResult(failure, error)
   - Denial:  sendToolResult(denial, reason)
         ↓
5. LLM receives result
         ↓
6. Continues reasoning or completes
```

#### **Tool Result Handling**

```typescript
session.on("tool.call.request", async (event) => {
  const { toolName, toolId, args } = event.data;
  
  try {
    if (toolName === "get_weather") {
      const result = await getWeatherForLocation(args.location);
      await session.sendToolResult(toolId, {
        type: "success",
        data: result
      });
    }
  } catch (error) {
    await session.sendToolResult(toolId, {
      type: "failure",
      error: error.message
    });
  }
});
```

---

### 18.9 Error Handling and Resilience

#### **Error Context Tracking**

```typescript
session.on("session.error", (event) => {
  const error = event.data;
  
  console.log(`Error: ${error.errorMessage}`);
  console.log(`Context: ${error.errorContext}`); // "model_call" | "tool_execution" | "system" | "user_input"
  console.log(`Code: ${error.errorCode}`);
  
  // Handle based on context
  switch (error.errorContext) {
    case "model_call":
      // LLM API error
      console.log("Issue with LLM provider");
      break;
    case "tool_execution":
      // Tool execution failed
      console.log("Tool failed to execute");
      break;
  }
});
```

#### **Common Error Scenarios**

| Error | Cause | Recovery |
|-------|-------|----------|
| **authentication_failed** | Invalid/expired auth token | Refresh token, check credentials |
| **model_not_found** | Model doesn't exist or unavailable | Use listModels() to find available |
| **rate_limited** | Too many requests | Implement exponential backoff |
| **context_length_exceeded** | Input exceeds model limits | Reduce input or use infinite sessions |
| **provider_unreachable** | BYOK provider API unavailable | Check network, validate endpoint |
| **tool_execution_timeout** | Tool took too long | Increase timeout or optimize tool |

#### **Automatic Retry Strategy**

The CLI implements exponential backoff for transient errors:

```
Attempt 1: Immediate
Attempt 2: Wait 100ms
Attempt 3: Wait 200ms (up to 5 retries)
Attempt 4: Wait 400ms
Attempt 5: Wait 800ms
Then: Fail with error
```

Retryable errors:
- Network timeouts
- Temporary provider unavailability (5xx)
- Rate limiting (429)

Non-retryable errors:
- Authentication failures (401)
- Invalid model (404)
- Malformed requests (400)

---

### 18.10 Model Switching and Resumption

#### **Model Selection Strategy**

```
Session Creation:
  1. If config.model specified → Use that model
  2. Else if provider specified → Use provider's default
  3. Else → Use GitHub Copilot's default model
  
Resumption:
  1. Resume with same model as original session
  2. Can override reasoningEffort on resume
  3. Cannot change model mid-session (create new session instead)
```

#### **Session Resumption with Updated Config**

```typescript
// Original session
const session1 = await client.createSession({
  model: "claude-sonnet-4.5",
  reasoningEffort: "medium"
});

// Later: resume and change reasoning effort
const session2 = await client.resumeSession(session1.sessionId, {
  reasoningEffort: "high"  // Can change this
  // model stays the same (set at creation)
});
```

**Why no mid-session model switching?**
- Different models have different capabilities
- Context interpretation varies per model
- Would break agentic continuity
- Message history is model-specific

---

### 18.11 Vision Support and Attachments

#### **Vision Capabilities**

Check if a model supports images:

```typescript
const model = await client.listModels()
  .then(m => m.find(m => m.id === "claude-opus-4"));

if (model.capabilities.supports.vision) {
  const limits = model.capabilities.limits.vision;
  console.log(`Max images: ${limits.max_prompt_images}`);
  console.log(`Max image size: ${limits.max_prompt_image_size} bytes`);
  console.log(`Supported types: ${limits.supported_media_types.join(', ')}`);
}
```

#### **Sending Images**

```typescript
await session.send({
  prompt: "Analyze this image",
  attachments: [
    {
      type: "image",
      data: imageBuffer // PNG, JPEG, GIF, WebP
    }
  ]
});
```

---

### 18.12 Performance Characteristics

#### **Latency Profile for LLM Requests**

| Operation | Latency | Notes |
|-----------|---------|-------|
| **session.create** | 100-300ms | Model validation, workspace setup |
| **First token (streaming)** | 500ms-5s | Depends on model, reasoning effort, request complexity |
| **Token generation** | 50-200ms per token | Variable; higher with xhigh reasoning |
| **Tool execution** | Variable | Depends on tool implementation |
| **Tool result processing** | 100-500ms | LLM processes result |
| **session.idle event** | 1-30s | Total response time |

#### **Typical Full Conversation Latency**

```
Simple prompt (no tools):
  Initial: 2-5 seconds
  Per follow-up: 1-3 seconds

Complex prompt (reasoning_effort: high):
  Initial: 5-15 seconds
  Per follow-up: 3-10 seconds

With tool calls:
  Initial: 3-8 seconds
  Per tool round: 2-5 seconds
  Multiple rounds: Can take minutes
```

#### **Token Consumption Estimates**

```
Typical conversational exchanges:
  User prompt: 100-500 tokens
  Assistant response: 200-1000 tokens
  Context overhead: 200-500 tokens

With reasoning (xhigh):
  Reasoning tokens: 500-5000+ tokens
  Actual response: Additional 100-500 tokens
  Total: 3-10x normal cost

Tool calling:
  Tool call overhead: 50-200 tokens
  Tool result context: 100-500 tokens per tool call
  Per round: 150-700 tokens additional
```

---

### 18.13 Advanced: Direct CLI Protocol Integration

#### **For Developers Building on Top of Copilot SDK**

If you're extending the SDK, understanding the CLI protocol is valuable:

**Protocol Version Check:**
```typescript
const status = await client.getStatus();
console.log(`CLI Version: ${status.version}`);
console.log(`Protocol Version: ${status.protocolVersion}`);
```

**Raw Message Connection:**
```typescript
// Direct JSON-RPC access (for advanced use cases)
const response = await connection.sendRequest("custom.method", {
  param: "value"
});
```

**Event Stream Monitoring:**
```typescript
// Listen to raw JSON-RPC notifications
connection.onNotification((method, params) => {
  if (method === "session/event") {
    const { sessionId, event } = params;
    console.log(`Raw event: ${event.type}`);
  }
});
```

---

### 18.14 LLM Integration Best Practices

#### **1. Model Selection**

```typescript
// ✅ Good: Check capabilities before use
const models = await client.listModels();
const modelForVision = models.find(m => m.capabilities.supports.vision);
if (modelForVision) {
  const session = await client.createSession({ model: modelForVision.id });
}

// ❌ Avoid: Assuming model capabilities
await client.createSession({ model: "some-model" });
// Then later trying to use features it doesn't support
```

#### **2. Reasoning Effort**

```typescript
// ✅ Good: Match reasoning effort to complexity
const models = await client.listModels();
const model = models.find(m => m.id === "claude-opus-4");

if (isComplexProblem) {
  await client.createSession({
    model: model.id,
    reasoningEffort: "high"
  });
} else {
  // Save tokens for simple queries
  await client.createSession({
    model: model.id,
    reasoningEffort: "low"
  });
}
```

#### **3. Context Management**

```typescript
// ✅ Good: Enable infinite sessions for long conversations
const session = await client.createSession({
  infiniteSessions: {
    enabled: true,
    bufferExhaustionThreshold: 0.85  // Compact early
  }
});

// ✅ Good: Listen for truncation events
session.on("session.context_truncation", (event) => {
  console.log(`Context compacted. Tokens removed: ${event.data.tokensRemovedDuringTruncation}`);
});

// ❌ Avoid: Ignoring context limits
// Sessions will fail if context exceeds limits without infinite sessions
```

#### **4. Tool Definitions**

```typescript
// ✅ Good: Precise parameter definitions
const tool = defineTool({
  name: "search_database",
  description: "Search the product database",
  parameters: z.object({
    query: z.string().describe("Search query"),
    limit: z.number().int().min(1).max(100).default(10),
    includeArchived: z.boolean().optional()
  })
}, handler);

// ❌ Avoid: Vague or overly complex tools
const tool = defineTool({
  name: "do_something",
  description: "Do something",
  parameters: z.object({ anything: z.any() })
}, handler);
```

#### **5. Error Handling**

```typescript
// ✅ Good: Comprehensive error handling
session.on("session.error", async (event) => {
  if (event.data.errorContext === "model_call") {
    console.error("LLM API error:", event.data.errorMessage);
    // Handle gracefully
  }
});

session.on("tool.call.request", async (event) => {
  try {
    const result = await executeTool(event.data);
    await session.sendToolResult(event.data.toolId, { type: "success", data: result });
  } catch (error) {
    await session.sendToolResult(event.data.toolId, { type: "failure", error: error.message });
  }
});
```

#### **6. Provider Configuration**

```typescript
// ✅ Good: Secure credential handling
const session = await client.createSession({
  provider: {
    type: "anthropic",
    baseUrl: "https://api.anthropic.com",
    apiKey: process.env.ANTHROPIC_API_KEY  // From env, never hardcode
  }
});

// ✅ Good: Validate configuration
if (!process.env.ANTHROPIC_API_KEY) {
  throw new Error("ANTHROPIC_API_KEY not set");
}

// ❌ Avoid: Hardcoding credentials
provider: { apiKey: "sk-ant-abc123..." }
```

---

**Generated:** February 3, 2026  
**Repository:** github.com/anomalyco/copilot-sdk  
**SDK Versions Analyzed:** Node.js v0.1.8, Python v0.1.0, Go, .NET (latest)
