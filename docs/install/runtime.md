# Runtime Configuration

## Behind a HTTP[S] Proxy

If you are running IXP Manager behind a load balancer / proxy that terminates TLS / SSL connections, you may notice your application sometimes does not generate HTTPS links. Typically this is because your application is being forwarded traffic from your load balancer on port 80 and does not know it should generate secure links.

Set `TRUSTED_PROXIES` and `TRUSTED_HEADERS` in `.env` so IXP Manager knows which proxies it can trust. See [Trusted Proxies](../usage/trusted-proxies.md).

If IXP Manager is reached by more than the hostname in `APP_URL`, also see [Trusted Hosts](../usage/trusted-hosts.md).

**NB:** as well as the above, it is also critical that you have correctly set `APP_URL` in the `.env` file for URL generation to correctly work.


## Disabling Controllers

Controllers can be disabled by setting the following config item in `config/ixp_fe.php`:

```php
<?php
[
    // ...,

    'frontend' => [
        'disabled' => [
            'xxx'   => true,
        ],
    ],
];
```

where `xxx` is the controller name. This name is in kebab-case format including any non-`IXP\Http\Controllers` namespace. Here are some controller - xxx examples:

* \IXP\Http\Controllers\InfrastructureController => infrastructure
* \IXP\Http\Controllers\CustKitController => cust-kit
* \IXP\Http\Controllers\Interfaces\PhysicalInterfaceController => interfaces-physical-interface

This action is controlled by the `IXP\Http\Middleware\ControllerEnabled` middleware.

Note that in the configuration file, we have some pre-defined dotenv settings for commonly disabled controllers. It is a bad idea to manually edit the configuration files. If you find a controller than should be disabled and there there is no dotenv option, please [open an issue](https://github.com/inex/IXP-Manager/issues).
