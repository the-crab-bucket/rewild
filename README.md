# rewild

Host a static website from your own computer.

![The rewild control panel](docs/screenshot.png)

*The control panel, captured in a browser with the desktop backend stubbed out.*

## What it is

A Jekyll site served by nginx in Docker, put on the web through a tunnel, plus a small Electron app meant to start and stop it without a terminal.

## Why

Your website can live on a machine you own, in plain files you can read and move, instead of inside a platform that can change the rules or disappear.

The honest caveat: the public tunnel is a Cloudflare Tunnel. That is a dependency on one large company, and replacing it is a goal.

## Status

An early prototype, last worked on in May 2025.

- The Docker + Jekyll + nginx setup is the part to use, through `make`.
- The Electron app's start/stop buttons point at `src/website/`, a folder that has since been renamed to `src/rewild-official/`, so they need fixing.
- The battery readout is macOS only.

## Run it

You need Docker. The app also needs Node.

Local preview, with live reload, at `localhost:4000`:

```bash
make dev-b
```

Put it on the internet (needs a domain and a Cloudflare Tunnel):

1. In the Cloudflare dashboard, go to Zero Trust > Networks > Tunnels, create a Cloudflared tunnel and copy its token.
2. Save it in `src/rewild-official/.env` as `TUNNEL_TOKEN=<token>`. This file is gitignored. Never commit it.
3. Run `make prod-b`.

The desktop app (work in progress):

```bash
npm install
npm run dev
```

## Credits and license

Made by [@evelyn-nelson](https://github.com/evelyn-nelson) and [@cyberjewess](https://github.com/cyberjewess). MIT, see [LICENSE](LICENSE).
