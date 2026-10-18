
Run when a statistic that has already been recorded in the database is updated.

## Auto-generated Example

```php
add_action(
   'wpa_save_stats_update',
    function(
        int $exists,
        array $stats
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`int`* `$exists` Existing post ID.
- *`array`* `$stats` Stats data sent via AJAX.

## Files

- [src/wp-accessibility-stats.php:125](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-stats.php#L125)
```php
do_action( 'wpa_save_stats_update', $exists, $stats )
```



[← All Hooks](Hooks)
