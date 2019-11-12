# lol-viewer

[Click here to view the web-app hosted on Heroku.](https://lol-viewer.herokuapp.com/)

lol-viewer uses the Riot Games API to retrieve League of Legends match information. The Riot Games API offers various endpoints to retrieve player information (know as "summoner's") and matches associated with these players. 

## Search Criteria
This web-app allows the user to search for matches by specifying a "summoner name" (the search criteria). If a summoner with that name exists, the user will be displayed a list of 40 matches associated with that summoner (match history). 

## Results Page and Filters
Once on this page, there is an option to filter these matches by "queue type". Queue types include different game-modes such as Ranked, Normal-Draft, and All-Random All-Mid. Selecting one of these filters will re-query the API for up to 40 matches of the specified queue type.

## Details Page
Each match will display with a "details" button. When clicked this button takes the user to the match summary page, which shows more detailed information on the match, including who won, scorelines, champions (in-game characters) used, and various other details. To get this information the Riot Games API is queried once more.

## Backend server
The Riot Games API does not allow direct client-side requests because it uses api keys to allow access to the api. To solve this problem i created a backend proxy which handles the requests from the client, forwards them to the API, and returns the results. This is hosted [here.](https://lol-viewer-backend.herokuapp.com/) 

## Example Queries
1. Navigate to the home page "/" (the link should take you there by default).
2. In the "Summoner Name" search box search for the summoner: "Rat Simulator"
3. A "summoner profile" should appear along with a list of matches under the "Match History" heading.
4. The profile will include the name of the summoner, their icon, and their account level.
5. The match history should contain up to 40 of their most recent matches. Each match should:
 - Display the champion (in-game character) played by the summoner.
 - The queue type (game mode).
 - The map the game was played on.
 - The date the game was played.
 - A details button.
6. Take note of the queue-types of the macthes displayed.
7. Use the "Queue Type" drop-down menu at the top of the page to filter matches. Select "URF".
8. Note the remaining matches. All of them should now have the label "Ultra-Rapid-Fire".
9. Feel free to try any of the other filters as well.
10. Now click on the details button of any match.
11. You should see a page which displays
 - The queue type.
 - The map (Summomer's Rift, or Howling Abyss).
 - The two teams, and the 5 players on each team.
 - Details about the players performance in that match.
 - One of the two teams should be marked as the (Winner).
12. Click the Home button at the top.
13. If you want, try searching another summoner. [Here is a link to the leaderboards](https://lolprofile.net/leaderboards/na), which has a list of the top players and their "summoner name".
14. Here is a list of other summoner names you could try:
 - Icarus73
 - CantManageAnger
 - Kynci22
 - Alchmyst
 - Sniffy the Rat
 - Grendeltoro
 - DeathHandsNP
 - King Trixter

## Notes on Grading
There is one issue that I could not work around. The Riot Games API refreshes API Keys daily, and there is no easy way to automatically generate new API keys. I have requested a permanent key, but have not heard back yet. The only solution is for me to manually update the API key every 24 hours.

*Please let me know when you are grading my prototype so that I can refresh the API key. Thank you!*
