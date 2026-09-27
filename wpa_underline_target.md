
Filter target element selector for underlines. Default `a`.

## Auto-generated Example

```php
add_filter(
   'wpa_underline_target',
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

- [src/wp-accessibility.php:506](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L506)
```php
apply_filters( 'wpa_underline_target', 'a' )
```



[← All Hooks](Hooks)
