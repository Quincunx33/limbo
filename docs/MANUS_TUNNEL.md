# Limbo + Manus Tunnel

Limbo can connect an existing local app to the deployed Limbo Tunnel server without `cloudflared`. The core package stays dependency-free; install the optional signing dependency first:

```bash
python -m pip install -e '.[manus-tunnel]'
```

The recommended no-token flow uses a server-brokered temporary enrollment. `ADMIN_TOKEN` remains server-side; the user receives neither it nor a manual enrollment token. The broker applies rate limits and the temporary client expires automatically. The private key is written with mode `0600` and never sent to Manus:

```bash
python -m pip install "limbo33[manus-tunnel]"
limbo tunnel manus \
  --url https://limbotunnel.example.com \
  --auto-enroll \
  --name "My Limbo project" \
  --local-origin http://127.0.0.1:8000
```

Short HTTPS polling is the default transport, so the tunnel client does not require a persistent WebSocket or long-poll connection. The command prints a temporary `/api/preview/<id>` URL after automatic enrollment. Existing `/preview/<id>` links remain valid. Keep the process running while sharing the URL; stopping it or expiry disables the preview. The existing WSS transport remains available with `--transport wss` for compatible hosts. For controlled operator sharing, the existing single-use invite flow remains supported:

```python
from limbo import ManusTunnelClient

client, result = ManusTunnelClient.enroll(
    enrollment_url="https://limbotunnel-klzbnko7.manus.space",
    tunnel_url="wss://limbotunnel-klzbnko7.manus.space/tunnel",
    token="ONE_TIME_TOKEN",
    client_id="my-limbo-dev",
    name="My Limbo development app",
    key_path=".limbo/manus-ed25519.pem",
    local_origin="http://127.0.0.1:8000",
)
client.run_forever()
```

The client signs the server challenge with Ed25519, sends heartbeats, reconnects with exponential backoff, and forwards HTTP requests through the temporary preview path or registered hostname. Polling adds HTTPS request overhead and is intended primarily for HTTP project previews; the existing WSS mode retains the separate WebSocket relay path for compatible deployments.

```bash
python -m pip install "limbo33[manus-tunnel]"
export LIMBO_MANUS_ENROLLMENT_TOKEN="ONE_TIME_SHARE_TOKEN"
limbo tunnel manus \
  --url wss://limbotunnel.example.com/tunnel \
  --client-id my-limbo-project \
  --name "My Limbo project" \
  --key .limbo/manus-ed25519.pem \
  --local-origin http://127.0.0.1:8000
```

The user does not need `ADMIN_TOKEN` or a separate hostname-registration API in either flow.

For production, run the client as a supervised process alongside Limbo. Store the private key outside source control, use `wss://`, and revoke the client or hostname through the protected operator API when the key or host is no longer trusted.

The client buffers each incoming HTTP request until `http_end` before making the local request. The Manus server still enforces request/response size limits and cancellation; true chunk-by-chunk local request streaming can be added later if a Limbo application needs it.
