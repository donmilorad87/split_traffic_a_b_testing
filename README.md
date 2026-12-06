# Split Traffic A/B Testing

A WordPress plugin that splits website traffic between two versions of a page (Control and Experiment A) and counts visits, conversions and unique conversions for each one. Results and settings are shown on a dedicated admin page.

## Features

- On activation, creates two pages (`Control - Djukovic` and `Experiment A - Djukovic`) and two custom database tables; the pages are removed on deactivation and the tables on uninstall
- Alternates visitors of the Control page between Control and Experiment A (round-robin redirect stored in the database)
- Counts page traffic for each variant
- Conversion form on both pages, submitted over AJAX (`admin-ajax.php`) with a nonce, counting total and unique conversions per logged-in user
- Unique conversions expire after a configurable period (amount + unit: seconds to months, default 30 days)
- Admin page under "A/B Split Testing" (requires `manage_options`) showing all counters and the expiry setting, saved over AJAX with nonce and capability checks
- Front-end and admin scripts loaded as ES modules (`type="module"`) built with ES6 classes
- Translation-ready (`split_traffic_a_b_testing` text domain) with a Serbian (`sr_RS`) translation included
- Settings links in the plugin list and plugin row meta

## Tech stack

- PHP 8.2+ (named arguments, traits), WordPress 6.4.1+
- WordPress APIs: `$wpdb` / `dbDelta`, AJAX actions, nonces, `add_menu_page`, i18n
- Vanilla JavaScript ES modules with ES6 classes
- CSS

## Getting started

1. Copy this folder to `wp-content/plugins/split_traffic_a_b_testing` of a WordPress 6.4.1+ site running PHP 8.2+.
2. Activate **Split Traffic A/B Testing** in **Plugins**. This creates the two test pages and the database tables.
3. Visit the `control-djukovic` page: visitors are alternated between the Control and Experiment A pages.
4. Log in and submit the conversion form on either page to record a conversion.
5. Open **A/B Split Testing** in the admin menu to see the counters and set the unique-conversion expiry.

## Project structure

```
split_traffic_a_b_testing/
├── index.php                 # plugin bootstrap and main class (hooks, AJAX handlers, redirect)
├── include/Helpers.php       # trait: DB table creation/queries, page create/delete
├── templates/
│   ├── page-template.php     # conversion form added to the test pages
│   └── admin-template.php    # admin counters and settings form
├── assets/
│   ├── js/                   # App.js, Admin_App.js and ES6 classes
│   ├── css/
│   └── images/               # admin menu SVG icon
└── languages/                # .pot and sr_RS .po/.mo
```

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE).
