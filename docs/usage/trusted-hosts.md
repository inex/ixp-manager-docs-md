# Trusted Hosts

IXP Manager only answers requests addressed to hostnames it knows about. By default that is the hostname in `APP_URL`. This page explains why, and how to add more.

Most installations reach IXP Manager by a single name and do not need to change anything here.


## Why is this needed?

Every HTTP request carries a `Host` header saying which hostname the client asked for. This comes from the client, so it can be anything.

IXP Manager uses the requested hostname when it builds absolute links, such as redirects and the links in emails. If an attacker can make IXP Manager accept a request with a hostname of their choosing, those links can point to the attacker's site. This is problematic for instance with a password reset form: the attacker requests a reset for a victim's username with `Host: attacker.example`, and the victim receives a genuine email from your IXP whose reset link sends the token to `attacker.example`.

To prevent this, IXP Manager checks the requested hostname against a list of trusted hosts and rejects anything else.


## What goes wrong without it?

Without a trusted hosts check, IXP Manager relies entirely on your web server to reject unknown hostnames. Many web servers are already configured to do this with name-based virtual hosts, but a default or catch-all virtual host, or a proxy that passes any `Host` header through will hand IXP Manager whatever the client sent.

The trusted hosts check makes IXP Manager safe regardless of how the web server is configured.

Conversely, if a hostname you legitimately use is missing from the list, requests to it fail. See [Troubleshooting](#troubleshooting).


## Configuration

### `APP_URL`

The hostname in `APP_URL` is always trusted. For example, with:

```
APP_URL=https://portal.ixp.example
```

requests for `portal.ixp.example` are accepted. If that is the only name IXP Manager is reached by, there is nothing else to configure.

`APP_URL` must contain a valid hostname or IP address. If it does not, IXP Manager will refuse to serve requests with an error.

### `TRUSTED_HOSTS`

Additional hostnames or IP addresses to accept, comma separated, in your `.env` file:

```
TRUSTED_HOSTS=portal.ixp.internal,192.0.2.10,[2001:db8::10]
```

* Matching is exact and case insensitive. There are no wildcards, so `ixp.example` does not match `www.ixp.example`. List *each name*.
* Do not include a port or scheme. `192.0.2.10:8080` and `https://192.0.2.10` are errors.
* IPv6 addresses can be written with or without square brackets.
* A trailing dot is ignored, so `portal.ixp.example.` is the same as `portal.ixp.example`.
* Invalid entries are an error and IXP Manager will refuse to serve requests until they are fixed.

### Development environments

The check is not enforced when `APP_ENV` is `local` (or `testing`). Production installations should use `APP_ENV=production` in any case.

### Behind a proxy

The hostname checked is the one IXP Manager believes the client requested:

* Normally, that is the `Host` header the proxy sends to IXP Manager. If your proxy replaces the `Host` header with the backend's name (for example `localhost` or an internal address), either add that name to `TRUSTED_HOSTS`, or better, configure the proxy to pass the original `Host` through (in nginx, `proxy_set_header Host $host;`).
* If you trust the `host` header in [Trusted Proxies](trusted-proxies.md), it is the `X-Forwarded-Host` value from your proxy. That hostname must still be in the trusted list.


## Examples

### A single public name

```
APP_URL=https://portal.ixp.example
```

Nothing else is needed.

### A public name plus an internal name

Members use `portal.ixp.example`, but your staff or monitoring systems also reach IXP Manager on an internal name and directly by IP address:

```
APP_URL=https://portal.ixp.example
TRUSTED_HOSTS=ixp-manager.mgmt.ixp.internal,192.0.2.10
```

Remember that links IXP Manager generates while handling a request use the hostname of that request. A page loaded via `192.0.2.10` will link to `192.0.2.10`.


## Troubleshooting

A request for a hostname that is not trusted gets a plain **400 Bad Request** response. These are **not** written to the IXP Manager log.

If IXP Manager returns 400 Bad Request for a name you expect to work:

1. Check the hostname in the browser's address bar, including any `www.` prefix, is either the `APP_URL` hostname or listed in `TRUSTED_HOSTS`.
2. If you are behind a proxy, check what `Host` header (or `X-Forwarded-Host`) the proxy sends to IXP Manager, as described [above](#behind-a-proxy).
3. If you have cached your configuration (`php artisan config:cache`), run it again after changing `.env`.
