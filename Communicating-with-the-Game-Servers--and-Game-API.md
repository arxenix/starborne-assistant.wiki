The starborne client communicates with the game through 3 methods:
1. Base HTTP API (GlobalApiUrl in the code): https://sba.starborne.com
2. the Game server's HTTP API e.g. https://starbornegameserver-live-02.azurewebsites.net/
3. a SignalR WebSocket connection to the game server e.g: https://starbornegameserver-live-02.azurewebsites.net/GameHub

If you want to make an application that interacts with the starborne servers, I highly recommend doing it in a language that Microsoft officially supports for its SignalR clients. (TypeScript, C#, or Java). Unfortunately at this time, it seems to be impossible to connect *directly* to the game servers via a browser due to restrictions on the browser WebSocket API

The connection steps are as follows:

1. Obtain an authentication token from the HTTP api
    1. The API uses OAuth and implements grant types `refresh_token` and `password`. POST to `${GlobalApiUrl}/Token`
    2. To login with username and password, send the following data (application/x-www-form-urlencoded)
    - `grant_type: password`
    - `username: ${USERNAME}`
    - `password: ${PASSWORD}`
    - `client_id: StarborneClientApp`
    - `client_secret: starborneclients.123`
    3. The response will be JSON, and will include the fields `refresh_token` and `access_token`. The access token is what is used to authenticate your requests. The refresh token can be used to refresh the access token, without resubmitting the username and password (use grant_type: refresh_token) 

           {
               "access_token": "**REDACTED**",
               "token_type": "bearer",
               "expires_in": 1799,
               "refresh_token": "**REDACTED**",
               "client_id": "StarborneClientApp",
               "userName": "arxenix",
               ".issued": "Sun, 03 May 2020 17:56:08 GMT",
               ".expires": "Sun, 03 May 2020 18:26:08 GMT",
               "roles": "User",
               "is_confirmed": false,
               "userId": "**REDACTED**"
           }

    4. We can now use the access token to authenticate requests we make to any endpoints. We do this by adding the header `Authorization: Bearer ${ACCESS_TOKEN}`.
3. Get the list of games
    1. POST `${GlobalApiUrl}/api/Player/ListGames` with our access token header
    2. response will be JSON, as follows: 

           {
               "DateReceived": "2020-05-03T17:56:23.3500834Z",
               "Games": [
                 {
                   "Id": 98,
                   "Name": "Beta #1",
                   "DateStarted": "2020-04-02T13:00:37.927",
                   "DateEnding": "2020-06-11T13:00:37.927",
                   "ScheduledMaintenance": null,
                   "DateWhenCompleted": null,
                   "RoleRequiredToAccess": 1,
                   "PlayersMaximum": 3476,
                   "PlayersJoined": 3476,
                   "PlayersOnline": 115,
                   "Version": "0.0.0.0",
                   "ServerId": null,
                   "HasRequestingPlayer": true,
                   "RequestingPlayerSector": 5,
                   "EmpireStatus": 10,
                   "EmpireStatusChange": "2020-04-03T01:29:43.197",
                   "StationCount": 0,
                   "ServerStatus": 2,
                   "ServerType": 0,
                   "IsRestricted": false,
                   "DateWhenServerStatusInfoExpires": "2020-05-03T17:59:47.547",
                   "Server": {
                     "Id": "4db2989d-ae2a-4373-a6cf-2415ee620cea",
                     "Url": "https://starbornegameserver-live-01.azurewebsites.net"
                   },
                   "ClientPatchkitSecret": "8a7016c07680d34c60133c03ac23df3f",
                   "IsPlayerEligible": true
                 },
                 ...
               ]
           }
    3. The game server API URL (ServerUrl) is at `Games[index].Server.Url
    4. The game server Id (GameId) is at `Games[index].Id`
4. Join specific game server
    1. POST to `${GlobalApiUrl}/api/Player/JoinServer` with data (application/x-www-form-urlencoded):
        - `GameId: ${GameId}`

    2. Response JSON will contain the important fields `PlayerIdGlobal`, `PlayerJoinToken`, and `ServerUrl`. 

           {
                "PlayerIdGlobal": "**REDACTED**",
                "GameName": "Beta #1",
                "PlayerJoinToken": "**REDACTED**",
                "ServerUrl": "https://starbornegameserver-live-01.azurewebsites.net"
           }
5. Establish SignalR WebSocket connection
    1. The client communicates with the game server via SignalR using a websocket backend at `${ServerUrl}/GameHub`
    2. The server requires the access token header to be sent along with the websocket. Unfortunately, this is impossible in a web browser. Therefore, all custom clients need to be running on-device/on-server. See [here](https://docs.microsoft.com/en-us/aspnet/core/signalr/authn-and-authz?view=aspnetcore-3.1#bearer-token-authentication) for details.
    3. Use one of Microsoft's signalR client libs to do this. Take a look at the decompiled code to see how exactly the HubConnection is built (`Starborne.Client.Assets.Code.Components.Network.GameServerHandler.CreateHubRelay(string)`)
6. Once connected, send an "EnterGame" SignalR message with the required parameters.

        {
            PlayerIdGlobal: ${PlayerIdGlobal},
            PlayerJoinToken: ${PlayerJoinToken},
            IsBot: false,
            VersionValue: ${GAME_CLIENT_VERSION},
            PlayerJoinRole: 1, // RoleType.User
            ClientType: 3 // ClientType.Game
        }
    
7. Now, you are fully connected! You will start receiving all SignalR messages and can send any SignalR messages that require the player to be connected to the server. 
8. To figure out what SignalR messages you can send and their required parameters, you will need to decompile the game with dnSpy and look at the code. Most of what you will need is in the class `Starborne.Client.Assets.Code.SignalR.ClientGameHub`