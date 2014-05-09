# God Tools API Documentation
### Headers for all requests
These are required for all requests. They can be sent as request headers or request parameters. We recommend request headers.

| Name | Possible Values |  Required | Notes |
|------|-----------------|-----------|-------|
|authentication|String|yes|A string matching your API key|
|interpreter|Positive Integer|no (default: latest)|Represents Interpreter Version. When we change the xml specification in anyway we will increase this value in apps we release. You will need to store this somewhere in your code, preferably a config file.|
|density|String: High, Medium, Low  |no (default: High)|representing image density as appropriate for requesting device.|

### General Responses for Failures
- 401 - authtentication failed, authentication token was missing or invalid
- 404 - language/package/item was not found
- 500 - server issue.

## The Meta Endpoint - How to get a list of Available resources

_Endpoint: /meta/{language}/{package}_

**Method: GET**

Parameters:

| Name | Type | Possible Values | Required? | Notes |
|------|------|-----------------|-----------|-------|
|language|path|String|no|representing valid language code|
|package|path|String|no|representing valid package code|

### Response:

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
            <package code="{package-code}" name="{package-display-name}" icon="{icon-file-name}" type="{interactive/classic}" status="{live/draft}" version={package-version-number} />
            ...
        </packages>
    </langauge>
    ...
</langauges>
````

Attributes for Language Elements
Name
Possible Values
Always Present?
Notes
code
String
yes
a string that represents a unique identifier for that language

Attributes for Package Elements
Name
Possible Values
Always Present?
Notes
code
String
yes
A string that represents an non-unique identifier for that package. Will be repeated across languages. It is recommended that if you need a unique identifier that you concatenate the package code, language code and version number. That will uniquely identify the current resource.
name
String
yes
Display name for package in the current language
icon
String
yes
Filename of icon so it can be displayed in a menu. Can be requested by ...
status
“live” or “draft”
no
A String representing whether a resource should be shown to everyone or just to translators/content producers. This will not be included if your API key does not give you access to draft resources.
version
Positive Integer
yes
A number that represents the latest version available on the server. You should compare your local version number to this version number to see if the user needs to download a new version of the package.
