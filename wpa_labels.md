
Customize labels passed to automatically label core WordPress fields.

## Auto-generated Example

```php
add_filter(
   'wpa_labels',
    function( array $labels ) {
        // Your code here.
        return $labels;
    }
);
```

## Parameters

- *`array`* `$labels` Array of labels for search and comment fields.

## Returns

`array` 

## Files

- [src/wp-accessibility.php:453](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L453)
```php
apply_filters( 'wpa_labels', $labels )
```



[← All Hooks](Hooks)
