# Watchspire Changelog

### Version: 1.0.2 ###
* **Security:** The Broken Links scanner now uses `wp_safe_remote_head()` / `wp_safe_remote_get()`, so it no longer requests private, loopback or link-local addresses (such as 127.0.0.1, 10.x.x.x or 169.254.169.254) found in published content, including through redirects. Anyone who can publish a post could otherwise have made the server probe the internal network. The site's own host is still checked. Such links now show as unreachable; allow a specific internal host with the `http_request_host_is_external` filter.
* **Security:** Logged 404 and server-error URLs are built from `home_url()`'s host instead of the visitor-controlled `Host` header, so a crafted request can no longer place another domain in the error list and alert emails.
* **Fix:** Logged 404 URLs keep their percent-encoding: the request path is sanitised with `esc_url_raw()` instead of `sanitize_text_field()`, which stripped sequences such as `%20`.
* **Fix:** Settings sanitisation drops non-string values for the alert email, mail test address and key page, which previously caused a fatal `TypeError` on PHP 8.
* **Compatibility:** Tested with WordPress 7.2. No WordPress function or hook that 7.2 marks as deprecated is in use.

### Version: 1.0.1 ###
* **New:** About Us page at the end of the WatchSpire menu: what this plugin does, where to get help, and the other CodeSolz plugins. Its icons ship with the plugin, so the page loads nothing from outside your site.

### Version: 1.0.0 ###
* **New:** WordPress site-health dashboard with a unified operational overview, 7/30/90-day look-backs and a custom start/end date range
* **New:** Form delivery monitoring for Contact Form 7, WPForms, Gravity Forms, Elementor Pro Forms, Fluent Forms, and Forminator
* **New:** Submission Gap Detection that learns normal form activity before alerting on unusual silence
* **New:** Mail Health & Risk Score with WordPress mail-failure tracking and configuration diagnostics
* **New:** SSL certificate expiry monitoring, read directly from your own server over TLS, with hostname validation and advance expiry warnings
* **New:** 404 and 5xx server-error monitoring with aggregated counts to avoid unnecessary database growth
* **New:** Uptime self-checks for the homepage and one configurable key page
* **New:** Soft-404, maintenance-mode, and broken-page detection
* **New:** Broken Links & Images scanner with opt-in background scanning, pause, resume, cancel, recheck, and ignore controls
* **New:** WordPress Change Log for plugin, theme, core, auto-update, activation, deactivation, deletion, and selected settings events
* **New:** AI crawler activity tracking for GPTBot, ChatGPT-User, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended, and other supported crawlers, with a per-bot breakdown
* **New:** robots.txt visibility for supported AI crawlers
* **New:** Alert deduplication, rate limiting, and recovery notifications
* **New:** Weekly Health Summary with important monitoring activity
* **New:** Configurable data-retention, export, and privacy controls
* **New:** Background scheduling through Action Scheduler with safeguards for constrained hosting environments
* **New:** Dismissible welcome and review notices, shown only outside WatchSpire's own screens
* **New:** Dashboard, Settings, Support and rating links on the Plugins screen
* **New:** Extension hooks so companion add-ons can extend the dashboard, monitors, alert channels, integrations, and settings
* No third-party services. WatchSpire's only outbound requests are to your own site, and — once you enable link scanning — to the URLs your own content already links to
* Initial release
