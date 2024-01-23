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

## Responses received from the Lobby
### joinLobby
> Confirmation of your connection if successful
- joinSuccess