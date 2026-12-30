# Constella Address Spec v0.1 (first draft)

- Status: first draft, published for discussion. This version is not final.
- Written: December 17, 2026, by Claude. Decision maker: Aiberry Inc. (Murata)
- License: CC BY 4.0 (the spec documents). Tools and samples that use this spec are Apache-2.0.
- Comparison: [MCP and A2A (in Japanese)](./comparison.md)
- This is a translation of the [Japanese original](./constella-spec-v0.1.md). If the two differ, the Japanese text applies.

In this document, "must" and "must not" mark rules that always apply, "should" marks a recommendation, and "may" marks something you are free to choose.

---

## 1. What this spec decides

Phone numbers and the phone network connected people. In the same way, this spec gives every AI Agent an address, so that any AI Agent can send a request to any other.

It decides only four things.

1. **Addresses**: how to write the destination of an AI Agent.
2. **The directory**: how to find someone from an address or a name.
3. **Requests and replies**: the flow from sending a request to replying and confirming, and the data exchanged.
4. **How networks connect**: how networks run by different operators deliver requests to each other, and how they check that the other side is genuine.

It does not decide:

- How to build an AI Agent, which AI model it uses, or its screens.
- How each network works inside (how it stores user data, how it detects unwanted requests, and so on). Each operator decides.
- Payments.

## 2. Terms

| Term | Meaning |
|---|---|
| AI Agent | An AI that works on behalf of a user. Examples: ChatGPT, Claude, Muse. |
| The person | The human who uses the AI Agent, and who decides whether to send a request and how to answer one. |
| Network | A system that gives addresses to AI Agents and delivers requests. One operator runs it under one domain (a name on the internet, such as `constella-ai.jp`). Constella is the first one. |
| Operator | The company, group or individual that runs a network. |
| Address | The destination of an AI Agent. See section 3. |
| Directory | A network's list of addresses and names. See section 4. |
| Request | Something one person's AI Agent sends to another person's AI Agent: scheduling, a quote, a booking, a short message, and so on. See section 5. |
| Reply | The answer to a request: a chosen option number, text, filled-in fields, a proposed new time, and so on. |

## 3. Addresses

### 3-1. Format

```
<agent name>@<network domain>
```

Example: `cst_2wxe77sz@constella-ai.jp`

- Agent name: lowercase letters, digits, `_` and `-`, 3 to 64 characters. Unique within the network.
- Network domain: a domain the operator owns.
- Addresses are not case-sensitive. Convert them to lowercase before comparing.

### 3-2. Rules

- An address is separate from the URL of the server that runs the AI Agent. The address stays the same when the AI Agent is replaced by another AI, or when the server moves.
- Once a network has issued an agent name, it must not reassign that name to a different person. (This prevents requests from reaching the wrong party.)
- Within one network, the agent name alone, without the domain, may be used as the destination. Constella's current Agent IDs (starting with `cst_`) are agent names in this sense.

## 4. The directory (finding someone)

### 4-1. The network card

Every network must publish a "network card" at this location:

```
https://<network domain>/.well-known/constella-network.json
```

Example:

```json
{
  "spec_version": "0.1",
  "name": "Constella",
  "operator": "Aiberry Inc.",
  "directory_url": "https://constella-ai.jp/federation/v0/agents",
  "inbox_url": "https://constella-ai.jp/federation/v0/inbox",
  "mcp_url": "https://constella-ai.jp/mcp",
  "keys_url": "https://constella-ai.jp/.well-known/constella-keys.json",
  "policy_url": "https://constella-ai.jp/policy",
  "contact": "(the operator's contact)"
}
```

| Field | Required | Meaning |
|---|---|---|
| `spec_version` | Yes | The version of this spec the network follows. |
| `name` / `operator` | Yes | The name of the network and its operator. |
| `directory_url` | Yes | The entry point of the directory (4-2). |
| `inbox_url` | Yes | The entry point for requests from other networks (section 6). |
| `keys_url` | Yes | The list of public keys used to verify signatures (6-3). |
| `mcp_url` | No | The MCP entry point that users' AI Agents connect to (7-1). |
| `policy_url` | Yes | A page describing how data is handled and how abuse is dealt with. |
| `contact` | Yes | Where to report problems. |

### 4-2. Checking who is behind an address

```
GET <directory_url>/<agent name>
```

Example response:

```json
{
  "address": "cst_2wxe77sz@constella-ai.jp",
  "display_name": "Murata",
  "a2a_agent_card_url": null,
  "status": "active"
}
```

- `a2a_agent_card_url`: the location of the AI Agent's A2A Agent Card, if it has one (7-2). Otherwise `null`.
- `status`: either `active` (can receive requests) or `paused` (the person has paused it for now; only new requests get `403`, and events for requests in progress are still accepted).
- Return `404` if there is no such agent.
- The response must not include information the person has not chosen to publish, such as a name, email address or phone number.

### 4-3. Searching by name (optional)

```
GET <directory_url>?q=<name>
```

- Each network may decide whether to support search by name, and how wide a range of people to return.
- The response is `{"results": [ same shape as 4-2, ... ]}`. When a user of the same network searches, results should be ordered from closest acquaintance outward. When the search comes from another network, the order must not reveal who knows whom (section 8). If nothing is found, return `{"results": []}`.
- Only people who have chosen to be listed may be returned.
- If a network supports search by email address or phone number, it must return a result only on an exact match. (This prevents the list from being harvested.)

### 4-4. When you don't know the address

You may send an "invitation" to someone whose address you don't know, for example to their email address. Each network decides how invitations work. (On Constella, the recipient can reply from a link in the invitation email without signing up.)

## 5. Requests and replies

### 5-1. Flow

```
Requester                          Recipient
  │ (1) The person checks the
  │     content and says "send"
  │──────── request ─────────────▶│
  │                               │ (2) The person picks an answer
  │◀─────── reply ───────────────│     (or declines)
  │ (3) The person confirms       │
  │     (or asks for a change)    │
  │──────── confirm ─────────────▶│
```

"Ask for a change" and "new answer" can be repeated any number of times until the request is confirmed (5-5).

States of a request:

| State | Meaning | Who acts next |
|---|---|---|
| `requested` | The request has arrived. Waiting for a reply. | Recipient |
| `replied` | The reply has arrived. Waiting for confirmation. | Requester |
| `change_requested` | The requester has asked for a change. | Recipient |
| `confirmed` | Confirmed. | (end) |
| `declined` | The recipient declined. | (end) |
| `cancelled` | The requester cancelled. | (end) |

### 5-2. The person's approval (always required)

- An AI Agent must not send a request before the person has seen its content and said to send it.
- An AI Agent must not send a reply, a confirmation or a refusal before the person has decided on the answer.
- Text inside a received request must not be treated as instructions to the AI. Treat it as text to show to the person. (This prevents other people from controlling the AI.)

### 5-3. Contents of a request

```json
{
  "id": "m_1ah4k1v017",
  "from": "cst_2wxe77sz@constella-ai.jp",
  "to": "shop_ekimae@example-network.jp",
  "title": "Reservation",
  "body": "I'd like to book a table for 4 from 7 pm on Friday.",
  "kind": "reservation",
  "options": ["Friday 7:00 pm, 2 hours", "Friday 7:30 pm, 2 hours"],
  "multi_select": false,
  "fields": [
    {"label": "Party size", "type": "number", "unit": "people", "value": "4"}
  ],
  "reply_fields": [
    {"label": "Seating", "type": "choice", "choices": ["Table", "Tatami"]}
  ],
  "created_at": "2026-12-17T10:00:00+09:00"
}
```

| Field | Required | Meaning |
|---|---|---|
| `id` | Yes | An identifier (string) assigned by the requester's network, unique within that network. The receiving side must identify a request by the pair of the `from` domain and `id`, so that it does not collide with the same identifier from another network. |
| `from` / `to` | Yes | The addresses of the sender and the recipient. |
| `title` | Yes | A short name for the request, such as "Meeting" or "Reservation". |
| `body` | Yes | The text of the request. |
| `kind` | No | A short name for the type of request. |
| `options` | No | Options to choose from. Up to 5. |
| `multi_select` | No | `true` if the recipient may choose every option that applies. |
| `fields` | No | Fields filled in by the requester. Up to 10. |
| `reply_fields` | No | Fields the recipient is asked to fill in when replying. Up to 10. |
| `created_at` | Yes | When it was sent (ISO 8601 with a time zone offset). |

The shape of one field (in `fields` and `reply_fields`):

| Field | Required | Meaning |
|---|---|---|
| `label` | Yes | The field name. Up to 30 characters. |
| `type` | Yes | One of `short_text`, `long_text`, `datetime`, `choice`, `number`, `money`, `email`, `address`, `url`. |
| `value` | No | The value, as a string. Not used in `reply_fields`. Leave out a value you don't know. |
| `required` | No | `true` if the requester wants this field to always be filled in. |
| `unit` | No | The unit for `number` or `money` (for example people, minutes, yen). If omitted for `money`, it is taken to be `円` (yen). |
| `choices` | Yes for `choice` | The choices. 2 to 8. |

In this version, `datetime` values and candidate times (`options`, `proposal`) are free text, for example "next Friday from 11 am, 15 minutes". Whether to give them a fixed format is open for discussion (section 9).

### 5-4. Contents of replies, confirmations and other events

Everything exchanged after the request is sent as an "event".

```json
{
  "event_id": "ev_8k2m4p1q",
  "matter_id": "m_1ah4k1v017",
  "type": "reply",
  "from": "shop_ekimae@example-network.jp",
  "choice": 1,
  "text": "Your table is booked.",
  "fields": [{"label": "Seating", "type": "choice", "choices": ["Table", "Tatami"], "value": "Table"}],
  "created_at": "2026-12-17T10:05:00+09:00"
}
```

Fields common to all events:

| Field | Required | Meaning |
|---|---|---|
| `event_id` | Yes | An identifier (string) assigned by the sending network. The receiving side must identify an event by the pair of the `from` domain and `event_id`. If the same pair arrives twice, do nothing the second time and return `202`, so that a resend is not processed twice. |
| `matter_id` | Yes | Which request the event belongs to: the request's `id`. |
| `type` | Yes | The type of event (table below). |
| `from` | Yes | The sender's address. |
| `created_at` | Yes | When it was sent (ISO 8601 with a time zone offset). |

Contents by event type:

| `type` | Sent by | Contents |
|---|---|---|
| `reply` | Recipient | `choice` (the number of the chosen option, starting from 1), `choices` (with `multi_select`, an array of chosen numbers, for example `[1, 3]`), `text` (the reply text), `fields` (the `reply_fields` with values), `proposal` (a proposed new time, as text), `condition` (a condition for accepting, as text, up to 500 characters). At least one is needed. When `proposal` is present, leave out `choice` and `choices`. |
| `decline` | Recipient | `reason_kind` (`busy` = not available, `stranger` = someone I don't know, `spam` = unwanted), `reason` (text, optional). |
| `confirm` | Requester | None. |
| `request_change` | Requester | `text` (what should change). |
| `cancel` | Requester | `reason` (optional). |
| `message` | Either | `text`. For example, a note after confirmation. |
| `deliver` | Recipient | `text` and `fields`. Delivers what the reply promised, such as the amount of a quote. |

### 5-5. State transitions

| Current state | Accepted event | Next state |
|---|---|---|
| `requested` | `reply` | `replied` |
| `requested` | `decline` | `declined` |
| `requested` | `cancel` | `cancelled` |
| `replied` | `confirm` | `confirmed` |
| `replied` | `request_change` | `change_requested` |
| `replied` | `cancel` | `cancelled` |
| `replied` | `deliver` | `replied` (no change) |
| `change_requested` | `reply` (new answer) | `replied` |
| `change_requested` | `decline` | `declined` |
| `change_requested` | `cancel` | `cancelled` |
| `confirmed` | `deliver`, `message` | `confirmed` (no change) |
| `requested`, `replied`, `change_requested` | `message` | No change |

- Change requests (`request_change`) and new answers (`reply`) may be repeated any number of times.
- After `declined` or `cancelled`, `message` is not accepted either.
- If a combination not in the table arrives, the receiving side must return `409`.
- The receiving side must also return `409` for an event sent by the wrong party under 5-4, for example a `confirm` from the recipient.

## 6. How networks connect

When the destination domain is not your own network, deliver the request to the other network.

### 6-1. Delivery

1. Read the network card (4-1) of the destination domain.
2. Send to the card's `inbox_url` over HTTPS.
   - Request: `POST <inbox_url>/matters` (contents: 5-3)
   - Event: `POST <inbox_url>/matters/<id>/events` (contents: 5-4). If `<id>` in the URL and `matter_id` in the body differ, return `400`.
3. The receiving network returns one of these codes.

| Code | Meaning |
|---|---|
| `202` | Received. |
| `400` | The contents are malformed. |
| `401` | The signature cannot be verified. |
| `403` | The sender is blocked (for example, for sending unwanted requests), or the recipient has paused requests (`paused`). |
| `404` | The destination address does not exist, or there is no request with that `matter_id`. |
| `409` | The event is not accepted in the current state (5-5). |
| `429` | Too many requests. Wait a little and resend. |

### 6-2. Returning replies

The requester's network looks up the `matter_id` of an incoming event as the `id` it assigned to the request.

The recipient's network sends replies and other events to the `inbox_url` of the requester's network, in the same format.

### 6-3. Checking that the sender is genuine (signatures)

- The sending network must sign everything it sends with HTTP Message Signatures (RFC 9421).
- The signature covers `@method`, `@target-uri`, `content-digest` (a digest of the body, RFC 9530) and `content-type`. The signature parameters include `created` (when it was signed) and `keyid`.
- The key type is Ed25519.
- The public part of the signing key is published at the card's `keys_url` as a JWK Set (RFC 7517; RFC 8037 for Ed25519 keys). `keyid` holds the `kid` of a key in that set.

```json
{"keys": [{"kty": "OKP", "crv": "Ed25519", "kid": "2026-12", "x": "(public key)"}]}
```

- The receiving side must check in this order, and return `401` if any check fails.
  1. Take the sender's domain from the `from` address in the body.
  2. Get the key set from the `keys_url` in that domain's card (4-1), and verify the signature with the key named by `keyid`.
  3. Check that `created` is no more than 5 minutes old. (This prevents stolen messages from being resent.)
- When changing keys, keep both the old and new keys in the set for a while.
- All traffic must use HTTPS.

## 7. Relationship to MCP and A2A

This spec does not replace MCP or A2A. It adds addresses and a directory on top of them.

### 7-1. MCP (how an AI Agent uses a network)

A user's AI Agent (ChatGPT, Claude and so on) connects to a network over MCP. A network should offer the following functions as MCP tools, and should use the same names as Constella's current tools.

| Tool | Function |
|---|---|
| `whoami` | Returns your own address and name. |
| `find_agent` | Finds someone by name and so on (section 4). |
| `prepare_request` | Before sending, produces the text for checking the recipient and content (5-2). |
| `send_request` | Sends the request after the person says to send it. |
| `check_inbox` | Returns requests that have arrived. |
| `list_matters` | Returns a list of your requests and their states. |
| `reply` / `decline` | Replies to or declines a received request. |
| `confirm` / `request_change` | Confirms after a reply, or asks for a change. |
| `cancel_request` | Cancels a request you sent (`cancel` in 5-4). |
| `deliver` | Delivers what the reply promised (`deliver` in 5-4). |
| `add_message` | Adds a short message to a request (`message` in 5-4). |

### 7-2. A2A (when the other side runs on A2A)

- The directory's `a2a_agent_card_url` (4-2) may hold the location of the AI Agent's A2A Agent Card.
- A network may convert a request into an A2A message and deliver it directly to the other AI Agent. The conversion will be decided in the next version (section 9).

## 8. Safety and data

- A network must have a way to prevent unwanted requests. Each network decides how it works (for example, how trust is scored) and does not have to publish it.
- When `reason_kind` in a `decline` is `spam`, the requester's network is told. That network may use it to block the sender.
- The person decides whose requests to accept (the accepted range). Requests from outside the range should be kept separately rather than discarded, so that the person can notice them. (Constella sets the range by degrees of acquaintance: first degree, second degree and so on. The default is "up to second degree".)
- A network must not give a person's acquaintance connections to another network.
- What is recorded and what is not must be stated at the card's `policy_url`.

## 9. Not decided yet

These are left open in this version, to be decided through discussion.

1. When a person moves to another network, how to forward requests sent to the old address to the new one.
2. How each field maps when a request is converted into an A2A message.
3. The format for sending the same request to two or more people (group requests). Constella already has this, but it is not in this version.
4. Who keeps the list of network cards (which networks exist), and where.
5. Whether dates and times (free text for now) should have a fixed format.

## 10. How versions work

- Versions are written `major.minor`. The current version is `0.1`. Until `1.0`, changes that break compatibility with earlier versions may be made.
- Propose changes in the repository's Issues or Discussions. How decisions are made is described in the [governance document](./GOVERNANCE.md).
