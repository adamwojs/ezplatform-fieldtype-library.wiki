`ezplatform-fieldtype-library` provides an abstract implementation for the field types which value is represented as `string` e.g postcode code, phone number, e-mail. 

## Example

The following example shows how to build the Postal Code field type. The accepted format is `DD-DDD` where the `D` is any digit e.g. `31-916` (it's the format used in Poland).    

### 1. Create Field Type Definition 

```php
<?php

declare(strict_types=1);

namespace App\FieldType\PostalCode;

use AdamWojs\EzPlatformFieldTypeLibrary\Core\FieldType\AbstractTextLine\Type as AbstractTextLine;

final class Type extends AbstractTextLine
{
    public function getFieldTypeIdentifier(): string
    {
        return 'postalcode';
    }
}
```

### 2. Provide `TextLineFormat` implementation 

```php
<?php

declare(strict_types=1);

namespace App\FieldType\PostalCode;

use AdamWojs\EzPlatformFieldTypeLibrary\API\FieldType\AbstractTextLine\TextLineFormat;
use eZ\Publish\API\Repository\Values\ContentType\FieldDefinition;

final class Format implements TextLineFormat
{
    private const PATTERN = '/^[0-9]{2}-[0-9]{3}$/';

    public function validate(FieldDefinition $fieldDefinition, string $text): bool
    {
        return preg_match(self::PATTERN, $text) !== 0;
    }
}
```

### 3. Configure services

Add the following service definitions: 

```yaml
services:
    _defaults:
        autowire: true
        autoconfigure: true
        public: false

    app.field_type.postalcode:
        class: App\FieldType\PostalCode\Type
        arguments:
            $format: '@app.field_type.postalcode.format'
        tags:
            - { name: ezplatform.field_type, alias: postalcode }

    app.field_type.postalcode.format:
        class: App\FieldType\PostalCode\Format

    app.field_type.postalcode.converter:
        class: AdamWojs\EzPlatformFieldTypeLibrary\Core\Persistence\Legacy\Converter\TextLineConverter
        tags:
            - { name: ezplatform.field_type.legacy_storage.converter, alias: postalcode }

    app.field_type.postalcode.indexable:
        class: AdamWojs\EzPlatformFieldTypeLibrary\Core\FieldType\AbstractTextLine\SearchField
        tags:
            - { name: ezplatform.field_type.indexable, alias: postalcode }

    app.field_type.postalcode.form_mapper.value:
        class: AdamWojs\EzPlatformFieldTypeLibrary\Core\FieldType\AbstractTextLine\FormMapper\FieldValueFormMapper
        arguments:
            $format: '@app.field_type.postalcode.format'
        tags:
            - { name: ezplatform.field_type.form_mapper.value, fieldType: postalcode }
```

## Build-in `TextLineFormat` implementations

This package provides two default implementations of `TextLineFormat` interface which could be used by your field type:

### `NullTextLineFormat` 

It's accept all given data. 

```yaml
services:
    # ...
    app.field_type.custom_text_line.format:
        class: AdamWojs\EzPlatformFieldTypeLibrary\API\FieldType\AbstractTextLine\NullTextLineFormat

```

### `PatternTextLineFormat` 

Accepts values matching regular expression passed as the first argument of the constructor 

```yaml
services:
    # ...
    app.field_type.custom_text_line.format:
        class: AdamWojs\EzPlatformFieldTypeLibrary\API\FieldType\AbstractTextLine\PatternTextLineFormat
        arguments:
            $pattern: '/^[0-9]{2}-[0-9]{3}$/'  
```

