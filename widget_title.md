## Auto-generated Example

```php
add_filter(
   'widget_title',
    function(
        $instance_title,
        $instance,
        $args
    ) {
        // Your code here.
        return $instance_title;
    },
    10,
    3
);
```

## Parameters

- `$instance_title`
- `$instance`
- `$args`

## Files

- [src/class-wp-accessibility-toolbar.php:50](https://github.com/joedolson/wp-accessibility/blob/master/src/class-wp-accessibility-toolbar.php#L50)
```php
apply_filters( 'widget_title', ( empty( $instance['title'] ) ? false : $instance['title'] ), $instance, $args )
```



[← All Hooks](Hooks)
