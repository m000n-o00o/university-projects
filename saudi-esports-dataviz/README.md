# Saudi Arabia in Global Esports

**Course:** Data Visualization (DS3302) · Group project (4 members)
**My part:** the Esports World Cup 2025 network graph, and building the final Tableau dashboard and story

**Question:** Where does Saudi Arabia stand in global esports, and what drives its earnings?

## Key insights
- Saudi Arabia ranks **25th of 183 countries** in all-time esports prize earnings ($17.13M), about 0.84% of the global total.
- It sits close to its peers: about $1.05M behind Spain (24th) and $95K ahead of Turkey (26th).
- **Rocket League** drives Saudi earnings: 32.7% of the country's total, and the source of all prize money for four of the top five Saudi players.
- **Team Falcons** ranks 13th among clubs worldwide ($18.70M).
- At EWC 2025, **Saudi clubs are the hub**: Team Falcons placed top 8 in 12 of 25 games, three more than any other club, and Saudi clubs together reached 15 of the 25 games.

## Visualizations

| View | Tool | Shows |
|---|---|---|
| Bar chart dashboard | Tableau | Saudi Arabia vs. nearby countries, Team Falcons vs. top clubs, top 5 Saudi players |
| Treemap | Tableau | Each country's share of global earnings |
| Choropleth map | Tableau | Earnings by country, with a switch between earnings and number of players |
| Network graph | Flourish | Which clubs connect the most games at EWC 2025 |

One color rule across all views: Saudi items in green, everything else in grey. In the final dashboard, selecting a country on the map highlights it in the treemap and the peers bar chart.

## My part: the network graph
[Open the interactive version on Flourish](https://public.flourish.studio/visualisation/31005818/)

- **Data:** top 8 placings of every EWC 2025 game that awards Club Championship points, collected from Liquipedia.
- **Cleaning:** kept one link per club per game at its best placing (200 rows to 189 links), credited joint rosters to the parent club following EWC rules, and removed the 70 clubs that placed in only one game, since they cannot connect games. Final network: **62 nodes (37 clubs, 25 games) and 119 links**.
- **Why a network:** the question is about connections. A bar chart can count games per club, but not show which games clubs share.
- **Why Flourish:** Tableau has no native network layout, which the project brief allowed us to work around.
- **Encodings:** node size = number of games placed (degree), color = Saudi club / other club / game, link width = Club Championship points of the placing (1,000 for 1st down to 50 for 8th). Labels appear only for the selected node and its neighbors, to avoid a cluttered "hairball".

I also merged the team's three Tableau workbooks into one file and built the final dashboard and the 4-point story, with the network embedded on its own story page.

## Data sources
- [Esports Earnings](https://www.esportsearnings.com/countries): countries, Saudi top players and top teams (accessed Nov 2026)
- [Liquipedia: Esports World Cup 2025](https://liquipedia.net/esports/Esports_World_Cup/2025)

## Files
| File | Content |
|---|---|
| `saudi-esports.twbx` | Tableau packaged workbook (dashboard and story, with the data). Opens in Tableau Desktop or Tableau Public |
| `design-notes.pdf` | Data, task abstraction and design decisions for every view |
