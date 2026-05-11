# Fork changes vs JohNan/homeassistant-tibber_grid_rewards

This is a personal fork maintained at <https://github.com/LarsSjostrom/homeassistant-tibber_grid_rewards>.

## Changes from upstream

### 1. SSL certificate validation re-enabled (security fix)

`custom_components/tibber_grid_reward/__init__.py`:

```diff
- client = get_async_client(hass, verify_ssl=False)
+ client = get_async_client(hass)
```

Upstream disables TLS certificate validation for the background HTTP client used for all live Tibber app-API traffic (including the credential POST). This exposes username/password and session tokens to MITM attacks. There is no documented reason to bypass SSL for `app.tibber.com`, which serves a valid certificate.

### 2. `manifest.json` cleanup

- Added `requirements: ["PyJWT>=2.8.0", "websockets>=12.0"]` to declare external dependencies that were previously implicit (worked only because of HA core transitives).
- Corrected `documentation` and `issue_tracker` URLs (upstream pointed to a non-existent `gemini/tibber-grid-reward`).
- Changed `iot_class` from `cloud_polling` to `cloud_push` to reflect that the integration uses WebSocket subscriptions, not polling.
- Bumped `version` to `1.0.1`.
- Added `@LarsSjostrom` to `codeowners`.

### 3. `hacs.json` simplified

- Set `zip_release: false` so HACS installs from source on this fork (the fork does not publish release zip assets).
- Renamed display to "Tibber Grid Reward (LarsSjostrom fork)" to make it visually distinct in HACS.

## What is NOT changed

- API surface (sensors, services) is identical to upstream — no breaking changes.
- The integration still requires Tibber username/password (for the undocumented app-API) and a Tibber Developer API key (for prices via the public API).
- Same upstream risks remain: the integration relies on `app.tibber.com/v4/gql` which is undocumented and may change without notice.

## Upstream PR

The SSL fix should be contributed back to upstream as a PR.
