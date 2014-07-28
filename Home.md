## Current DEV API:

http://godtoolsapi-stage-1291189452.us-east-1.elb.amazonaws.com/godtools-api/rest/

## Headers for all requests

These are required for all requests. They can be sent as request headers or request parameters. We recommend request headers.

| Name | Possible Values |  Required | Notes |
|------|-----------------|-----------|-------|
|Authorization|String|yes|A string matching your API key|
|interpreter|Positive Integer|no (default: latest)|Represents Interpreter Version. When we change the xml specification in anyway we will increase this value in apps we release. You will need to store this somewhere in your code, preferably a config file.|
|density|String: High, Medium, Low  |no (default: High)|representing image density as appropriate for requesting device.|

## General Responses for Failures
- 401 - authentication failed, authentication token was missing or invalid
- 404 - language/package/item was not found
- 500 - server issue.

## Available Endpoints
 - [[/meta|the meta endpoint]]
 - [[/translations|the translations endpoint]]
 - [[/drafts|the drafts endpoint]]
 - [[/packages|the packages endpoint]]
 - [[/auth|the authentication endpoint]]