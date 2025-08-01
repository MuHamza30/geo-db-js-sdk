
# Populated Place Details

Full populated-place details

## Structure

`PopulatedPlaceDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string \| undefined` | Optional | The country name (varies by languageCode) |
| `countryCode` | `string \| undefined` | Optional | The ISO-3166 country code |
| `deleted` | `boolean \| undefined` | Optional | If this place has been soft-deleted |
| `elevationMeters` | `number \| undefined` | Optional | The place elevation (meters) above sea level |
| `id` | `number \| undefined` | Optional | The place GeoDB native id |
| `latitude` | `number \| undefined` | Optional | The place latittude (-90.0 to 90.0) |
| `longitude` | `number \| undefined` | Optional | The place longitude (-180.0 to 180.0) |
| `name` | `string \| undefined` | Optional | The place name (varies by languageCode) |
| `population` | `number \| undefined` | Optional | The place population |
| `region` | `string \| undefined` | Optional | The region name (varies by languageCode) |
| `regionCode` | `string \| undefined` | Optional | The ISO or FIPS region code |
| `timezone` | `string \| undefined` | Optional | The place timezone id |
| `type` | [`PopulatedPlaceTypeEnum \| undefined`](../../doc/models/populated-place-type-enum.md) | Optional | One of a set of enumerated populated-place types known by the service (currently only level-2 admin divisions and<br>cities) |
| `wikiDataId` | `string \| undefined` | Optional | The place WikiData id |

## Example (as JSON)

```json
{
  "country": "United States of America",
  "countryCode": "US",
  "deleted": false,
  "elevationMeters": 10,
  "id": 123214,
  "latitude": 40.67,
  "longitude": -73.94,
  "name": "New York City",
  "population": 8398748,
  "region": "New York",
  "regionCode": "NY",
  "timezone": "America__New_York",
  "type": "CITY",
  "wikiDataId": "Q60"
}
```

