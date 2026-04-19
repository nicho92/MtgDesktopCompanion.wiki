# Chat Module

This page documents the **network chat module** used by MTG Desktop Companion for peer communication, shared deck messages, and stock search collaboration.

## Overview

The chat module is exposed in the UI via `NetworkChatPanel`, where users can:

- Connect/disconnect from a configured network endpoint.
- Send plain chat messages.
- Share decks in-chat.
- Send stock search requests and receive answer payloads.
- Change player status (online/away/busy/offline-like states except disconnected).
- Optionally spawn the AI virtual user helper.

The panel defaults to `MTGConstants.MTG_CHAT_DEFAULT_URI` when no previous server is stored, and persists the last server in the user configuration.

## Main Components

### UI Layer

- `NetworkChatPanel` (`org.magic.gui.components.network`)
  - Builds the chat + search tabs.
  - Manages connect/logout lifecycle.
  - Publishes outgoing messages (talk/search/deck/status).
  - Runs a background consumer loop and routes inbound messages to UI models.

### Network Client Abstraction

- `MTGNetworkClient` defines the contract:
  - `join`, `logout`, `consume`, `sendMessage`, `changeStatus`, `searchStock`, etc.

- `AbstractNetworkProvider` provides shared behavior:
  - JSON serialization/deserialization of message payloads.
  - Default `join` behavior (set player + connect + subscribe + mark online).
  - Message type dispatch in `consume()`.

### Default Implementation

- `ActiveMQNetworkClient` (plugin name: `ArtemisMQ`)
  - Opens Artemis/ActiveMQ Core connection.
  - Creates producer + per-user queue consumer.
  - Serializes messages to JSON in body buffer.
  - Handles logout/cleanup and active session checks.

### Message Model

All chat traffic extends `AbstractMessage` with shared metadata (`id`, `author`, `message`, `typeMessage`, timestamps).

Concrete message classes used by the module:

- `TalkMessage` (`MSG_TYPE.TALK`): plain text chat; attempts `{Card Name}` extraction to attach card metadata.
- `StatutMessage` (`MSG_TYPE.CHANGESTATUS`): player presence updates.
- `SearchMessage` (`MSG_TYPE.SEARCH`): stock lookup request for a selected product/card.
- `SendStockMessage` (`MSG_TYPE.ANSWER`): stock lookup response with card stock list.
- `DeckMessage` (`MSG_TYPE.DECK`): shared deck payload.
- `TechnicalMessage` (`MSG_TYPE.SYSTEM`): server-side synchronization payload (online players/channels).

## Runtime Flow

1. User clicks **Connect** in `NetworkChatPanel`.
2. UI invokes `client.join(profilePlayer, server, ActiveMQServer.DEFAULT_TOPIC)`.
3. Client opens transport/session and subscribes to topic/address.
4. Panel starts background daemon (`runningDaemon`) consuming messages.
5. Inbound messages are switched by `MSG_TYPE` and applied to:
   - Player list model (status/system events).
   - Message list model (chat/search/deck).
   - Search result table model (`ANSWER` payloads).
6. User can logout, which sends a disconnected status and closes transport resources.

## Configuration Keys

The module uses the following persisted properties:

- `network-config/network-last-server`
  - Last connected server URI (used to prefill the host field).
- `network-config/online-autoconnect`
  - If true, chat attempts connection at panel startup.
- `network-config/online-query`
  - If true, incoming search requests trigger local DAO stock lookup + automatic response.

## UX Notes

- Message list supports a context menu:
  - For `DECK` messages: import or open deck.
  - For `ANSWER` messages: open received stock items in stock panel.
- Chat input sends on **Enter** and clears after send.
- Color picker updates player foreground color in profile config.

## Extension Points

To add/replace chat backends:

1. Implement `MTGNetworkClient` (prefer extending `AbstractNetworkProvider`).
2. Register as `PLUGINS.NETWORK` plugin.
3. Ensure message JSON compatibility with `AbstractMessage` hierarchy.
4. Validate `consume()` non-blocking and cleanup behavior on logout.

## Operational Considerations

- The default transport URI (`tcp://my.mtgcompanion.org:61616`) implies external connectivity requirements.
- The consumer loop is continuous while `client.isActive()`; backend implementations must close/interrupt cleanly.
- Stock query auto-response can generate additional traffic in large rooms when enabled.
