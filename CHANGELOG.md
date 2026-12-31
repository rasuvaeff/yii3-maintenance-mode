# Changelog

## Unreleased

- `predis/predis` in `require-dev` and `suggest` is now `^3.9`: earlier versions carry open security advisories, and 3.9.0 is the first release outside all of them. The package still does not require predis, so an application picks its own version; upgrade it if you use `Redis\PredisMaintenanceClient`.

## 1.3.0 — 2026-11-26

- Enh #29: Add PHP 8.6 support: `"php": "8.3 - 8.6"`, a regular (non-experimental) PHP 8.6 job in the CI matrix, and the backward-compatibility job moved to PHP 8.5. Unlocked by `yiisoft/error-handler` 4.3.3, which lifted its PHP ceiling to 8.6.

## 1.2.0 — 2026-11-13

- Add a Redis backend for multi-node deployments: `RedisMaintenanceProvider` reads the state from a shared Redis key and `RedisMaintenanceWriter` toggles it (`write()`/`clear()`); every node of a deployment sees the same maintenance toggle at the same time. Client-agnostic through the `MaintenanceRedisClient` seam, with ready `ext-redis` (`Redis\PhpRedisMaintenanceClient`) and `predis/predis` (`Redis\PredisMaintenanceClient`) implementations — both optional (`suggest`), installing the package pulls neither. Missing key, malformed or schema-invalid JSON degrades to the default disabled state exactly like the file provider; the JSON document is shared with `FileMaintenanceProvider`/`AtomicMaintenanceFileWriter` (decode logic extracted into an internal `StateJson` codec, no behavior change). Unit suite covers the provider/writer/predis reply validation; `tests/Integration/RedisMaintenanceIntegrationTest` covers both real clients, including a WRONGTYPE GET that must surface as an exception rather than read as the disabled state (self-skips without `REDIS_HOST`; the CI coverage job now provides a redis service and `ext-redis`, and `testo.php` excludes `tests/Integration` from the Unit suite the way bulkhead does). Review hardening: a failed phpredis GET is distinguished from a missing key via the connection's last error; `allowedIps` must be a JSON list (a JSON object no longer slips through `is_array`); an unreachable Redis deliberately propagates instead of silently failing open; the ext-redis connection must not use a serializer (documented). [#26]

- `composer mutation` now runs Infection with `--with-uncovered`, so code the tests execute without naming it in `#[Covers]` is mutated and counted (overall MSI was 66% when measured this way, now 94% against `minMsi` 92). Added `IpMatcherTest` (CIDR boundaries, partial-byte prefixes, IPv6, family mismatch, rule validation), tests for the previously unexercised constructor validations, JSON-encode failure and missing-directory paths of `AtomicMaintenanceFileWriter`, and a trusted peer without a forwarded header. `infection.json5` gained the template's signature-default ignore regex and disabled `PublicVisibility`/`ProtectedVisibility`. No `src/` changes.

## 1.1.1 — 2026-08-04

- Fix `DefaultMaintenanceResponseFactory` calling `withHeader(name:, value:)` with named arguments: PSR-7's interface names the parameter `$name`, but concrete implementations (nyholm/psr7, guzzlehttp/psr7, laminas-diactoros) name it `$header`, so every maintenance response built against a real PSR-7 implementation failed with `Unknown named parameter $name` instead of returning 503. Switched to positional arguments.
- Add a real Yii3 integration suite: resolves `MaintenanceMiddleware` from an actual `Yiisoft\Di\Container` built off the package's own `config/di.php`/`config/params.php` and runs it through a real PSR-15 pipeline (`ErrorCatcher` wrapping `MaintenanceMiddleware`, matching the documented middleware order) — this is what caught the bug above; the unit suite exercised the middleware against a fake response whose `withHeader()` parameter happens to be named `$name`.
- Add `examples/yii3-integration.php`, an executable mirror of the integration test's container-build recipe.

## 1.1.0 — 2026-08-02

- Add safe header bypass with a backward-compatible query migration switch.
- Add health-path exclusions, IPv4/IPv6 CIDR matching, and trusted proxy client IP resolution.
- Add customizable maintenance response factories and standards-aware content negotiation.
- Add strict file-state parsing, atomic state writes, and the `yii3-maintenance` command.
- Validate `REMOTE_ADDR` with `filter_var()` before using it as a client address.

## 1.0.4 — 2026-07-31

Documentation only — no runtime code, public API or dependency changed.

- Correct the SHA-256 example for `my-secret-token`: the documented hash was the hash of `"test"`, so copying it produced a bypass token nobody could use.
- Replace `(bool) ($_ENV['MAINTENANCE_ENABLED'] ?? false)` with `filter_var(..., FILTER_VALIDATE_BOOL)`: a cast turns `MAINTENANCE_ENABLED=false` into maintenance mode being on.
- Drop the claim that `hash_equals()` means "no brute-force risk", and require a long random token plus TLS. State that the query bypass token reaches access logs, `Referer` headers, browser history and proxies.
- Fix the documented middleware order: `MaintenanceMiddleware` goes before routing and authentication but **inside** `ErrorCatcher`, request ID and observability middleware — it was documented as the outermost entry.
- Replace `echo '{"enabled":true}' > maintenance.json` with an atomic write (temp file in the same directory + `mv`), since the file is re-read on every request.
- Name the `FileMaintenanceProvider` failure behaviour what it is — fail-open — and document that values are coerced, not validated.
- Document the `REMOTE_ADDR` allow-list limits: exact string match, no CIDR, no IPv6 normalization, and the reverse-proxy consequence (`X-Forwarded-For` is deliberately ignored).
- Correct the response customization claim: a `MaintenanceProvider` returns state, not markup; the 503 body is changed by decorating the middleware.
- State that the shipped `config/di.php` and `config/params.php` are applied only when the root application uses the `yiisoft/config` plugin, and show manual wiring.
- List what 1.0.x does not provide (header bypass, path exclusions, CIDR matching, trusted-proxy resolution, custom response factories, atomic writer, console command).
- Mirror all of the above in `README.ru.md`, `llms.txt` and `examples/yii3-app.php`.
- Restore the missing `1.0.1` changelog section, fill in the empty `1.0.0` one, and remove the Keep a Changelog preamble that had been left between the `1.0.3` and `1.0.2` entries.
- Development-only housekeeping, not shipped in the dist archive: apply constructor property promotion in the test doubles (`composer rector` was red) and give `make release-check` the `safe.directory` setting its `bc-check` step needs inside the container.

## 1.0.3 — 2026-06-30

- Add `/benchmarks` and `/Makefile` to `.gitattributes` export-ignore.

## 1.0.2 — 2026-06-26

- Migrated the test suite from PHPUnit to Testo (`testo/testo`).
- Replaced `phpunit/phpunit` and `testo/bench` with `testo/testo` (bench is bundled).
- Added `testo/bridge-infection`, bumped `infection/infection` to `^0.33` (built-in Testo support).
- `infection.json5` now uses `testFramework: "testo"`; `minMsi` lowered to 92 because five equivalent `ReturnRemoval` mutants on defensive fallback guards cannot be killed by any test.
- Removed `phpunit.xml.dist`; `testo.php` gained a `Unit` suite (benchmarks moved under a separate `Benchmarks` suite).

## 1.0.1 — 2026-06-26

- Align quality tooling, CI workflows and documentation with the package template.
- Require PHP 8.3+ and make eligible classes `final readonly`.
- Harden CI workflows: SHA-pinned actions, `permissions: { contents: read }`, `persist-credentials: false`.
- Add a benchmarks suite and the `make audit-package` target.
- Migrate the test suite from PHPUnit to Testo; the tooling settings were finalised in 1.0.2.

## 1.0.0 — 2026-06-02

- Initial release: `MaintenanceMiddleware` (PSR-15) answering 503 with a `Retry-After` header while maintenance is on.
- `MaintenanceState` value object and the `MaintenanceProvider` interface, with `ConfigMaintenanceProvider` and `FileMaintenanceProvider` implementations.
- Content negotiation: JSON for `Accept: application/json` or a missing `Accept`, HTML otherwise.
- IP allow-list and a bypass token compared with `hash_equals()`.
- Ship `config/di.php` and `config/params.php` for the `yiisoft/config` plugin; bind `MaintenanceProvider` to `ConfigMaintenanceProvider` by default.
