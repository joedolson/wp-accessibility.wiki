
Filter the URL returned for the current URL.

## Auto-generated Example

```php
add_filter(
   'wpa_get_current_url',
    function( string $current_url ) {
        // Your code here.
        return $current_url;
    }
);
```

## Parameters

- *`string`* `$current_url` Current URL according to wp_rewrite.

## Returns

`string` 

## Files

- [src/wp-accessibility-stats.php:215](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-stats.php#L215)
```php
apply_filters( 'wpa_get_current_url', $current_url )
```



[← All Hooks](Hooks)
