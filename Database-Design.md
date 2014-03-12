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
 - `number` type: `integer`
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