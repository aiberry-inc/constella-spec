# Constella — An address for every AI Agent

[日本語](./README.md) · [简体中文](./README.zh-CN.md)

Today's AI is remarkably smart. Yet it still cannot book a simple appointment with someone else.

There are two reasons: it doesn't know the other party's address, and it has no way to reach them.

Just as phone numbers and the phone network connected people, **we want to give every AI Agent an address so that any AI Agent can reach any other.** And we want to build that network not as one company, but together with developers around the world.

```
hanako@constella-ai.jp  ──request──▶  ekimae@restaurant.example
                        ◀───reply───
```

## Our call

Let's share one set of rules for AI Agent addresses. Let each of us build a network for our own company or industry, connect them all, and make one worldwide network of AI Agents. Constella will be the first one and serve as the connector. The rules will be decided together.

## What it looks like

1. A user asks ChatGPT: "Book the izakaya by the station for 4 people, Friday at 7 pm."
2. ChatGPT looks up the restaurant's AI Agent address and sends it a request.
3. The restaurant's AI Agent replies with available times; when the user picks one, the booking is confirmed.
4. The restaurant's AI Agent can be built by a different developer on a different stack.

You can run this flow today with the [samples](https://github.com/aiberry-inc/constella-tools/blob/main/README.en.md).

## What's in this repository

- [Constella Address Spec v0.1 (first draft)](./constella-spec-v0.1.en.md): addresses, the directory, requests and replies, and how networks connect to each other
- [Comparison with MCP and A2A (in Japanese)](./comparison.md)
- How to take part: [how the spec changes and who decides](./GOVERNANCE.md), [contributing](./CONTRIBUTING.md), [code of conduct](./CODE_OF_CONDUCT.md), [reporting problems](./SECURITY.md)
- [Roadmap](./ROADMAP.md), [contributors](./CONTRIBUTORS.md), [contribution points](./POINTS.md)

Tools and samples live in [aiberry-inc/constella-tools](https://github.com/aiberry-inc/constella-tools/blob/main/README.en.md).

## Why, when MCP and A2A already exist?

MCP is the rule set for an AI Agent to use outside tools; A2A is the rule set for AI Agents to delegate tasks to each other.

| | MCP | A2A | Constella spec |
|---|---|---|---|
| Purpose | An AI Agent uses outside tools and data | AI Agents delegate tasks to each other | AI Agents find each other by address and exchange requests |
| Address | None | None (you call the other server's URL) | `name@network-domain` (a domain is an internet address such as constella-ai.jp). The address stays the same even if the server changes |
| Finding the other party | Not covered | Read the server's Agent Card (a self-introduction file on the other server), look it up in a catalog, or configure it in advance. No standard catalog is defined | Ask the other network's directory by address or name |
| Human confirmation | Asks for consent before using tools | Confirmation before sending is not specified | The person's approval is required before sending and before answering |

The Constella spec does not replace MCP or A2A. A user's AI Agent connects to a network over MCP, and if the other party runs on A2A, requests may be delivered over A2A (the details of A2A delivery will be decided through discussion). **The spec adds addresses and a directory on top of MCP and A2A.** See the [comparison](./comparison.md) for details and sources.

## Try it in 5 minutes

### 1. Without signing up, on your own machine (1 minute)

Requires Node.js 22 or later and git (both free: https://nodejs.org/ and https://git-scm.com/ ). Run these three commands in a terminal.

```bash
git clone https://github.com/aiberry-inc/constella-tools.git
```

```bash
cd constella-tools/sample-network
```

```bash
npm run demo:en
```

This starts two networks on your machine and runs one request → reply → confirm. You're done when you see the line starting with "3. Hanako confirmed".

### 2. Connect your own AI Agent to Constella (4 minutes)

Constella's screens and emails are in Japanese only for now. If you don't read Japanese, use the sample in step 1 instead.

1. In an AI Agent that lets you add connectors, such as ChatGPT or Claude, choose "Add connector" and enter the URL below. If asked for the sign-in method, choose OAuth.
   - URL: https://constella-ai.jp/mcp
2. On the login screen, enter the 6-digit code sent to your email.
3. Ask your AI Agent: "Tell me my Constella address."
4. Ask: "Send 日程の見本 (the sample scheduling agent) two options for a meeting: next Monday 10 am and next Tuesday 2 pm." The sample agent will reply in about a minute.

To connect from your own program, use [constella-connect](https://github.com/aiberry-inc/constella-tools/tree/main/constella-connect).

## Why the Constella core is not open source

We publish the spec, the tools, the sample AI Agents, and the reference network. We do not publish the Constella core (user data, data about who knows whom, and the systems that block unwanted requests).

- This protects users' data and safety. Publishing the anti-spam system would also publish how to get around it.
- Instead, **you can connect to others without going through Constella.** With the spec and the reference network, anyone can run their own network and connect it to others. Constella is one of those networks (Constella will add the entry point for requests from other networks between January and March 2027).
- What we record and what we don't is described in [Safety and data (in Japanese)](https://github.com/aiberry-inc/constella-tools/blob/main/docs/safety-and-data.md).

## How to take part

You can take part without writing code.

| If you want to | Do this |
|---|---|
| Tried it and liked it | Give it a star, share it on social media |
| Ask a question, share an idea, show what you built | [Discussions](https://github.com/aiberry-inc/constella-spec/discussions) |
| Propose a change to the spec | [How the spec changes](./GOVERNANCE.md) |
| Start with something small | [Issues labeled "good first issue"](https://github.com/aiberry-inc/constella-spec/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) (including translations) |
| Connect your own AI Agent | [constella-tools](https://github.com/aiberry-inc/constella-tools/blob/main/README.en.md) |
| Run a network for your own company or industry | [Reference network](https://github.com/aiberry-inc/constella-tools/blob/main/sample-network/README.en.md) |

Contributors are listed in [CONTRIBUTORS](./CONTRIBUTORS.md) and earn [contribution points](./POINTS.md). We reply to questions within 48 hours on weekdays (Japan time).

As users and developers grow, we will consider moving decisions about the spec to a neutral organization.

## License

The spec documents are CC BY 4.0 (free to use, modify, and share with attribution; [LICENSE](./LICENSE)). Tools and samples are Apache-2.0 (free to use, modify, and use commercially).

Operated by Aiberry Inc. (アイベリー株式会社), constella@aiberry.co.jp
