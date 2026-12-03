# Tools

A snapshot of the server's `tools/list` answer (protocol 2025-06-18). The live server is authoritative:

```bash
curl -s -X POST https://zugferd-bereit.de/api/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

| Tool | Title | Kind |
|---|---|---|
| [`inspect_e_invoice`](#inspect_e_invoice) | Inspect & validate e-invoice (free) | read-only |
| [`extract_invoice_draft`](#extract_invoice_draft) | Extract invoice draft from PDF, image, or XML | writes |
| [`update_invoice_draft`](#update_invoice_draft) | Update extracted invoice draft fields | writes |
| [`validate_invoice_json`](#validate_invoice_json) | Validate structured invoice JSON (free) | read-only |
| [`get_price_quote`](#get_price_quote) | Get Single Order price quote | read-only |
| [`create_payment_link`](#create_payment_link) | Create Stripe payment link for Single Order | writes |
| [`generate_and_download`](#generate_and_download) | Generate & download ZUGFeRD PDF/A-3 or XRechnung XML | writes |

## inspect_e_invoice

**Inspect & validate e-invoice (free)**

Free e-invoice validator and inspector. Validates ZUGFeRD 2.4, XRechnung 3.0.2, Factur-X, PEPPOL BIS 3.0, and detects openTRANS XML or hybrid PDF/A-3 files via EN 16931 Schematron, KoSIT 1.6.3, and veraPDF. Returns structured status, profile, errors, warnings, and parsed summary. No account or payment required.

Annotations: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `filename` | string | yes | Original file name with extension (.xml or .pdf). |
| `content_base64` | string | yes | Base64-encoded XML or PDF bytes (max 10 MiB decoded). |

## extract_invoice_draft

**Extract invoice draft from PDF, image, or XML**

Single Orders are for businesses only (§ 14 BGB), no sale to consumers (§ 13 BGB). Consumers use a user account. Uploads an invoice file (PDF, XML, JPEG/PNG scan, CSV/XLSX) to create or update a job and extract structured EN 16931 invoice fields plus preflight field_issues (free preview). Without an API key, the first call of a new job MUST set buyer_is_business: true and accept_avv: "1.3" after your user confirmed acting as a business and accepted the AVV. Anonymous jobs default to allow_ai: false (deterministic local parsing only); set allow_ai: true only after your user explicitly consented to sending file content to Microsoft Azure OpenAI (EU).

Annotations: `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: false`, `openWorldHint: true`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `filename` | string | yes | File name with extension (.pdf, .xml, .jpg, .png, .csv, .xlsx). |
| `content_base64` | string | yes | Base64-encoded file bytes (max 10 MiB decoded). |
| `job_token` | string | no | Optional existing job_token to re-extract or update consent on the same job. |
| `buyer_is_business` | boolean | no | Required (true) on the first anonymous Single Order upload confirming the user acts as a business (§ 14 BGB). |
| `accept_avv` | string | no | Required ("1.3") on the first anonymous Single Order upload confirming acceptance of the AVV. |
| `allow_ai` | boolean | no | Anonymous jobs only: set true ONLY after explicit user consent to Azure OpenAI (EU) extraction; false withdraws consent. Default: `false`. |

## update_invoice_draft

**Update extracted invoice draft fields**

Patches fields on an existing invoice draft (or creates a structured JSON draft for a Single Order / API-key job) to fill missing required fields (e.g. service_date, payment.payment_terms, seller/buyer details) and returns updated preflight field_issues.

Annotations: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: false`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | no | Existing job_token to patch; omit to start a new job directly from structured JSON. |
| `invoice` | object | yes | InvoiceRequest fields (full object for a new job, or deep-merge patch for an existing job). |
| `buyer_is_business` | boolean | no | Required (true) when starting a new anonymous Single Order without job_token. |
| `accept_avv` | string | no | Required ("1.3") when starting a new anonymous Single Order without job_token. |

## validate_invoice_json

**Validate structured invoice JSON (free)**

Free EN 16931 / ZUGFeRD / XRechnung validation of a job draft (by job_token) or raw structured InvoiceRequest JSON. Runs model preflight, Schematron, and PDF/A-3 checks before payment or final generation.

Annotations: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | no | Existing job_token whose current draft should be validated. |
| `invoice` | object | no | Raw InvoiceRequest JSON object to validate directly (if job_token is omitted). |

## get_price_quote

**Get Single Order price quote**

Single Orders are for businesses only (§ 14 BGB), no sale to consumers (§ 13 BGB). Consumers use a user account. Returns the exact net price in EUR (plus VAT at checkout) to generate a compliant ZUGFeRD PDF/A-3 or XRechnung XML for a job, or EUR 0.00 when authenticated with a paid ZUGFeRD-Bereit API key within its monthly quota.

Annotations: `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The job_token returned by extract_invoice_draft or update_invoice_draft. |

## create_payment_link

**Create Stripe payment link for Single Order**

Single Orders are for businesses only (§ 14 BGB), no sale to consumers (§ 13 BGB). Consumers use a user account. Creates a 23-hour Stripe Checkout payment link (card only, automatic VAT, Stripe invoice) for an unpaid Single Order job and expires any previous open link for the same job. Show the returned checkout_url to your user to complete payment.

Annotations: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: false`, `openWorldHint: true`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The unpaid job_token to pay for. |

## generate_and_download

**Generate & download ZUGFeRD PDF/A-3 or XRechnung XML**

Generates the final EN 16931 + veraPDF-validated ZUGFeRD PDF/A-3 or XRechnung XML for a paid Single Order job (or an authenticated paid-subscriber API-key job, charging 1 monthly invoice unit). Returns a short-lived signed download_url (and optional inline XML text for xrechnung_xml).

Annotations: `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: false`, `openWorldHint: false`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `job_token` | string | yes | The paid (or API-key authenticated) job_token. |
| `format` | `zugferd_pdf` \| `xrechnung_xml` | no | Output format: zugferd_pdf (EN 16931 ZUGFeRD 2.4 PDF/A-3) or xrechnung_xml (CII XML). Default: `"zugferd_pdf"`. |
| `include_inline_xml` | boolean | no | When format is xrechnung_xml, also return the XML string inline in the tool result. Default: `false`. |
