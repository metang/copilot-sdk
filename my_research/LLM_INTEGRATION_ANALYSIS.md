# GitHub Copilot SDK: Complete LLM Integration Architecture Analysis

## Executive Summary

The GitHub Copilot SDK implements a sophisticated multi-layer architecture for LLM integration that decouples application code from direct LLM provider interactions. The SDK communicates exclusively with the Copilot CLI server via JSON-RPC, which in turn manages all LLM provider interactions.

## Key Findings

### 1. Architecture Layers

**User Application**
    ↓
**SDK Client (CopilotClient)** - JSON-RPC communication
    ↓
**Copilot CLI Server** - LLM and tool orchestration
    ↓
**LLM Providers** - OpenAI, Anthropic, Azure, Ollama, etc.

### 2. LLM Connection Methods

The SDK connects to LLMs through:

1. **Copilot CLI (Default)**
   - SDK spawns CLI process automatically
   - Can also connect to external CLI server
   - Transport: TCP (default) or stdio pipes

2. **Provider Configuration (BYOK)**
   - Type: "openai" | "azure" | "anthropic"
   - baseUrl: API endpoint
   - apiKey: Authentication
   - bearerToken: Alternative auth

### 3. Model Discovery

```typescript
async listModels(): Promise<ModelInfo[]>
// Returns: Model ID, capabilities, limits, reasoning effort support
// Cached after first call, cleared on disconnect
```

Models include:
- Capabilities (vision, reasoning effort support)
- Context limits (max tokens)
- Policy state (enabled/disabled)
- Reasoning effort levels ("low" | "medium" | "high" | "xhigh")

### 4. Authentication Flow

Priority order:
1. Explicit GitHub token (`githubToken` option)
2. Environment variable (`COPILOT_SDK_AUTH_TOKEN`)
3. Logged-in user (gh CLI, OAuth stored)
4. BYOK provider auth (API key/token)

### 5. Session Lifecycle

```
createSession({
    model: "gpt-4",
    reasoningEffort: "high",
    streaming: true,
    infiniteSessions: { enabled: true },
    provider?: ProviderConfig,
    tools?: Tool[],
    systemMessage?: SystemMessageConfig
})
    ↓
Session created via RPC
    ↓
send({ prompt: "..." }) → Returns immediately
    ↓
Listen for events:
  - assistant.message_delta (streaming chunks)
  - assistant.reasoning_delta (extended thinking)
  - tool.execution_start/complete
  - session.idle (completion)
    ↓
destroy() → Cleanup
```

### 6. Streaming Implementation

When `streaming: true`:
- `assistant.message_delta` events sent with `deltaContent`
- `assistant.reasoning_delta` for reasoning/chain-of-thought
- `assistant.message` sent with complete content at end
- Clients accumulate deltas to build full response

### 7. Tool Integration

LLM can invoke tools via RPC request:

```
LLM decides to use tool
    ↓
CLI sends RPC: tool.call {
    sessionId, toolCallId, toolName, arguments
}
    ↓
SDK looks up handler, executes, catches errors
    ↓
SDK responds with ToolResultObject {
    textResultForLlm, resultType, error?, toolTelemetry?
}
    ↓
CLI incorporates result, continues LLM interaction
```

### 8. Model Configuration Options

**Reasoning Effort**
- "low" | "medium" | "high" | "xhigh"
- Only for models with `capabilities.supports.reasoningEffort = true`
- Affects cost and processing time

**System Message**
- Append mode (default): SDK guardrails + custom content
- Replace mode: Full control, removes security guardrails

**Streaming**
- Enable real-time response chunks
- Works with both message and reasoning content

**Infinite Sessions**
- Auto-compacting context (background at 80%, blocking at 95%)
- Persistent workspace with checkpoints and files
- Automatic message summarization

### 9. Context Management

**Automatic Compaction**:
- Tracks token usage via `assistant.usage` events
- Events: `session.compaction_start`, `session.compaction_complete`
- Trades small token cost (summary) for large savings
- Emits `session.truncation` for message removal events

**Token Tracking**:
- `inputTokens`, `outputTokens`, `cacheReadTokens`, `cacheWriteTokens`
- Cost calculation included
- Quota information with remaining percentage

### 10. Error Handling

**Tool Errors**:
- Caught and wrapped in ToolResultObject
- Error details hidden from LLM for security
- Returns `resultType: "failure"`

**Session Errors**:
- Emitted as `session.error` events
- Caught in `sendAndWait()` and rethrown

**Cleanup Errors**:
- Retry logic (3 attempts, exponential backoff)
- Returns array of errors from `client.stop()`

**Hook/Permission/UserInput Errors**:
- Gracefully degraded to safe defaults
- Hooks: continue without hook
- Permissions: deny by default
- User input: throw error

### 11. Rate Limiting & Quota

**Quota Information** in `assistant.usage`:
- Remaining percentage
- Overage information
- Reset dates
- Entitlement tracking

**No SDK-level rate limiting** - handled by CLI and provider

### 12. Provider Support Matrix

| Provider | Type | Auth | Wire API | Notes |
|----------|------|------|----------|-------|
| OpenAI | "openai" | apiKey | "completions" | Standard ChatCompletion |
| Azure OpenAI | "azure" | apiKey | Custom | API versioning support |
| Anthropic | "anthropic" | apiKey | Distinct | Native Claude support |
| Ollama | "openai" | None | "completions" | Local inference |
| Custom | "openai" | API key/bearer | "completions" | Any OpenAI-compatible API |

### 13. Permission System

Types: `"shell"` | `"write"` | `"mcp"` | `"read"` | `"url"`

Handler can:
- Return: "approved" | "denied-by-rules" | "denied-..." | "denied-interactively-by-user"
- Default (no handler): Deny

### 14. User Input System

`ask_user` tool enables agent to ask user questions:

```typescript
onUserInputRequest: async (request) => {
    return {
        answer: "User's response",
        wasFreeform: true/false
    }
}
```

### 15. Hook System

Lifecycle events:
- `onPreToolUse` - Can allow/deny/modify tool arguments
- `onPostToolUse` - Can modify results
- `onUserPromptSubmitted` - Can modify prompt
- `onSessionStart` - Initialization
- `onSessionEnd` - Cleanup
- `onErrorOccurred` - Error handling strategy

### 16. MCP Integration

MCP (Model Context Protocol) servers provide pre-built tools:

```typescript
mcpServers: {
    github: {
        type: "http",
        url: "https://...",
        tools: ["*"], // or specific tool names
    }
}
```

### 17. Protocol Version Management

- SDK and CLI must have matching protocol version
- Verified on connection via `ping()` RPC
- Version from `sdk-protocol-version.json`

### 18. Connection States

`ConnectionState = "disconnected" | "connecting" | "connected" | "error"`

Transitions:
- Constructor: "disconnected"
- start(): "disconnected" → "connecting" → "connected"
- Error during start: "connecting" → "error"
- Auto-restart on connection loss

### 19. JSON-RPC Message Types

**Requests** (expect response):
- session.create, session.resume, session.send, session.destroy
- models.list, auth.getStatus, status.get, ping
- tool.call (server requests tool execution)
- permission.request, userInput.request, hooks.invoke

**Notifications** (one-way):
- session.event (streaming session events)

### 20. Complete Message Flow Example

```
1. Client: session.create { model: "gpt-4", tools: [...] }
2. Server: { sessionId: "..." }
3. Client: session.send { sessionId, prompt: "What is 2+2?" }
4. Server: { messageId: "..." } (returns immediately)
5. Server ⇒ Client: session.event { assistant.message_delta: "4" }
6. Server ⇒ Client: session.event { session.idle: {} }
7. Client listens to all events via on() handler
8. If LLM calls tool:
   a. Server ⇒ Client: tool.call RPC request
   b. Client executes handler, returns result
   c. Client ⇒ Server: tool.call RPC response
   d. Server continues LLM processing
9. Final: assistant.message, assistant.usage, session.idle
```

## Implementation Details by File

### client.ts (1256 lines)
- CopilotClient class: Connection management, session lifecycle
- CLI spawn/connect logic
- JSON-RPC message handlers
- Tool call execution
- Permission/hook request handling
- Model caching with promise-based locking
- Graceful shutdown with retry logic

### session.ts (537 lines)
- CopilotSession class: Conversation wrapper
- Message sending (blocking/non-blocking)
- Event subscription (typed and wildcard)
- Tool/permission/ho
