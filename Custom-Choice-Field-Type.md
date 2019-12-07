## Example #1: Enumerated values 

The following example shows how to build the [U.S. State](https://en.wikipedia.org/wiki/List_of_states_and_territories_of_the_United_States) choice field type. 

### 1. Create Value Object representing the state

Create the Value Object representing the [U.S. State](https://en.wikipedia.org/wiki/List_of_states_and_territories_of_the_United_States) with two properties: the name and code of the state.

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
            // ...    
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

### Example 2: Doctrine Entity

The following example shows how to build the Product Category choice field type.

### 1. Create Entity representing the product category

```php
<?php

declare(strict_types=1);

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

/**
 * @ORM\Entity
 */
class ProductCategory
{
    /**
     * @ORM\Id
     * @ORM\GeneratedValue
     * @ORM\Column(type="integer")
     */
    private $id;

    /**
     * @ORM\Column(type="string", length=255)
     */
    private $name;

    public function getId()
    {
        return $this->id;
    }

    public function getName()
    {
        return $this->name;
    }

    public function setName($name)
    {
        $this->name = $name;
    }
}
```

### 2. Create Field Type Definition 

```php
<?php

declare(strict_types=1);

namespace App\FieldType\ProductCategoryChoice;

use AdamWojs\EzPlatformFieldTypeLibrary\Core\FieldType\AbstractChoice\Type as AbstractChoiceType;

final class Type extends AbstractChoiceType
{
    public function getFieldTypeIdentifier(): string
    {
        return 'product_category_choice';
    }
}
```

### 3. Provide `ChoiceProvider` implementation 

```php

```

### 4. Configure services

```yaml
```


## Build-in `ChoiceProvider` implementations

### InMemoryChoiceProvider