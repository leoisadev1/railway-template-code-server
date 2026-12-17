# Deploy and Host code-server on Railway

A personal VS Code workspace in the browser, using code-server 4.151.0 (VS Code 1.151.0) with Node.js 24 LTS, npm, Python 3.13, and a persistent home directory. This is one editor service, not the Coder control plane.

## About Hosting code-server

The Dockerfile pins the code-server image by digest, installs Node.js 24 LTS from nodejs.org with pinned release checksums (24.22.3, the release code-server bundles for its editor server), and adds Python and build tools from Debian. Startup initializes ownership of the mounted home, then runs the editor and integrated terminal as `coder` (UID 1000). Password authentication is explicitly enabled.

### Deploy and sign in

1. Deploy with the `/home/coder` volume attached.
2. Copy the generated `PASSWORD` from the service's Railway Variables tab.
3. Open your public HTTPS domain and sign in on the code-server login page.
4. Open a folder beneath `/home/coder`. Use Terminal → New Terminal to check `id`, `pwd`, `node --version`, and `python --version`.
5. Save an editor file, reload it, and verify it again after a restart before depending on the workspace for important work.

### Authentication and ports

- `PASSWORD` defaults to Railway's `${{secret()}}` generator. Do not use a shared or dummy password.
- Optional `HASHED_PASSWORD` accepts an upstream-supported Argon2 hash and takes precedence over `PASSWORD`; remove the plaintext variable when switching to a hash. Startup rejects empty credentials even if an old config file contains a password.
- `PORT` defaults to `8080` and is passed explicitly to the editor. Keep an explicitly configured domain target port aligned with it.
- Railway terminates HTTPS and forwards HTTP/WebSocket traffic to the container. There is no bundled SSH daemon.
- Anonymous requests to the editor (`/`, `/vscode`), the port proxies (`/proxy/<port>/`, `/absproxy/<port>/`) and the editor and proxy websockets are redirected to the login page or refused with 401. The session cookie is `HttpOnly`, and code-server strips it from requests it forwards to proxied ports. Proxied pages share the editor's origin, so open only services you trust through the proxy.
- `/healthz` is an unauthenticated process-heartbeat endpoint, with a 60-second startup healthcheck allowance. It does not prove a successful editor save, authenticated session, or terminal connection.

### Persistence and access boundaries

The `/home/coder` volume stores projects, editor settings, Open VSX extensions, git configuration, and code-server configuration. Existing root-owned files are migrated without following symlinks; existing user-owned content is preserved. Keep Python virtual environments and other user-installed dependencies under the mounted home. Add system packages in the Dockerfile rather than relying on ephemeral container changes.

The upstream image includes passwordless sudo: an authenticated terminal user can become root. Running the editor as coder is not a privilege boundary. Use one workspace service for trusted users only. Integrated-terminal access includes workspace files and the application's environment; this is not isolation between untrusted developers. Back up the home volume separately and test recovery before upgrades.

code-server 4.151.0 fixes the December 17, 2026 code-server advisories (an unauthenticated session cookie that could exhaust memory when `PASSWORD` is used, and a login cookie without `Secure`). It bundles VS Code 1.151.0, which includes the December 2026 VS Code security fixes (terminal suggestions, task labels, the markdown preview error page, and `*.localhost` in the agent network filter) and the earlier Workspace Trust, MCP and extension-dialog fixes. Open folders you do not trust in Restricted Mode, and install extensions and MCP servers only from publishers you trust: an extension or MCP server runs with the workspace user's full access.

## Common Use Cases

- Browser-based Node.js and Python development.
- Personal git working trees and Open VSX extensions.
- A persistent editor without running a full Coder control plane.

## Dependencies for code-server Hosting

A Railway service, `/home/coder` volume, generated password, and public HTTPS domain.

### Deployment Dependencies

- [Template source](https://github.com/leoisadev1/railway-template-code-server).
- [code-server documentation and source](https://github.com/coder/code-server).
- The Dockerfile's pinned image and installed development tools.

## Why Deploy code-server on Railway?

Railway hosts the editor container, HTTPS/WebSocket routing, and home volume. You control workspace access, tool updates, backups, and the resources allocated to builds and development processes.

## Verification limits

Release v1.1.7 (code-server 4.151.0 with VS Code 1.151.0, which fixes the high GHSA-rxmr-m2mw-855x and the medium GHSA-r3fv-qr2r-5h52; Node.js stays 24.22.3) was verified locally on amd64 with `scripts/smoke.sh`, including an upgrade of a volume first used by v1.1.6. The smoke now also checks that the login cookie is `Secure` behind an HTTPS forwarding header and not over plain HTTP, that a session cookie with other Argon2 parameters or a malformed hash is refused, and that a session from v1.1.6 survives the upgrade. It has not been deployed to Railway yet. The `Secure` cookie there depends on Railway's edge sending `X-Forwarded-Proto: https`, which the candidate-branch deployment must confirm before `release-v1` moves to this release.

Release v1.1.6 (code-server 4.149.1 with VS Code 1.149.1, which fixes five high VS Code advisories; Node.js stays 24.22.3) was verified locally on amd64 with `scripts/smoke.sh`, including an upgrade of a volume first used by v1.1.5. The smoke now also checks the VS Code version, the version the running server reports, and that a killed inner server process ends the container with code 137, so Railway's on-failure restart applies. It was then deployed to Railway amd64 on 2026-12-09 from its candidate branch and passed the checks listed for v1.1.5 (61 of 61), before and after a redeploy.

Release v1.1.5 (code-server 4.149.0 with VS Code 1.149.0; its bundled Node.js is now 24.22.3, so the editor server runs on it unmodified) was verified locally on amd64 with `scripts/smoke.sh`, including the path proxy's new normalization of `..` segments, anonymous refusal of such paths, a browser-session login cookie, and an upgrade of a volume first used by v1.1.4. It was then deployed to Railway amd64 on 2026-12-08 from the live listing's stored configuration with only the source branch set to its candidate distribution branch; the remote checks listed for v1.1.2 below passed, plus anonymous refusal of proxy paths with dot segments and authenticated proxying to `/proxy/8080/healthz` with and without them, before and after a redeploy.

Releases v1.1.3 and v1.1.4 build the same image as v1.1.2. They copy the build and deploy settings that `railway.toml` carries into the template's stored configuration, because Railway stops reading that file (on 2027-01-01, postponed from 2026-12-01): the root `Dockerfile` path, the `/healthz` health check with a 60-second timeout, and restart on failure up to 10 times. A disposable Railway deployment from the v1.1.4 configuration on 2026-11-23 stored those settings, built the Dockerfile and passed the remote checks listed for v1.1.2 below, before and after a redeploy; a second one on 2026-12-02 did the same while Railway still read `railway.toml`, whose values are identical. No deployment has yet run after Railway stopped reading the file. Services created from the template before 2026-11-23 store no Dockerfile path or timeout; `UPGRADE.md` explains how to set them.

Release v1.1.2 (code-server 4.146.0 with VS Code 1.146.0, and the editor server on Node.js 24.22.3 instead of the bundled 24.22.1) was verified locally on amd64 with `scripts/smoke.sh`, which also loads every bundled native module under that Node.js, spawns a terminal process, and upgrades a volume first used by v1.1.1. It was then deployed to Railway amd64 on 2026-11-22 from the live listing's stored configuration, building `release-v1`. The remote checks covered the pinned code-server image, the health check, login redirects for the editor and both port proxies, a refused anonymous websocket, wrong-password rejection, the `HttpOnly` session cookie, authenticated editor and websocket access, the served version 4.146.0, logs with no error lines besides the deliberate wrong-password attempt and no password, and the same checks after a redeploy that reused the stored code-server config. Editor saves and terminal commands were not repeated on Railway; the local smoke covers them.

Release v1.1.1 ships the same Dockerfile, entrypoint and Railway configuration as v1.1.0, so the checks below still apply. It adds guidance on the VS Code advisories that code-server has not shipped yet, and local tests for Argon2 login and for refusing to start without a credential.

Release v1.1.0 (code-server 4.145.2, Node.js 24.22.3) was verified locally on amd64 with `scripts/smoke.sh`, then deployed to Railway amd64 on 2026-11-18 from the live listing's configuration. The remote checks covered the health check, login redirects for the editor and both port proxies, a refused anonymous websocket, wrong-password rejection, the `HttpOnly` session cookie, authenticated editor and websocket access, the served code-server version, and login and the stored code-server config surviving a redeploy. Editor saves and terminal commands were not repeated on Railway for v1.1.0; the local smoke covers them.

Earlier Railway checks against v1.0.0 (code-server 4.135.0) exercised generated-password browser login, editor saves, terminal commands, restart/redeploy file persistence, and root-owned-file migration on Railway amd64. Port 9123 was exercised in cloud; the 8080 fallback has local regression coverage. Argon2 `HASHED_PASSWORD` login has local regression coverage since v1.1.1 but was not tested on Railway; arm64 runtime and extension installation/persistence were not tested. Mobile checks used a 390×844 server-side Chromium viewport, not a physical phone: login and a resized terminal worked, but the default desktop layout is cramped and a full mobile editor-save workflow was not tested.
