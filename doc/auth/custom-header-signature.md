
# Custom Header Signature



Documentation for accessing and setting credentials for UserSecurity.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| x-rapidapi-key | `string` | - | `xRapidapiKey` |



**Note:** Auth credentials can be set using `customHeaderAuthenticationCredentials` object in the client.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```ts
import { Client } from 'geo-db-sdk';

const client = new Client({
  customHeaderAuthenticationCredentials: {
    'x-rapidapi-key': 'x-rapidapi-key'
  },
});
```


