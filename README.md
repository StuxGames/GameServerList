<p align="center"><img src="https://global.media.stux.games/logo.png" height="80" alt="Stux.Games"></p>

# Game Server List - Generic Server Browser API

This repo contains a generic game server list written in Rust with the Axum framework which can be
used as an API for in-game server browsers. Uses WebSockets to connect new game servers and update
their state in real time. This should work with any game engine as long as it's able to send HTTP
requests and start WebSocket connections.

Originally written for Stux.Games' multiplayer game Flappie Race ([stux.games](https://stux.games)), where it runs
alongside [GameServerManager](https://github.com/StuxGames/GameServerManager).

## Features
- Automatically detects IP addresses of new game servers to stop them spoofing their IP.
- Automatically flags game servers originating from the same IP as the Game Server List as
"official" ones (can be useful on the game client).
- Unit tested
- Stores the following info for each game server:
  - Name: String
  - IP: IpAddr
  - TLS: bool
  - Port: u16
  - Official: bool
  - Players: u32 (updated in real time using messages from the game server)

## API Overview
- `GET /api/list/servers`: return a JSON list of active servers.
- `WebSocket /api/list/ws`: used to connect new game servers and update their state.
  - Must use text mode for messages
  - Must send some initial info to create an entry for the server
  - Can send more payloads to update game stats
  - See below for more details.

## Client Usage in Godot 4
This is how to use the API from a game server made with Godot 4; other game engines work the same way. Messages are
JSON, sent as WebSocket **text** messages.

1. Connect a WebSocket to `<your server list URL>/api/list/ws` with the subprotocol `json`
2. Once it's open, send the server's details: `{"name": <server name>, "tls": <bool>, "port": <int>}`
3. Whenever the player count changes, send `{"players": <int>}`

```gdscript
var ws := WebSocketPeer.new()
var announced := false

func _ready() -> void:
    ws.supported_protocols = PackedStringArray(["json"])
    var err := ws.connect_to_url("wss://list.example.com/api/list/ws")
    assert(err == OK)

func _process(_delta: float) -> void:
    ws.poll()
    if ws.get_ready_state() == WebSocketPeer.STATE_OPEN and not announced:
        announced = true
        # 1. Create this server's entry in the list
        ws.send_text(JSON.stringify({"name": server_name, "tls": use_tls, "port": port}))

# 2. Call this whenever someone joins or leaves
func update_players(count: int) -> void:
    ws.send_text(JSON.stringify({"players": count}))
```

If the connection closes (`get_ready_state()` becomes `STATE_CLOSED`), connect again and resend the server's details.

## Running the Server List
Can either be compiled and run standalone or through the Docker images provided on Dockerhub at
[`stuxgames/gameserverlist`](https://hub.docker.com/repository/docker/stuxgames/gameserverlist/general).

### Docker
Docker images are automatically built from the `main` branch for every commit.
Ensure you have Docker installed and then run:
```
docker pull stuxgames/gameserverlist:latest
docker run stuxgames/gameserverlist
```
See [this page](https://hub.docker.com/repository/docker/stuxgames/gameserverlist/general) for more
details on available versions.

### Standalone
First ensure you have Rust and cargo installed on your system and then use:
```bash
cargo run
```

## Versioning

This project is in its pre-stable stage and uses [Semantic Versioning](https://semver.org) on `0.x.y`; its first stable
release will be its first [Date Versioning](https://datevers.ing) release. See [CHANGELOG.md](CHANGELOG.md) for every
release and [CONTRIBUTING.md](CONTRIBUTING.md) for how releases and the `test` → `staging` → `main` branches work.
