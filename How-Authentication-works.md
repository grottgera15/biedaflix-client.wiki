# Authentication
All auth implementations can be found in `/src/auth.js`. This article covers everything you (or I in the future) need to know about it.

## Functions
### `login`
#### Description
Main authentication function. If response status equals 200 it invokes `auth`.
#### Arguments
This function takes arguments as object.

Argument | Type | Description
-|-|-
`login` | `string` | User email or username (as server wiki stands).
`password` | `string` | User password.
#### Returns
It can throw errors if `axios` fail to connect to API. In all other cases it returns response status.

***

### `refreshToken`
#### Description
Function that refresh both provided tokens and cookie with token expiry. If response status equals 200 it invokes `auth`.
#### Returns
As above.

***

### `auth`
#### Description
It should be used only internally. If there is no cookies (`jwt_token` or `jwt_token_expiry`) or if `jwt_token` already expired it invokes `refreshToken`. In other case it creates sets timeout to invoke `refreshToken` exactly one minute before token expiry. 

## Import
It can be imported to component via `@/auth` path.

***

### `updateUser`
#### Description
It should be used only internally. It unpacks user data from `jwt_token` cookie. If cookie is not present it will throw a reference errow. Unpacked user is then stored inside `vuex` store.

## Import
It can be imported to component via `@/auth` path.