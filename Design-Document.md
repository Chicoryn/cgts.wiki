# Computer Go Tournament Server (CGTS)

## High-level Architecture Diagram

```
┌────────────────────────┐
│ heroku                 │
│       ┌─────────────┐  │
│       │  postgres   │  │
│       └─────────────┘  │
│              ▲         │        ┌──────────────────┐
│              │         │        │ internet         │
│          ┌───┴───┐     │  HTTP  │      ┌───────┐   │
│          │ cgts  │◄────┼────────┼──────┤ user  │   │
│          └───────┘     │        │      └───────┘   │
│              ▲         │        │                  │
│              │         │        └──────────────────┘            
└──────────────┼─────────┘
               │
               │ REST
               │
┌──────────────┼─────────────────────────┐
│ distributed  ├──────────────┐          │
│        ┌─────┴─────┐  ┌─────┴─────┐    │
│        │cgts_client│  │cgts_client│    │
│        └───────────┘  └───────────┘    │
│                                        │
└────────────────────────────────────────┘
```

### Actors

- `cgts` is a web application that coordinates all tournament participators and presents a web UI for creating and monitoring tournaments.
- `cgts_client` is a GTP [[1]](https://www.lysator.liu.se/~gunnar/gtp/) program that is participating in a tournament.
- `postgres` is a SQL database server.
- `user` is an web browser.

### `cgts`

Is a web application that provides a web UI for managing tournaments between multiple connected `cgts_client` applications.

#### Web UI

The web application should provide a _modern_ interface that allows a user to:

- create a new tournament with basic configuration in regard to the number of games to play.
- create a new engines inside of a tournament (this action create keys that can be used to connect with a `cgts_client`).
- monitor games being played live.
- view statistics about current and past tournaments.

#### API endpoints

##### `/api/v1/heartbeat/:key`

Is a long polling `GET` route that blocks for up to 3 seconds waiting for any action that is required by the connected client. If this endpoint times out then it replies with a status code 204 (no content), otherwise it returns a JSON object with three keys:

- `sequence` is all moves played in the game so far. This should be enough to completely reproduce the game state from scratch if necessary.
- `action` is the action the client is requested to take.
- `webhook_url` is an URL that the response should be provided to.

```json
{
  "sequence": ["…", "…", "…"],
  "action": "…",
  "webhook_url": "…"
}
```

##### `/api/v1/hook/:key`

Is a `POST` route that clients should use to provide the response to actions. It takes a JSON body with one key and always returns status 200 (OK):

- `response` the content of the GTP response.

```json
{
  "response": "…"
}
```

### `cgts_client`

Is a pypi [[2]](https://pypi.org/) package that acts as a proxy between a GTP program (ran as a subprocess) and an upstream `cgts` server. The client communicate with the `cgts` server using a set of RESTful APIs and web hooks.

#### Runtime example

```
cgts_client requests https://cgts.herokuapp.com/api/v1/heartbeat/fFhK7as6qD
cgts_client receives {"sequence": […], "action": "genmove b", "webhook_url": "https://cgts.herokuapp.com/api/v1/hook/VeLjyQa7ea" }
cgts_client → 1000 genmove b
cgts_client ← =1000 d4
cgts_client requests https://cgts.herokuapp.com/api/v1/hook/VeLjyQa7ea with data {"response": "d4"}
cgts_client receives status 200 (OK)
cgts_client requests https://cgts.herokuapp.com/api/v1/heartbeat/fFhK7as6qD
cgts_client receives status 204 (no content)
cgts_client requests https://cgts.herokuapp.com/api/v1/heartbeat/fFhK7as6qD
cgts_client receives {"sequence": […], "action": "genmove b", "webhook_url": "https://cgts.herokuapp.com/api/v1/hook/SW4Ju4BpO4" }
cgts_client → 1001 play w q16
cgts_client ← =1001
cgts_client → 1002 genmove b
cgts_client ← =1002 q4
cgts_client requests https://cgts.herokuapp.com/api/v1/hook/SW4Ju4BpO4with data {"response": "q4"}
cgts_client receives status 200 (OK)
…
```

#### Installation

```bash
pip3 install cgts_client
```

#### Example usage

```bash
cgts_client --host cgts.herokuapp.com --key 2hth7uWzF7-- gnugo --mode gtp --level 9
```

```bash
cgts_client --host cgts.herokuapp.com --key RPakXe4jWK-- docker run -i --rm ebifrier/katago
```

## References

[1] https://www.lysator.liu.se/~gunnar/gtp/

[2] https://pypi.org/