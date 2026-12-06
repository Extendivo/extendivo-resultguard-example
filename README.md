# Extendivo ResultGuard x402 Example

Structured data validation for autonomous AI agents,
API responses and automated workflows.

Validate JSON data against a defined schema before
using it in downstream operations.

## API

- Endpoint: https://api.extendivo.com/v1/result-guard
- Method: POST
- Price: 0.003 USDC per request
- Protocol: x402 v2
- Network: Base mainnet (eip155:8453)
- Payment scheme: exact
- No API key or subscription

## Features

- JSON Schema validation
- JSON Schema 2020-12 support
- Required field detection
- Data type validation
- Structural constraint validation
- Machine-readable validation results

## Use cases

- AI-generated structured output validation
- Third-party API response validation
- Data pipeline quality checks
- Agent-to-agent communication validation
- Preprocessing checks before automated decisions

## Install

    npm ci

## Unpaid preflight

    node index.mjs result-guard

No wallet or private key is required.

The client verifies the price, network, USDC contract
and expected payment recipient.

## Configure paid requests

    cp .env.example .env

Set your wallet private key locally:

    PRIVATE_KEY=0xYOUR_PRIVATE_KEY_HERE

Never commit your private key or .env file.
Use a dedicated wallet with limited funds.

## Execute a paid request

    node index.mjs result-guard --pay 0.003

## Example request

    {
      "schema": {
        "type": "object",
        "required": ["price"],
        "properties": {
          "price": {
            "type": "number"
          }
        }
      },
      "data": {
        "price": 100
      }
    }

The example validates that the supplied data contains
a required numeric price field.

## Validation scope

ResultGuard validates data against the supplied schema.

Structural validity does not establish factual accuracy,
authenticity or the trustworthiness of the data source.

## Payment safety

- Unpaid mode is the default.
- Explicit payment approval is required.
- Unexpected payment requirements are rejected.
- HTTP redirects are not followed by the payment client.
- Uncertain payments are never automatically retried.
- Review settlement status before authorizing another payment.
- Reported settlement is not independent on-chain verification.

## Official resources

- Website: https://extendivo.com
- Documentation: https://api.extendivo.com/docs/
- OpenAPI: https://api.extendivo.com/portfolio/openapi.json
- Portfolio: https://github.com/Extendivo/extendivo-apis

## Repository scope

Public client integration example only.
The hosted API implementation remains proprietary.
