
Modify the selector used to attach the alt attribute toggle button on images. Default `.hentry img[alt!=""], .comment-content img[alt!=""]`.

## Auto-generated Example

```php
add_filter(
   'wpa_show_alt_selector',
    function( string $selector ) {
        // Your code here.
        return $selector;
    }
);
```

## Parameters

- *`string`* `$selector` Valid CSS selector string.

## Returns

`string` 

## Files

- [src/wp-accessibility.php:497](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L497)
```php
apply_filters( 'wpa_show_alt_selector', '.hentry img[alt]:not([alt=""]), .comment-content img[alt]:not([alt=""]), #content img[alt]:not([alt=""]),.entry-content img[alt]:not([alt=""])' )
```



[← All Hooks](Hooks)
