**Description:** _How to view current authorization status and request ability to manage translation drafts_

## Request

**Endpoint:** /auth/status

**Method:** GET

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
|authorization|header OR query param|String|yes||

## Response

- 204 No Content - Successful response.  authToken response header set.

##### Examples


## Request

**Endpoint:** /auth/{accessCode}

**Method:** POST

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
|authorization|header|String|yes||
|accessCode|path|String|no|pass a valid access code to gain receive an access token with ability to perform functions related to new translation versions.  without a code, an authorization token with read-only access to live translations is returned|

## Response

- 204 No Content - Successful response.  authToken response header set.
- 401 Unauthorized - Invalid access code was passed in.