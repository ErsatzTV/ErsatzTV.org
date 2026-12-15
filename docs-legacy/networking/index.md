---
uid: networking-index
title: Networking
---

## Port Numbers

By default, ErsatzTV listens on port **8409** for all requests. If desired, the following environment variables can be used to enable separate port numbers:

- `ETV_UI_PORT`: This port allows all requests, management and streaming.
- `ETV_STREAMING_PORT`: This port allows streaming requests and will block all management requests.

## Securing Management Interface

ErsatzTV supports [OpenID Connect (OIDC)](https://openid.net/developers/how-connect-works/) (e.g. Pocket ID, Keycloak, Authelia, Auth0) to secure the management interface. The following environment variables can be used to enable OIDC support:

- `OIDC__AUTHORITY` (required)
- `OIDC__CLIENTID` (required)
- `OIDC__CLIENTSECRET` (required)
- `OIDC__LOGOUTURI` (optional, needed for Auth0)

## Streaming Requests

Streaming requests (IPTV playlists, guide data, streams and HDHomeRun endpoints) are not authenticated. Anyone who can reach the streaming port can watch every channel.

To watch from outside your network, use a VPN or a reverse proxy that you configure, and do not expose the streaming port to the internet directly.

:::warning
JWT authentication for streaming has been removed. If `JWT__ISSUERSIGNINGKEY` is still set, ErsatzTV disables all streaming and HDHomeRun endpoints and shows a warning in the UI until the variable is removed.
:::
