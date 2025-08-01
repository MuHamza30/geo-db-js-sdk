
# Country Region Details

Full country region details

## Structure

`CountryRegionDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `capital` | `string \| undefined` | Optional | The region's capital city (varies by languageCode) |
| `countryCode` | `string \| undefined` | Optional | An ISO-3166 country code |
| `fipsCode` | `string \| undefined` | Optional | The FIPS 10-4 region code |
| `isoCode` | `string \| undefined` | Optional | The ISO region code |
| `name` | `string \| undefined` | Optional | The region name (varies by languageCode) |
| `numCities` | `number \| undefined` | Optional | The number of cities in this region |
| `wikiDataId` | `string \| undefined` | Optional | The region WikiData id |

## Example (as JSON)

```json
{
  "capital": "Sacramento",
  "countryCode": "US",
  "fipsCode": "6",
  "isoCode": "CA",
  "name": "California",
  "numCities": 1532,
  "wikiDataId": "Q99"
}
```

