# Deploy FrankMD without Docker

This guide runs FrankMD as a user service on Ubuntu and publishes it through a Cloudflare Tunnel. The Rails server listens on localhost. Cloudflare Access should restrict the hostname to your identity before you add the tunnel route.

## Install Ruby and dependencies

Run the FrankMD setup and service as `agente`, which owns the current checkout. Use `leoduarte` only to authorize administrative commands with `sudo`. Do not run project commands, own app files, or manage the FrankMD user service as `leoduarte`.

Install Ruby 3.4.8 with `mise` or another Ruby version manager. Install Node.js 20 or newer and Bundler. From the repository root, run:

```bash
bundle install
npm ci
RAILS_ENV=production SECRET_KEY_BASE_DUMMY=1 bin/rails assets:precompile
```

## Create persistent data and secrets

Create private directories for notes and app configuration:

```bash
mkdir -p "$HOME/data/frankmd/notes" "$HOME/.config/frankmd"
chmod 700 "$HOME/data/frankmd" "$HOME/data/frankmd/notes" "$HOME/.config/frankmd"
```

Create `$HOME/.config/frankmd/frankmd.env` with these values:

```dotenv
SECRET_KEY_BASE=replace-with-openssl-rand-hex-64
FRANKMD_AUTH_TOKEN=replace-with-openssl-rand-hex-32
```

Generate each value with `openssl rand -hex 64` and `openssl rand -hex 32`, respectively. Keep this file private:

```bash
chmod 600 "$HOME/.config/frankmd/frankmd.env"
```

## Install the FrankMD user service

Copy the service file as `agente`. Ask an administrator to enable lingering for `agente` with `sudo loginctl enable-linger agente`, so systemd keeps the user service running after logout and across reboot:

```bash
mkdir -p "$HOME/.config/systemd/user"
cp deploy/frankmd.service "$HOME/.config/systemd/user/frankmd.service"
systemctl --user daemon-reload
systemctl --user enable --now frankmd.service
```

The service file expects the checkout at `/home/agente/projects/FrankMD` and Ruby 3.4.8 installed through `mise`. Update `WorkingDirectory` and the `mise` path if either changes. The only privileged step in this section is enabling lingering for `agente`.

Check the service and local health endpoint:

```bash
systemctl --user status frankmd.service
curl --fail http://127.0.0.1:3000/up
```

## Test with a temporary URL

A Quick Tunnel creates a random public URL without a domain. The URL changes if the tunnel restarts, so use it for testing only. Do not enable `cloudflared --allowed-mail` for this setup: a current `cloudflared` issue can expire the email-PIN session within seconds, blocking form submissions and static assets ([issue #1752](https://github.com/cloudflare/cloudflared/issues/1752)).

Copy and start the example unit:

```bash
install -m 600 deploy/cloudflared-quick-tunnel.service "$HOME/.config/systemd/user/frankmd-quick-tunnel.service"
systemctl --user daemon-reload
systemctl --user enable --now frankmd-quick-tunnel.service
journalctl --user -u frankmd-quick-tunnel.service -f
```

The Quick Tunnel URL is publicly reachable, so protect FrankMD with its access token and use a long, randomly generated value. Open the `trycloudflare.com` URL from the log and sign in to FrankMD. The Quick Tunnel has no uptime guarantee and its hostname changes when it restarts.

## Use a stable Cloudflare hostname

Use a dedicated remotely managed tunnel for FrankMD. Do not change the existing `cloudflared` process owned by another service. Create the tunnel in Cloudflare Zero Trust and add a published application route for the hostname to `http://127.0.0.1:3000`. Create a Cloudflare Access application and an allow policy for your identity before you connect the tunnel.

Copy the tunnel token from the Cloudflare dashboard. Anyone with this token can run a replica of the tunnel, so keep it private. Save it in `/home/agente/.config/frankmd/cloudflare-tunnel.token` with mode `600`. Keep the FrankMD token enabled as a second login layer.

Install the Cloudflare Tunnel binary at `/home/agente/.local/bin/cloudflared`. Copy `deploy/cloudflared-frankmd.service` to `$HOME/.config/systemd/user/cloudflared-frankmd.service`, then enable the service:

```bash
install -m 600 /path/to/tunnel-token /home/agente/.config/frankmd/cloudflare-tunnel.token
install -m 600 deploy/cloudflared-frankmd.service "$HOME/.config/systemd/user/cloudflared-frankmd.service"
systemctl --user daemon-reload
systemctl --user enable --now cloudflared-frankmd.service
```

The unit reads the token from a private file and does not place it in the process arguments. Check `systemctl --user status cloudflared-frankmd.service` and open the hostname after Cloudflare reports the connector as healthy. Sign in with the FrankMD token.

## Back up and update

Back up `$HOME/data/frankmd/notes` regularly. This directory contains the Markdown notes, `.fed` settings, and local media. To update, fetch the intended code revision, run `bundle install` and `npm ci`, precompile assets, then restart the FrankMD service.
