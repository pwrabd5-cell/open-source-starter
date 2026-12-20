# Unreal UDP Endpoint Helper

A small browser-based helper for formatting IPv4 UDP endpoints for an Unreal Multi-User setup over Tailscale. It runs locally and does not test connectivity or configure Unreal or Tailscale.

## Use

Download the repository and open `index.html` in a browser. Enter the local Tailscale IPv4 address, the server's Tailscale IPv4 address, and the server's actual UDP listening port. Select Generate.

The result formats a unicast endpoint as `local-ip:0` and a static endpoint as `server-ip:port`. Use these values in the relevant UDP Messaging settings for your setup. Verify Unreal version, network access, firewall rules, and server status separately.

## Limitations

Only IPv4 addresses and ports from 1 to 65535 are accepted. The helper does not discover addresses, verify that a port is listening, send network requests, or guarantee a working connection. No data is sent by the page.
