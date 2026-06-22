# Go HTTP/HTTPS Proxy — Learning Project

This is a small Go/Golang learning project for an HTTP/HTTPS forward proxy. It handles regular HTTP requests and HTTPS `CONNECT` tunneling. It is not production proxy software.

## Learning Goals

- Practice `net/http` server handlers.
- Learn how HTTPS proxy tunneling uses `CONNECT`.
- Use `http.Hijacker` to take over a client connection.
- Copy bytes between client and destination connections.
- Understand basic proxy header handling.

## Tech Stack

- Go / Golang
- Standard library only: `net/http`, `net`, `io`, `crypto/tls`, `flag`, `time`

## Application Domain

The proxy listens on `:8888` and supports:

- HTTP forwarding through `http.DefaultTransport`
- HTTPS tunneling with `CONNECT`
- optional TLS listener mode for the proxy itself

## Running Locally

Plain HTTP proxy mode:

```bash
go run . -proto http
```

TLS listener mode:

```bash
go run . -proto https -pem server.pem -key server.key
```

Local certificate/key files are ignored and should not be committed.

## Tests

No tests are included. Validate with:

```bash
go test ./...
```

## Configuration / Secrets

- No committed secrets are required.
- `server.pem` and `server.key` are local-only TLS files if you run HTTPS listener mode.

## Notes For Future Study

- Add integration tests with an upstream test server.
- Add request logging and timeout settings.
- Add access control before using outside a local lab.
- Study proxy-specific security risks before real deployment.

## Git / Remote Publishing

- Intended GitHub repository: `spleen1334/go-http-https-proxy`.

## Suggested GitHub Topics

- go
- golang
- learning-project
- http-proxy
- https-proxy
- connect-tunneling
- net-http
- tls

## Status

- Personal learning demo.
- Small proxy experiment.
- Not production-ready.
