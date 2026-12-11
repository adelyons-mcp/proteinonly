# ProteinOnly

The `proteinonly` MCP server (https://mcp.adelyons.com/proteinonly/mcp) reads the user's own ProteinOnly data, read-only:
Ask how much protein you've had today or this week, your streak, averages and best protein sources.
Use its tools (`day_log`, `protein_summary`, `streaks`, `top_sources`, `find_food`, `weekly_trend`, `log_food`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the ProteinOnly app (Settings → Connect an AI assistant (web edition: Account → Connect an AI assistant)). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/proteinonly.
