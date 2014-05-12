_under development, not yet completed!_

**Description:** _How to view current authorization status and request ability to manage translation drafts_

## Request

**Endpoint:** /auth/status

**Method:** GET

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
|authorization|header|String|yes||

## Response

#### Structure of a failed response
````xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<error>
    <error-message>.....</error-message>
</error>
````

#### Structure of successful XML response
````xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
````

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

#### Structure of a failed response
````xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<error>
    <error-message>.....</error-message>
</error>
````

#### Structure of successful XML response
````xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
````

##### Examples