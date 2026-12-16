# simple-payment

**Canonical repository:** https://github.com/ormastes/simple-payment  
**License:** Apache-2.0 (`LICENSE`)  
**Runtime profile:** `nogc_async_mut`  
**Issue Tracker:** https://github.com/ormastes/simple-payment/issues  

Credit and payment access interface library for the Simple language. MDSOC+ architecture, SFM Trusted module, pure Simple implementation.

## Provenance

- **Donor repository:** `https://github.com/ormastes/simple` (`release/1.0.0` at `3b2f68390a7fe343dfd8b7dcce7f36a4a206ac4a`, path `src/lib/nogc_async_mut/payment/`)
- **Legacy status in `ormastes/simple`:** Frozen in Phase 1 (new changes and issues belong here)
- **Tested SDK:** `rc-1.0.0-rc.74` (`linux-aarch64`, Phase-3b `compile --format=smf`)

## Public Card API Surface

- `src/card/card_types.spl`: `export CardBrand` (`Visa`, `Mastercard`, `Amex`, `Discover`, `JCB`, `UnionPay`, `Unknown`)
- `src/card/card_validator.spl`: `export luhn_check, detect_brand, mask_card_number, validate_expiry, extract_last4`
- Private helpers (`_char_to_digit`, `_text_to_int`) remain unexported.
- Design record: [doc/05_design/payment_public_api_decision.md](doc/05_design/payment_public_api_decision.md)

## Features

- **Gateway abstraction** — `authorize/capture/charge/refund/void/tokenize` across payment processors
- **Tokenized vault** — PCI-aware card storage (never stores raw PAN/CVV)
- **Card validation** — Luhn check, BIN detection, expiry validation (exported public API)
- **HW terminal adapter** — CardReader trait for EMV/NFC/mag-stripe readers (M5)
- **LLM agent tool & MCP tools** — token-only payment interface (M6)
- **Store checkout & subscriptions** — web store module (M7)

## Standalone & External Consumer Check (`rc-1.0.0-rc.74`)

From an installed `rc-1.0.0-rc.74` SDK root:

```sh
bin/simple compile /path/to/simple-payment/src/card/card_validator.spl --format=smf -o /tmp/card_validator.smf
```

> **SPM / Registry note:** `package.sdn` prepares package metadata for `simple-payment`. Public `simple_registry` index/install distribution is currently pending (see `ormastes/simple_registry` `9650bee`), so Phase 1 proves external consumption via clean source checkout compilation.

## Architecture

See `doc/04_architecture/payment/mdsoc_payment_arch.md` and `doc/05_design/payment_public_api_decision.md`.

## Pure-Simple UI Captures (Carbon 60-Icon v2 + WCAG AA/AAA Themes)

| Theme | Contrast (Body / CTA) | Capture |
|---|---|---|
| `liquid_dark` | `17.43:1` / `4.59:1` | ![Simple Payment Liquid Dark](doc/screenshots/payment_checkout_liquid_dark.png) |
| `aqua_light` | `17.65:1` / `5.30:1` | ![Simple Payment Aqua Light](doc/screenshots/payment_checkout_aqua_light.png) |
