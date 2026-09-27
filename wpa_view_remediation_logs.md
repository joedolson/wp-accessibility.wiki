
Filter whether console log messages about remediation actions will be sent.

## Auto-generated Example

```php
add_filter(
   'wpa_view_remediation_logs',
    function( bool $visible ) {
        // Your code here.
        return $visible;
    }
);
```

## Parameters

- *`bool`* `$visible` Default `true` if user is logged in and has capabilities to manage options.

## Returns

`bool` 

## Files

- [src/wp-accessibility.php:512](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L512)
```php
apply_filters( 'wpa_view_remediation_logs', current_user_can( 'manage_options' ) )
```



[← All Hooks](Hooks)
