
Filter array of case sensitive strings that make alt text suspicious.

## Auto-generated Example

```php
add_filter(
   'wpa_case_sensitive',
    function( array $case_sensitive ) {
        // Your code here.
        return $case_sensitive;
    }
);
```

## Parameters

- *`array`* `$case_sensitive` Array of strings.

## Returns

`array` 

## Files

- [src/wp-accessibility-alt.php:146](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-alt.php#L146)
```php
apply_filters( 'wpa_case_sensitive', $case_sensitive )
```



[← All Hooks](Hooks)
