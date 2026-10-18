
Customize the default value for extra skiplink. Turns on extra skiplink options in WP Accessibility versions > 1.9.0.

## Auto-generated Example

```php
add_filter(
   'asl_extra_target',
    function( string $setting ) {
        // Your code here.
        return $setting;
    }
);
```

## Parameters

- *`string`* `$setting` Value to use as a default for the extra skiplink target.

## Returns

`string` 

## Files

- [src/wp-accessibility.php:423](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L423)
```php
apply_filters( 'asl_extra_target', '' )
```

- [src/wp-accessibility-settings.php:219](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-settings.php#L219)
```php
apply_filters( 'asl_extra_target', '' )
```



[← All Hooks](Hooks)
