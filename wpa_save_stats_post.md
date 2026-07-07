
Run when a new statistic is recorded.

## Auto-generated Example

```php
add_action(
   'wpa_save_stats_post',
    function(
        int $stat,
        array $stats,
        int $post_ID
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`int`* `$stat` New post ID.
- *`array`* `$stats` Stats data sent via AJAX.
- *`int`* `$post_ID` Related post ID or false if a non-singular screen.

## Files

- [src/wp-accessibility-stats.php:154](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility-stats.php#L154)
```php
do_action( 'wpa_save_stats_post', $stat, $stats, $post_ID )
```



[← All Hooks](Hooks)
