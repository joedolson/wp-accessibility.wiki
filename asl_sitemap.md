
Customize the default value for sitemap skiplink. Turns on sitemap skiplink options in WP Accessibility versions > 1.9.0.

## Auto-generated Example

```php
add_filter(
   'asl_sitemap',
    function( string $setting ) {
        // Your code here.
        return $setting;
    }
);
```

## Parameters

- *`string`* `$setting` Value to use as a default for the sitemap.

## Returns

`string` 

## Files

- [src/wp-accessibility.php:440](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L440)
```php
apply_filters( 'asl_sitemap', '' )
```

- [src/wp-accessibility-settings.php:202](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-settings.php#L202)
```php
apply_filters( 'asl_sitemap', '' )
```



[← All Hooks](Hooks)
