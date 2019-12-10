### Domain Objects

**Comment** - A comment on a public match
  * user: String - the name of the user who made this comment
  * matchId: int - the id of the match the comment was made on
  * content: String - the content of the comment

**Team** - Represents a team of players who play matches together
  * name: String - the name of the team
  * players: String[] - the names of the users who are on this team
  * matches: String[] - the ids of the matches played by this team

**Match** - Represents the result of a match which belongs to a team
  * team: String - the name of the team which the match belongs to
  * date: Date - the date the match was played on
  * win: boolean - whether the team won or lost the match 'true' for a win, 'false' for a loss
  * type: one of("casual", "scrim", "tournament") - the nature of the match played.


Relationships

Users can have many comments attributed to them. (one to many)
Users(with the 'player' role) can have many teams; teams can have many players. (many to many)
Teams have many matches which belong to them. (one to many)
Matches only have one team which they are related to. (one to many)
