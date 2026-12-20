
## class-wp-accessibility-toolbar.php

- [`widget_title`](widget_title)

## wp-accessibility-alt.php

- [`wpa_case_insensitive`](wpa_case_insensitive) Filter array of case insensitive strings that make alt text suspicious.
- [`wpa_case_sensitive`](wpa_case_sensitive) Filter array of case sensitive strings that make alt text suspicious.
- [`wpa_long_alt`](wpa_long_alt) What length of an alt text is considered long. Default `140`.

## wp-accessibility-settings.php

- [`asl_extra_target`](asl_extra_target) Customize the default value for extra skiplink. Turns on extra skiplink options in WP Accessibility versions > 1.9.0.
- [`asl_sitemap`](asl_sitemap) Customize the default value for sitemap skiplink. Turns on sitemap skiplink options in WP Accessibility versions > 1.9.0.

## wp-accessibility-stats.php

- [`wpa_get_current_url`](wpa_get_current_url) Filter the URL returned for the current URL.
- [`wpa_save_stats_post`](wpa_save_stats_post) Run when a new statistic is recorded.
- [`wpa_save_stats_update`](wpa_save_stats_update) Run when a statistic that has already been recorded in the database is updated.
- [`wpa_stats_data_point`](wpa_stats_data_point) Filter the data displayed about a given stats point.

## wp-accessibility-toolbar.php

- [`wpa_fontsize_css`](wpa_fontsize_css) Filter the URL to the stylesheet controlling large font views.
- [`wpa_move_toolbar`](wpa_move_toolbar) Filter attachment location of the toolbar. Default `body`.
- [`wpa_toolbar_css`](wpa_toolbar_css) Filter URL for toolbar CSS.

## wp-accessibility.php

- [`wpa_disable_labels`](wpa_disable_labels) Filter whether automatic labeling is enabled.
- [`wpa_labels`](wpa_labels) Customize labels passed to automatically label core WordPress fields.
- [`wpa_remove_titles`](wpa_remove_titles) Filter whether title attributes are removed. Used to be image titles only, now applies buttons and links, as well.
- [`wpa_show_alt_selector`](wpa_show_alt_selector) Modify the selector used to attach the alt attribute toggle button on images. Default `.hentry img[alt!=""], .comment-content img[alt!=""]`.
- [`wpa_skiplink_styles`](wpa_skiplink_styles) Filter CSS styles output on front-end for skip links.
- [`wpa_summary_heading`](wpa_summary_heading) Filter the heading text for content summaries. Default `Summary`.
- [`wpa_summary_heading_level`](wpa_summary_heading_level) Filter the heading level for content summaries. Default `h2`.
- [`wpa_track_view_statistics`](wpa_track_view_statistics) Filter whether data from views will be tracked.
- [`wpa_underline_target`](wpa_underline_target) Filter target element selector for underlines. Default `a`.
- [`wpa_view_remediation_logs`](wpa_view_remediation_logs) Filter whether console log messages about remediation actions will be sent.
- [`wpa_viewport`](wpa_viewport) Filter whether WP Accessibility manipulates the viewport.
