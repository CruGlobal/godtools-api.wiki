## GET: /translations/{language}/{package}

_Download a translation resource w/ only XML, no images_

#### Request

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | no | representing valid package code |
| compressed | query | String (true, false) | no (default: false) | **when true:** the package(s) requested will be returned in a zipped folder with all pages & images included. **when false:** the XML described below will be returned with references to the configuration files for the resources available for requested packages |
| version | query | Positive Number | no (default: latest available version for package) representing a valid version of requested package.| |

#### Response

##### Structure of successful unzipped xml response

````xml
<content>
  <resource config="{config-filename}.xml" language="{language-code}" package="{package-code}"/>
  <resource … />
  ...
</content>
````

##### Examples:

With language (headers assumed) - /translations/en

````xml
<content>
  <resource config="413ddc963530c02ab89c3e4ba7633c1bbaedab96.xml" language="en" package="fourlaws" status="live"/>
  <resource config="448b7c35e7436c8df31f9859ddfff6bd01dae3e.xml" language="en" package="kgp" status="live"/>
  <resource config="30b5b990687ee142e975a60559977ae69e2d16.xml" language="en" package="satisfied" status="live"/>
</content>
````

With language & package (headers assumed) - /translations/en/kgp

````xml
<content>
  <resource config="448b7c35e7436c8df31f9859ddfff6bd01dae3e.xml" language="en" package="kgp" status="live"/>
</content>
````

## POST: /translations/{language}/{package}

_Create a new Translation version in "Draft" status that can receive updates from a translation tool.  This endpoint can be used to update an existing translation, or to begin a translation in a new language_

#### Request

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code |

#### Response

- 201 Created: The translation was successfully created.
- 401 Unauthorized: The authorization header was missing, or the provided authorization headed does not have permission to create translations
- 404 Not Found: The package passed as path parameter does not exist.

## PUT: /translations/{language}/{package}

_Takes the draft version of a translation and publishes it to live status.  Currently this call assumes there is a version in draft status.  Calling this endpoint w/o setting publish=true (not case sensitive) will yield no changes._

#### Request

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code |
| publish | query | Boolean | no **default:** false | set to true to publish translation to "live" status |

#### Response
 - 204 No Content: publish was successful
 - 401 Unauthorized: The authorization header was missing, or the provided authorization headed does not have permission to create translations
 - 404 Not Found: The package passed as path parameter does not exist OR there is no translation in "Draft" status for this package and language.  call POST /translations/{language}/{package} first.

## GET: /translations/{language}/{package}/page_structure

_Receive a list of all `PageStructure` IDs for the given language and package._

_Not sure this endpoint actually exists... - RC 12/31/14_

#### Request
 
##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code|
 
#### Response
 
 - 200 successful response
 - 401 Unauthorized: The authorization header was missing, or the provided authorization header does not have permission to view contents
 - 404 Not Found: The package or language passed as path parameters do not exist.
 - 500 Internal Server Error: generic error message, usually signifying there is an error in the API code or database
 
##### Structure of successful response
 
````xml
<Page_Structures>
	<Page_Structure ID="3e107a9e-1eac-48f9-9358-83384c5459cc"/>
	<Page_Structure ID="f6ef698c-d016-4342-b4dd-f123d43b1f81"/>
	<Page_Structure ID="69791757-5e15-4d52-b8e5-f7a6ef19649e"/>
	<Page_Structure ID="e3f5da1c-b80d-480b-aa24-e37116836eca"/>
	<Page_Structure ID="e09d83ee-c8a6-4981-b361-1f2440fa9534"/>
	<Page_Structure ID="ddf5f429-1344-4994-bcc5-6e10b4ac156a"/>
	...
</Page_Structures>
````

## GET: /translations/{language}/{package}/config

_Download a config file.  The config file contains the list of pages and the respective filename for each page that can be retrieved by calling the "get page" endpoint (see below)._

#### Request

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code |

#### Response

With language & package (headers assumed) - /translations/en/kgp

## GET: /translations/{language}/{package}/pages/{pageId}

#### Request

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code |
| pageId | path | String (UUID format) | yes | representing valid page ID |

#### Response
