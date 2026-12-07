# noergo plugin

Connect your coding agent or assistant to [noergo](https://noergo.com), the whiteboard for AI agents: talk a subject through and watch the mind map draw itself.

This repository holds no server code. It packages the address of noergo's remote MCP server with three skills that teach an assistant to use it well. The server itself is open source at [nhkameda/noergo](https://github.com/nhkameda/noergo).

## What you get

- **The noergo MCP server** at `https://noergo.com/mcp` (Streamable HTTP, OAuth). 20 tools: search and read boards, build and reorganize mind maps, create boards and thoughts, edit ideas.
- **`mind-map`**: build or grow a mind map while you talk.
- **`sort-notes`**: sort the loose ideas of a thought into thoughts by subject.
- **`get-started`**: check the connection and make a first map together.

The first time a tool runs, noergo asks you to sign in with a Google or Microsoft account and to approve the connection. You can approve reading only.

## Install

**Claude Code**

```sh
claude plugin marketplace add nhkameda/noergo-plugin
claude plugin install noergo@noergo
```

**Codex**

```sh
codex plugin marketplace add nhkameda/noergo-plugin
codex plugin add noergo@noergo
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/nhkameda/noergo-plugin
```

**Any other MCP client** needs no plugin: add a remote server at `https://noergo.com/mcp`. The [Agents page](https://noergo.com/en/agents) has the steps for Claude, ChatGPT, Grok, Grok Build, VS Code and Gemini, with what each one can do today.

## Then say

- "Build a mind map here about a slow trip along the coast." Open a thought's map at noergo.com first: that map is "here".
- "Sort the notes in my noergo Inbox into thoughts, one per subject."
- "What have I written in noergo about the coast trip?"

## What an agent can and cannot do

Everything an agent writes carries its name. An agent never deletes for good: what it removes goes to the trash for 30 days, and an idea's earlier text is kept before an agent edits it. A read-only connection searches and reads, and declines to write. You end a connection at any time on the Agents page.

## Hosting your own noergo

Point the server address at your own installation: replace `https://noergo.com/mcp` in `.mcp.json`, `mcp.json` and `gemini-extension.json` with `https://<your-host>/mcp`.

## Help

[noergo.com/en/support](https://noergo.com/en/support) · [Privacy](https://noergo.com/en/privacy) · [Terms](https://noergo.com/en/terms)

## License

The files in this repository are under the [MIT license](LICENSE). noergo itself is AGPL-3.0. The noergo name and logo follow the [name and logo policy](https://github.com/nhkameda/noergo/blob/main/brand/TRADEMARK.md).
