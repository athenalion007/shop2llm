# Security Policy

## Reporting a Vulnerability

Do **not** open a public issue. Email: `athenalion@gmail.com`

We follow responsible disclosure. You'll receive a response within 48 hours.

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.0.x   | ✅        |

## Security Notes

- All AI connections use Bearer token authentication
- API keys are auto-generated and rotatable
- No customer or order data is transmitted externally
- Optional analytics are opt-in and transmit anonymized metadata only

## Compliance

- Follows WordPress security best practices (nonces, capability checks, data escaping)
- Input sanitization via `sanitize_text_field` + `wp_unslash`
- Output escaping via `esc_html`, `esc_attr`, `esc_url`
