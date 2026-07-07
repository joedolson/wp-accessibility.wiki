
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

- *`string`* `$stylesheet` URL for increased font size stylesheet.

## Returns

`string` 

## Files

- [src/wp-accessibility-toolbar.php:95](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-toolbar.php#L95)
```php
apply_filters( 'wpa_fontsize_css', plugins_url( 'toolbar/css/' . $fontsize_stylesheet . '.css', __FILE__ ) )
```



[← All Hooks](Hooks)
