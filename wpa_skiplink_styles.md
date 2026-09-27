
Filter CSS styles output on front-end for skip links.

## Auto-generated Example

```php
add_filter(
   'wpa_skiplink_styles',
    function( string $styles ) {
        // Your code here.
        return $styles;
    }
);
```

## Parameters

- *`string`* `$styles` Styles configured by settings.

## Returns

`string` 

## Files

- [src/wp-accessibility.php:358](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L358)
```php
apply_filters( 'wpa_skiplink_styles', $styles )
```



[← All Hooks](Hooks)
