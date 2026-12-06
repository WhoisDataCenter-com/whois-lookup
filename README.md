# Free WHOIS Lookup APIs

Free WHOIS Lookup APIs by WhoisDataCenter.

Get fresh WHOIS information for any domain name through a simple REST API. Access domain registration details, registrar information, creation and expiry dates, registrant contact data, name servers, domain status, and more.

## Endpoint

```http
GET https://api.whoisdatacenter.com/v4/domain/whois/live
```

## Parameters

| Parameter | Required | Description |
|---|---|---|
| domain | Yes | Domain name to look up, such as `marketxy.com` |
| format | No | Response format: `json`, `xml`, or `csv`. Default is `json` |

## Example Request

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois/live?domain=marketxy.com" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/json"
```

## Get Your Free API Key

Create your free WhoisDataCenter account and get your API key.

https://app.whoisdatacenter.com/sign-up

## Authentication

Use your API key as a Bearer token:

```text
Authorization: Bearer YOUR_API_KEY
```

Never publish your real API key on GitHub or in public code.

## Example API URL

```text
https://api.whoisdatacenter.com/v4/domain/whois/live?domain=marketxy.com
```

## Response Formats

The API supports:

- JSON
- XML
- CSV

JSON is used by default.

### JSON

```text
https://api.whoisdatacenter.com/v4/domain/whois/live?domain=marketxy.com
```

### XML

```text
https://api.whoisdatacenter.com/v4/domain/whois/live?domain=marketxy.com&format=xml
```

### CSV

```text
https://api.whoisdatacenter.com/v4/domain/whois/live?domain=marketxy.com&format=csv
```

## Example JSON Response

```json
{
  "execution_time_ms": 2283,
  "status": true,
  "data": {
    "domain_name": "marketxy.com",
    "query_time": "2026-05-12 11:27:03",
    "create_date": "2024-10-09",
    "update_date": "2025-07-12",
    "expiry_date": "2034-10-09",
    "domain_registrar_id": "1068",
    "domain_registrar_name": "NAMECHEAP INC",
    "domain_registrar_whois": "whois.namecheap.com",
    "domain_registrar_url": "http://www.namecheap.com",
    "registrant_name": "Redacted for Privacy",
    "registrant_company": "Privacy service provided by Withheld for Privacy ehf",
    "registrant_address": "Kalkofnsvegur 2",
    "registrant_city": "Reykjavik",
    "registrant_state": "Capital Region",
    "registrant_zip": "101",
    "registrant_country": "IS",
    "registrant_email": "226954c46487463d9eee2ab909daafd5.protect@withheldforprivacy.com",
    "registrant_phone": "+354.4212434",
    "registrant_fax": "",
    "administrative_name": "Redacted for Privacy",
    "administrative_company": "Privacy service provided by Withheld for Privacy ehf",
    "administrative_address": "Kalkofnsvegur 2",
    "administrative_city": "Reykjavik",
    "administrative_state": "Capital Region",
    "administrative_zip": "101",
    "administrative_country": "IS",
    "administrative_email": "226954c46487463d9eee2ab909daafd5.protect@withheldforprivacy.com",
    "administrative_phone": "+354.4212434",
    "administrative_fax": "",
    "technical_name": "Redacted for Privacy",
    "technical_company": "Privacy service provided by Withheld for Privacy ehf",
    "technical_address": "Kalkofnsvegur 2",
    "technical_city": "Reykjavik",
    "technical_state": "Capital Region",
    "technical_zip": "101",
    "technical_country": "IS",
    "technical_email": "226954c46487463d9eee2ab909daafd5.protect@withheldforprivacy.com",
    "technical_phone": "+354.4212434",
    "technical_fax": "",
    "billing_name": "",
    "billing_company": "",
    "billing_address": "",
    "billing_city": "",
    "billing_state": "",
    "billing_zip": "",
    "billing_country": "",
    "billing_email": "",
    "billing_phone": "",
    "billing_fax": "",
    "name_server_1": "cass.ns.cloudflare.com",
    "name_server_2": "gerald.ns.cloudflare.com",
    "name_server_3": "",
    "name_server_4": "",
    "domain_status_1": "clientTransferProhibited https://icann.org/epp#clientTransferProhibited",
    "domain_status_2": "",
    "domain_status_3": "",
    "domain_status_4": ""
  }
}
```

## Response Fields

The API can return information including:

| Field | Description |
|---|---|
| domain_name | The domain name |
| query_time | Time when the WHOIS query was made |
| create_date | Domain registration date |
| update_date | Last WHOIS update date |
| expiry_date | Domain expiration date |
| domain_registrar_name | Name of the domain registrar |
| domain_registrar_whois | Registrar WHOIS server |
| domain_registrar_url | Registrar website |
| registrant_name | Domain registrant name |
| registrant_company | Registrant company or organization |
| registrant_country | Registrant country code |
| registrant_email | Registrant email address, when available |
| administrative_name | Administrative contact name |
| technical_name | Technical contact name |
| name_server_1 | Primary name server |
| name_server_2 | Secondary name server |
| domain_status_1 | Current domain status |
| execution_time_ms | API response time in milliseconds |
| status | Shows whether the API request was successful |

Some WHOIS fields may be empty, redacted, or hidden because of domain privacy protection or registry policies.

## Use Cases

The WHOIS Lookup API can be used for:

- Domain research
- Cybersecurity
- Threat intelligence
- OSINT investigations
- Brand protection
- Domain monitoring
- Fraud detection
- Due diligence
- Market research
- Registrar and ownership research

## For Support

https://whoisdatacenter.com/contact-us/

## Official Documentation

https://whoisdatacenter.com/api-docs/#live-whois-lookup

## About WhoisDataCenter

WhoisDataCenter provides WHOIS data, historical WHOIS records, reverse WHOIS lookup, newly registered domain feeds, updated domain feeds, expired domains, expiring domains, dropped domains, and other domain intelligence APIs.

Website: https://whoisdatacenter.com
