# Locale

Locale Endpoints

```ts
const localeController = new LocaleController(client);
```

## Class Name

`LocaleController`

## Methods

* [Get Currencies Using GET](../../doc/controllers/locale.md#get-currencies-using-get)
* [Get Languages Using GET](../../doc/controllers/locale.md#get-languages-using-get)
* [Get Locales Using GET](../../doc/controllers/locale.md#get-locales-using-get)
* [Get Timezones Using GET](../../doc/controllers/locale.md#get-timezones-using-get)
* [Get Time Zone Using GET](../../doc/controllers/locale.md#get-time-zone-using-get)
* [Get Time Zone Date Time Using GET](../../doc/controllers/locale.md#get-time-zone-date-time-using-get)
* [Get Time Zone Time Using GET](../../doc/controllers/locale.md#get-time-zone-time-using-get)


# Get Currencies Using GET

Find currencies, filtering by optional criteria. If no criteria are set, you will get back all known currencies.

```ts
async getCurrenciesUsingGET(
  countryId: string,
  hateoasMode?: boolean,
  limit?: number,
  offset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CurrenciesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `countryId` | `string` | Query, Required | Currencies for this country id |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CurrenciesResponse`](../../doc/models/currencies-response.md).

## Example Usage

```ts
const countryId = 'countryId6';

const hateoasMode = true;

const limit = 10;

const offset = 0;

try {
  const { result, ...httpResponse } = await localeController.getCurrenciesUsingGET(
    countryId,
    hateoasMode,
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


# Get Languages Using GET

Get all supported languages

```ts
async getLanguagesUsingGET(
  hateoasMode?: boolean,
  limit?: number,
  offset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<LanguagesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`LanguagesResponse`](../../doc/models/languages-response.md).

## Example Usage

```ts
const hateoasMode = true;

const limit = 10;

const offset = 0;

try {
  const { result, ...httpResponse } = await localeController.getLanguagesUsingGET(
    hateoasMode,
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


# Get Locales Using GET

Get all known locales

```ts
async getLocalesUsingGET(
  hateoasMode?: boolean,
  limit?: number,
  offset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<LocalesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`LocalesResponse`](../../doc/models/locales-response.md).

## Example Usage

```ts
const hateoasMode = true;

const limit = 10;

const offset = 0;

try {
  const { result, ...httpResponse } = await localeController.getLocalesUsingGET(
    hateoasMode,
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


# Get Timezones Using GET

Get all known time-zones

```ts
async getTimezonesUsingGET(
  hateoasMode?: boolean,
  limit?: number,
  offset?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TimeZonesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hateoasMode` | `boolean \| undefined` | Query, Optional | Include HATEOAS-style links in results<br><br>**Default**: `true` |
| `limit` | `number \| undefined` | Query, Optional | The maximum number of results to retrieve<br><br>**Default**: `10` |
| `offset` | `number \| undefined` | Query, Optional | The zero-ary offset index into the results<br><br>**Default**: `0` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TimeZonesResponse`](../../doc/models/time-zones-response.md).

## Example Usage

```ts
const hateoasMode = true;

const limit = 10;

const offset = 0;

try {
  const { result, ...httpResponse } = await localeController.getTimezonesUsingGET(
    hateoasMode,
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


# Get Time Zone Using GET

Get time-zone

```ts
async getTimeZoneUsingGET(
  zoneId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TimeZoneResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zoneId` | `string` | Template, Required | A time-zone id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TimeZoneResponse`](../../doc/models/time-zone-response.md).

## Example Usage

```ts
const zoneId = 'zoneId8';

try {
  const { result, ...httpResponse } = await localeController.getTimeZoneUsingGET(zoneId);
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


# Get Time Zone Date Time Using GET

Get time-zone date-time

```ts
async getTimeZoneDateTimeUsingGET(
  zoneId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DateTimeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zoneId` | `string` | Template, Required | A time-zone id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DateTimeResponse`](../../doc/models/date-time-response.md).

## Example Usage

```ts
const zoneId = 'zoneId8';

try {
  const { result, ...httpResponse } = await localeController.getTimeZoneDateTimeUsingGET(zoneId);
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


# Get Time Zone Time Using GET

Get time-zone time

```ts
async getTimeZoneTimeUsingGET(
  zoneId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TimeResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `zoneId` | `string` | Template, Required | A time-zone id |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TimeResponse`](../../doc/models/time-response.md).

## Example Usage

```ts
const zoneId = 'zoneId8';

try {
  const { result, ...httpResponse } = await localeController.getTimeZoneTimeUsingGET(zoneId);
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

