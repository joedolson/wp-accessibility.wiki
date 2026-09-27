
Filter the URL to the stylesheet controlling large font views.

## Auto-generated Example

```php
add_filter(
   'wpa_fontsize_css',
    function(
        string $stylesheet,
        __FILE__ = null
    ) {
        // Your code here.
        return $stylesheet;
    }
);
```

## Parameters

- *`string`* `$stylesheet` URL for increased font size stylesheet. Default empty string.
- `__FILE__`

## Returns

`string` 

## Files

- [src/wp-accessibility-toolbar.php:93](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-toolbar.php#L93)
```php
apply_filters( 'wpa_fontsize_css', '', __FILE__ )
```

- [src/wp-accessibility-toolbar.php:212](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-toolbar.php#L212)
```php
apply_filters( 'wpa_fontsize_css', '' )
```



[← All Hooks](Hooks)
