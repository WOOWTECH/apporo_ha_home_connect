# Apporo Home Connect

A Home Assistant custom integration that connects your Home Assistant to the
[Apporo](https://www.apporo.ai) platform. Apporo gives the installation a
public HTTPS address (remote access, optionally with an MCP endpoint for AI
tools). The integration signs in to Apporo and runs the service's connector
next to Home Assistant: `frpc` for a Woow Tunnel Smart Home (public address
under `wt-sm.apporo.ai`), or `cloudflared` for a Cloudflare Tunnel service. You
do not need to open any port on your router.

Security Access (several routes behind an Apporo sign-in page) is set up in
the [Apporo portal](https://www.apporo.ai/woow) and run with
[Woow Cloudflare Tunnel WebGUI](https://github.com/WOOWTECH/Woow_cloudflare_tunnel_webgui)
(Podman or a Home Assistant OS add-on), not with this integration.

## Features

- **Sign in with your Apporo account** (OAuth 2.0 with PKCE). Browsers use a
  redirect; the Home Assistant Companion app uses a device code instead.
- **Two service types**, chosen before you sign in:
  - **Remote access**: a public address for this Home Assistant. If your
    account has no workspace or no matching service yet, one is created with a
    seven-day trial. The trial pauses when it ends; nothing is charged unless
    you choose a paid plan in the Apporo portal.
  - **Remote access + MCP**: the same, plus the HA-MCP server component is
    installed and its MCP URL is shown (Home Assistant 2026.6.0 or newer).
- **Woow Tunnel Smart Home** (since 1.1.0): a Smart Home whose service name is
  marked "Woow Tunnel" is paired natively. The integration claims it for this
  installation, downloads the official `frpc` 0.72.0 release once and checks
  its SHA-256, and runs it with the pairing configuration kept in memory only.
  See [Pairing a Woow Tunnel Smart Home](#pairing-a-woow-tunnel-smart-home).
- **Self-healing tunnel**: the connector (`frpc` or `cloudflared`) is
  downloaded once and restarted with backoff after network problems or
  unexpected exits.
- **Sensors**: tunnel status, tunnel URL, MCP status and MCP URL (MCP plans).
- **Services**: `apporo_home_connect.start_tunnel`, `stop_tunnel` and
  `get_status`.

## Requirements

- Home Assistant 2026.2 or newer (CI tests 2026.2.3 and 2026.10.4). Remote
  access + MCP needs 2026.6.0 or newer.
- An Apporo account at <https://www.apporo.ai>. Only owners and admins of a
  workspace can connect its services.
- Home Assistant running on Linux (x86_64 or aarch64) or macOS, with outbound
  access to GitHub (one-time `cloudflared` download) and Cloudflare.
- Woow Tunnel Smart Home: Linux amd64 or arm64 with `memfd` and child
  processes allowed, outbound access to GitHub (one-time `frpc` download) and
  `wt-sm.apporo.ai:443`, and Home Assistant listening on plain HTTP at
  `127.0.0.1:8123`.

## Installation

### HACS (custom repository)

1. In HACS, open the menu (⋮) and choose **Custom repositories**.
2. Add `https://github.com/WOOWTECH/apporo_ha_home_connect` with the type
   **Integration**.
3. Search for **Apporo Home Connect**, download it and restart Home Assistant.

### Manual

The repository root is the integration directory. Copy its contents to
`config/custom_components/apporo_home_connect/` and restart Home Assistant.

## Setup

1. Go to **Settings → Devices & services → Add integration** and choose
   **Apporo Home Connect**.
2. Choose the service type.
3. Sign in to Apporo in the window that opens and approve the request.
4. If your account has several workspaces, choose one. Then choose the service
   if the workspace has several of the chosen type. Without a workspace, or
   without a service of the chosen type, Apporo creates them with a seven-day
   trial.
5. The entry is created and the tunnel starts in the background. With
   **Remote access + MCP**, the HA-MCP server is installed and started as well.

Each service can be connected to only one Home Assistant installation at a
time; release it in the Apporo portal (or remove the entry on the old
installation) before moving it.

## Pairing a Woow Tunnel Smart Home

A Woow Tunnel Smart Home is ordered in the [Apporo portal](https://www.apporo.ai/woow)
(or started from Home Assistant, where the platform allows it). It must be
active and not bound to another installation.

1. Add **Apporo Home Connect**, choose **Remote access** and sign in. You need
   to be an owner or admin of the workspace.
2. Choose the workspace, then the Smart Home marked **Woow Tunnel**. Even a
   single option has to be chosen by hand. The integration never orders a
   Cloudflare service instead.
3. The integration claims the Smart Home for this installation
   (`POST /api/smarthome/homes/{id}/woow-config`), downloads `frpc` 0.72.0 from
   the official [fatedier/frp](https://github.com/fatedier/frp/releases/tag/v0.72.0)
   release and checks its pinned SHA-256. The pairing configuration is
   accepted only if it is exactly the configuration the Apporo platform issues
   for `paas-sm-….wt-sm.apporo.ai:443` (WSS, system CA, one HTTP proxy to
   `127.0.0.1:8123`); any other domain, including a WOOW one, is rejected. It is
   kept in memory only; the entry stores the OAuth session, the device identity
   and a non-secret pairing marker.
4. Check that **Tunnel status** shows **connected**, then open the **Tunnel
   URL** from a mobile network and confirm you see your Home Assistant login
   page.

Cameras integrated into Home Assistant work through the same tunnel when their
snapshots or streams are served by Home Assistant's HTTP server. The
integration creates only the one proxy to `127.0.0.1:8123`; it does not expose
RTSP, WebRTC media ports or other LAN services.

**Reconnects and revocation.** After a restart or reload the integration only
resumes the existing claim (`resume_only=1`) and never claims again on its own.
If `frpc` exits unexpectedly it is restarted after 30 seconds, doubling up to
600 seconds. When the platform reports a pending revocation, a binding that is
no longer `claimed`, a changed tunnel type or a changed `bound_at`, the
integration stops `frpc`, confirms that it stopped and clears the tunnel URL.
It never falls back to Cloudflare. Use `stop_tunnel` / `start_tunnel` to pause
and resume; disabling or reloading the entry keeps the binding.

**Moving to another installation.** Remove the integration on the old
installation; it releases the binding (`DELETE` on the same path). Confirm in
the Apporo portal that the binding is gone before pairing the new one. If the
old installation could not reach the platform, release the binding in the
portal. Do not run two copies of a full Home Assistant backup at the same time:
they share the same identity.

## Home Assistant reverse proxy settings

The connector reaches Home Assistant through localhost, so Home Assistant must
trust the local proxy. `frpc` (Woow Tunnel) always uses `127.0.0.1` and port
8123; `cloudflared` connecting to `localhost` can use IPv4 or IPv6. Trust only
the addresses you actually use (`::1/128` is needed only for `cloudflared` over
IPv6).

**Home Assistant 2026.8 and newer:** open **Settings → System → Network → HTTP
server**, enable trusting `X-Forwarded-For` and add `127.0.0.1/32` and
`::1/128` as trusted proxies. Keep the current port (new HAOS installs use 80)
and save; Home Assistant restarts. Confirm the new settings within five minutes
after checking that local and remote access both work, otherwise Home Assistant
rolls them back. Once these settings are stored through the UI, a YAML `http:`
section does not override them. See the
[Home Assistant HTTP documentation](https://www.home-assistant.io/integrations/http/).

**Older versions:** merge this into `configuration.yaml` and restart:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 127.0.0.1/32
    - ::1/128
```

If `cloudflared` runs in another container or on another address, trust that
exact address instead; do not trust your whole LAN. A tunnel status of
`connected` only means the tunnel is up: also check that the login page, the
REST API and WebSocket work through the public address.

## Differences from the WOOW integration

This integration is a fork of WOOW's `woow_paas_smart_home` 0.4.19
([WOOWTECH/Woow_ha_paas_smart_home_connect](https://github.com/WOOWTECH/Woow_ha_paas_smart_home_connect))
for the Apporo platform. Version 1.1.0 brings in the Woow Tunnel pairing of
WOOW 0.4.20 and 0.4.21.

| | WOOW 0.4.21 | Apporo Home Connect 1.1.0 |
|---|---|---|
| Domain | `woow_paas_smart_home` | `apporo_home_connect` |
| Platform | `https://aiot.woowtech.io` (staging `stg.woowtech.io`) | `https://www.apporo.ai` only |
| Woow Tunnel domain | `wt-sm.woowtech.io` (staging `stg-sm.woowtech.io`) | `wt-sm.apporo.ai` only |
| `frpc` archive directory | `config/.woow_frpc` | `config/.apporo_frpc` |
| Language | parts of the UI hardcoded in Traditional Chinese | English everywhere; Traditional Chinese translation kept |
| Security Access setup | not in the setup flow (since 0.4.12) | not in the setup flow; use Woow Cloudflare Tunnel WebGUI |
| `cloudflared` directory | `config/.woow_paas_smart_home` | `config/.apporo_home_connect` |
| Branding | woowtech | Apporo (icon, logo, sign-in result page) |

Unchanged on purpose, because the platform depends on them: the OAuth client
id `woow-ha-smart-home`, the OAuth callback path
`/auth/external/woow/callback` and all platform API paths.

### Using both integrations on one Home Assistant

The two integrations have different domains, so they can be installed side by
side. Each keeps its own entries, tunnels and `cloudflared` / `frpc` files; removing one
never deletes the other's files.

Both platforms send the sign-in result to `/auth/external/woow/callback`, and
Home Assistant serves that path with one of the two integrations' pages. Both
pages resume the setup flow named in Home Assistant's signed `state`, so a WOOW
setup and an Apporo setup each finish in their own flow and exchange the code
with their own platform. The only visible difference is that the page shown
right after signing in may carry the other brand.

## Security Access routes

New Security Access entries are not created by this integration (see the top
of this page). An existing entry keeps working and creates one URL sensor per
application route. Routes
added in the Apporo portal appear in Home Assistant within one poll (30
seconds) without a reload; the sensor of a removed route becomes unavailable.

Changing a route's hostname (its subdomain prefix) recreates the route on the
platform with a new id. The old sensor becomes unavailable and a new sensor
appears, so history and automations that use the old entity id do not carry
over. Changing other route settings keeps the sensor and its history.

## Automatic access revocation

When the platform tightens Cloudflare Access for a protected route (for
example, after removing a member), the status the integration polls reports a
new access revision (for a Security Access, a fingerprint of its route
policies). After a successful poll sees a new value, the integration waits
five seconds for Cloudflare to propagate the change, then restarts the tunnel
connector so every existing connection passes Access again. **All remote
connections of that service drop briefly.** Failed resets are retried
with backoff from 30 to 300 seconds. The tunnel status sensor exposes
`access_revision`, `access_revision_applied` and `last_access_reset`; it never
contains a token. `cutoff_verified` only means the local connector exited, not
that Cloudflare revoked anything globally.

## MCP

With **Remote access + MCP** and a plan that includes MCP, the integration:

1. checks that Home Assistant is 2026.6.0 or newer;
2. if `ha_mcp_tools` is not installed, downloads it from
   [WOOWTECH/Woow_ha_ai_mcp](https://github.com/WOOWTECH/Woow_ha_ai_mcp) at a
   pinned commit, verifies its SHA-256 and installs
   `custom_components/ha_mcp_tools` (1.2.3); existing files are never
   overwritten;
3. creates a single **HA-MCP Server** entry through the component's own setup
   flow, or reuses an existing one, keeping any choice you made (disabled
   server, webhook off, custom OAuth);
4. shows **MCP Tools** and **MCP URL** sensors once the server runs and its
   webhook is registered.

The MCP URL is `https://<tunnel host>/api/webhook/<secret>`. The path itself is
the access secret, so treat the sensor value like a password; it is readable by
accounts, templates and the recorder that can read Home Assistant states. To
keep it out of history, add the sensor to `recorder.exclude.entities`.

## Development

- `.github/workflows/tests.yml` runs `tests/` with
  `pytest-homeassistant-custom-component` (Python 3.13 and 3.14), the MCP
  installer regressions (`scripts/test_mcp.py`) and the portable watchdog suite
  (`scripts/test_watchdog.py`, which also runs the Woow Tunnel contract tests
  in `scripts/test_woow_config.py` and the `frpc` process tests, and
  `scripts/probe_connector_transport.py`). Set `WOOW_FRPC_TEST_ARCHIVE` to a
  downloaded official Linux amd64 `frp` 0.72.0 archive to also run the real
  `frpc` test; otherwise it is skipped.
- To run `tests/` locally, place the checkout at
  `<dir>/custom_components/apporo_home_connect`, install
  `pytest-homeassistant-custom-component` in a virtual environment and run
  `pytest` from the checkout (`pytest.ini` sets `asyncio_mode = auto`).
- Do not collect `watchdog_tests/` directly; use the runners in `scripts/`.
- `docs/` holds engineering notes inherited from the WOOW integration (partly
  in Traditional Chinese).
- Internal names (`WoowPaasApiClient`, `WOOW_AUTH_CALLBACK_PATH`, ...) are kept
  from upstream so WOOW fixes can be merged with few conflicts.
