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
|accessCode|path|String|yes|pass a valid access code to gain ability to perform functions related to new translation versions|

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