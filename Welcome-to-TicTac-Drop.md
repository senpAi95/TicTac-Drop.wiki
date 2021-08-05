# Design

Design and develop a backend service for playing a Token drop game allowing players to create games, post moves, query moves, and get state of the games.

Rules of the Game
Drop Token takes place on a 4x4 grid. A token is dropped along a column and said token goes to the lowest unoccupied row of the board. A player wins when they have 4 tokens next to each other either along a row, in a column, or on a diagonal. If the board is filled, and nobody has won then the game is a draw. Each player takes a turn, starting with player 1, until the game reaches either win or draw. If a player tries to put a token in a column that is already full, it results in an error state, and the player must play again until they play a valid move.
Users

Scale

Performance

Cost

[Functional Requirements](https://github.com/senpAi95/TicTac-Drop/wiki/Functional-Requirements)

Non Functional Requirements

High level design

Datamodel (Where/how to store data)

Individual components

Scale

Availability

Ratelimiter

Tradeoffs?
