# obsidian-mcp-k8s

k3s deployment for a remote-accessible Obsidian vault MCP server. One pod,
three containers:

- **sync** — `ghcr.io/crosbyh/obsidian-headless-sync-docker`, keeps the vault
  in sync via Obsidian Sync
- **web-mcp** — [obsidian-web-mcp](https://github.com/jimprosser/obsidian-web-mcp),
  MCP-over-HTTPS server on the vault; image built from `./obsidian-web-mcp`
- **cloudflared** — Cloudflare Tunnel, the only ingress

Traffic: internet → cloudflared → web-mcp over pod loopback (127.0.0.1:8420) →
vault volume shared with sync. No Service, no inbound ports.

## Layout

- `obsidian-web-mcp/` — Dockerfile for the web-mcp image
- `deploy/k8s/base/` — kustomize base (namespace, PVCs, deployment, placeholder
  secret so it builds standalone)
- `.github/workflows/build.yaml` — multi-arch image builds (see below)

This repo holds **no real configuration or secrets**. Deploys happen from the
cluster's own config repo, which uses this as a kustomize remote base and
supplies the real credentials — see the `obsidian-mcp/` dir in the `duloc`
repo for the pattern (remote base + `secretGenerator` with `behavior: replace`
from a gitignored `credentials.env`).

## Credentials

The cluster repo's `credentials.env` needs these keys (see
`deploy/k8s/base/secret.env` for the commented placeholder version):

| Key | Where it comes from |
|-----|---------------------|
| `OBSIDIAN_AUTH_TOKEN` | `podman run --rm -it ghcr.io/crosbyh/obsidian-headless-sync-docker:latest get-token` (interactive: email, password, MFA) |
| `VAULT_NAME` | Exact, case-sensitive remote vault name (`ob sync-list-remote` to list) |
| `VAULT_PASSWORD` | Only if the vault has E2E encryption |
| `VAULT_MCP_TOKEN` | `python3 -c "import secrets; print(secrets.token_hex(32))"` — bearer token for MCP clients |
| `VAULT_OAUTH_PASSWORD` | Passphrase you invent; required for the OAuth browser login (`/oauth/authorize`) |
| `TUNNEL_TOKEN` | Cloudflare Zero Trust → Networks → Tunnels → your tunnel |
| `VAULT_MCP_ALLOWED_HOSTS` | Public hostname from the tunnel route below. Not secret, just per-site |
| `VAULT_MCP_PUBLIC_URL` | `https://` + that same hostname |
| `FILE_TYPES` | Optional. `image,audio,video,pdf,unsupported` to sync everything, not just markdown. Unset = `ob` defaults |

## Builds

GitHub Actions (`.github/workflows/build.yaml`), multi-arch (amd64+arm64),
only when `obsidian-web-mcp/` changes:

- push to `main` → `:latest`
- push to `develop` → `:dev`
- both also tagged `:<branch>-<sha>`

The GHCR package must be public (or the cluster needs `imagePullSecrets`):
github.com → Packages → obsidian-mcp-k8s → Package settings.

`skaffold.yaml` remains for optional local builds (`skaffold run`), but those
are single-arch for the build host — arm64 on merlin, so useless for amd64
nodes. Prefer pushing to `develop`.

## Remote access (Cloudflare Tunnel)

The cloudflared container runs a **remotely-managed** tunnel — all config lives
in the Cloudflare dashboard; the container just needs `TUNNEL_TOKEN`.

1. Zero Trust dashboard → **Networks → Tunnels → Add a tunnel** → **cloudflared**.
   Name it; the token goes in `credentials.env` as `TUNNEL_TOKEN`.
2. On the tunnel's **Public Hostname** tab, **Add a public hostname**:
   - **Subdomain**: e.g. `obsidian-mcp`; **Domain**: a domain of yours on
     Cloudflare (the DNS record is created for you)
   - **Service**: type `HTTP`, URL **`localhost:8420`** — web-mcp binds pod
     loopback and cloudflared shares the pod's network, so this is correct
     (and keeps the server unreachable except through the tunnel)
   - **Path**: leave empty
3. Put that hostname in `credentials.env` (`VAULT_MCP_ALLOWED_HOSTS` and
   `VAULT_MCP_PUBLIC_URL=https://<hostname>`) and redeploy — without it,
   web-mcp's DNS-rebinding protection rejects every tunneled request.

## Connect Claude

In Claude (web, desktop or mobile): **Settings → Integrations → Add
Integration**, URL `https://<hostname>` — the root path, no `/mcp` suffix.
Claude auto-registers (dynamic client registration), discovers the OAuth
endpoints and opens a browser at `/oauth/authorize`. Sign in with username
`obsidian` (default; `VAULT_OAUTH_USERNAME` overrides) and your
`VAULT_OAUTH_PASSWORD`. After the redirect back, all vault tools are available.
