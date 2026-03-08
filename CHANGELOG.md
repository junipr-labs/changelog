# Junipr API Changelog

All notable changes to the Junipr API are documented here.

This project follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

---

## [1.0.0] - 2026-03-10

### Added

- **Screenshot API** (`POST /v1/screenshot`) — Capture full-page or viewport screenshots in PNG, JPEG, or WebP. Supports custom dimensions, device emulation (desktop/mobile/tablet), cookie banner blocking, and CSS selector wait conditions.
- **PDF API** (`POST /v1/pdf`) — Generate PDFs from URLs or raw HTML. Configurable page format (A4, Letter, Legal, Tabloid, A3, A5), margins, orientation, headers/footers, and background printing.
- **Metadata API** (`GET /v1/metadata`) — Extract page title, description, Open Graph tags, Twitter Cards, favicons, canonical URLs, language, and JSON-LD structured data.
- **Two-tier caching** — Redis hot cache (15 min TTL) and disk warm cache (4 hr TTL) for faster repeat requests. Bypass with `cache: false`.
- **SSRF protection** — DNS resolution with IP validation blocks requests to private/internal networks.
- **API key authentication** via Unkey with per-key rate limiting.
- **Usage-based billing** via Stripe Billing Meters.
- **Node.js SDK** — `@junipr/sdk` ([junipr-node](https://github.com/junipr-labs/junipr-node))
- **Python SDK** — `junipr` ([junipr-python](https://github.com/junipr-labs/junipr-python))
- **OpenAPI 3.1 specification** — ([openapi](https://github.com/junipr-labs/openapi))
