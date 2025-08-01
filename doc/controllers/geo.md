# Geo

Geo Endpoints

```ts
const geoController = new GeoController(client);
```

## Class Name

`GeoController`

## Methods

* [Find Admin Divisions Using GET](../../doc/controllers/geo.md#find-admin-divisions-using-get)
* [Get Admin Division Using GET](../../doc/controllers/geo.md#get-admin-division-using-get)
* [Find Cities Near Admin Division Using GET](../../doc/controllers/geo.md#find-cities-near-admin-division-using-get)
* [Find Divisions Near Admin Division Using GET](../../doc/controllers/geo.md#find-divisions-near-admin-division-using-get)
* [Find Cities Using GET](../../doc/controllers/geo.md#find-cities-using-get)
* [Get City Using GET](../../doc/controllers/geo.md#get-city-using-get)
* [Get City Date Time Using GET](../../doc/controllers/geo.md#get-city-date-time-using-get)
* [Get City Distance Using GET](../../doc/controllers/geo.md#get-city-distance-using-get)
* [Get City Located in Using GET](../../doc/controllers/geo.md#get-city-located-in-using-get)
* [Find Cities Near City Using GET](../../doc/controllers/geo.md#find-cities-near-city-using-get)
* [Get City Time Using GET](../../doc/controllers/geo.md#get-city-time-using-get)
* [Get Countries Using GET](../../doc/controllers/geo.md#get-countries-using-get)
* [Get Country Using GET](../../doc/controllers/geo.md#get-country-using-get)
* [Get Regions Using GET](../../doc/controllers/geo.md#get-regions-using-get)
* [Get Region Using GET](../../doc/controllers/geo.md#get-region-using-get)
* [Find Region Divisions Using GET](../../doc/controllers/geo.md#find-region-divisions-using-get)
* [Find Region Cities Using GET](../../doc/controllers/geo.md#find-region-cities-using-get)
* [Find Cities Near Location Using GET](../../doc/controllers/geo.md#find-cities-near-location-using-get)
* [Find Divisions Near Location Using GET](../../doc/controllers/geo.md#find-divisions-near-location-using-get)


# Find Admin Divisions Using GET

Find administrative divisions, filtering by optional criteria. If no criteria are set, you will get back all
known divisions.

```ts
async findAdminDivisionsUsingGET(
  location?: string,
  radius?: number,
  distanceUnit?: string,
  countryIds?: string,
  excludedCountryIds?: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `string \| undefined` | Query, Optional | Only places near this location. Latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `number \| undefined` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `string \| undefined` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `countryIds` | `string \| undefined` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `string \| undefined` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const distanceUnit = 'MI';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findAdminDivisionsUsingGET(
    undefined,
    undefined,
    distanceUnit,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get Admin Division Using GET

Get the details for a specific administrative division, including location coordinates, population, and
elevation above sea-level (if available).

```ts
async getAdminDivisionUsingGET(
  divisionId: string,
  asciiMode?: boolean,
  languageCode?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlaceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `divisionId` | `string` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md).

## Example Usage

```ts
const divisionId = 'divisionId2';

const asciiMode = false;

try {
  const { result, ...httpResponse } = await geoController.getAdminDivisionUsingGET(
    divisionId,
    asciiMode
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Find Cities Near Admin Division Using GET

Find cities near the given administrative division, filtering by optional criteria. If no criteria are set, you
will get back all known cities.

```ts
async findCitiesNearAdminDivisionUsingGET(
  divisionId: string,
  radius?: number,
  distanceUnit?: string,
  countryIds?: string,
  excludedCountryIds?: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  types?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `divisionId` | `string` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `radius` | `number \| undefined` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `string \| undefined` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `countryIds` | `string \| undefined` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `string \| undefined` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `string \| undefined` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const divisionId = 'divisionId2';

const distanceUnit = 'MI';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findCitiesNearAdminDivisionUsingGET(
    divisionId,
    undefined,
    distanceUnit,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Find Divisions Near Admin Division Using GET

Find administrative divisions near the given origin division, filtering by optional criteria. If no criteria
are set, you will get back all known divisions.

```ts
async findDivisionsNearAdminDivisionUsingGET(
  divisionId: string,
  radius?: number,
  distanceUnit?: string,
  countryIds?: string,
  excludedCountryIds?: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `divisionId` | `string` | Template, Required | An admin-division id (either native 'id' or 'wikiDataId') |
| `radius` | `number \| undefined` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `string \| undefined` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `countryIds` | `string \| undefined` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `string \| undefined` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const divisionId = 'divisionId2';

const distanceUnit = 'MI';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findDivisionsNearAdminDivisionUsingGET(
    divisionId,
    undefined,
    distanceUnit,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Find Cities Using GET

Find cities, filtering by optional criteria. If no criteria are set, you will get back all known cities.

```ts
async findCitiesUsingGET(
  location?: string,
  radius?: number,
  distanceUnit?: string,
  countryIds?: string,
  excludedCountryIds?: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  types?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `string \| undefined` | Query, Optional | Only places near this location. Latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `number \| undefined` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `string \| undefined` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `countryIds` | `string \| undefined` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `string \| undefined` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `string \| undefined` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const distanceUnit = 'MI';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findCitiesUsingGET(
    undefined,
    undefined,
    distanceUnit,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get City Using GET

Get the details for a specific city, including location coordinates, population, and elevation above sea-level
(if available).

```ts
async getCityUsingGET(
  cityId: string,
  asciiMode?: boolean,
  languageCode?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlaceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `string` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md).

## Example Usage

```ts
const cityId = 'cityId4';

const asciiMode = false;

try {
  const { result, ...httpResponse } = await geoController.getCityUsingGET(
    cityId,
    asciiMode
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get City Date Time Using GET

Get city date-time

```ts
async getCityDateTimeUsingGET(
  cityId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DateTimeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `string` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DateTimeResponse`](../../doc/models/date-time-response.md).

## Example Usage

```ts
const cityId = 'cityId4';

try {
  const { result, ...httpResponse } = await geoController.getCityDateTimeUsingGET(cityId);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get City Distance Using GET

Get distance from the given city

```ts
async getCityDistanceUsingGET(
  cityId: string,
  toCityId: string,
  distanceUnit?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DistanceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `string` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `toCityId` | `string` | Query, Required | Distance to this city |
| `distanceUnit` | `string \| undefined` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DistanceResponse`](../../doc/models/distance-response.md).

## Example Usage

```ts
const cityId = 'cityId4';

const toCityId = 'toCityId8';

const distanceUnit = 'MI';

try {
  const { result, ...httpResponse } = await geoController.getCityDistanceUsingGET(
    cityId,
    toCityId,
    distanceUnit
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get City Located in Using GET

Get the details for the containing populated place (e.g., its county or other administrative division), including location coordinates, population, and elevation above sea-level
(if available).

```ts
async getCityLocatedInUsingGET(
  cityId: string,
  asciiMode?: boolean,
  languageCode?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlaceResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `string` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlaceResponse`](../../doc/models/populated-place-response.md).

## Example Usage

```ts
const cityId = 'cityId4';

const asciiMode = false;

try {
  const { result, ...httpResponse } = await geoController.getCityLocatedInUsingGET(
    cityId,
    asciiMode
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Find Cities Near City Using GET

Find cities near the given origin city, filtering by optional criteria. If no criteria are set, you will get
back all known cities.

```ts
async findCitiesNearCityUsingGET(
  cityId: string,
  radius?: number,
  distanceUnit?: string,
  countryIds?: string,
  excludedCountryIds?: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  types?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `string` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `radius` | `number \| undefined` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `string \| undefined` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `countryIds` | `string \| undefined` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `string \| undefined` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `string \| undefined` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const cityId = 'cityId4';

const distanceUnit = 'MI';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findCitiesNearCityUsingGET(
    cityId,
    undefined,
    distanceUnit,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get City Time Using GET

Get city time

```ts
async getCityTimeUsingGET(
  cityId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TimeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cityId` | `string` | Template, Required | A city id (either native 'id' or 'wikiDataId') |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TimeResponse`](../../doc/models/time-response.md).

## Example Usage

```ts
const cityId = 'cityId4';

try {
  const { result, ...httpResponse } = await geoController.getCityTimeUsingGET(cityId);
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get Countries Using GET

Find countries, filtering by optional criteria. If no criteria are set, you will get back all known countries.

```ts
async getCountriesUsingGET(
  currencyCode?: string,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CountriesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currencyCode` | `string \| undefined` | Query, Optional | Only countries supporting this currency |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort countries.<br>Format: ±SORT_FIELD<br>where SORT_FIELD = code \| name |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CountriesResponse`](../../doc/models/countries-response.md).

## Example Usage

```ts
const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

try {
  const { result, ...httpResponse } = await geoController.getCountriesUsingGET(
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get Country Using GET

Get the details for a specific country, including number of regions.

```ts
async getCountryUsingGET(
  countryId: string,
  asciiMode?: boolean,
  languageCode?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CountryResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `string` | Template, Required | An ISO-3166 country code or WikiData id |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CountryResponse`](../../doc/models/country-response.md).

## Example Usage

```ts
const countryId = 'countryId6';

const asciiMode = false;

try {
  const { result, ...httpResponse } = await geoController.getCountryUsingGET(
    countryId,
    asciiMode
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get Regions Using GET

Get all regions in a specific country. These could be states, provinces, districts, or otherwise major
political divisions.

```ts
async getRegionsUsingGET(
  countryId: string,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CountryRegionsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `string` | Template, Required | An ISO-3166 country code or WikiData id |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort regions.<br>Format: ±SORT_FIELD<br>where SORT_FIELD = fipsCode \| isoCode \| name |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CountryRegionsResponse`](../../doc/models/country-regions-response.md).

## Example Usage

```ts
const countryId = 'countryId6';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

try {
  const { result, ...httpResponse } = await geoController.getRegionsUsingGET(
    countryId,
    undefined,
    namePrefixDefaultLangResults,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Get Region Using GET

Get the details of a specific country region, including number of cities.

```ts
async getRegionUsingGET(
  countryId: string,
  regionCode: string,
  asciiMode?: boolean,
  languageCode?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CountryRegionResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `string` | Template, Required | An ISO-3166 country code or WikiData id |
| `regionCode` | `string` | Template, Required | An ISO-3166 or FIPS region code |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CountryRegionResponse`](../../doc/models/country-region-response.md).

## Example Usage

```ts
const countryId = 'countryId6';

const regionCode = 'regionCode4';

const asciiMode = false;

try {
  const { result, ...httpResponse } = await geoController.getRegionUsingGET(
    countryId,
    regionCode,
    asciiMode
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Find Region Divisions Using GET

Get the administrative divisions in a specific country region. The country and region info is omitted in the
response.

```ts
async findRegionDivisionsUsingGET(
  countryId: string,
  regionCode: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `string` | Template, Required | An ISO-3166 country code or WikiData id |
| `regionCode` | `string` | Template, Required | An ISO-3166 or FIPS region code |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort place results.<br>'Format: ±SORT_FIELD,±SORT_FIELD'<br>where SORT_FIELD = elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const countryId = 'countryId6';

const regionCode = 'regionCode4';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findRegionDivisionsUsingGET(
    countryId,
    regionCode,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Find Region Cities Using GET

Get the cities in a specific country region. The country and region info is omitted in the response.

```ts
async findRegionCitiesUsingGET(
  countryId: string,
  regionCode: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  types?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `string` | Template, Required | An ISO-3166 country code or WikiData id |
| `regionCode` | `string` | Template, Required | An ISO-3166 or FIPS region code |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `string \| undefined` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort place results.<br>'Format: ±SORT_FIELD,±SORT_FIELD'<br>where SORT_FIELD = elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const countryId = 'countryId6';

const regionCode = 'regionCode4';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findRegionCitiesUsingGET(
    countryId,
    regionCode,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 404 | 404 - Not Found | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Find Cities Near Location Using GET

Find cities near the given location, filtering by optional criteria. If no criteria are set, you will get back
all known cities.

```ts
async findCitiesNearLocationUsingGET(
  locationId: string,
  radius?: number,
  distanceUnit?: string,
  countryIds?: string,
  excludedCountryIds?: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  types?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationId` | `string` | Template, Required | A latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `number \| undefined` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `string \| undefined` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `countryIds` | `string \| undefined` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `string \| undefined` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `types` | `string \| undefined` | Query, Optional | Only places for these types (comma-delimited): CITY \| ADM2 |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const locationId = 'locationId2';

const distanceUnit = 'MI';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findCitiesNearLocationUsingGET(
    locationId,
    undefined,
    distanceUnit,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |


# Find Divisions Near Location Using GET

Find administrative divisions near the given location, filtering by optional criteria. If no criteria are set,
you will get back all known divisions.

```ts
async findDivisionsNearLocationUsingGET(
  locationId: string,
  radius?: number,
  distanceUnit?: string,
  countryIds?: string,
  excludedCountryIds?: string,
  minPopulation?: number,
  maxPopulation?: number,
  namePrefix?: string,
  namePrefixDefaultLangResults?: boolean,
  timeZoneIds?: string,
  asciiMode?: boolean,
  hateoasMode?: boolean,
  languageCode?: string,
  limit?: number,
  offset?: number,
  sort?: string,
  includeDeleted?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PopulatedPlacesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locationId` | `string` | Template, Required | A latitude/longitude in ISO-6709 format: ±DD.DDDD±DDD.DDDD |
| `radius` | `number \| undefined` | Query, Optional | The location radius within which to find places |
| `distanceUnit` | `string \| undefined` | Query, Optional | The unit of distance: MI \| KM<br><br>**Default**: `'MI'` |
| `countryIds` | `string \| undefined` | Query, Optional | Only places in these countries (comma-delimited country codes or WikiData ids) |
| `excludedCountryIds` | `string \| undefined` | Query, Optional | Only places NOT in these countries (comma-delimited country codes or WikiData ids) |
| `minPopulation` | `number \| undefined` | Query, Optional | Only places having at least this population |
| `maxPopulation` | `number \| undefined` | Query, Optional | Only places having no more than this population |
| `namePrefix` | `string \| undefined` | Query, Optional | Only entities whose names start with this prefix. If languageCode is set, the prefix will be matched on the name<br>as it appears in that language. |
| `namePrefixDefaultLangResults` | `boolean \| undefined` | Query, Optional | When name-prefix matching, whether or not to match on names in the default language if a non-default languageCode is set.<br><br>**Default**: `true` |
| `timeZoneIds` | `string \| undefined` | Query, Optional | Only places in these time-zones (comma-delimited) |
| `asciiMode` | `boolean \| undefined` | Query, Optional | Display results using ASCII characters<br><br>**Default**: `false` |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `languageCode` | `string \| undefined` | Query, Optional | Display results in this language |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `sort` | `string \| undefined` | Query, Optional | How to sort places.<br>Format: ±SORT_FIELD,±SORT_FIELD<br>where SORT_FIELD = countryCode \| elevation \| name \| population |
| `includeDeleted` | `string \| undefined` | Query, Optional | Whether to include any divisions marked deleted: ALL \| SINCE_YESTERDAY \| SINCE_LAST_WEEK \| NONE<br><br>**Default**: `'NONE'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PopulatedPlacesResponse`](../../doc/models/populated-places-response.md).

## Example Usage

```ts
const locationId = 'locationId2';

const distanceUnit = 'MI';

const namePrefixDefaultLangResults = true;

const asciiMode = false;

const hateoasMode = true;

const limit = 10;

const offset = 0;

const includeDeleted = 'NONE';

try {
  const { result, ...httpResponse } = await geoController.findDivisionsNearLocationUsingGET(
    locationId,
    undefined,
    distanceUnit,
    undefined,
    undefined,
    undefined,
    undefined,
    undefined,
    namePrefixDefaultLangResults,
    undefined,
    asciiMode,
    hateoasMode,
    undefined,
    limit,
    offset,
    undefined,
    includeDeleted
  );
  // Get more response info...
  // const { statusCode, headers } = httpResponse;
} catch (error) {
  if (error instanceof ApiError) {
    const errors = error.result;
    // const { statusCode, headers } = error;
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | 400 - Bad Request | [`BaseResponseError`](../../doc/models/base-response-error.md) |
| 401 | 401 - Unauthorized | `ApiError` |
| 403 | 403 - Forbidden | [`BaseResponseError`](../../doc/models/base-response-error.md) |

