##Functions
>**Note:** To test or use functions in terminal first import tournament.py before attempting to call any of these functions by entering `import tournament`.

>**Note:** All functions need to be proceeded by `tournament.` e.g. `tournament.playerStandings()`

**deleteMatches()**
Remove all the match records from the database.


**deletePlayers(tournament)**
Remove all the player records that belong a chosen tournament from the database. If no *tournament* argument is passed function while delete all players from database regardless of tournament.


**deleteTournament(tournament)**
Remove a tournament and all the player records from the database.
contestants

Args:
- Tournament: The tournament name which is a none required argument. Should be a single string.
  - two word example *Fake_Tournment*

**countPlayers()**:
Returns the number of players currently registered.


**registerPlayer(name, tournament=None)**
Adds a player to the tournament database. The database assigns a unique serial id number for the player.

Args:
- Name: The player's full name.
- Tournament: The tournament name which is a none required argument. Should be a single string.
  - two word example *Fake_Tournment*


**playerStandings(tournament=None)**
Returns a list of the players and their win records, sorted by wins.

The first entry in the list should be the player in first place, or a
player tied for first place if there is currently a tie.

Args:
- Tournament: The tournament name which is a none required argument. Should be a single string, two word example

Returns:
A list of tuples, each of which contains (id, name, wins, matches):
- id: the player's unique id (assigned by the database)
- name: the player's full name (as registered)
- wins: the number of matches the player has won
- matches: the number of matches the player has played
- `[(117, 'Bruno Walton', 0L, 0L), (118, "Boots O'Neal", 0L, 0L), (119, 'Cathy Burton', 0L, 0L), (120, 'Diane Grant', 0L, 0L)]`

**findtournament(tournament)**
Finds the current standings of for the named tournament.

Args:
- Tournament: The tournament name which is a none required argument. Should be a single string, two word example


**reportMatch(contestant, opponent, result)**:
Records the outcome of a single match between two players. Reads as contestant faced opponent and result was

Args:
- contestant:  the id number of the player who won
- opponent:  the id number of the player who lost
- result: result of the match


**findplayed(player):**
Create search wording for finding players depending case.
ex: `SELECT opponent FROM matches where contestant is null;`

Args:
- player: the player's full name (as registered)

**tournamentfind(tournament)**
Used make seach wording for getting a tournament depeding case.
Returns players in lowerest to highest order, because bye matches are
paired first and lower ranked players should play byes first.
ex: `SELECT * FROM standings ORDER BY points ASC, omw ASC;`

Args:
- tournament: The tournament name which is a none required argument. Should be a single string, two word example

**swissPairings(tournament)**
Returns a list of pairs of players for the next round of a match.

Each player appears exactly once in the pairings.  Each player is paired
with another player with an equal or nearly-equal win record, that is, a
player adjacent to him or her in the standings.

Args:
- tournament: The tournament name which is a none required argument. Should be a single string, two word example

Returns:
A list of tuples, each of which contains (id1, name1, id2, name2)
- id1: the first player's unique id
- name1: the first player's name
- id2: the second player's unique id
- name2: the second player's name
- example: `((73, 'Fluttershy', 75, 'Pinkie Pie'), (72, 'Twilight Sparkle', 74, 'Applejack'))`

**addContestants(contestants, tournament)**
Used to insert a list of contestants into the database. Takes two required arguments contestants which is a list of players and tournament which is the name of the tournament.

Args:
- contestants: A list if contestants that will be insert into database.
- tournament: The tournament name which is a none required argument. Should be a single string, two word example


**simtournament(contestants, tournament)**
This function is use to simulate a swiss pairing tournament. Takes two required arguments contestants which is a list of players and tournament which is the name of the tournament

Args:
- contestants: A list if contestants that will be insert into database.
- tournament: The tournament name which is a none required argument. Should be a single string, two word example

Returns:
- Tournament results listing first to last place
```
Tournament Fake_Tournament_0 with 9 players will lasted 4 rounds.
Final Results
1. Shazman with 10 pionts and record of 3 - 1 - 0 omw 5
2. Superman with 7 pionts and record of 2 - 1 - 1 omw 6
3. Green_Lantern with 6 pionts and record of 1 - 3 - 0 omw 4
4. Atom with 6 pionts and record of 1 - 3 - 0 omw 4
5. Flash with 5 pionts and record of 1 - 2 - 1 omw 6
6. Aquaman with 5 pionts and record of 1 - 2 - 1 omw 6
7. Cycborg with 5 pionts and record of 1 - 2 - 1 omw 5
8. Batman with 4 pionts and record of 1 - 1 - 2 omw 5
9. Wonder_Woman with 4 pionts and record of 1 - 1 - 2 omw 3
```
