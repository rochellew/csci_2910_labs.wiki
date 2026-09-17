# Lab 04: MLB Standings per Team

## Objective

In the PokeAPI demo, you aw how to call a REST API, pull a few fields out
of a JSON response, and display them in a table. In this lab, you will do
the same thing with a live sports data feed: the MLB Stats API. By the end,
your script will fetch the current standings for one MLB league/season, extract
each team's home, away, and overall win-loss record, and print a
color-coded standings table sorted from best record to worst.

> [!NOTE]
> Starter code: `mlb_standings_starter.py`. Fill in the `TODO` comments based onteh instructions below..
>
> Download or copy the starter code <a href="https://github.com/rochellew/csci_2910_labs/blob/main/mlb_standings_starter.py" target="_blank">here</a>.

## The MLB Stats API

> [!IMPORTANT]
> Y'all better read this!!!

The MLB Stats API (`statsapi.mlb.com`) is the API that powers MLB.com's own
scoreboards and stats pages. It is not the same as PokeAPI in one important
way: MLB does not publish free, public documentation for it. Full docs
exist at `docs.statsapi.mlb.com`, but that site sits behind an MLB partner
login, so we cannot use it in class.

Instead, developers rely on a well-known, community-maintained reference
that documents the same endpoints by observing real responses:

- Endpoint reference (unofficial): https://github.com/toddrob99/MLB-StatsAPI/wiki/Endpoints
- Full wiki (unofficial): https://github.com/toddrob99/MLB-StatsAPI/wiki

That project's own disclaimer is worth repeating: this documentation is
provided for reference only, without warranty, and its authors are not
affiliated with MLB. Treat it the way you would treat any third-party API
notes - useful, but verify against the real response when in doubt (which
is exactly what Part 2 below has you do).

> [!NOTE]
> This is also a goodand realistic lesson: a lot of APIs you will use are only "documented" by a mix of official pages, community wikis, and reading the actual JSON. Knowing how to explore an under-documented API is a real skill worth developing further.

## Baseball Terms to know

If you don't follow baseball, here are the terms you need for this lab:

- **League** - MLB (Major League Baseball) has two leagues: the American League (AL) and the
  National League (NL). The API refers to them by ID: `103` = AL, `104` = NL.
- **Division** - each league is split into three divisions (East, Central,
  West) of five teams each. The standings response groups teams by division.
- **Regular season** - the ~162-game season each team plays before the
  playoffs. This is why the script passes `standingsTypes=regularSeason` -
  otherwise you might get playoff or spring-training records mixed in.
- **Win-loss record** - a team's number of wins and losses, written like
  `95-67` (95 wins, 67 losses).
- **Winning percentage (pct)** - wins divided by games played, e.g. a
  95-67 record is a `.586` winning percentage (58.6%). This is the standard
  way to rank teams, since teams don't all play the same number of games at
  any given point in the season.
- **Home / away record** - a team's win-loss record specifically in games
  played at their own ballpark (home) versus at another team's ballpark
  (away).
- **Games back (GB)** - how many games behind the division leader a team
  is. You won't need this field for the lab, but you will see it in the
  raw JSON.
- **Streak** - a team's current run of consecutive wins or losses, e.g.
  `W1` means "won the last 1 game," `L3` means "lost the last 3 games."
  Also not required, but useful for the stretch goal below.
- **Standings** - the ranked table of teams and their records. This is the
  thing you are building.

## Part 1: Explore the API in Your Browser

Before writing any code, visit this URL in your browser:

```
https://statsapi.mlb.com/api/v1/standings?leagueId=104&season=2024&standingsTypes=regularSeason
```

This asks for National League (`leagueId=104`) regular-season standings for
the 2024 season. Try changing `leagueId` to `103` for the American League,
or `season` to a different year, and reload.

Use your browser's search (Ctrl+F / Cmd+F) to find `"Phillies"` in the raw
JSON, and look at the object it belongs to. 

> [!IMPORTANT]
> You should be able to spot its
win-loss record before you write a single line of Python.

## Part 2: Understand the JSON

The response is one big object. The part you care about is nested like this
(irrelevant fields removed):

```json
{
  "records": [
    {
      "league": { "id": 104 },
      "teamRecords": [
        {
          "team": { "name": "Phillies" },
          "leagueRecord": { "wins": 95, "losses": 67, "pct": ".586" },
          "records": {
            "overallRecords": [
              { "type": "home", "wins": 54, "losses": 27, "pct": ".667" },
              { "type": "away", "wins": 41, "losses": 40, "pct": ".506" }
            ]
          }
        }
      ]
    }
  ]
}
```

The keys you need for this lab:

| JSON path (relative to one team) | What it is | Example |
| --- | --- | --- |
| `team.name` | The team's name | `"Phillies"` |
| `leagueRecord` | The team's overall record for the season | `{"wins": 95, "losses": 67, "pct": ".586"}` |
| `records.overallRecords` | A list of home/away split records | `[{"type": "home", ...}, {"type": "away", ...}]` |

Watch the naming closely - it trips people up: `leagueRecord` (singular)
holds the team's **overall** record for the whole season, while
`records.overallRecords` (plural) actually holds the **home/away split**
records, not an "overall" record. This is exactly the kind of naming
confusion you will run into with real-world APIs, and why Part 1 (reading
the raw response yourself) matters more than trusting any summary,
including this one.

The top level of the response also has a `records` list with one entry
*per division* - that's why the extraction code needs two nested loops:
one over divisions, one over the teams within each division.

## Part 3: Fill In the Starter Code

Open `mlb_standings_starter.py`. It defines the same four functions as the
finished `mlb_stats.py`, with the logic replaced by `TODO` comments:

1. **`fetch_mlb_data(league, season)`** - build the request URL, send a GET
   request with `requests.get()`, and return the parsed JSON on a `200`
   response (or `None`, with an error message, otherwise). This is the same
   pattern as `fetch_pokemon()` in `pokeapi_console_demo.py`.
2. **`extract_team_stats(mlb_json)`** - walk the nested JSON described
   above and build a flat list of dicts, one per team, with keys `"team"`,
   `"home"`, `"away"`, and `"overall"`.
3. **`colorize_pct(record)`** - format a record as `"wins-losses (pct)"`,
   in green if `pct >= .500` and red otherwise. The color codes
   (`RED`, `GREEN`, `RESET`) are already defined for you at the top of the
   file; they are just special character sequences that most terminals
   interpret as "change text color" instead of printing visible characters.
4. **`build_standings_table(team_data)`** - sort the teams by overall
   winning percentage (best first) and build a `PrettyTable` with columns
   `Team`, `Home`, `Away`, `Overall`.

You can choose to run this script through the terminal command, if you wish, with the following:

```
python mlb_standings_starter.py
```

## Expected Output

Once everything is filled in, running the script should print a table like
this (colors won't show here, but winning records print in green and
losing records print in red in your terminal):

```
+------------------------+---------------+---------------+----------------+
| Team                   | Home          | Away          | Overall        |
+------------------------+---------------+---------------+----------------+
| Phillies               | 54-27 (.667)  | 41-40 (.506)  | 95-67 (.586)   |
| Braves                 | ...           | ...           | ...            |
+------------------------+---------------+---------------+----------------+
```

Rows should be sorted best record to worst.

Below is a screenshot of what you should expect to see in your output:
<div align = "center">
<img width="488" height="344" alt="image" src="https://github.com/user-attachments/assets/6bc4ec1f-432d-48c7-b760-3051cf7a444b" />
</div>

## Submission

Turn in your completed script (the `.py` or `.ipynb` (Jupyter) file to the drop box on D2L by the specified d ue date.

## Reference Links

- MLB Stats API endpoint reference (unofficial, community-maintained): https://github.com/toddrob99/MLB-StatsAPI/wiki/Endpoints
- MLB Stats API wiki home (unofficial): https://github.com/toddrob99/MLB-StatsAPI/wiki
- `requests` library documentation: https://requests.readthedocs.io/
- `prettytable` on PyPI: https://pypi.org/project/prettytable/
