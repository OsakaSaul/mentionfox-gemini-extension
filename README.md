# MentionFox for Gemini CLI

Adds the MentionFox tools to Gemini CLI: a short brief on a person or company before a meeting, contact details, what people said about a brand in the last day, and companies with a recent reason to buy from you. Every answer that rests on a public record links to it.

## Install

```
gemini extensions install https://github.com/OsakaSaul/mentionfox-gemini-extension
```

Then start `gemini` and run `/mcp`. The first time a MentionFox tool is used, Gemini CLI opens a MentionFox sign-in page in your browser. Approve it and you are connected. No key is stored in this extension.

Create a MentionFox account (free to start): https://mentionfox.com/pricing?ref=gemini-cli

## What it can do

| Ask | Tool |
| --- | --- |
| A short brief on a person or company | `get_snapshot` |
| The long written report | `get_full_report` |
| How to reach one person | `enrich_person` |
| What people said about a brand or topic in the last day | `scan_for_mentions` |
| Companies with a recent filed reason to buy from you | `find_buyers_now` |
| What you already looked up (free) | `get_my_recent_research` |

Each tool's description states its cost in credits; the current plans and credits are at https://mentionfox.com/pricing?ref=gemini-cli . `GEMINI.md` tells the model to read the cost and tell you before spending.

## Privacy and limits

The extension only points Gemini CLI at `https://mentionfox.com/mcp`. What you type into a tool (a name, a company, a website) is sent to MentionFox to answer it. Do not use the results for credit, employment, insurance or housing decisions about a person.

Tested: the MentionFox MCP server at this address answers `initialize`, `tools/list` and a free tool call, and a paid `get_snapshot` call was accepted and charged but answered that the brief was still being written (3 December 2026 test run, over plain MCP with an access key). Not tested: inside Gemini CLI itself, including its browser sign-in step.

## Source and contact

https://github.com/OsakaSaul/mentionfox-gemini-extension . Questions: https://mentionfox.com/help?ref=gemini-cli

---

Part of the Fox family, made by one developer: [FoxAPIs](https://foxapis.com), [FoxPlug](https://foxplug.com/?utm_source=github&utm_medium=readme&utm_campaign=mentionfox-gemini-extension), [GetFoxChat](https://getfoxchat.com/?utm_source=github&utm_medium=readme&utm_campaign=mentionfox-gemini-extension) and [MentionFox](https://mentionfox.com/?utm_source=github&utm_medium=readme&utm_campaign=mentionfox-gemini-extension). Every product is listed at https://github.com/OsakaSaul/OsakaSaul .
