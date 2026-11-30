# CarrierLookup

Original carrier, line type, phone validation, activity and phone-to-name lookups.

[**Website**](https://carrierlookup.online) · [**API documentation**](https://carrierlookup.online/api-docs) · [**Pricing**](https://carrierlookup.online/pricing) · [**Get an API key**](https://carrierlookup.online/register?utm_source=github&utm_medium=referral&utm_campaign=carrierlookup_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Repository | Product code | How it runs | Input |
|---|---|---|---|
| **[Original Carrier Lookup](https://github.com/carrierlookup/phone-carrier-lookup-api)** | `carrier` | Realtime (single or multi) | phone number (E.164) |
| **[Global carrier lookup](https://github.com/carrierlookup/bulk-carrier-lookup-api)** | `carrier_batch` | Bulk file task | phone number (E.164) |
| **[Instant Phone Validation](https://github.com/carrierlookup/phone-number-validation-api)** | `number_validation` | Realtime (single or multi) | phone number (E.164) |
| **[Phone Number Validation](https://github.com/carrierlookup/phone-number-validation-api)** | `number_validation_batch` | Bulk file task | phone number (E.164) |
| **[Instant Number Activity Check](https://github.com/carrierlookup/number-activity-checker-api)** | `number_activity` | Realtime (single or multi) | phone number (E.164) |
| **[Number Activity](https://github.com/carrierlookup/number-activity-checker-api)** | `number_activity_batch` | Bulk file task | phone number (E.164) |
| **[Bulk Phone to Name](https://github.com/carrierlookup/phone-to-name-api)** | `phone_to_name_batch` | Bulk file task | phone number (E.164) |
| [carrierlookup-resources](https://github.com/carrierlookup/carrierlookup-resources) | — | — | Technical notes, guides and announcements |

## Which call to use

All endpoints share one API key (`X-API-Key`), one balance and the base URL `https://api.carrierlookup.online`.

- **Realtime:** `POST /api/v1/check` for one identifier, or `POST /api/v1/batch-check` for up to 100. The answer comes back in the same response — use it in sign-up forms, CRMs and support tools.
- **Bulk:** `POST /api/v1/bulk-tasks` uploads a `.txt`/`.csv` file and returns a task id; poll `GET /api/v1/bulk-tasks/{id}` and download `result_url` when it succeeds.

Prices are on the [pricing page](https://carrierlookup.online/pricing); the repositories do not hard-code them.

*Last reviewed: 2026-11-30.*
