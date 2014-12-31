**Description** - _How to download or update a package resource w/ ONLY XML, NO images_

## Request

**Endpoint:** /drafts/{language}/{package}

**Method:** GET

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | no | representing valid package code |
| compressed | query | String (true, false) | no (default: false) | **when true:** the package(s) requested will be returned in a zipped folder with all pages & images included. **when false:** the XML described below will be returned with references to the configuration files for the resources available for requested packages |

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
  <resource config="413ddc963530c02ab89c3e4ba7633c1bbaedab96.xml" language="en" package="fourlaws" status="draft"/>
  <resource config="448b7c35e7436c8df31f9859ddfff6bd01dae3e.xml" language="en" package="kgp" status="draft"/>
  <resource config="30b5b990687ee142e975a60559977ae69e2d16.xml" language="en" package="satisfied" status="draft"/>
</content>
````

With language & package (headers assumed) - /translations/en/kgp

````xml
<content>
  <resource config="448b7c35e7436c8df31f9859ddfff6bd01dae3e.xml" language="en" package="kgp" status="draft"/>
</content>
````

## Request

**Endpoint:** /drafts/{language}/{package}/pages/{pageId}

**Method:** GET

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code |
| pageId | path | String (UUID format) | yes | representing valid page ID |

## Response

##### Note: Response is always compressed, and contains just the page requested.  No contents file or config file.

## Request

**Endpoint:** /drafts/{language}/{package}/pages/{pageId}

**Method:** PUT

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
| language | path | String | yes | representing valid language code |
| package | path | String | yes | representing valid package code |
| pageId | path | String (UUID format) | yes | representing valid page ID |

## Response



## Request

**Endpoint:** /drafts/{language}/{package}/config

**Method:** GET

## Response