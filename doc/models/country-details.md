
# Country Details

Full country details

## Structure

`CountryDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `callingCode` | `string \| undefined` | Optional | The country dialing prefix |
| `code` | `string \| undefined` | Optional | The ISO-3166 country code |
| `currencyCodes` | `string[] \| undefined` | Optional | A list of supported ISO-4217 currency codes |
| `flagImageUri` | `string \| undefined` | Optional | The country flag image |
| `name` | `string \| undefined` | Optional | The country name (varies by languageCode) |
| `numRegions` | `number \| undefined` | Optional | The number of regions in this country |
| `wikiDataId` | `string \| undefined` | Optional | The country WikiData id |

## Example (as JSON)

```json
{
  "callingCode": "+1",
  "code": "US",
  "currencyCodes": [
    "USD"
  ],
  "flagImageUri": "http://commons.wikimedia.org/wiki/Special:FilePath/Flag%20of%20the%20United%20States.svg",
  "name": "United States",
  "numRegions": 56,
  "wikiDataId": "Q30"
}
```

