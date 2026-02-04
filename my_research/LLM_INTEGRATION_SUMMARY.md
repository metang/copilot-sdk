# LLM Integration Architecture - Deep Dive Summary

**Document Location:** `my_research/architecture.md` (Section 18)  
**Total Size:** 2,526 lines (1,091 new lines added)  
**Commit:** d69d90f

## Overview

This comprehensive deep-dive explains how the Copilot SDK integrates with Language Models, covering the complete request/response flow from application code to LLM providers.

## Key Topics Covered

### 1. **Complete Integration Flow** (Architecture Diagram)
- Application → SDK Layer → JSON-RPC Protocol → CLI Server → LLM Provider
- Visual flow showing all layers and responsibilities

### 2. **Model Discovery and Selection**
- listModels() API returns ModelInfo[] with full capabilities
- Smart caching strategy with locking to prevent thundering herd
- Automatic cache clearing on authentication changes
- Model capabilities: vision, reasoning effort, context limits

### 3. **Session Creation and Model Selection**
- Detailed SessionConfig structure for LLM configuration
- JSON-RPC session.create request format and parameters
- CLI processing pipeline
- Model validation and provider initialization

### 4. **Provider Configuration (BYOK)**

Two Modes:
- **Standard Mode:** Uses GitHub Copilot API (requires subscription)
- **BYOK Mode:** Bring Your Own Key (Anthropic, OpenAI, Azure OpenAI)

Provider types:
- "openai" | "azure" | "anthropic"
- Wire API format: "completions" | "responses"
- Base URL and authentication options

### 5. **Reasoning Effort Control**

Four Levels:
- low - Fast, minimal reasoning
- medium - Balanced (default)
- high - More thorough analysis
- xhigh - Maximum depth

### 6. **Message Transmission and Streaming**

- Streaming response chunks via assistant.message_delta events
- Extended reasoning via assistant.reasoning events
- Delta accumulation pattern for UI updates
- Session.idle event when ready for next message

### 7. **Token Management and Context Handling**

- Token limits per model
- Infinite sessions with automatic context compaction
- Workspace structure: checkpoints, plans, files
- Truncation events for monitoring

### 8. **Tool Integration with LLM**

- JSON Schema auto-generation from Zod/Pydantic
- Tool invocation flow and result handling
- Result types: success, failure, denial

### 9. **Error Handling and Resilience**

- Error context tracking (model_call, tool_execution, system, user_input)
- Automatic retry strategy with exponential backoff
- Retryable vs non-retryable errors

### 10. **Best Practices**

- Model selection and capability checking
- Reasoning effort matching to complexity
- Context management for long conversations
- Precise tool definitions
- Comprehensive error handling
- Secure credential management

---

## Quick Reference: Common Patterns

### Pattern 1: Basic Messaging
```typescript
const session = await client.createSession({ model: "claude-opus-4" });
await session.send({ prompt: "Your prompt here" });
```

### Pattern 2: Streaming Responses
```typescript
session.on("assistant.message_delta", (event) => {
  process.stdout.write(event.data.deltaContent);
});
```

### Pattern 3: Tool Integration
```typescript
session.on("tool.call.request", async (event) => {
  const result = await executeTool(event.data.toolName, event.data.args);
  await session.sendToolResult(event.data.toolId, { 
    type: "success", 
    data: result 
  });
});
```

### Pattern 4: BYOK Configuration
```typescript
const session = await client.createSession({
  provider: {
    type: "anthropic",
    baseUrl: "https://api.anthropic.com",
    apiKey: process.env.ANTHROPIC_API_KEY
  },
  model: "claude-opus-4"
});
```

### Pattern 5: Reasoning with Streaming
```typescript
const session = await client.createSession({
  model: "claude-opus-4",
  reasoningEffort: "high",
  streaming: true
});

session.on("assistant.reasoning_delta", (event) => {
  console.log("Reasoning:", event.data.deltaContent);
});
```

---

**Last Updated:** February 3, 2026
