# @egain/ai-agent-sdk

TypeScript-first SDK for eGain's AI Agent platform with WebSocket communication, automatic reconnection, and comprehensive message handling.

**Current release:** v0.7.1

[![npm version](https://img.shields.io/npm/v/@egain/ai-agent-sdk.svg)](https://www.npmjs.com/package/@egain/ai-agent-sdk)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue.svg)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Features

- 🔌 **WebSocket Communication** - Real-time bidirectional messaging with auto-reconnection
- 📬 **Message Queuing** - Automatic queuing when offline, flush on reconnect
- 🔐 **Multiple Auth Strategies** - Pre-Auth, Anonymous, PKCE, Client Credentials
- 🎯 **Type-Safe Events** - Full TypeScript support with strongly-typed events
- 📝 **Transcript Management** - Built-in conversation history with filtering
- 🧠 **In-memory user context** - `setContext()` / `getContext()` on the current `AiAgent` instance; survives reconnect on the same instance, not browser reload (pass `initialize({ context })` again)
- 🛡️ **Error Handling** - Comprehensive typed errors that protect your app
- 🌐 **Universal** - Works in Browser and Node.js
- 🏢 **Portal initialization** - Contact center REST pipeline (portals, agents, profiles) before WebSocket `connect()`
- 🔌 **Platform connectors** - Legacy CC connector scripts (`HookContract` / `PlatformComponentService`) or agent-assist via `@egain/connector-client-sdk` when `platform` and `integrationId` are in `initParams`
- 🎭 **Data masking** - Department chat patterns when enabled in agent config; masks outbound customer messages and `maskContent()` for UI/escalation
- 🔑 **Client actions** - Mid-chat PKCE sign-in for tools (`pkce_user_auth`); supports RFC 8707 `resource` for MCP server tokens (see [Client Actions](https://egain.github.io/ai-agent-sdk/guide/client-actions.html))

## Installation

```bash
npm install @egain/ai-agent-sdk
```

## Quick Start

The sample below uses the **pre-auth** option, where your server obtains an access token and passes it directly to the SDK. Before running it, generate an access token using the PKCE flow:

### [Generating An Access Token using PKCE Flow](https://apidev.egain.com/developer-portal/guides/authentication/pkce-flow)

**Required scopes (PKCE / pre-auth):**

- `core.aiservices.read`
- `knowledge.portalmgr.manage`
- `core.customermgr.read` _(required for AI Agent for Customer Self Service only)_

For **anonymous** sessions (no `auth` config or `auth: { type: "anonymous" }`), the SDK-managed client-credentials token requests `knowledge.portalmgr.read` instead of `manage`. Host `scopes`, agent `extraScopes`, and platform `addCustomAuthScopes` can still add other scopes.

### Sample Code

```typescript
import { AiAgent } from "@egain/ai-agent-sdk";

const agent = new AiAgent({
  id: "your-agent-id",
  endpoint: "https://your-endpoint.com",
  auth: { type: "pre-auth", accessToken: "your-access-token" },
  autoConnect: true
});

agent.on("agentMessage", (event) => {
  console.log("Agent:", event.payload.message?.content);
});

agent.on("error", (event) => {
  console.error("Error:", event.payload.error);
});

await agent.initialize();
await agent.send("Hello!");
```

### Contact center (portal flow)

For agents that use the portal / profile pipeline, listen for selection events and call `connect()` after `initialized`:

```typescript
import { AiAgent } from "@egain/ai-agent-sdk";

const agent = new AiAgent({
  id: "your-agent-id",
  endpoint: "https://your-endpoint.com",
  initParams: { authType: "user", userid: "user-1", platform: "standalone" },
  authScheme: "popup"
});

agent.on("portalsAvailable", (e) => agent.selectPortal(e.payload.portals[0]));
agent.on("profilesAvailable", (e) =>
  agent.selectUserProfile(e.payload.profiles[0])
);
agent.on("initialized", async () => {
  await agent.connect();
});

await agent.initialize();
```

See the [Portal initialization](https://egain.github.io/ai-agent-sdk/guide/portal-initialization.html) guide for the full flow.

## Documentation

Published docs and TypeDoc on the site below describe the **current release** (version at top of this file).

📚 **[Full Documentation](https://egain.github.io/ai-agent-sdk/)**

| Guide                                                                                                      | Description                                                               |
| ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [Getting Started](https://egain.github.io/ai-agent-sdk/guide/)                                 | Introduction and concepts                                                 |
| [Installation](https://egain.github.io/ai-agent-sdk/guide/installation.html)                   | Setup instructions                                                        |
| [Quick Start](https://egain.github.io/ai-agent-sdk/guide/quick-start.html)                     | First integration                                                         |
| [Authentication](https://egain.github.io/ai-agent-sdk/guide/authentication.html)               | Auth strategies                                                           |
| [Events](https://egain.github.io/ai-agent-sdk/guide/events.html)                               | Event handling                                                            |
| [Portal initialization](https://egain.github.io/ai-agent-sdk/guide/portal-initialization.html) | CC portal / agent / profile pipeline                                      |
| [Platform connectors](https://egain.github.io/ai-agent-sdk/guide/platform-connectors.html)     | Connector scripts and `HookContract`                                      |
| [Message Flow](https://egain.github.io/ai-agent-sdk/guide/message-flow.html)                   | Sending/receiving messages                                                |
| [Client Actions](https://egain.github.io/ai-agent-sdk/guide/client-actions.html)             | Mid-chat tool sign-in (`pkce_user_auth`, MCP `resource`)                  |
| [API Reference](https://egain.github.io/ai-agent-sdk/api-generated/README.html)                | TypeDoc: classes, interfaces, and methods                                 |
| [Types](https://egain.github.io/ai-agent-sdk/api-generated/README.html)                        | `Portal`, `UserProfile`, `AgentListItem`, API options (see TypeDoc index) |

## Authentication Options

```typescript
// Pre-Auth (API Key / Token)
auth: { type: "pre-auth", accessToken: "your-access-token" }

// Anonymous (SDK defaults include knowledge.portalmgr.read)
auth: { type: "anonymous" }

// PKCE (Browser OAuth)
auth: {
  type: "pkce",
  config: {
    authorizationUrl: "https://auth.example.com/authorize",
    tokenUrl: "https://auth.example.com/token",
    clientId: "your-client-id",
    redirectUri: "https://your-app.com/callback"
  }
}

// Pre-Auth (Server-provided token)
auth: {
  type: "pre-auth",
  accessToken: "token-from-server"
}
```

All built-in strategies treat an access token as stale **five minutes** before its JWT `exp`, so session create and other APIs stay ahead of the server’s ~290s “token will expire soon” guard. The same value is exported for custom hosts:

```typescript
import {
  ACCESS_TOKEN_REFRESH_BUFFER_MS,
  ACCESS_TOKEN_REFRESH_BUFFER_MINUTES
} from "@egain/ai-agent-sdk";
```

## Events

```typescript
agent.on("connected", (event) => {
  /* Connected */
});
agent.on("agentMessage", (event) => {
  /* Agent response */
});
agent.on("message", (event) => {
  /* Any message */
});
agent.on("heartbeat", (event) => {
  /* Agent typing */
});
agent.on("error", (event) => {
  /* Error occurred */
});
agent.on("closed", (event) => {
  /* Disconnected */
});
agent.on("stateChanged", (event) => {
  /* State change */
});
agent.on("queueFlushed", (event) => {
  /* Queue sent */
});
agent.on("tokenExpiring", (event) => {
  /* Token refresh needed */
});
agent.on("transcriptUpdate", (event) => {
  /* Chat transcript line */
});
agent.on("initialized", (event) => {
  /* CC init done; safe to connect */
});
agent.on("portalsAvailable", (event) => {
  /* Call selectPortal */
});
agent.on("agentsAvailable", (event) => {
  /* Call selectAgent */
});
agent.on("profilesAvailable", (event) => {
  /* Call selectUserProfile */
});
agent.on("contextValidation", (event) => {
  /* Rejected context attributes */
});
```

## Message Helpers

```typescript
import {
  createContextMessage,
  createFeedbackMessage,
  createEscalationMessage
} from "@egain/ai-agent-sdk";

// Send context (stored in memory on this agent; same instance reconnect uses sendStoredContext)
await agent.send(
  createContextMessage({
    context: { userId: "123", language: "en" }
  })
);

// Send feedback
await agent.send(
  createFeedbackMessage({
    rating: 5,
    answerMessageId: "msg-456"
  })
);

// Trigger escalation
await agent.send(
  createEscalationMessage({
    escalationEvent: { type: "transfer", reason: "complex" }
  })
);
```

## Node.js Setup

```bash
npm install ws
```

The SDK automatically loads the `ws` package when running in Node.js. Just import and use:

```typescript
import { AiAgent } from "@egain/ai-agent-sdk";

const agent = new AiAgent({
  id: "your-agent-id",
  endpoint: "https://your-endpoint.com",
  auth: { type: "pre-auth", accessToken: process.env.AI_AGENT_TOKEN }
});
// ... rest of code
```

If the automatic polyfill doesn't work in your environment, you can set it up manually:

```typescript
import WebSocket from "ws";
(global as any).WebSocket = WebSocket;

import { AiAgent } from "@egain/ai-agent-sdk";
// ... rest of code
```

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Test
npm test

# Documentation
npm run docs:dev     # Dev server
npm run docs:build   # Build docs
```

## Examples

See [usage-examples](https://github.com/egain/ai-agent-sdk/tree/master/ai-agent-sdk/usage-examples) in this repository for complete examples:

- **Basic Usage** - Simple getting started
- **Browser Test** - Browser integration with UI
- **Server Test** - Node.js implementation

## API Reference

### AiAgent Methods

| Method                                          | Description                                                                                          |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `initialize(options?)`                          | Initialize the agent (optional `{ context }` for portal/profile auto-select)                         |
| `connect()`                                     | Connect to the server                                                                                |
| `disconnect(options?)`                          | Disconnect from server                                                                               |
| `restartConnection()`                           | Restart with new session                                                                             |
| `send(data, options?)`                          | Send a message                                                                                       |
| `maskContent(text)`                             | Mask plain text with loaded patterns (UI/escalation; `send()` masks eligible messages automatically) |
| `getState()`                                    | Get connection state                                                                                 |
| `isConnected()`                                 | Check if connected                                                                                   |
| `getTranscript(options?)`                       | Get conversation transcript                                                                          |
| `getContext()`                                  | Get in-memory context for this agent instance                                                        |
| `removeContext()`                               | Clear in-memory context for this agent instance                                                      |
| `updateAccessToken(token)`                      | Update auth token                                                                                    |
| `selectPortal(portal)`                          | CC: continue after `portalsAvailable`                                                                |
| `selectAgent(agent)`                            | CC Flow B: continue after `agentsAvailable`                                                          |
| `selectUserProfile(profile)`                    | CC: continue after `profilesAvailable`                                                               |
| `getInitParams()`                               | Copy of configured `initParams`                                                                      |
| `getIsInitialized()`                            | Whether `initialize()` completed                                                                     |
| `restartPortalInitializer()`                    | Re-run CC portal pipeline (or `restartConnection` fallback)                                          |
| `updateUserProfile(profile)`                    | Switch profile after CC init (persists select, busts profile list caches, restarts session)          |
| `getUserDetails()`                              | User/customer details from init when the agent is authenticated (or `null`)                          |
| `getCallTranscript()` / `clearCallTranscript()` | Telephony call transcript (connector)                                                                |
| `getCallerInfo()` / `getConversationId()`       | Connector-provided CTI state                                                                         |

### Configuration

```typescript
new AiAgent({
  id: string,                    // Required: Agent ID
  endpoint: string,              // Required: Endpoint URL
  auth?: AuthenticationInput,    // Optional: Auth config (defaults to anonymous)
  autoConnect?: boolean,         // Auto-connect (default: false)
  maxQueueSize?: number,         // Queue size (default: 1000)
  maxReconnectAttempts?: number, // Reconnect attempts (default: Infinity)
  baseReconnectDelay?: number,   // Base delay ms (default: 1000)
  maxReconnectDelay?: number,    // Max delay ms (default: 30000)
  logLevel?: LogLevel,           // Log level (default: INFO)
  transcriptConfig?: TranscriptConfig,
  cache?: CacheConfig,
  sessionId?: string | number,  // Skip session fetch if already known
  initParams?: Record<string, string>, // CC: portalIds, authType, platform, etc.
  context?: Record<string, unknown>,  // Optional; merged with initialize({ context })
  platformScriptUrl?: string,     // Override connector script URL
  authScheme?: "popup" | "redirect" // Auto-built PKCE only
});
```

## License

MIT

## Support

For issues and questions, please open an issue on [GitHub](https://github.com/egain/ai-agent-sdk/issues). Release notes: [changelog](https://egain.github.io/ai-agent-sdk/changelog.html).
