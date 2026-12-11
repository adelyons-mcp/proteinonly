# ProteinOnly: Gemini CLI extension

Ask how much protein you've had today or this week, your streak, averages and best protein sources.

Ask Gemini CLI about your own [ProteinOnly](https://mcp.adelyons.com/proteinonly) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/proteinonly
```

## Connect

1. In the ProteinOnly app, open **Settings → Connect an AI assistant (web edition: Account → Connect an AI assistant)** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth proteinonly`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `day_log`, `protein_summary`, `streaks`, `top_sources`, `find_food`, `weekly_trend`, `log_food`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/proteinonly/mcp`.
Step-by-step setup: https://mcp.adelyons.com/proteinonly#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
