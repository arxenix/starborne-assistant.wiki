# Map
Send GET to `${ServerUrl}/api/Map/GetMap` with headers `Content-Type: application/x-msgpack` and your access token. You will receive MessagePack'd data back. You do NOT need a fully established connection to retrieve the game map.

# Other

```
		STATIONS: "/api/Player/GetStations",
		PLAYERS: "/api/Player/GetPlayers",
		ALLIANCES: "/api/Player/GetAlliances",
		EMPIRES: "/api/Player/GetEmpires",
		CLAIM_PROVIDERS: "/api/Player/GetClaimProviders",
```

You can also fetch station data, player data, alliance data, empire data, etc. But I believe the game connection must be fully established (EnterGame sent)

