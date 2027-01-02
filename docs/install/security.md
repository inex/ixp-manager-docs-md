# IXP Manager Security

This document provides security guidance on various parts of IXP Manager installations.

 - [Cache configuration](./security.md#cache-configuration)

 - [HTTP Headers](./security.md#http-headers)

 - [Content Security Policy](./security.md#content-security-policy)

 - [Securing Administrative Functions](./security.md#securing-administrative-functions)

 - [Accepting API Keys though GET Parameters](./security.md#api-key-as-get-parameter)

## Cache Configuration

IXP Manager relies on a cache to improve the performance of some operations, and to provide a reliable backend for carrying out throttling and rate limiting.

The cache is configured via the .env file. A driver setting is required, and some driver specific settings may also be required.

At minimum, a CACHE_DRIVER of `file` should be used. However several major caveats come with this. If you run multiple application servers, the cache will be inconsistent from server to server. And features like atomic read and increment will not work, so rate limiting will not operate as it should during a burst of requests.

We recommend installing a fast data store such as memcached or redis, which are performant, and support the atomic read and increment operations relied on for rate limiting.

For example:
```
CACHE_DRIVER=memcached

MEMCACHED_HOST=127.0.0.1
MEMCACHED_PORT=11211
```

## Securing Administrative Functions

IXP Manager has always been both an administrative portal for organisations that run IXPs and a member/customer portal for the participants at an IXP. This creates a security paradox in that IXP Manager's administrative frontend must be publicly available if IXPs wish to provide the customer portal element. 

To address this, v7.1.0 has prepended all administrative-only URLs, both web and api, with `admin/`. This will allow IXP administrators to restrict access to these prepended URLs to known-safe IP addresses via web server access lists, for which [we provide examples for Varnish, Apache and Nginx here](./security/securing-admin.md).

### Transition Settings

Prepending web requests with `/admin` should not cause any issues. However, IXPs that consume a number of the API endpoints may not be able to repoint them all to their newer `/admin` versions in a single maintenance window. 

For this reason, IXP Manager v7.1.0 will ship with these API endpoints available under both `/api/v4/...` and `/admin/api/v4/...`. Any requests to `/api/v4/...` will be logged and these can be grepped as follows:

```sh
/srv/ixpmanager $ cat storage/logs/laravel.log | grep grep 'UNPREPENDED/DEPRECATED'
[2026-02-15 10:10:20] local.NOTICE: UNPREPENDED/DEPRECATED usage of API request api/v4/nagios/switches/2 from 127.0.0.1
[2026-02-15 10:27:01] local.NOTICE: UNPREPENDED/DEPRECATED usage of API request api/v4/router/gen-config/as112-cork-ipv4 from 127.0.0.1
[2026-02-15 10:27:07] local.NOTICE: UNPREPENDED/DEPRECATED usage of API request api/v4/router/gen-config/as112-lan1-ipv4 from 127.0.0.1
```

You can further refine this to something like:

```sh
/srv/ixpmanager $ cat storage/logs/laravel.log | grep 'UNPREPENDED/DEPRECATED' | awk '{print $11 "\t" $9}' | uniq -c
   4 127.0.0.1	api/v4/nagios/switches/2
   1 127.0.0.1	api/v4/router/gen-config/as112-cork-ipv4
   1 127.0.0.1	api/v4/router/gen-config/as112-lan1-ipv4
```

???+ note "**The default will be changed to disabled in the next minor release.**"

Once you transition the clients consuming the APIs from the unsecured endpoints (`/api/v4`) to the secured endpoints (`/admin/api/v4`), you can disable the unsecured endpoints ahead of the next minor release via the *Authentication / Unsecured API Access Enabled* checkbox on the Settings frontend, or by setting the following in your `.env` file:

```
UNSECURED_API_ACCESS=0
```

## API Key as GET Parameter

In v7.3.0 IXP Manager started generating warnings in log files about use of API Keys via GET parameters, and a setting was added to allow enabling/disabling the feature. The practice is discouraged as GET parameters are included in webserver logs by default.

In v7.4.0 the setting allowing the feature **is disabled by default**

You can search for ongoing usage of this authentication method.

```sh
/srv/ixpmanager $ cat storage/logs/laravel.log | grep 'API KEY in GET'
[2026-07-20 17:19:20] vagrant.NOTICE: DEPRECATED usage of API Key in GET parameter (API Key ID: 2): api/v4/test from ::1
[2026-07-20 17:19:20] vagrant.NOTICE: DEPRECATED usage of API Key in GET parameter (API Token Identifier: iqLw1OF50aPU): api/v4/test from ::1
```

And analyse usage of API keys in this way using the following command which outputs 1) the number of occurrences, 2) the api key ID for legacy keys, or the token identifier for new API keys, 3) the URI fragment, and 4) the IP address which originated the request.

```sh
/srv/ixpmanager $ grep 'API Key in GET' storage/logs/laravel.log  | sed -E 's/.*\(([^:]*:\s*)?([^)]*)\):\s*([^ ]+)\s+from\s+(.*)/\2\t\3\t\4/' | sort | uniq -c
      1 14	api/v4/test	127.0.0.1
      4 2	api/v4/test	::1
     24 6	api/v4/test	127.0.0.1
      1 7	api/v4/test	127.0.0.1
     26 	api/v4/test	127.0.0.1
     52 iqLw1OF50aPU	api/v4/test	127.0.0.1
```

Once you have updated any integrations, you can disable the practice entirely ahead of the next minor release via the *Authentication / Allow API authentication via GET parameter* checkbox on the [Settings frontend](../features/settings.md), or by setting the following in your `.env` file:

```
## To disable support:
IXP_ALLOW_DEPRECATED_APIKEYS_VIA_GET=false
## To enable support:
IXP_ALLOW_DEPRECATED_APIKEYS_VIA_GET=true
```

## HTTP Headers

Configuring security-focused HTTP headers on your web server is a simple, low-effort step to harden your
IXP Manager installation and protect user sessions.

### Strict Transport Security

Strict Transport Security forces browsers to only use HTTPS for connections to a web server, preventing
credentials or cookies from being sent over plaintext HTTP, and users from bypassing HTTPS connection.

Ensure your webserver also redirects users from HTTP to HTTPS, as browsers will not trust HSTS headers
sent over HTTP.

> **Note on `includeSubDomains`:** Only include `includeSubDomains` if **all** subdomains on your domain
> serve HTTPS. Setting a long `max-age` (e.g., 31536000 = 1 year) is standard practice once confirmed working.

#### HSTS Examples

```
# For apache2. Run `a2enmod headers` first. Add this inside your VirtualHost block.
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
```

```
# For nginx. Add this inside your server { ... } block
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

### X-Frame-Options and Content Security Policy frame-ancestors

When a web application like IXP Manager is allowed to be embedded in an `iframe` by other websites, it may be
subject to clickjacking attacks.

Both `X-Frame-Options` and `Content-Security Policy 'frame ancestors'` instruct browsers about a websites policy
for being included in an `iframe`, with CSP being a more modern way of doing so.  When set, browsers will determine
whether the website is allowed to be embedded, and refuse to display the website if not.

#### Example

This example Apache configuration permits IXP Manager to only be embedded by other pages on the same origin, that is, the
same domain, protocol, and port.

```
Header always set Content-Security-Policy "frame-ancestors 'self';"
Header always set X-Frame-Options SAMEORIGIN
```

From V8, IXP Manager sends a full [content security policy](#content-security-policy) itself, which includes `frame-ancestors`. You can keep this header as well.

### Content Security Policy

From V8, IXP Manager sends a [content security policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) with every page. It tells the browser which scripts it may run, and where the page may load things from. If someone ever finds a way to put a script in a page, the browser refuses to run it.

**Most IXPs do not have to do anything.** Read on if your [skin](../features/skinning.md) has scripts, or loads anything from another site.

#### What is Allowed

| | From |
|:--|:--|
| Scripts | IXP Manager itself, and those in a template that have the *nonce* of the page (see below) |
| Requests that scripts make, fonts | IXP Manager itself |
| Styles | IXP Manager itself, and `style="..."` in a page |
| Images and frames | Any site, as logos and weather maps are often elsewhere |
| Forms | Can only be sent to IXP Manager itself |
| Frames around IXP Manager | Only on its own site |

Attributes such as `onclick="..."` never work, and there is no way to allow them.

#### Adding Your Own Scripts

For example, to add analytics, [skin](../features/skinning.md) `layouts/footer-custom.blade.php`.

1. Put the nonce on each script. It is a random text that is different each time, so an attacker cannot know it:

    ```html
    <script nonce="{{ Vite::cspNonce() }}" src="https://stats.example.com/stats.js"></script>

    <script nonce="{{ Vite::cspNonce() }}">
        startStatistics( 'ixp' );
    </script>
    ```

2. Allow the site that they send data to, or load anything more from, in your `.env`:

    ```
    IXP_CSP_EXTRA_SOURCES="https://stats.example.com"
    ```

#### Settings

These are all in `.env`:

| Setting | |
|:--|:--|
| `IXP_CSP_MODE` | `enforce` (the default), `report` or `off` |
| `IXP_CSP_EXTRA_SOURCES` | Other sites that scripts, styles, fonts and requests may use, with spaces between them, such as `"https://stats.example.com https://*.example.net"`. A hash of a script (`'sha256-...'`) also works. Anything else is ignored |
| `IXP_CSP_FRAME_ANCESTORS` | The sites that can show IXP Manager in a frame. The default is `"'self'"`. For example: `"'self' https://www.example.com"`, or `"'none'"` |

#### Finding What is Blocked

Open the page with your browser's developer tools open. Its console says what was refused, and why.

If a page of your skin does not work after an upgrade, set `IXP_CSP_MODE=report`. Nothing is blocked then, and the console still says what would be. Once you have changed your skin, take the setting out again. **We do not recommend `off`.**

???+ note "If your web server also sets this header"
    The example [above](#x-frame-options-and-content-security-policy-frame-ancestors) sets `frame-ancestors`, as do those for [securing administrative functions](./security/securing-admin.md). Browsers apply both, and the stricter one wins. To check that both are sent, and that one does not replace the other:

    ```sh
    curl -sI https://ixp.example.com/login | grep -i content-security-policy
    ```

#### When Developing

- Put scripts in `resources/js/pages`, and not in templates: see [Frontend](../dev/frontend.md#javascript). They then need nothing else.
- `npm run dev` works: its server is allowed while it runs.
- Telescope and the debug bar have scripts of their own. Their own pages do not get the policy, and nor does Laravel's page for errors if `APP_DEBUG` is on.
- The tests fail if a page has a script without a nonce, or an attribute such as `onclick`, and if a browser blocks anything.
