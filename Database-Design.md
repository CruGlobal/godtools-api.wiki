## Packages
 - `id` type: `uuid`
 - `name` type: `text`
 - `code` type: `text`
 - `default_language_id` type: `uuid`

#### References
 - Versions (1:M)

## Versions
 - `id` type: `uuid`
 - `package_id` type: `uuid`
 - `translation_id` type: `uuid`
 - `version_number` type: `integer`
 - `released` type: `boolean`

#### References
 - Packages (M:1)
 - Translations (M:1)

## Translations
 - `id` type: `uuid`
 - `package_id` type: `uuid`
 - `language_id` type: `uuid`

#### References
 - Languages (M:1)
 - Versions (1:M)

## Languages
 - `id` type: `uuid`
 - `name` type: `text`
 - `code` type: `text`

#### References
 - Translations (M:1)

## Pages
 - `id` type: `uuid`
 - `version_id` type: `uuid`
 - `ordinal` type: `integer`
 - `content` type: `xml`
 - `description` type: `text`

## Images
 - `id` type: `uuid`
 - `version_id` type: `version_id`
 - `content` type: `bytea`

## Page_Images
 - `id` type: `uuid`
 - `image_id` type: `uuid`
 - `page_id` type: `uuid`