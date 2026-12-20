<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# simple-payment

A credit and payment access library for [Simple](https://github.com/ormastes/simple), written in pure Simple.

Part of the Simple ecosystem: [simple](https://github.com/ormastes/simple) (language and compiler) and [simply](https://github.com/ormastes/simply).

## Features

- Gateway abstraction (`authorize`, `capture`, `charge`, `refund`, `void`, `tokenize`) with local, Stripe, PayPal and BTCPay connectors, a circuit breaker and a webhook handler
- Tokenized vault (in-memory and encrypted) that never stores raw card numbers or CVV
- Card validation: Luhn check, brand detection, number masking, expiry validation
- Card reader trait with EMV, NFC and magnetic-stripe adapters and P2PE support
- Token-only payment tool for LLM agents and MCP tools, with authorization flow and rate limiting
- Store checkout and subscriptions

Runtime profile: `nogc_async_mut`.

## Status

Early (version 0.1.0). Public registry distribution is not available yet; consume the library from a source checkout.

## Quick start

With the Simple SDK installed, compile the card validator:

```sh
simple compile src/card/card_validator.spl --format=smf -o card_validator.smf
```

Public card API:

- `src/card/card_types.spl` exports `CardBrand` (`Visa`, `Mastercard`, `Amex`, `Discover`, `JCB`, `UnionPay`, `Unknown`)
- `src/card/card_validator.spl` exports `luhn_check`, `detect_brand`, `mask_card_number`, `validate_expiry`, `extract_last4`

See [doc/05_design/payment_public_api_decision.md](doc/05_design/payment_public_api_decision.md) for the API decision record.

Run the [card API consumer](test/fixtures/card_consumer/main.spl) from the root of a source checkout to check brand detection, masking, last-four extraction, and expiry validation:

```sh
simple run test/fixtures/card_consumer/main.spl
```

## Layout

| Path | Contents |
|------|----------|
| `src/card/`, `src/vault/` | Card types and validation, vault implementations |
| `src/gateway/` | Gateway trait, connectors, circuit breaker, webhooks |
| `src/hw/` | Card reader adapters and P2PE |
| `src/agent/`, `src/mcp/` | LLM agent tool and MCP tools |
| `src/store/`, `src/sfm/` | Checkout, subscriptions, trusted module |
| `test/` | Specs |
| `doc/` | Research, plan, architecture ([mdsoc_payment_arch.md](doc/04_architecture/payment/mdsoc_payment_arch.md)), design, guide |

## Screenshots

| Liquid Dark | Aqua Light |
|---|---|
| ![Checkout, Liquid Dark theme](doc/screenshots/payment_checkout_liquid_dark.png) | ![Checkout, Aqua Light theme](doc/screenshots/payment_checkout_aqua_light.png) |

## Testing

Specs are in `test/*_spec.spl` (card, gateway, vault, webhook, circuit breaker, agent, MCP tools, store and others) plus `test/03_system/app/enterprise/payment_boundary_spec.spl`. CI (`.github/workflows/ci.yml`) verifies the manifest and builds against the Simple SDK.

## License

Apache-2.0. See [LICENSE](LICENSE).
