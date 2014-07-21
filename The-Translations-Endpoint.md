**Description** - _How to download or update a package resource w/ ONLY XML, NO images_

## Request

**Endpoint:** /translations/{language}/{package}

**Method:** GET

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | no | representing valid package code |
| compressed | query | String (true, false) | no (default: false) | **when true:** the package(s) requested will be returned in a zipped folder with all pages & images included. **when false:** the XML described below will be returned with references to the configuration files for the resources available for requested packages |
| version | query | Positive Number | no (default: latest available version for package) representing a valid version of requested package.| |

## Response

#### Structure of successful unzipped xml response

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

## Request

**Description** - _Create a new Translation version in "Draft" status that can receive updates from a translation tool.  This endpoint can be used to update an existing translation, or to begin a translation in a new language_

**Endpoint:** /translations/{language}/{package}

**Method:** POST

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code |

## Response

- 201 Created: The translation was successfully created.
- 401 Unauthorized: The authorization header was missing, or the provided authorization headed does not have permission to create translations
- 404 Not Found: The package passed as path parameter does not exist.

## Request

**Description** - _Takes the draft version of a translation and publishes it to live status.  Currently this call assumes there is a version in draft status.  Calling this endpoint w/o setting publish=true (not case sensitive) will yield no changes._

**Endpoint:** /translations/{language}/{package}

**Method:** PUT

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code |
| publish | query | Boolean | no **default:** false | set to true to publish translation to "live" status |

## Response
 - 204 No Content: publish was successful
 - 401 Unauthorized: The authorization header was missing, or the provided authorization headed does not have permission to create translations
 - 404 Not Found: The package passed as path parameter does not exist OR there is no translation in "Draft" status for this package and language.  call POST /translations/{language}/{package} first.