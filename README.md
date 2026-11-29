# BunnyNode Backend

The website and real-time backend for [BunnyNode](https://github.com/MiklKanikl/BunnyNode), a desktop node and flow-diagram editor.

The service provides:

- the BunnyNode home, download, and documentation pages
- room creation for collaborative sessions
- a WebSocket endpoint for joining rooms and synchronizing scene changes
- HTTP endpoints for reading room data and session status

## Requirements

- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/getting-started/installation/)

## Run locally

Clone the repository, then start the development server:

```
uv sync
uv run main.py
```

The server listens on `0.0.0.0:5000` by default. Open `http://localhost:5000` in a browser.

To choose another host or port:

```
uv run main.py 127.0.0.1 8080
```

## Pages

| Route | Description |
| --- | --- |
| `/` | Project overview |
| `/downloads` | BunnyNode download information |
| `/docs` | BunnyNode documentation |

## HTTP API

### Create a room

`GET /api/create_token/`

Creates a new room and returns its numeric room key. This endpoint is rate-limited to 10 requests per minute.

### Read room data

`GET /api/get_data/?key=<room-key>`

Or send a JSON POST request:

```json
{
  "key": 1234
}
```

The response contains the room version, nodes, and edges:

```json
{
  "version": 0,
  "nodes": [],
  "edges": []
}
```

Invalid or unknown keys return HTTP 400.

### Read session status

`GET /api/session_info/`

Returns the number of active sessions and the number of connected clients in each room.

## WebSocket protocol

Connect to `/ws` and send a join request as the first JSON message:

```json
{
  "type": "join",
  "room": 1234,
  "user_info": {
    "name": "Example User"
  }
}
```

After joining, the server sends a `joined` message containing the room snapshot and scene version.

Scene changes use the `scene_change` message:

```json
{
  "type": "scene_change",
  "version": 0,
  "changes": {
    "type": "nodes_modified",
    "nodes": []
  }
}
```

The server responds with `update_success` or `conflict`. It broadcasts accepted scene updates to the other clients in the room as `scene_update`.

Use `ping` to keep a session active and `leave` to disconnect intentionally:

```json
{"type": "ping"}
```

```json
{"type": "leave"}
```