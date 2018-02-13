### Array Key Search

Search the multi-dimensional array with a key (PHP 5.5+).

```php
$found_index = array_search( $needle, array_column( $array, $key ) );

// EXAMPLE

$employees = array(
  array('id' => 100, 'name' => 'Jack' ),
  array('id' => 101, 'name' => 'Sarah' ),
  array('id' => 102, 'name' => 'Bob' ),
);

$i = array_search( 'Sarah', array_column( $employees, 'name' ) );

echo $i; // 1
```