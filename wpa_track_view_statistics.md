
Filter whether data from views will be tracked.

## Auto-generated Example

```php
add_filter(
   'wpa_track_view_statistics',
    function( bool $visible ) {
        // Your code here.
        return $visible;
    }
);
```

## Parameters

- *`bool`* `$visible` Default `true` if user is logged in and has capabilities to manage options or if enabled in settings.

## Returns

`bool` 

## Files

- [src/wp-accessibility.php:524](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L524)
```php
apply_filters( 'wpa_track_view_statistics', $track )
```



[← All Hooks](Hooks)
