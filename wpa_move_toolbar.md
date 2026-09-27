
Filter attachment location of the toolbar. Default `body`.

## Auto-generated Example

```php
add_filter(
   'wpa_move_toolbar',
    function( string $el ) {
        // Your code here.
        return $el;
    }
);
```

## Parameters

- *`string`* `$el` Target element selector.

## Returns

`string` 

## Files

- [src/wp-accessibility-toolbar.php:191](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-toolbar.php#L191)
```php
apply_filters( 'wpa_move_toolbar', $default )
```



[← All Hooks](Hooks)
