## Requests to the Hub

> requireLobbyFromCode
- code: the code from the lobby you are searching

## Responses received from the Hub
> requireLobbyFromCode
- lobbyFound - ip - port
	- The request has been successful
- lobbyNotFound
	- The lobby doesn't exist
- lobbyUnavailable
	- The lobby is unavailable (maximum players reached, lobby has already started)