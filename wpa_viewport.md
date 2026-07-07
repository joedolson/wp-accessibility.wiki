
Filter whether WP Accessibility manipulates the viewport.

## Auto-generated Example

```php
add_filter(
   'wpa_viewport',
    function( bool $enabled ) {
        // Your code here.
        return $enabled;
    }
);
```

## Parameters

- *`bool`* `$enabled` True viewport can be modified.

## Returns

`bool` 

## Files

- [src/wp-accessibility.php:512](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L512)
```php
apply_filters( 'wpa_viewport', $set_viewport )
```



[← All Hooks](Hooks)
