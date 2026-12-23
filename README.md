# GrantPulse OpenAPI 3.1 definition

Curated, lint-clean public-only OpenAPI 3.1 definition for the GrantPulse API.

- Live API and product page: https://grants.listingrail.com
- API documentation and pricing: https://grants.listingrail.com/federal-grant-alerts-api
- Definition: `openapi.yaml` (OpenAPI 3.1.0, version 1.0.0)
- Source data: Grants.gov public REST API (`search2` and `fetchOpportunity`) plus USAspending.gov public agency award data

The definition covers service health and live feed statistics, keyless grant search and exports, subscriber saved-search webhooks, the remote Streamable HTTP MCP endpoint and its discovery cards. The framework-generated document at https://grants.listingrail.com/openapi.json also lists internal HTML, checkout, lead-capture, telemetry and webhook routes, so this file is the curated public-only API definition submitted to the APIs.guru OpenAPI Directory.

## Validation

```bash
npx @redocly/cli lint openapi.yaml
```

Result: valid with 0 errors and 0 warnings under the Redocly recommended ruleset.

## License

The API definition is contributed to the APIs.guru OpenAPI Directory under CC0 1.0, matching the directory's contribution terms. API access and data remain subject to the GrantPulse Terms of Service at https://grants.listingrail.com/terms.
