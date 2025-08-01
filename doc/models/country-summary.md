
# Country Summary

Minimal country info

## Structure

`CountrySummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| undefined` | Optional | The ISO-3166 country code |
| `currencyCodes` | `string[] \| undefined` | Optional | A list of supported ISO-4217 currency codes |
| `name` | `string \| undefined` | Optional | The country name (varies by languageCode) |
| `wikiDataId` | `string \| undefined` | Optional | The country WikiData id |

## Example (as JSON)

```json
{
  "code": "US",
  "currencyCodes": [
    "USD"
  ],
  "name": "United States",
  "wikiDataId": "Q30"
}
```

