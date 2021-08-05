
#### Minimal Requirements
* Each game is between k = 2 individuals, basic board size is 4x4 (number of columns x number of rows)
* A player can quit a game at every moment while the game is still in progress. The game will continue as long as there are 2 or more active players and the game is not done. In case only a single player is left, that player is considered the winner.
* The backend should validate that a move move is valid (it's the player's turn, column is not already full)
* The backend should identify a winning state.
* Multiple games may be running at the same time.


GET /drop_token - Return all in-progress games.
```
Output
{ 
  "games" : ["gameid1", "gameid2"] 
}

Status codes:
● 200 - OK. On success
```

POST /drop_token - Create a new game.
```
Input:

{ 
"players": ["player1", "player2"],
"columns": 4,
"rows": 4
}

Output:
{ "gameId": "some_string_token"}
Status codes
● 200 - OK. On success
● 400 - Malformed request
```
GET /drop_token/{gameId} - Get the state of the game.
```
Output:
{ 
"players" : ["player1", "player2"], # Initial list of players.
"state": "DONE/IN_PROGRESS",
"winner": "player1", # in case of draw, winner will be null, state will be DONE.
# in case game is still in progess, key should not exist.
}

Status codes
● 200 - OK. On success
● 400 - Malformed request
● 404 - Game/moves not found.
```
GET /drop_token/{gameId}/moves- Get (sub) list of the moves played.
Optional Query parameters: GET /drop_token/{gameId}/moves?start=0&until=1.
```
Output:
{
"moves": [
{"type": "MOVE", "player": "player1", "column":1},
{"type": "QUIT", "player": "player2"}
 ]
}
Status codes
● 200 - OK. On success
● 400 - Malformed request
● 404 - Game/moves not found.
```

POST /drop_token/{gameId}/{playerId} - Post a move.
```
Input:
{
"column" : 2
}

Output:
{
"move": "{gameId}/moves/{move_number}"
}

Status codes
200 - OK. On success
400 - Malformed input. Illegal move
404 - Game not found or player is not a part of it.
409 - Player tried to post when it's not their turn.
```

GET /drop_token/{gameId}/moves/{move_number} - Return the move.
```
Output:
{
"type" : "MOVE",
"player": "player1",
"column": 2
}

Status codes
● 200 - OK. On success
● 400 - Malformed request
● 404 - Game/moves not found.
```

DELETE /drop_token/{gameId}/{playerId} - Player quits from game.
```
Status codes
● 202 - OK. On success
● 404 - Game not found or player is not a part of it.
● 410 - Game is already in DONE state.
```