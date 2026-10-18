
Filter the URL to the stylesheet controlling large font views.

## Auto-generated Example

```php
add_filter(
   'wpa_fontsize_css',
    function( string $stylesheet ) {
        // Your code here.
        return $stylesheet;
    }
);
```

## Parameters

- *`string`* `$stylesheet` URL for increased font size stylesheet. Default empty string.

## Returns

`string` 

## Files

- [src/wp-accessibility-toolbar.php:97](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-toolbar.php#L97)
```php
apply_filters( 'wpa_fontsize_css', '' )
```

- [src/wp-accessibility-toolbar.php:216](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-toolbar.php#L216)
```php
apply_filters( 'wpa_fontsize_css', '' )
```



[← All Hooks](Hooks)
