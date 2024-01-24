## Requests to the User
### joinLobby (104)
> Answer to the joinLobby request from the user.
- joinSuccess (202)
- serverUnavailable (503)
	- The server is currently in an unavailable state (the game has already started, ended...)
- serverFull (504)
	- The server has reached its maximum player capacity

### answerWord (105)
- advanceStep - codeword - triesLeft (203)
    - codeword: a code that indicates whether the letter is correct, incorrect, or in the wrong position (see [Codewords](https://github.com/namuuu/badle-royale/wiki/Miscellaneous#codewords))
    - triesLeft: The number of tries left before being automatically ejected out of the game
- success (204)
    - The user succesfully guessed the word
- outOfTries (505)
    - The user guessed wrong and is now out of attempts

### gameStart (106)
> Sends a notification to the player that the game has started.

## Requests received from the User
### joinLobby (102)
> The user wants to join the lobby. The lobby checks the game state to add the player to the game.

### playWord (103)
> The user wants to use a chosen word in the game.
- word
	- The word the user wants to use as its input