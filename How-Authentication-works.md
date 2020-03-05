# Authentication
All auth implementations can be found in `/src/auth.js`. This article covers everything you (or I in the future) need to know about it.

## Functions
### login
#### Description
Main authentication function. If response status equals 200 it invoke `refreshToken()`.
#### Arguments
This function takes arguments as object.
* login
    * type: `string`
    * User email or username (as server wiki stands).
* password
    * type: `string`
    * User password.
#### Returns
It can throw errors if `axios` fail to connect to API. In all other cases it returns response status.
