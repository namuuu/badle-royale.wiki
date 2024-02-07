## Requests to the Hub
### requireLobbyFromCode (100)
> Tries to obtain the Lobby information from the associated code
- code: the code from the lobby you are searching

### createLobby (101)
> Asks the Hub to create a lobby with the specified information
- (code): the code that you want to give to the created lobby

## Responses received from the Hub
### requireLobbyFromCode
> IP and Port associated to the requested code
- lobbyFound - ip - port - code (200)
	- The request has been successful
- lobbyNotFound (500)
	- The lobby doesn't exist
- lobbyUnavailable (501)
	- The lobby is unavailable (maximum players reached, lobby has already started)
- missingArgument (506)
	- The hub didn't receive a proper code to search

### createLobby
> All the information associated to the Lobby you created
- lobbyCreated - ip - port - code (201)
	- The lobby was successfully created
- internalServerError (502)
	- An error occured during the process

## Requests to the Lobby
### joinLobby (102)
> Sends a connection request to the Lobby

### startGame (107)
> Sends a Start Game Request
- gameStart (106)
	- The Lobby has started and ready to play a game
- unabletoStart(506)
	- The Lobby is unable to start the game

### playWord (103)
> Input a word to the Lobby
- idPlayer
	- indicates which player just played
- word
	- The word the user wants to use as its input

## Responses received from the Lobby
### joinLobby (104)
> Confirmation of your connection if successful
- joinSuccess (202)
	- You will receive your idPlayer as argument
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
> The Lobby signals to the user that the game just began.

### startRound(108)
> Data sent by the lobby that indicates a new round starting, also giving the size of the new word.

### endRound(109)
> Data sent by the lobby that indicates that the current round is finished, therefore the user must stop playing the round
