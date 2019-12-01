
## Example #1

The following example shows how to build the [U.S. State](https://en.wikipedia.org/wiki/List_of_states_and_territories_of_the_United_States) choice field type. 

### 1. Create Value Object representing the state

```php
<?php

declare(strict_types=1);

namespace App\FieldType\State;

final class State
{
    /** @var string */
    private $name;

    /** @var string */
    private $code;

    public function __construct(string $name, string $code)
    {
        $this->name = $name;
        $this->code = $code;
    }

    public function getName(): string
    {
        return $this->name;
    }

    public function getCode(): string
    {
        return $this->code;
    }
}
```


### 2. Create Field Type Definition 

```php
<?php

declare(strict_types=1);

namespace App\FieldType\State;

use AdamWojs\EzPlatformFieldTypeLibrary\Core\FieldType\AbstractChoice\Type as AbstractChoiceType;

final class Type extends AbstractChoiceType
{
    public function getFieldTypeIdentifier(): string
    {
        return 'state';
    }
}
```

### 3. Provide `ChoiceProvider` implementation 

```php
<?php

declare(strict_types=1);

namespace App\FieldType\State;

use AdamWojs\EzPlatformFieldTypeLibrary\API\FieldType\AbstractChoice\ChoiceProvider as ChoiceProviderInterface;
use AdamWojs\EzPlatformFieldTypeLibrary\API\FieldType\AbstractChoice\ChoiceCriteria;
use AdamWojs\EzPlatformFieldTypeLibrary\API\FieldType\AbstractChoice\ChoiceList;

final class ChoiceProvider implements ChoiceProviderInterface
{
    /** @var \App\FieldType\State\State[] */
    private $states = [];

    public function __construct()
    {
        foreach ($this->getAvailableStates() as $code => $name) {
            $this->states[] = new State($name, $code);
        }
    }

    public function getChoiceList(ChoiceCriteria $criteria, ?int $offset = null, ?int $limit = null): ChoiceList
    {
        return new ChoiceList($this->states, count($this->states));
    }

    public function getValueForChoice($choice): string
    {
        return $choice->getCode();
    }

    public function getLabelForChoice($choice): string
    {
        return $choice->getName();
    }

    private function getAvailableStates(): array
    {
        return [
            'AL' => 'Alabama',
            'AK' => 'Alaska',
            'AZ' => 'Arizona',
            'AR' => 'Arkansas',
            'CA' => 'California',
            'CO' => 'Colorado',
            'CT' => 'Connecticut',
            'DE' => 'Delaware',
            'FL' => 'Florida',
            'GA' => 'Georgia',
            'HI' => 'Hawaii',
            'ID' => 'Idaho',
            'IL' => 'Illinois',
            'IN' => 'Indiana',
            'IA' => 'Iowa',
            'KS' => 'Kansas',
            'KY' => 'Kentucky',
            'LA' => 'Louisiana',
            'ME' => 'Maine',
            'MD' => 'Maryland',
            'MA' => 'Massachusetts',
            'MI' => 'Michigan',
            'MN' => 'Minnesota',
            'MS' => 'Mississippi',
            'MO' => 'Missouri',
            'MT' => 'Montana',
            'NE' => 'Nebraska',
            'NV' => 'Nevada',
            'NH' => 'New Hampshire',
            'NJ' => 'New Jersey',
            'NM' => 'New Mexico',
            'NY' => 'New York',
            'NC' => 'North Carolina',
            'ND' => 'North Dakota',
            'OH' => 'Ohio',
            'OK' => 'Oklahoma',
            'OR' => 'Oregon',
            'PA' => 'Pennsylvania',
            'RI' => 'Rhode Island',
            'SC' => 'South Carolina',
            'SD' => 'South Dakota',
            'TN' => 'Tennessee',
            'TX' => 'Texas',
            'UT' => 'Utah',
            'VT' => 'Vermont',
            'VA' => 'Virginia',
            'WA' => 'Washington',
            'WV' => 'West Virginia',
            'WI' => 'Wisconsin',
            'WY' => 'Wyoming'
        ];
    }
}
```

### 4. Configure services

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