# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary users are a public developer audience: security-conscious software engineers who regularly inspect, format, convert, or generate sensitive payloads (production JSON, JWTs, SQL queries, YAML/CSV configs, UUIDs, timestamps, QR codes, and Mermaid diagrams) and refuse to paste them into third-party backend web utilities.

## Product Purpose

Sandbanks DevTools (`https://tools.sandbanks.tech/`) is a lightweight, local-first developer utility workbench built in Rust and Leptos (Client-Side WebAssembly). It provides fast, zero-backend browser utilities so engineers can transform and inspect sensitive data without transmitting it off-machine. Success means instant responsiveness, reliable output across all tools, and complete confidence that user payloads never leave the browser.

## Positioning

Strict zero-egress for user data backed by a pure client-side Rust/Wasm (Leptos CSR) runtime: no backend API, no user accounts, no analytics or tracking, no SaaS upsell, and no heavy JavaScript framework overhead. Unlike tracking-heavy or server-backed online utilities, every data transformation runs locally inside the browser's WebAssembly sandbox.

## Operating Context

Used mid-task alongside code editors, terminals, API clients, and browser tabs when debugging production payloads, generating Go or Rust structs from JSON, inspecting JWTs, formatting SQL or JSON, or producing diagrams, UUIDs, and QR codes. Runs across desktop (persistent sidebar) and mobile (navigation drawer) viewports with persisted light/dark theme preference. Built with `trunk build --release` to flat static assets (`dist/`) and served locally on `0.0.0.0:3034` via `trunk serve`.

## Capabilities and Constraints

- **Confirmed capabilities (13 tools + searchable dashboard at `/`):**
  - Encoders & Decoders: Base64 Codec (`/base64`), URL Codec (`/url`), JWT Decoder (`/jwt`)
  - Formatters & Beautifiers: JSON Formatter (`/json`), SQL Formatter (`/sql-format`)
  - Converters: JSON to Go Struct (`/json-to-go`), JSON to Rust Struct (`/json-to-rust`), YAML ↔ JSON (`/yaml-json`), CSV ↔ JSON (`/csv-json`), Timestamp Converter (`/timestamp`)
  - Generators: UUID Generator v4/v7 (`/uuid`), Mermaid Diagrams (`/mermaid`), QR Code Generator with SVG/PNG export (`/qr-generator`)
- **Zero-egress boundary:** User data processing must remain 100% client-side with no backend API, accounts, or analytics/telemetry. External CDN assets in `index.html` (font stylesheet and `mermaid@10` from `cdn.jsdelivr.net`) are acceptable for non-sensitive assets.
- **Workbench scope:** Strictly a developer utility workbench—no accounts, no telemetry/tracking, no backend, and no SaaS upsell.
- **Technical stack & build:** Rust (`edition = "2021"`, crate `devtools`), Leptos `0.8` CSR, `leptos_router`, Tailwind CSS v4 (`4.3.0`), compiled via `trunk` to static `dist/` targeting `wasm32-unknown-unknown`. Dual-licensed MIT / Apache-2.0.
- **Known naming gap to reconcile in future work:** `README.md` and `INTERFACE.md` use "Sandbanks DevTools", while `index.html` (`<title>`) and `src/app.rs` currently display "DevTools".

## Brand Commitments

- **Canonical name:** Sandbanks DevTools (`https://tools.sandbanks.tech/`), tied to the Sandbanks brand.
- **Voice:** Direct, technical, and utility-first—no marketing hype or SaaS fluff.
- **Assets:** `assets/qr-code.svg` (QR code linking to the live app).

## Evidence on Hand

- Live app: `https://tools.sandbanks.tech/`
- Documentation and contracts: `README.md`, `INTERFACE.md`, `Cargo.toml`, `Trunk.toml`
- Assets: `assets/qr-code.svg`
- **Absences not to fabricate:** No user testimonials, usage metrics, benchmarks, press quotes, customer logos, or compliance certifications.

## Product Principles

1. **Zero egress for user data:** Every payload stays inside the browser's Wasm sandbox; never introduce backend processing, tracking, or telemetry.
2. **Pure utility workbench:** Keep the product focused on fast, frictionless developer tools—no accounts, gates, or SaaS upsells.
3. **Keyboard-first, fast-path workflows:** Optimize for paste → transform → copy with minimal friction and instant feedback.
4. **Accessible by default:** Maintain WCAG AA contrast, semantic markup, and full keyboard navigability across light and dark themes.
5. **Lean static architecture:** Keep the Rust/Leptos CSR and static `dist/` footprint small, reliable, and free of unnecessary runtime dependencies.

## Accessibility & Inclusion

- Target **WCAG AA** compliance across both light and dark modes.
- Prioritize **keyboard-first** workflows and fast-path copy/paste across dashboard search, navigation, and all tool inputs/outputs.
