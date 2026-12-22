# College Sports API MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sports-data-hq-college-sports-mcp-cc832f46/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sports-data-hq-college-sports-mcp-cc832f46)

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-listed-8f1d27?style=flat-square)](https://registry.modelcontextprotocol.io/v0/servers?search=com.collegesportsapi/mcp)

**The college sports data API.** Scores, box scores, play-by-play, historical sportsbook lines, standings and our own team ratings for Division I football (FBS and FCS), men's and women's basketball, baseball and softball, on one key. REST and a remote MCP server, so the same account works from code and from Claude, ChatGPT, Cursor or any MCP client.

Website: https://collegesportsapi.com?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp · Docs: https://collegesportsapi.com/docs/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp · Get a key: https://app.collegesportsapi.com/signup?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp · Coverage and known limits: https://collegesportsapi.com/coverage/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp

## First call in plain Python

No package needed: standard library only. Set `COLLEGE_SPORTS_API_KEY` to your key (free at https://app.collegesportsapi.com/signup) and run this. `get_standings` costs 2 credits.

```python
import json, os, urllib.request

req = urllib.request.Request(
    "https://api.collegesportsapi.com/v1/football/get_standings",
    data=json.dumps({"season": 2026}).encode(),
    headers={"x-api-key": os.environ["COLLEGE_SPORTS_API_KEY"], "content-type": "application/json"},
)
with urllib.request.urlopen(req) as resp:
    data = json.load(resp)["data"]
    print("credits left:", resp.headers["x-credits-remaining"])
rows = next(v for v in data.values() if isinstance(v, list))
for row in rows[:5]:
    print(row)
```

Every tool works the same way: POST `https://api.collegesportsapi.com/v1/<sport>/<tool>`, JSON in, `{"data": ...}` out, with `X-Credits-Used` and `X-Credits-Remaining` headers.

## At a glance

- 122 tools across six leagues: football (FBS) 20, football (FCS) 14, men's basketball 32, women's basketball 25, baseball 18, softball 13. Each call costs 1 to 25 credits; the tables below have every price.
- Free: 500 credits every month, no card. Plans: Starter $19/month (10,000 credits), Pro $49/month (30,000 credits), Scale $149/month (125,000 credits), Business $299/month (300,000 credits). Every plan includes every sport and commercial use.
- History: football since 2004, men's basketball since 2013-14, women's basketball since 2014-15, baseball since 2010.
- Team ids are the same across sports, with a [crosswalk](https://collegesportsapi.com/crosswalk/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp) to other common ids and one page per [Division I school](https://collegesportsapi.com/teams/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp).
- Sportsbook lines are market data: opening and closing spreads, totals and moneylines beside the games they belong to. No picks, no stake sizing, no bet links.
- Independent: not affiliated with any school, conference or governing body.

## Connect an AI assistant (MCP)

Remote MCP server over Streamable HTTP: `https://mcp.collegesportsapi.com/mcp`

- **Claude, ChatGPT and other connector clients:** add `https://mcp.collegesportsapi.com/mcp` as a custom connector and sign in. No key to paste.
- **Clients that take a header:** send your key as `x-api-key`, read from the environment variable `COLLEGE_SPORTS_API_KEY` (see [llms-install.md](llms-install.md)). Never put a key in a URL or paste it into a chat with an AI assistant.

```json
{
  "mcpServers": {
    "college-sports-api": {
      "type": "http",
      "url": "https://mcp.collegesportsapi.com/mcp"
    }
  }
}
```

The server exposes four tools: `list_sports`, `find_tool`, `describe_tool` and `run_tool`. The first three are free; `run_tool` costs the credits of the tool it runs. Listing tools works without a key.

```
You:    "Which FBS teams had the best record against the spread in 2025?"
Claude: [calls find_tool, then run_tool with football get_odds]

You:    "Where did each team take its shots in last night's top-rated men's game?"
Claude: [calls run_tool with basketball/men get_plays]

You:    "Who leads Division I baseball in strikeouts per nine this season?"
Claude: [calls run_tool with baseball get_leaders]
```

## Tools and prices

### Football (FBS): 20 tools

`POST https://api.collegesportsapi.com/v1/football/<tool>` · [reference](https://collegesportsapi.com/docs/football/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp)

| Credits | Tools |
| --- | --- |
| 1 | list_teams |
| 2 | get_schedule, get_standings, get_ratings, get_rankings, search_players |
| 5 | get_games, get_team_stats, get_player_stats, get_player_leaders, get_line_at_time, get_bracket_forecast |
| 10 | get_game_detail, get_head_to_head, get_plays, get_odds, get_player_props, get_alt_lines |
| 25 | get_line_movement, get_prop_projections |

### Football (FCS): 14 tools

`POST https://api.collegesportsapi.com/v1/football/fcs/<tool>` · [reference](https://collegesportsapi.com/docs/football-fcs/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp)

| Credits | Tools |
| --- | --- |
| 1 | list_teams |
| 2 | get_schedule, get_standings, get_rankings, search_players |
| 5 | get_games, get_team_stats, get_player_stats, get_player_leaders |
| 10 | get_game_detail, get_head_to_head, get_plays, get_odds |
| 25 | get_line_movement |

### Men's basketball: 32 tools

`POST https://api.collegesportsapi.com/v1/basketball/men/<tool>` · [reference](https://collegesportsapi.com/docs/basketball-men/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp)

| Credits | Tools |
| --- | --- |
| 1 | list_teams, search_players, get_data_status |
| 2 | list_games, get_schedule, get_standings, get_ratings, get_rankings, get_roster |
| 5 | get_game, get_player, get_player_games, get_leaders, get_team_stats, get_odds, get_line_at_time, get_line_vs_close, get_rest_and_travel, get_game_probabilities, get_projected_field |
| 10 | get_plays, get_line_movement, get_player_props, get_prop_history, get_prop_movement, get_prop_probabilities, get_fair_prices, get_alt_lines |
| 25 | get_prop_correlation, get_prop_backtest, get_prop_projections, get_book_accuracy |

### Women's basketball: 25 tools

`POST https://api.collegesportsapi.com/v1/basketball/women/<tool>` · [reference](https://collegesportsapi.com/docs/basketball-women/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp)

| Credits | Tools |
| --- | --- |
| 1 | list_teams, search_players, get_data_status |
| 2 | list_games, get_schedule, get_standings, get_ratings, get_rankings, get_roster |
| 5 | get_game, get_player, get_player_games, get_leaders, get_team_stats, get_odds, get_line_at_time, get_line_vs_close, get_rest_and_travel, get_game_probabilities, get_projected_field |
| 10 | get_plays, get_line_movement, get_fair_prices |
| 25 | get_prop_projections, get_book_accuracy |

### Baseball: 18 tools

`POST https://api.collegesportsapi.com/v1/baseball/<tool>` · [reference](https://collegesportsapi.com/docs/baseball/?utm_source=github&utm_medium=readme&utm_campaign=college-sports-mcp)

| Credits | Tools |
| --- | --- |
| 1 | list_teams, search_players, get_data_status |
| 2 | get_games, get_schedule, get_standings, get_ratings, get_rankings |
| 5 | get_game, get_player, get_player_games, get_leaders, get_team_stats, get_odds, get_line_at_time |
| 10 | get_plate_appearances, get_line_movement |
| 25 | get_book_accuracy |

### Softball: 13 tools

`POST https://api.collegesportsapi.com/v1/softball/<tool>`

| Credits | Tools |
| --- | --- |
| 1 | list_teams, search_players, get_data_status |
| 2 | get_games, get_schedule, get_standings, get_rankings |
| 5 | get_game, get_player, get_player_games, get_leaders, get_team_stats |
| 25 | get_book_accuracy |

The live list for a league, with every argument: `GET https://api.collegesportsapi.com/v1/<sport>/tools`. OpenAPI: `https://api.collegesportsapi.com/v1/<sport>/openapi.json`.

## Licence

The files in this repository are MIT licensed. Data returned by the API is covered by the [terms of service](https://app.collegesportsapi.com/terms).
