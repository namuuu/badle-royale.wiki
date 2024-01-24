## Requests to the Hub
### requireLobbyFromCode
> Tries to obtain the Lobby information from the associated code
- code: the code from the lobby you are searching

### createLobby
> Asks the Hub to create a lobby with the specified information
- (code): the code that you want to give to the created lobby

## Responses received from the Hub
### requireLobbyFromCode
> IP and Port associated to the requested code
- lobbyFound - ip - port
	- The request has been successful
- lobbyNotFound
	- The lobby doesn't exist
- lobbyUnavailable
	- The lobby is unavailable (maximum players reached, lobby has already started)

### createLobby
> All the information associated to the Lobby you created
- lobbyCreated - ip - port - code
	- The lobby was successfully created
- internalServerError
	- An error occured during the process

## Requests to the Lobby
### joinLobby
> Sends a connection request to the Lobby

### playWord
> Input a word to the Lobby
- advanceStep - codeword - triesLeft
    - codeword: a code that indicates whether the letter is correct, incorrect, or in the wrong position (see [Codewords](https://github.com/namuuu/badle-royale/wiki/Miscellaneous#codewords))
    - triesLeft: The number of tries left before being automatically ejected out of the game
- success
    - The user succesfully guessed the word
- outOfTries
    - The user guessed wrong and is now out of attempts

## Responses received from the Lobby
### joinLobby
> Confirmation of your connection if successful
- joinSuccess
- serverUnavailable
	- The server is currently in an unavailable state (the game has already started, ended...)
- serverFull
	- The server has reached its maximum player capacity