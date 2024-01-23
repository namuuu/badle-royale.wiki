## Requests to the Hub
### requireLobbyFromCode
- code: the code from the lobby you are searching

### createLobby
- (code): the code that you want to give to the created lobby

## Responses received from the Hub
### requireLobbyFromCode
- lobbyFound - ip - port
	- The request has been successful
- lobbyNotFound
	- The lobby doesn't exist
- lobbyUnavailable
	- The lobby is unavailable (maximum players reached, lobby has already started)

### createLobby
- lobbyCreated - ip - port - code
	- The lobby was successfully created
- internalServerError
	- An error occured during the process

## Requests to the Lobby
### joinLobby

## Responses received from the Lobby
### joinLobby