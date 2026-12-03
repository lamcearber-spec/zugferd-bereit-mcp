<p align="center"><img src="assets/logo.png" width="96" alt="ZUGFeRD-Bereit logo"></p>

# ZUGFeRD-Bereit MCP server

ZUGFeRD-Bereit validates and generates compliant German e-invoices: **ZUGFeRD 2.4 PDF/A-3** and **XRechnung 3.0.2 XML** (EN 16931, KoSIT 1.6.3, veraPDF). This repository describes its hosted MCP server and holds ready-made client configurations. It contains no source code; the service runs at [zugferd-bereit.de](https://zugferd-bereit.de).

- **Free validation & inspection:** validate ZUGFeRD 2.4, XRechnung 3.0.2, Factur-X, and PEPPOL BIS 3.0 XML or hybrid PDF/A-3 files (and detect openTRANS XML) with EN 16931 Schematron, KoSIT 1.6.3, and veraPDF — no account or payment required.
- **Draft extraction & preflight:** upload a PDF, scan, image, XML, CSV, or Excel invoice to extract structured EN 16931 invoice fields and check preflight issues before generating.
- **Compliant generation:** produce validated ZUGFeRD 2.4 PDF/A-3 (embedded CII XML + PDF/A-3) or XRechnung 3.0.2 XML with German B2B and public-sector rules.

## Connection

| | |
|---|---|
| URL | `https://zugferd-bereit.de/api/mcp` |
| Transport | Streamable HTTP (JSON-RPC, stateless), protocol 2025-06-18 |
| Sign-in | None for free validation and Single Orders. Optional: `Authorization: Bearer zfb_live_...` with a paid ZUGFeRD-Bereit API key |
| Official MCP Registry | [`de.zugferd-bereit/zugferd-bereit`](https://registry.modelcontextprotocol.io/v0/servers?search=zugferd-bereit) |
| Server description | [`/.well-known/mcp.json`](https://zugferd-bereit.de/.well-known/mcp.json), [`llms.txt`](https://zugferd-bereit.de/llms.txt) |

## Install

**Claude (claude.ai, Desktop):** Settings → Connectors → Add custom connector, URL `https://zugferd-bereit.de/api/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http zugferd-bereit https://zugferd-bereit.de/api/mcp
```

or as a plugin from this repository:

```text
/plugin marketplace add lamcearber-spec/zugferd-bereit-mcp
/plugin install zugferd-bereit@zugferd-bereit
```

**Cursor:** [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=zugferd-bereit&config=eyJ1cmwiOiJodHRwczovL3p1Z2ZlcmQtYmVyZWl0LmRlL2FwaS9tY3AifQ==), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "zugferd-bereit": {
      "url": "https://zugferd-bereit.de/api/mcp"
    }
  }
}
```

**VS Code:** `.vscode/mcp.json`:

```json
{
  "servers": {
    "zugferd-bereit": {
      "type": "http",
      "url": "https://zugferd-bereit.de/api/mcp"
    }
  }
}
```

**With an API key** (generated at [zugferd-bereit.de/de/mcp](https://zugferd-bereit.de/de/mcp) for paid plans), add the header, for example in Claude Code:

```bash
claude mcp add --transport http zugferd-bereit https://zugferd-bereit.de/api/mcp \
  --header "Authorization: Bearer zfb_live_..."
```

## How a workflow runs

1. `inspect_e_invoice`: free validation & inspection of any existing ZUGFeRD, XRechnung, Factur-X, or PEPPOL XML/PDF file.
2. `extract_invoice_draft`: upload a PDF, scan, image, XML, CSV, or XLSX invoice to start a job and extract structured fields (free preview).
3. `update_invoice_draft`: create or patch the structured EN 16931 invoice draft and review field issues.
4. `validate_invoice_json`: free EN 16931 / ZUGFeRD / XRechnung validation of a job draft or raw JSON before generating.
5. `get_price_quote`, then `create_payment_link`: EUR 1.00 net Single Order Stripe payment link (card only, automatic VAT, Stripe invoice) when running without a paid API key.
6. `generate_and_download`: final EN 16931 + veraPDF-validated ZUGFeRD 2.4 PDF/A-3 or XRechnung 3.0.2 XML download link (valid for 1 hour).

All seven tools with their parameters: [docs/tools.md](docs/tools.md).

## Access and price

- **Free tools (no account, no payment):** `inspect_e_invoice`, `validate_invoice_json`, and `extract_invoice_draft` preview.
- **Single Orders (no API key, no sign-up) are for businesses only** (§ 14 BGB). Consumers use a user account. The first upload or new-job draft carries `buyer_is_business: true` and `accept_avv: "1.3"` after your user confirmed business status and accepted the [data processing agreement](https://zugferd-bereit.de/en/avv).
- Final generation costs **EUR 1.00 net per e-invoice** (plus VAT at checkout, card only via Stripe, Stripe issues the invoice). Current prices: [llms.txt](https://zugferd-bereit.de/llms.txt).
- **With a paid API key** (`zfb_live_...`), each generated e-invoice charges 1 unit from the account's monthly plan quota (Solo 30, Starter 400, Professional 1,000, Business 4,000) and no payment link is needed.

## Data and AI

- Anonymous Single Orders use **no AI by default** (`allow_ai: false`); files are parsed locally on servers in Germany. Pass `allow_ai: true` only after your user explicitly consented to sending file content to Microsoft Azure OpenAI in the EU for reading.
- Temporary anonymous MCP jobs and generated files are automatically deleted no later than 7 days after creation.
- [Privacy policy](https://zugferd-bereit.de/en/datenschutz#ai-agents) · [Terms (AGB)](https://zugferd-bereit.de/en/agb) · [Data processing agreement (AVV)](https://zugferd-bereit.de/en/avv) · [Imprint](https://zugferd-bereit.de/de/impressum)

## Support

Email [support@zugferd-bereit.de](mailto:support@zugferd-bereit.de) (German or English). Issues in this repository are welcome for configuration or listing problems; please do not post invoices, customer data, or account details.

## Auf Deutsch

ZUGFeRD-Bereit prüft und erstellt rechtskonforme E-Rechnungen nach **ZUGFeRD 2.4 PDF/A-3** und **XRechnung 3.0.2** (EN 16931, KoSIT 1.6.3, veraPDF). Der MCP-Server läuft unter `https://zugferd-bereit.de/api/mcp`. Prüfung und Auslese-Vorschau sind kostenlos; die Erstellung als Einzelauftrag ohne Konto richtet sich ausschließlich an Unternehmer (§ 14 BGB, 1,00 € netto je E-Rechnung zzgl. USt. über Stripe). Mit einem API-Schlüssel eines kostenpflichtigen Tarifs erfolgt die Abrechnung über Ihr monatliches Kontingent. Fragen an [support@zugferd-bereit.de](mailto:support@zugferd-bereit.de).

## About this repository

This repository holds documentation and client configuration files: `server.json` (MCP Registry entry), `mcp.json` with `.cursor-plugin/` (Cursor plugin), `.mcp.json` with `.claude-plugin/` (Claude Code plugin), and the logo. The files in this repository are under the [MIT license](LICENSE). The ZUGFeRD-Bereit service itself is proprietary and governed by its [terms](https://zugferd-bereit.de/en/agb).

ZUGFeRD-Bereit is a product of RADOM UG (haftungsbeschränkt), Frankfurt am Main, Germany.
