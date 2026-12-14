# Trusted Proxies

If IXP Manager sits behind a reverse proxy or load balancer, it needs to be told which proxies it can trust to report the original client's details. This page explains why, and how to configure it.

If users connect to IXP Manager directly, you do not need any of this. Leave the settings below unset.


## Why is this needed?

When a proxy sits in front of IXP Manager, every request IXP Manager receives comes from the proxy, not from the user's browser. Without further information, IXP Manager believes:

* the client's IP address is the proxy's IP address;
* the request was made over plain `http`, if the proxy terminates TLS and forwards to IXP Manager on port 80;
* the port is whatever the proxy connected to, not the one the user connected to.

To fix this, proxies add a number of `X-Forwarded-*` headers (or the standard `Forwarded` header) describing the original request. For example:

```
X-Forwarded-For: 198.51.100.23
X-Forwarded-Proto: https
X-Forwarded-Port: 443
```

These headers are only trustworthy when your own proxy set them. Anybody can send an `X-Forwarded-For` header directly to IXP Manager and claim to be any IP address they like. So IXP Manager ignores these headers unless the request comes from a proxy you have listed, and then only reads the headers you have told it to.


## What goes wrong without it?

If IXP Manager is behind a proxy and trusted proxies are not configured:

* **Wrong client IP addresses.** Every user appears to come from the proxy's IP address. This affects the IP addresses recorded in logs, in users' login history, and in the list of a user's active sessions. It makes investigating suspicious logins much harder.
* **Wrong scheme in generated links.** If the proxy terminates TLS, IXP Manager believes the request arrived over `http` and may generate `http://` links and redirects. Depending on your setup, you may see mixed content warnings, links that bypass your proxy, or redirect loops.
* **Wrong port in generated links,** where the proxy forwards to IXP Manager on a non-standard port.

If you configure it too broadly (for example, trusting headers your proxy does not set, or trusting hosts that are not your proxies), clients can forge their IP address and the other forwarded details.


## Configuration

Both settings go in your `.env` file.

### `TRUSTED_PROXIES`

The proxies allowed to tell IXP Manager the original client details. A comma separated list of IP addresses and/or CIDR networks, IPv4 or IPv6:

```
TRUSTED_PROXIES=192.0.2.10
TRUSTED_PROXIES=192.0.2.10,192.0.2.11,2001:db8:10::/64
```

* **Unset or empty** (the default): trusted proxies are disabled and forwarded headers are ignored. This is correct if users connect to IXP Manager directly.
* **A comma separated list:** a request is treated as coming via a proxy if it arrives from any address in the list. The order of the list does not matter.
* **`*`:** trust whichever host is directly connected to IXP Manager. See [Using `*`](#using-wildcard) below before using this.

If your requests pass through more than one proxy (for example, a cloud load balancer in front of a local nginx), list **every** proxy in the chain. IXP Manager reads `X-Forwarded-For` from right to left, skipping addresses that are trusted proxies, and the first address that is not a trusted proxy is taken as the client. If you leave a proxy out that proxy's address will be reported as the client, meaning the _proxy IP_ will be recorded as the user's IP in logs, and anywhere else.

Entries are validated, and IXP Manager will refuse to serve requests with an error if there is a problem. The following are rejected:

* anything that is not an IP address or CIDR network (hostnames are not supported);
* a `/0` network (use `*` if that is genuinely what you mean);
* `*` inside a list with other entries;
* `**` and `REMOTE_ADDR`, which some other Laravel applications accept. List the proxy IPs or subnets instead.

#### Using wildcard

`TRUSTED_PROXIES=*` trusts whichever host connects directly to IXP Manager, whatever its address. It is convenient when your proxy's address is not fixed, such as in some container or cloud environments.

It is only safe if IXP Manager **cannot be reached except through the proxy**, for example because a firewall only allows the proxy to connect. Otherwise anybody who can connect to IXP Manager can pretend to be the proxy and spoof the trusted headers, meaning they can forge their IP address.

`*` also only trusts one proxy: the one directly connected. If you have a chain of proxies, list them explicitly instead.


### `TRUSTED_HEADERS`

Which forwarded headers to read from a trusted proxy. A comma separated list of the following:

| Value | Header | Tells IXP Manager |
|-------|--------|-------------------|
| `for` | `X-Forwarded-For` | the client's IP address |
| `proto` | `X-Forwarded-Proto` | whether the client used `http` or `https` |
| `port` | `X-Forwarded-Port` | the port the client connected to |
| `host` | `X-Forwarded-Host` | the hostname the client requested |
| `prefix` | `X-Forwarded-Prefix` | a path prefix the proxy serves IXP Manager under |
| `forwarded` | `Forwarded` | all of the above, using the [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239) header |

```
TRUSTED_HEADERS=for,proto,port
TRUSTED_HEADERS=forwarded
```

* If `TRUSTED_PROXIES` is set and `TRUSTED_HEADERS` is not, only `for` is trusted.
* `forwarded` cannot be combined with any of the `X-Forwarded-*` values, an error will be raised.
* Unknown values are an error.

**Only list headers that your proxy sets or overwrites on every request.** If your proxy passes a header through from the client unchanged, the client controls it. For example, if you list `host` but your proxy does not set `X-Forwarded-Host`, a client can send their own and IXP Manager will believe it.

If you set `TRUSTED_HEADERS=` to an empty value, no headers are trusted at all and `TRUSTED_PROXIES` has no effect. Remove the line or set the headers you want.

For the `host` header, see also [Trusted Hosts](trusted-hosts.md). A forwarded host must still be one of IXP Manager's trusted hosts.

## Examples

### nginx or Apache on the same server, terminating TLS

A common setup: nginx (or Apache) on the IXP Manager server accepts HTTPS from users and forwards to PHP / IXP Manager over plain HTTP on the same machine.

```
TRUSTED_PROXIES=127.0.0.1,::1
TRUSTED_HEADERS=for,proto,port
```

The proxy must set those headers. For nginx:

```nginx
location / {
    proxy_pass         http://127.0.0.1:8080;
    proxy_set_header   Host               $host;
    proxy_set_header   X-Forwarded-For    $remote_addr;
    proxy_set_header   X-Forwarded-Proto  $scheme;
    proxy_set_header   X-Forwarded-Port   $server_port;
}
```

This sets `X-Forwarded-For` to the connecting client's address, overwriting anything the client sent. Because nginx passes the original `Host` header through, you do not need to trust `host`.


### Cloud load balancer in front of IXP Manager

For example, an AWS Application Load Balancer with its nodes in `10.0.1.0/24`, forwarding to IXP Manager:

```
TRUSTED_PROXIES=10.0.1.0/24
TRUSTED_HEADERS=for,proto,port
```

Load balancer node addresses can change, so trust the subnet the load balancer lives in rather than individual addresses. Make sure nothing else in that subnet can reach IXP Manager.

If the load balancer forwards to an nginx on the IXP Manager server, which then forwards to PHP, both are proxies. List both:

```
TRUSTED_PROXIES=10.0.1.0/24,127.0.0.1,::1
TRUSTED_HEADERS=for,proto,port
```

In this case **nginx must append** to `X-Forwarded-For` rather than overwrite it, otherwise the client address the load balancer added is lost:

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

and it should pass through, not overwrite, the `X-Forwarded-Proto` and `X-Forwarded-Port` set by the load balancer.


## Upgrading from earlier versions

Earlier versions of IXP Manager configured trusted proxies by publishing `config/trustedproxy.php`. That file is no longer used.

If the file exists and `TRUSTED_PROXIES` is not set, IXP Manager will refuse to serve requests with an error asking you to move the configuration. Copy the addresses from the `proxies` array in that file into `TRUSTED_PROXIES`, set `TRUSTED_HEADERS`, and delete the file:

```sh
cd $IXPROOT
rm config/trustedproxy.php
```

