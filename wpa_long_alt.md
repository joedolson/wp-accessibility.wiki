
What length of an alt text is considered long. Default `140`.

## Auto-generated Example

```php
add_filter(
   'wpa_long_alt',
    function( int $limit ) {
        // Your code here.
        return $limit;
    }
);
```

## Parameters

- *`int`* `$limit` Default length to call alt text long.

## Returns

`int` 

## Files

- [src/wp-accessibility-alt.php:94](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-alt.php#L94)
```php
apply_filters( 'wpa_long_alt', 140 )
```



[← All Hooks](Hooks)
