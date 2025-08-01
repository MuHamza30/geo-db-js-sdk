
# Country Region Summary

Minimal country region info

## Structure

`CountryRegionSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryCode` | `string \| undefined` | Optional | An ISO-3166 country code |
| `fipsCode` | `string \| undefined` | Optional | The FIPS 10-4 region code |
| `isoCode` | `string \| undefined` | Optional | The ISO region code |
| `name` | `string \| undefined` | Optional | The region name (varies by languageCode) |
| `wikiDataId` | `string \| undefined` | Optional | The region WikiData id |

## Example (as JSON)

```json
{
  "countryCode": "US",
  "fipsCode": "6",
  "isoCode": "CA",
  "name": "California",
  "wikiDataId": "Q99"
}
```

