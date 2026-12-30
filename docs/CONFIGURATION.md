# Configuration

Root key: `nowo_google_translate_php`.

## Table of contents

- [Named profiles](#named-profiles)
- [Profile options](#profile-options)
- [Timeout hierarchy (REQ-RUNTIME-001)](#timeout-hierarchy-req-runtime-001)
- [Runtime settings (REQ-RUNTIME-004)](#runtime-settings-req-runtime-004)
- [Example](#example)

## Named profiles

The bundle uses **named profiles** (Nowo REQ-CFG-001):

| Key | Description |
|-----|-------------|
| `default_profile` | Profile name used for the autowired `GoogleTranslatorInterface` (since 1.4), `WorkerSafeGoogleTranslate` and the deprecated `GoogleTranslate` aliases |
| `profiles` | Map of profile name → options |

If `default_profile` is missing from `profiles`, compilation fails with `UnknownProfileException`.

Each profile is registered as `nowo_google_translate_php.translator.<name>` and tagged with `kernel.reset`. Since 1.4 each profile also has the named autowiring alias `GoogleTranslatorInterface $<name>Translator` (e.g. `$marketingTranslator`) when the camelized name is a valid, unique PHP variable name; a profile such as `2024`, or two profiles such as `fr_ca` and `fr-ca` that both camelize to `$frCaTranslator`, get no named alias (use the service id). Independently of `services_resetter`, already-instantiated profiles are also reset on each main HTTP request (see [USAGE.md](USAGE.md) / [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md)).

## Profile options

| Option | Default | Description |
|--------|---------|-------------|
| `target` | `en` | Target language (ISO 639) |
| `source` | `null` | Source language; empty/`null` = auto-detect |
| `timeout` | `10.0` | Guzzle total request timeout (seconds) |
| `connect_timeout` | `5.0` | Guzzle connect timeout (seconds) |
| `client` | `gtx` | Google Translate client param (`gtx` or `webapp`) |
| `url` | `null` | Optional endpoint override (**https:// only**; http/relative rejected) |
| `preserve_parameters` | `false` | `true`, `false`, or custom regex string |
| `cache_pool` | `null` | PSR-6 cache pool service id (e.g. `cache.app`) storing translations; `null` disables the cache |
| `cache_ttl` | `86400` | Lifetime of cached translations in seconds (`0` = no expiry) |
| `guzzle_options` | `[]` | Extra Guzzle options (merged; timeouts from profile win) |

## Timeout hierarchy (REQ-RUNTIME-001)

Innermost → outermost:

| Layer | Typical value | Role |
|-------|---------------|------|
| Profile `timeout` / `connect_timeout` | 10s / 5s | Fires first on hung Google HTTP |
| PHP `max_execution_time` | > profile timeout | Request hard stop |
| Caddy / FrankenPHP write timeout | > PHP | Proxy deadline |
| FrankenPHP `max_wait_time` | e.g. 30s | Caps wait for a free worker thread |

Raise PHP and proxy deadlines in the **same change** when increasing profile timeouts. See also [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md).

## Runtime settings (REQ-RUNTIME-004)

**No setting of this bundle can be changed at runtime from the database.** Every setting is env-only: it is read from the
Symfony configuration (YAML) when the container is built. The languages can still be chosen on every call
with `translateTo()` and `translateManyTo()`.

The bundle owns no secret: it uses no API key.

| Key | Type | Default | Secret | Env-only | Why env-only |
| --- | --- | --- | --- | --- | --- |
| `default_profile` | string | `default` | no | yes | compile-time wiring: selects the service behind the aliases |
| `url_host_allowlist` | list of hosts | `translate.google.com`, `translate.googleapis.com`, `translate.google.cn` | no | yes | **security control**: which servers `url` may name; checked when the container is built |
| `profiles.<name>.url` | string\|null (`https://` only) | `null` (the default server) | no | yes | **security control**: the server that receives the texts |
| `profiles.<name>.target`, `.source` | string / string\|null | `en` / `null` (detected) | no | yes | compile-time wiring: starting values of the service |
| `profiles.<name>.timeout`, `.connect_timeout` | float (≥ 0.1, s) | `10` / `5` | no | yes | time limits of a request |
| `profiles.<name>.client`, `.preserve_parameters` | string / bool or regex | `gtx` / `false` | no | yes | compile-time wiring: how a request is built and read |
| `profiles.<name>.cache_pool` | string\|null | `null` | no | yes | compile-time wiring: service id |
| `profiles.<name>.cache_ttl` | int (≥ 0, s) | `86400` | no | yes | protects the external service from repeated requests |
| `profiles.<name>.guzzle_options` | map | `{}` | only if you add credentials, for example of a proxy | yes | **security control**: it can change the TLS checks and the proxy |

## Example

```yaml
nowo_google_translate_php:
    default_profile: default
    profiles:
        default:
            target: es
            source: null
            timeout: 10.0
            connect_timeout: 5.0
            client: gtx
            preserve_parameters: false
        slow:
            target: fr
            timeout: 30.0
            connect_timeout: 10.0
```

Inject a non-default profile by service id:

```yaml
App\Service\FrenchTranslator:
    arguments:
        $translator: '@nowo_google_translate_php.translator.slow'
```
