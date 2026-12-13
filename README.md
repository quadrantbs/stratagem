# Stratagem

A small backend for managing player accounts. The server uses Gorilla Mux for HTTP routing and MongoDB for persistence.

## Routes

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Check that the server responds |
| POST | `/players/register` | Create a player account |
| POST | `/players/login` | Sign in |
| PUT | `/players/{username}/edit` | Update a player through the authentication middleware |

## Run locally

Use the Go version declared in [go.mod](server/go.mod) and a development MongoDB database. Create a local `server/.env` containing `MONGO_URI` and `JWT_SECRET`. Keep the file out of Git. The default port is 8080 and can be changed with `PORT`.

```sh
cd server
go mod download
go run .
```

Open [localhost:8080](http://localhost:8080/) to check the root route. See [main.go](server/main.go) for route registration and [controllers](server/controllers) for the request handlers.
