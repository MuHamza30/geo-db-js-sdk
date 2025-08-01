
# Getting Started with GeoDB Cities API

## Introduction

The GeoDB API focuses on getting global city and region data. Easily obtain country, region, and city data for use
in your apps!

<ul>
  <li>Filter cities by name prefix, country, location, time-zone, and even minimum population.</li>
  <li>Sort cities by name, country code, elevation, and population - or any combination of these.</li> 
  <li>Get all country regions.</li> <li>Get all cities in a given region.</li>
  <li>
    Display results in multiple languages.</li> <li>RESTful API adheres to industry best-practices, including
    HATEOAS-style links to facilitate paging results.
  </li> 
  <li>Backed by cloud-based load-balanced infrastructure for resiliency and performance!</li>
  <li>Data is periodically refreshed from GeoNames and WikiData.</li>
</ul>
<p>Notes:
<ul>
  <li>
    Since the database is periodically updated, this may <strong>very rarely</strong> result in certain cities
    being marked deleted (e.g., duplicates removed). By default, endpoints returning city data will exclude
    cities marked deleted. However, in the unlikely event that this occurs while your app is paging through a set
    of affected results - and you care about the paged results suddenly changing underneath - specify 
    <tt>includeDeleted=SINCE_YESTERDAY</tt> (or <tt>SINCE_LAST_WEEK</tt> if you're really paranoid!).
  </li>
</ul>
<hr/>
<h3>Useful Resources</h3>
<ul>
  <li>
    SDKs
    <ul>
      <li>
        <a href='https://www.npmjs.com/package/wft-geodb-angular-client'>Angular</a>, 
        <a href='https://github.com/wirefreethought/geodb-sample-angular-app'>Sample App</a>
      </li>
      <li><a href='https://github.com/wirefreethought/geodb-java-client'>Java</a></li>
      <li><a href='https://www.npmjs.com/package/wft-geodb-js-client'>JavaScript</a></li>
    </ul>
    <li><a href='swagger.json'>Swagger Docs</a></li>
    <li><a href='http://creativecommons.org/licenses/by/3.0/'>Usage License</a></li>
  </li>      
</ul>


## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install geo-db-sdk@1.0.0
```

For additional package details, see the [Npm page for the geo-db-sdk@1.0.0 npm](https://www.npmjs.com/package/geo-db-sdk/v/1.0.0).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| customHeaderAuthenticationCredentials | [`CustomHeaderAuthenticationCredentials`](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The credential object for customHeaderAuthentication |

The API client can be initialized as follows:

```ts
import { Client } from 'geo-db-sdk';

const client = new Client({
  customHeaderAuthenticationCredentials: {
    'x-rapidapi-key': 'x-rapidapi-key'
  },
  timeout: 0,
});
```

## Authorization

This API uses the following authentication schemes.

* [`UserSecurity (Custom Header Signature)`](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)

## List of APIs

* [Geo](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/controllers/geo.md)
* [Locale](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/controllers/locale.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/proxy-settings.md)

### HTTP

* [HttpRequest](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/MuHamza30/geo-db-js-sdk/tree/1.0.0/doc/api-error.md)

