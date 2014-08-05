#### Get to know the GodTools domain

See a description of the domain objects, what data is contained in each, and how they combine together to build the GodTools data domain.

### Package
_The top level object which represents a particular resource served by GodTools.  Examples include: "Knowing God Personally", "Four Spiritual Laws", "Satisfied?"._

| Field | Description |
|---|---|
| id | Internal unique identifier |
| name | External package name. ex: "Satisfied?" |
| code | External text code representing package. ex: "kgp" |
| default_language_id | Internal identifier of the default `Language` for the package |
| onesky_project_id  | Text based ID tying this package to its ID in oneskyapp.com (3rd party translation tool) |

### Language
_Object which represents that at least one `Package` has been translated into._

| Field | Description |
|---|---|
| id | Internal unique identifier |
| name | External language name. ex: "English" |
| code | External language code.  [ISO 639-1 codes](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) ex: "en" |

### Package Structure
_Object which contains the resources's XML structure.  The XML structure defines the pages contained within resource as well as the thumbnails that go along with them.  The `Package Structure` object is versioned._

| Field | Description |
|---|---|
| id | Internal unique identifier |
| package_id | Internal identifier of the `Package` for this package structure  |
| xml_content | The XML which defines the structure of this `Package`. |

### Page Structure
_Object which contains the XML structure for each page. The XML structure defines all the items contained within each page and which items need to be translated for each new version._

| Field | Description |
|---|---|
| id | Internal unique identified |
| translation_id | Internal identifier of the translation to which the page belongs |
| xml_content | The XML which defines the structure of this `Page` |

### Translation

### Translation Status

### Translation Elements

### Referenced Images

### Images

### Auth Tokens