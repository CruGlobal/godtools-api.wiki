**Description:** _How to get a list of Available resources_

## Request

**Endpoint:** /meta/{language}/{package}

**Method:** GET

##### Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
|language|path|String|no|representing valid language code|
|package|path|String|no|representing valid package code|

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
<langauges>
    <langauge code="{language-code}">
        <packages>
            <package code="{package-code}" name="{package-display-name}" icon="{icon-file-name}" status="{live/draft}" version={package-version-number} />
            ...
        </packages>
    </langauge>
    ...
</langauges>
````

#### Attributes for Language Elements
| Name | Possible Values | Always Present? | Notes |
|------|-----------------|------------------|------|
| code | String | yes | a string that represents a unique identifier for that language |

#### Attributes for Package Elements
| Name | Possible Values | Always Present? | Notes |
|------|-----------------|------------------|------|
| code | String | yes | A string that represents an non-unique identifier for that package. Will be repeated across languages. It is recommended that if you need a unique identifier that you concatenate the package code, language code and version number. That will uniquely identify the current resource. |
| name | String | yes | Display name for package in the current language |
| icon | String | yes | Filename of icon so it can be displayed in a menu. Can be requested by ...
|status |String: “live” or “draft” | no | A String representing whether a resource should be shown to everyone or just to translators/content producers. This will not be included if your API key does not give you access to draft resources. |
| version | Positive Number | yes | A number that represents the latest version available on the server. You should compare your local version number to this version number to see if the user needs to download a new version of the package. **The major version** refers the version of the overall package.  **The minor version** refers to the version of the translation |

##### Examples

No parameters - /meta

````xml
<languages>
  <language code="en">
    <packages>
      <package code="satisfied" name="Satisfied?" version="1.1" status="live"/>
      <package code="kgp" name="Knowing God Personally" version="1.1" status="live"/>
      <package code="fourlaws" name="The Four Spiritual Laws" version="1.1" status="live"/>
    </packages>
  </language>
  <language code="en_US">
    <packages>
    <package code="kgp" name="Knowing God Personally" version="1.1" status="live"/>
    </packages>
  </language>
</languages>
````

With language - /meta/en

````xml
<languages>
  <language code="en">
    <packages>
      <package code="satisfied" name="Satisfied?" version="1.1" status="live" />
      <package code="kgp" name="Knowing God Personally" version="1.1" status="live" />
      <package code="fourlaws" name="The Four Spiritual Laws" version="1.1" status="live" />
    </packages>
  </language>
</languages>
````

With language & package - /meta/en/kgp

````xml
<languages>
  <language code="en">
    <packages>
      <package code="kgp" name="Knowing God Personally" version="1.1" status="live"/>
    </packages>
  </language>
</languages>
````