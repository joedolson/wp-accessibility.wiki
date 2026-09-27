
Filter whether title attributes are removed. Used to be image titles only, now applies buttons and links, as well.

## Auto-generated Example

```php
add_filter(
   'wpa_remove_titles',
    function( bool $enabled ) {
        // Your code here.
        return $enabled;
    }
);
```

## Parameters

- *`bool`* `$enabled` True if title attributes are removed.

## Returns

`bool` 

## Files

- [src/wp-accessibility.php:546](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L546)
```php
apply_filters( 'wpa_remove_titles', $remove_titles )
```



[← All Hooks](Hooks)
