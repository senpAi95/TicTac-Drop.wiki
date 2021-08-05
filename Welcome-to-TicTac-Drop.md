# Design

### Aim
Design and develop a backend service for playing a Token drop game allowing players to create games, post moves, query moves, and get state of the games.

Rules of the Game
Drop Token takes place on a 4x4 grid. A token is dropped along a column and said token goes to the lowest unoccupied row of the board. A player wins when they have 4 tokens next to each other either along a row, in a column, or on a diagonal. If the board is filled, and nobody has won then the game is a draw. Each player takes a turn, starting with player 1, until the game reaches either win or draw. If a player tries to put a token in a column that is already full, it results in an error state, and the player must play again until they play a valid move.

### Users
Players who can play the game

### Scale
* Should be scaled to thousands of games in parallel.
* How many read queries per second? Assuming games are around 10000 to 15000 we should expect same number of queries per second.
* How much data is queried per request?
 Depends on our data model, currently its no more than 550 Bytes which is equal to 7.86 MB/s from Database.

### Performance
How fast our system can be be for a request?
ColdStart vs WarmStart (110 ms vs 8 ms)

### Cost
Minimize cost of development ? YES 
Minimize cost of maintenance ? NO
Because of initial development. If choosing for easy maintenance we can choose Amazon services.

### [Functional Requirements](https://github.com/senpAi95/TicTac-Drop/wiki/Functional-Requirements)

Non Functional Requirements
System Quality. (should be fast, consistent, fault tolerant, secure)

High level design

Datamodel (Where/how to store data)

Individual components

### Scale
LoadBalancer, Horizontal scaling

### Availability
system availability by instances

### Ratelimiter
Plans for implementations of RateLimiter.
Each game can be behind a key and we if things go wrong we can disable that key for our system.

### Tradeoffs?
Chose consistency over availability for DB. (Game transaction should be consistent over easily available or stale reads)
