
Filter the heading text for content summaries. Default `Summary`.

## Auto-generated Example

```php
add_filter(
   'wpa_summary_heading',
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

- *`string`* `$heading` Heading text.
- *`int`* `$post_id` Post ID.

## Returns

`string` 

## Files

- [src/wp-accessibility.php:1018](https://github.com/joedolson/wp-accessibility/blob/master/src/wp-accessibility.php#L1018)
```php
apply_filters( 'wpa_summary_heading', __( 'Summary', 'wp-accessibility' ), $post_id )
```



[← All Hooks](Hooks)
