# Phone Lookup JS Plugin Manifest Specification (`manifest.json`)

**Schema Version:** `1.0.0`  
**Protocol:** `phone_lookup_js`  
**Content Type:** `phone_lookup`

---

## 1. Directory Structure

Each standardized plugin lives under `plugins_standard/<slug>/`, where `<slug>` matches the plugin's unique `id` (alphanumeric and underscores only, no spaces):

```text
plugins_standard/
├── MANIFEST_SPEC.md
├── plugins_index.json
└── <slug>/
    ├── manifest.json
    └── source.js
```

- `source.js`: Unmodified, lossless copy of the JavaScript plugin implementation from `plugins html/`.
- `manifest.json`: Standardized JSON metadata descriptor used by loaders, validators, and indexers.

---

## 2. `manifest.json` Fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `schemaVersion` | `string` | Yes | Manifest schema version (currently `"1.0.0"`). |
| `id` | `string` | Yes | Globally unique, stable plugin identifier (e.g. `baiduPhoneNumberPlugin_bd_action`). Matches `<slug>`. |
| `name` | `string` | Yes | Human-readable display name of the plugin. |
| `version` | `string` | Yes | Semantic version of the plugin implementation (e.g. `"6.1.3"`). |
| `description` | `string` | Yes | Concise summary of the data source and parsing method. |
| `protocol` | `string` | Yes | Fixed protocol identifier: `"phone_lookup_js"`. |
| `contentType` | `string` | Yes | Fixed content type identifier: `"phone_lookup"`. |
| `entry` | `string` | Yes | Relative path to the JS entrypoint inside the plugin folder (`"source.js"`). |
| `countryCode` | `string` | Yes | Primary ISO-style country/region code (`CN`, `HK`, `TW`, `MO`, `JP`, `DE`, `FR`, `ES`, `AT`, `UK`, `US`, `RU`, `AR`, `PL`, `MY`, `ID`, or `GLOBAL`). |
| `supportedCountries` | `string[]` | No | List of supported country/region codes (e.g. `["TW", "HK", "MO"]`, `["MY", "ID"]`, or `["GLOBAL"]`). |
| `strategy` | `string` | Yes | Execution strategy derived from implementation: `"direct"` (HTTP HTML + Regex), `"api"` (`RequestChannel` API), or `"render"` (rendered page / headless). |
| `channels` | `string[]` | Yes | Native bridge channels invoked by `source.js` (e.g. `["httpFetch", "PluginResultChannel", "TestPageChannel", "Log"]`, `["RequestChannel", "PluginResultChannel", "TestPageChannel", "Log"]`). |
| `requiresApiKey` | `boolean` | Yes | `true` if the plugin requires a user-supplied API key / bearer token (`tellows_api`, `truecaller_api`, `unknownphone_api`), otherwise `false`. |
| `checksumSha256` | `string` | Yes | Lowercase hex SHA-256 digest of `source.js` for integrity verification. |
| `originalFile` | `string` | Yes | Original filename in `plugins html/` for provenance tracking. |
| `isEnabled` | `boolean` | Yes | Default activation state from `app_plugin_setup_config.json`. |

---

## 3. `plugins_index.json` Structure

The root index file `plugins_standard/plugins_index.json` aggregates all valid plugin manifests:

- `schema_version` (`string`): Index schema version (`"1.0.0"`).
- `last_updated` (`string`): UTC ISO-8601 timestamp of generation.
- `total_plugins` (`number`): Total count of standardized plugins (`40`).
- `plugins` (`object[]`): Array of full manifest objects augmented with:
  - `manifestPath` (`string`): Relative path `<slug>/manifest.json`.
  - `entryPath` (`string`): Relative path `<slug>/source.js`.

---

## 4. Validation Rules

1. Every `manifest.json` and `plugins_index.json` must parse cleanly with `jq .`.
2. Every `source.js` must pass syntax verification with `node --check`.
3. `checksumSha256` in `manifest.json` must strictly match `sha256sum source.js`.
4. Non-plugin assets in `plugins html/` (`template/`, `apikey`, `案例`) are excluded from `plugins_standard/`.
