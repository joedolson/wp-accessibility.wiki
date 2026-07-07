
Filter URL for toolbar CSS.

## Auto-generated Example

```php
add_filter(
   'wpa_toolbar_css',
    function( string $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`string`* `$url` URL to stylesheet for accessibility toolbar.

## Returns

`string` 

## Files

- [src/wp-accessibility-toolbar.php:81](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-toolbar.php#L81)
```php
apply_filters( 'wpa_toolbar_css', plugins_url( 'toolbar/css/a11y.css', __FILE__ ) )
```



[← All Hooks](Hooks)
