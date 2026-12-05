\# IPL Cricket Analysis (2008-2024)



SQL analysis of 1,095 IPL matches and 260,920 ball-by-ball deliveries, with an interactive Tableau Public dashboard.



\*\*Live dashboard:\*\*\ [https://public.tableau.com:9443/views/IPLCricketAnalysis2008-2024/IPLDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link]



![IPL dashboard](Images/dashboard.png)





\## Tools

SQL (SQLite, DB Browser for SQLite) | Tableau Public | Excel (CSV checks)



\## Dataset

IPL Complete Dataset (2008-2024) from Kaggle: \[(https://www.kaggle.com/datasets/patrickb1912/ipl-complete-dataset-20082020)]

\- matches.csv: one row per match

\- deliveries.csv: one row per ball



\## Data cleaning

\- Standardised season labels (for example 2007/08 became 2008)

\- Merged renamed teams into their current names (for example Delhi Daredevils became Delhi Capitals)

\- Excluded matches with no result when calculating wins



\## Key insights

\- Mumbai Indians have the most wins (144), followed by Chennai Super Kings (138) and Kolkata Knight Riders (131).

\- Chennai Super Kings have a higher win rate (58.23%) than Mumbai Indians (55.17%).

\- The toss has little effect: toss winners won 554 of 1,090 decided matches (50.83%).

\- Virat Kohli leads run scoring with 8,014 runs, 1,245 more than Shikhar Dhawan (6,769).

\- Yuzvendra Chahal is the only bowler with over 200 wickets (205), and six of the top 10 wicket takers are spinners.

\- AB de Villiers has the most Player of the Match awards (25) despite ranking 7th in runs.

\- Matches per season rose from 58 in 2008 to 76 in 2013, and reached 74 in 2022 and 2023 with two new teams.



\## Files

\- `ipl\_queries.sql`: all cleaning and analysis queries

\- `outputs/`: query results used in the dashboard

\- `images/dashboard.png`: dashboard screenshot



\## Note

Figures come from this Kaggle dataset and may differ slightly from official IPL statistics.

