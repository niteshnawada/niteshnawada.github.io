markdown
# Engineering Design Document (EDD): Zero-Knowledge Cross-Platform Vault

## 1. Vision & Security Model
I am building a cross-platform personal vault where users can safely store sensitive records—bank details, payment cards, web/app logins, contacts, property records, and custom key-value data—under a strict **Zero-Knowledge Architecture**.

* **Client-Side Cryptography Only:** All key derivation, encryption, decryption, and conflict diffing execute locally on the user's device inside a shared Rust core (`vault-core`). Our backend servers never receive plaintext passwords, sensitive records, or decryption keys.
* **Proprietary Codebase with Verifiable Trust:** The source code will remain closed-source. Public trust will be earned through verifiable network behavior (inspectable ciphertext-only API calls in browser DevTools), strict Content Security Policies (CSP), a transparent security whitepaper, and readiness for independent third-party security audits.
* **Strict Domain & Origin Isolation:**
  * `yourdomain.com` — Static marketing site, documentation, and security whitepaper (`landing-site`).
  * `https://yourdomain.com` — Isolated Vue 3 SPA (`web-app`) with zero third-party analytics or external scripts.
  * `https://yourdomain.com` — Stateless backend API (`api-service`).

---

## 2. Repository Structure & Build/Release Pipeline
To enforce clean separation between shared internal libraries and independently deployable production artifacts, the monorepo is organized into `core/` and `deployables/`:

```text
vault-platform/
├── core/                           # Shared internal libraries (Never deployed standalone)
│   ├── crypto-rust/                # Cargo workspace
│   │   ├── vault-core/             # Pure Rust: Argon2id, HKDF, XChaCha20-Poly1305, AAD, Schemas, Diff Engine
│   │   ├── vault-wasm/             # wasm-bindgen bridge -> outputs to deployables/web-app/src/wasm
│   │   └── vault-flutter/          # [TODO: Future] flutter_rust_bridge -> deployables/mobile-flutter
│   └── backend-ts/                 # Hexagonal TypeScript backend packages (Cloud-agnostic)
│       ├── domain/                 # Pure business use-cases, validation, and Port interfaces
│       └── adapter-cloudflare/     # D1 (SQLite), R2, and Turnstile implementations
│
├── deployables/                    # Each directory = 1 independently deployable production artifact
│   ├── api-service/                # Hono HTTP API + D1 migrations (Cloudflare Workers)
│   ├── web-app/                    # Vue 3 SPA (Vite + Web Worker + IndexedDB cache)
│   ├── landing-site/               # Static marketing & security guide site
│   ├── browser-extension/          # [TODO: Future] Manifest V3 extension for WebLogin autofill
│   └── mobile-flutter/             # [TODO: Future] iOS & Android native apps
│
├── scripts/
│   └── release.sh                  # Native CLI release orchestrator (--auto git-diff OR interactive menu)
├── ROADMAP.md                      # Tracked TODOs & architectural milestones
├── Cargo.toml
└── pnpm-workspace.yaml
```

### Build & Release Strategy (`scripts/release.sh`)
* **Native Platform Tooling Only:** Builds and deployments rely strictly on native CLIs (`git`, `cargo`, `wasm-pack`, `pnpm`, `wrangler`, and `flutter` when mobile is added).
* **Selective Component Releases:** Running `./scripts/release.sh --auto` inspects `git diff` against the latest release tag (`v*`), resolves transitive dependencies (e.g., changes in `core/crypto-rust` automatically trigger `web-app`), and builds/deploys only affected components. Running without flags launches an interactive selector for manual releases from my local machine or CI/CD.
* **Hardened Release Binaries:** Rust release builds compile with `strip = true` and `lto = true` to remove debug symbols and minimize WASM payload size.

---

## 3. Cryptography & Key Management
### Password-Derived Key Hierarchy
1. **Master Key Derivation (Client-Side):**
   * `Master_Key (256-bit)` = `Argon2id(Master_Password, kdf_salt, mem=64MB, iter=3, parallelism=1)`
   * `Auth_Hash` = `HKDF-SHA256(Master_Key, info="auth")` — Transmitted over HTTPS for server authentication.
   * `Master_Encryption_Key (MEK)` = `HKDF-SHA256(Master_Key, info="enc")` — Remains strictly in client memory.
2. **Envelope Key Wrapping:**
   * During registration, the client generates a random 256-bit `Data_Encryption_Key (DEK)` and a 24-character `Recovery_Key` (verified by the user during onboarding).
   * `wrapped_dek_password` = `XChaCha20-Poly1305(MEK, DEK)`
   * `wrapped_dek_recovery` = `XChaCha20-Poly1305(Recovery_Key, DEK)`
   * Rotating the Master Password only re-wraps the existing `DEK`, avoiding full vault re-encryption.
3. **Authenticated Associated Data (AAD) Binding:**
   * Every encryption call binds `user_id:item_id:version:part` into the Poly1305 authentication tag to prevent cross-account or cross-item ciphertext substitution attacks.
4. **Memory Hygiene:**
   * All sensitive Rust key structs implement `Zeroize` and `ZeroizeOnDrop` so cryptographic material is overwritten in RAM immediately when locked or dropped.

---

## 4. Dual-Envelope Schema & Search Architecture
To deliver instant client-side search and category filtering without decrypting sensitive credentials up front, every vault item is split into two separately encrypted envelopes within the same database record:

| Envelope Part | AAD Context Tag | Encrypted Fields | Client Decryption Timing |
| :--- | :--- | :--- | :--- |
| **`encrypted_index`** | `...:index` | `title`, `alias`, `category` (`WebLogin`, `AppLogin`, `BankDetails`, `CardDetails`, `Contact`, `PropertyDetails`, `Custom`), `tags`, `updated_by_device` | **On vault unlock** — Enables instant fuzzy search and filtering across thousands of items in milliseconds. |
| **`encrypted_secret`** | `...:secret` | `password`, `card_number`, `cvv`, `bank_account`, `routing_or_ifsc`, `pin`, `totp_secret`, `notes`, `custom_fields` | **On-demand** — Decrypted only when the user opens or copies a specific record. |

* **Versioned Payloads (`VersionedVaultItem`):** Structured as tagged Rust enums (`V1`, `V2`, etc.) serialized via `serde_json` prior to encryption, using `#[serde(default)]` on optional fields so new fields and categories can be introduced safely without breaking older clients.
* **No Silent Bulk Decryption:** The WASM Web Worker exposes `decryptSingleItem(itemId)` only and omits any `decryptAll()` API. Full vault export requires the user to re-enter their `Master_Password`.

---

## 5. Multi-Device Sync & Conflict Resolution
1. **Optimistic Concurrency Control:**
   * Each item record stores an integer `version`, `updated_at` timestamp, `last_modified_device_id`, and `last_modified_device_name`.
   * Updates (`PUT /vault/items/:id`) must pass `base_version`. If `db.version != base_version`, the API responds with `409 Conflict` alongside the server's latest record (`version`, device metadata, timestamp, `encrypted_index`, and `encrypted_secret`).
2. **Client-Side 3-Way Field Diff (`vault-core`):**
   * Upon receiving a `409 Conflict`, the client's Rust engine decrypts the remote blobs in memory and compares them field-by-field against both the local draft and the local base snapshot:
     * **Non-overlapping edits** (e.g., Laptop updated `password` while Mobile updated `notes`) are merged automatically and retried as `version + 1`.
     * **Overlapping field collisions** (both devices modified the same field) produce a structured conflict report identifying the exact conflicting field(s), source device name, and timestamp so the UI can prompt the user to keep remote, keep local, or save both.

---

## 6. Backend Architecture (Cloudflare Stack)
* **Hexagonal Portability:** All core business logic lives in `core/backend-ts/domain` with zero platform dependencies, allowing future migration to AWS (Lambda/DynamoDB/S3) by replacing only the adapter layer.
* **Infrastructure & Free/Low-Cost Tier Optimization:**
  * **API Compute:** Cloudflare Workers (Hono framework).
  * **Primary Database:** Cloudflare D1 (SQLite) with automated daily encrypted backups to R2.
  * **Binary Attachments:** Cloudflare R2 ($0 egress fees) for encrypted documents such as property deeds or ID scans.
  * **Edge Security:** Cloudflare WAF Managed Ruleset, edge rate-limiting on `/auth/*`, and Cloudflare Turnstile bot protection.
* **Server Authentication & Session Revocation (`security_stamp`):**
  * The client's `Auth_Hash` is hashed on the Worker using native `HMAC-SHA256` with a `SERVER_PEPPER` (executing in <0.1ms CPU time, well within Cloudflare Workers' free-tier CPU limits).
  * Every user record maintains a `security_stamp` UUID embedded inside short-lived (15-minute) access JWTs. Changing the Master Password or completing account recovery rotates `security_stamp`, immediately returning `401 SECURITY_STAMP_REVOKED` to any offline or secondary devices so they wipe cached keys and require re-authentication.

---

## 7. Web Client Guardrails (`deployables/web-app`)
* **Web Worker Isolation:** `vault-wasm` runs inside a dedicated Web Worker. The `DEK` stays strictly in WASM linear memory and is never persisted to `localStorage`, `sessionStorage`, or IndexedDB.
* **Automatic Vault Locking:**
  * Configurable idle inactivity timeout (5–15 minutes) immediately zeroizes the `DEK`.
  * Listening to `visibilitychange` and `pagehide` locks the vault automatically when the browser tab is hidden or the system sleeps.
* **Strict Content Security Policy:** Enforced via Cloudflare Pages headers (`default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; connect-src 'self' https://yourdomain.com; frame-ancestors 'none';`).

---

## 8. Tracked Roadmap (`ROADMAP.md`)
* `TODO(security-v2)`: Implement progressive per-account failed-login lockout counters in Cloudflare KV/D1 to mitigate distributed credential-stuffing attacks.
* `TODO(channel-extension)`: Package core/crypto-rust/vault-wasm into deployables/browser-extension (Manifest V3) to support native browser autofill for WebLogin records.
* `TODO(channel-mobile)`: Generate Dart/Swift/Kotlin bindings via flutter_rust_bridge for deployables/mobile-flutter with OS biometric (Keychain/Keystore) DEK wrapping.
