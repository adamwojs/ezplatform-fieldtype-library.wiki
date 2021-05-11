`adamwojs/ibexa-formatted-textline` provides an abstract implementation for the field types which value is represented as `string` e.g postcode code, phone number, e-mail, isbn 

## Example

The following example shows how to build the Postal Code field type. The accepted format is `DD-DDD` where the `D` is any digit e.g. `31-916` (it's format used in Poland).    

### 1. Create Field Type Definition 

```php
<?php

declare(strict_types=1);

namespace App\FieldType\PostalCode;

use AdamWojs\IbexaFormattedTextLineBundle\FieldType\FormattedTextLine\Type as FormattedTextLineType;

final class Type extends FormattedTextLineType
{
    public function getFieldTypeIdentifier(): string
    {
        return 'postalcode';
    }
}
```

### 2. Provide `AdamWojs\IbexaFormattedTextLineBundle\FieldType\FormattedTextLine\Format` implementation 

```php
<?php

declare(strict_types=1);

namespace App\FieldType\PostalCode;

use AdamWojs\IbexaFormattedTextLineBundle\FieldType\FormattedTextLine\Format;
use eZ\Publish\API\Repository\Values\ContentType\FieldDefinition;

final class Format implements Format
{
    private const PATTERN = '/^[0-9]{2}-[0-9]{3}$/';

    public function validate(FieldDefinition $fieldDefinition, string $text): bool
    {
        // Validate value against pattern here !
        return preg_match(self::PATTERN, $text) !== 0;
    }
}
```

### 3. Configure services

Add the following services definitions: 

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
        class: AdamWojs\IbexaFormattedTextLineBundle\Persistence\Legacy\Converter\TextLineConverter
        tags:
            - { name: ezplatform.field_type.legacy_storage.converter, alias: postalcode }

    app.field_type.postalcode.indexable:
        class: AdamWojs\IbexaFormattedTextLineBundle\FieldType\FormattedTextLine\SearchField
        tags:
            - { name: ezplatform.field_type.indexable, alias: postalcode }

    app.field_type.postalcode.form_mapper.value:
        class: AdamWojs\IbexaFormattedTextLineBundle\Form\Mapper\FormattedTextLine\FieldValueFormMapper
        arguments:
            $format: '@app.field_type.postalcode.format'
        tags:
            - { name: ezplatform.field_type.form_mapper.value, fieldType: postalcode }
```

## Build-in `Format` implementations

This package provides two default implementations of `AdamWojs\IbexaFormattedTextLineBundle\FieldType\FormattedTextLine\Format` interface which could be used by your field type:

### `NullFormat` 

It's accept all given data. 

```yaml
services:
    # ...
    app.field_type.custom_text_line.format:
        class: AdamWojs\IbexaFormattedTextLineBundle\FieldType\FormattedTextLine\Format\NullFormat

```

### `PatternFormat` 

Accepts values matching regular expression passed as the first argument of the constructor 

```yaml
services:
    # ...
    app.field_type.custom_text_line.format:
        class: AdamWojs\IbexaFormattedTextLineBundle\FieldType\FormattedTextLine\Format\PatternFormat
        arguments:
            $pattern: '/^[0-9]{2}-[0-9]{3}$/'  
```

