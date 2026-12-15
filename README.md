# telemetry-mitm-proxy

HTTP Man-in-the-Middle (MitM) proxy proof-of-concept written in Go. Demonstrates how unauthenticated, unsigned HTTP telemetry between an edge sensor (`modbus-honeypot`) and a collector (`honeypot-alert-server`) can be modified in transit to mask unauthorized write alerts as normal polling traffic.

## How It Works

1. `honeypot-alert-server` listens on `127.0.0.1:8080`.
2. `telemetry-mitm-proxy` listens on `127.0.0.1:8081` and forwards to `127.0.0.1:8080`.
3. When an incoming JSON alert contains an unauthorized write event, the proxy rewrites `attack_type` and `raw_hex` to a benign `Function 0x03` read frame before forwarding.

## Mitigation Notes

- Use **mTLS** between sensors and the collector so rogue proxies cannot terminate or spoof sessions.
- Authenticate payloads with **HMAC-SHA256** or digital signatures so tampered JSON bodies are rejected.

## Usage

```bash
go run main.go -listen 127.0.0.1:8081 -target http://127.0.0.1:8080/api/alert
```
