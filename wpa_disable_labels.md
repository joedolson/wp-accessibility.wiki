
Filter whether automatic labeling is enabled.

## Auto-generated Example

```php
add_filter(
   'wpa_disable_labels',
    function( bool $enabled ) {
        // Your code here.
        return $enabled;
    }
);
```

## Parameters

- *`bool`* `$enabled` True if labels are automatically added.

## Returns

`bool` 

## Files

- [src/wp-accessibility.php:535](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L535)
```php
apply_filters( 'wpa_disable_labels', $apply_labels )
```



[← All Hooks](Hooks)
