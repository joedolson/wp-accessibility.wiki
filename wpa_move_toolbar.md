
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

- [src/wp-accessibility-toolbar.php:194](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-toolbar.php#L194)
```php
apply_filters( 'wpa_move_toolbar', $default )
```



[← All Hooks](Hooks)
