
## Example #1

The following example shows how to build the [U.S. State](https://en.wikipedia.org/wiki/List_of_states_and_territories_of_the_United_States) field type. 


### 1. Create Field Type Definition 

```php
```

### 2. Provide `ChoiceProvider` implementation 

```php
```

### 3. Configure services

```yaml
services:
    _defaults:
        autowire: true
        autoconfigure: true
        public: false

    app.field_type.state:
        class: App\FieldType\State\Type
        arguments:
            $choiceProvider: '@app.field_type.state.choice_provider'
        tags:
            - { name: ezplatform.field_type, alias: state }

    app.field_type.state.choice_provider:
        class: App\FieldType\State\ChoiceProvider

    app.field_type.state.converter:
        class: AdamWojs\EzPlatformFieldTypeLibrary\Core\Persistence\Legacy\Converter\ChoiceConverter
        tags:
            - { name: ezplatform.field_type.legacy_storage.converter, alias: state }

    app.field_type.state.indexable:
        class: AdamWojs\EzPlatformFieldTypeLibrary\Core\FieldType\AbstractChoice\SearchField
        tags:
            - { name: ezplatform.field_type.indexable, alias: state }

    app.field_type.state.form_mapper.value:
        class: AdamWojs\EzPlatformFieldTypeLibrary\Core\FieldType\AbstractChoice\FormMapper\FieldValueFormMapper
        arguments:
            $choiceProvider: '@app.field_type.state.choice_provider'
        tags:
            - { name: ezplatform.field_type.form_mapper.value, fieldType: state }

    app.field_type.state.form_mapper.definition:
        class: AdamWojs\EzPlatformFieldTypeLibrary\Core\FieldType\AbstractChoice\FormMapper\FieldDefinitionFormMapper
        tags:
            - { name: ezplatform.field_type.form_mapper.definition, fieldType: state }
```

## Build-in `ChoiceProvider` implementations

### InMemoryChoiceProvider