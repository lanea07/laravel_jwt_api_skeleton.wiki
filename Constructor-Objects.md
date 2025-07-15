## Path
- app/Framework/ValueObjects

## Namespace
- App\Framework\ValueObjects

## Content

### TempTableColumn

```php
class TempTableColumn {
    
    public function __construct(public string $name, public string $type, public ?string $options = null)
}
```

Constructor to generate a new column for a temporary table using [`TempTable`](Facades#temptable).

#### Example

```php
TempTable::create('temp_table', [
    new TempTableColumn(
        name: 'id',
        type: 'int',
        options: 'NOT NULL AUTO_INCREMENT PRIMARY KEY'
    ),
])
```