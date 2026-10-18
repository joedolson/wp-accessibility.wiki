
Filter the data displayed about a given stats point.

## Auto-generated Example

```php
add_filter(
   'wpa_stats_data_point',
    function(
        array $return,
        WP_Post $post,
        string
    ) {
        // Your code here.
        return $return;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$return` Array with an `html` key containing HTML and a `count` string with the number of issues to display.
- *`WP_Post`* `$post` WordPress post object.
- `string` $type Type of stat; 'event' or 'view'. Other variable names: `$type`

## Returns

`array` 

## Files

- [src/wp-accessibility-stats.php:463](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-stats.php#L463)
```php
apply_filters( 'wpa_stats_data_point', $return, $post, $type )
```



[← All Hooks](Hooks)
