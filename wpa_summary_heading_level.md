
Filter the heading level for content summaries. Default `h2`.

## Auto-generated Example

```php
add_filter(
   'wpa_summary_heading_level',
    function(
        string $heading,
        int $post_id
    ) {
        // Your code here.
        return $heading;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$heading` Element selector.
- *`int`* `$post_id` Post ID.

## Returns

`string` 

## Files

- [src/wp-accessibility.php:1029](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L1029)
```php
apply_filters( 'wpa_summary_heading_level', 'h2', $post_id )
```



[← All Hooks](Hooks)
