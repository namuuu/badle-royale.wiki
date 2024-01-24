## Requests to the User
### joinLobby
> Answer to the joinLobby request from the user.
- joinSuccess
- serverUnavailable
	- The server is currently in an unavailable state (the game has already started, ended...)
- serverFull
	- The server has reached its maximum player capacity

### gameStart
> Sends a notification to the player that the game has started.

## Requests received from the User
### joinLobby
> The user wants to join the lobby. The lobby checks the game state to add the player to the game.

### playWord
> The user wants to use a chosen word in the game.
- advanceStep - wordCode - triesLeft
    - wordCode: a code that indicates whether the letter is correct, incorrect, or in the wrong position (see [Codewords](https://github.com/namuuu/badle-royale/wiki/Miscellaneous#codewords))
    - triesLeft: The number of tries left before being automatically ejected out of the game.
- success
    - The user succesfully guessed the word!
- outOfTries
    - The user guessed wrong and is now out of attempts.