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

### Configuration Panel

In config panel you can enable 2 features : 
 - Auto connect on latest server at startup
 - Enabling search query if you wan't to share your stock with other users

<img width="1255" height="116" alt="image" src="https://github.com/user-attachments/assets/d23a242b-111c-407c-b90e-c3502e28cc61" />


### Main UI

#### Toolbar

<img width="568" height="49" alt="image" src="https://github.com/user-attachments/assets/283209b6-c682-462a-adac-0f291494ee96" />

- type the server uri 
- click 'connect'. (not necessary if auto_connect is enable in configuration panel
- <img width="29" height="37" alt="image" src="https://github.com/user-attachments/assets/12eff424-8e5a-4906-a98d-b16ffaf4a1e5" /> Integrate your IA in the chat

#### Chat toolbar

- <img width="114" height="29" alt="image" src="https://github.com/user-attachments/assets/76d03867-3d16-4127-8edf-74c3e18901ed" /> Change your status
- <img width="29" height="29" alt="image" src="https://github.com/user-attachments/assets/eea46b29-ad1c-477b-842d-a1391080dfcc" /> change your foreground color
- <img width="29" height="29" alt="image" src="https://github.com/user-attachments/assets/ba5bef14-6feb-4346-a472-7c49610e1001" /> search for a card 
- <img width="29" height="29" alt="image" src="https://github.com/user-attachments/assets/df165055-1ef6-42da-8198-5b715277d214" /> share a deck

just press enter to send your text message.

### Chat syntax

- user markdown syntax <https://www.markdownguide.org/basic-syntax/>
- overlight a card name by surround the name with {'Black Lotus'}


### Discuss with your IA

- MTGCompanion can your your  [IA](Plugins#ia) provider and transform it as a Magic the gathering companion and can help you with 

- **Deckbuilding advice** (for any format)
- **Rules questions** (interactions, card rulings, etc.)
- **Card identification** (if you describe a card, I can try to find it)
- **Strategy tips** (for Limited, Constructed, or casual play)
- **Lore or flavor text** (if you're curious about the story behind a card)
- **Meta updates** (what decks are popular in Standard, Modern, etc.)

just press <img width="29" height="37" alt="image" src="https://github.com/user-attachments/assets/12eff424-8e5a-4906-a98d-b16ffaf4a1e5" /> and your agent will be online. Just ask him questions about mtg ;)

<img width="734" height="456" alt="image" src="https://github.com/user-attachments/assets/0927d122-598d-46c9-863c-aaf1d683b7e0" />


### Message Model

All chat traffic extends `AbstractMessage` with shared metadata (`id`, `author`, `message`, `typeMessage`, timestamps).

Concrete message classes used by the module:

- `TalkMessage` (`MSG_TYPE.TALK`): plain text chat; attempts `{Card Name}` extraction to attach card metadata.
- `StatutMessage` (`MSG_TYPE.CHANGESTATUS`): player presence updates.
- `SearchMessage` (`MSG_TYPE.SEARCH`): stock lookup request for a selected product/card.
- `SendStockMessage` (`MSG_TYPE.ANSWER`): stock lookup response with card stock list.
- `DeckMessage` (`MSG_TYPE.DECK`): shared deck payload.
- `TechnicalMessage` (`MSG_TYPE.SYSTEM`): server-side synchronization payload (online players/channels).

## Operational Considerations

- The default transport URI (`tcp://my.mtgcompanion.org:61616`) implies external connectivity requirements.
- The consumer loop is continuous while `client.isActive()`; backend implementations must close/interrupt cleanly.
- Stock query auto-response can generate additional traffic in large rooms when enabled.
