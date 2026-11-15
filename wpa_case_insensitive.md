
Filter array of case insensitive strings that make alt text suspicious.

## Auto-generated Example

```php
add_filter(
   'wpa_case_insensitive',
    function( array $case_insensitive ) {
        // Your code here.
        return $case_insensitive;
    }
);
```

## Parameters

- *`array`* `$case_insensitive` Array of strings.

## Returns

`array` 

## Files

- [src/wp-accessibility-alt.php:132](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-alt.php#L132)
```php
apply_filters( 'wpa_case_insensitive', $case_insensitive )
```



[← All Hooks](Hooks)
