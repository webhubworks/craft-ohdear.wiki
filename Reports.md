# Uptime

The Uptime report displays a heatmap diagram of the last 365 days. Hovering the days reveals the downtime periods, if any.

**Pro tip:** Press `Alt` to display the uptime percentage for each day.

You may have a look into the [Oh Dear documentation about the Uptime check](https://ohdear.app/docs/general/uptime) for further information.

<a href="https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/uptime.gif?raw=true">
<img alt="Uptime" src="https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/uptime.gif">
</a>

# Broken Links

The list shows all broken links reported by Oh Dear. The plugin tries to find the corresponding element edit page, where you may fix the broken link. Once the respective element has been saved it is marked as `Pending` until Oh Dear runs the next scheduled Broken Links check. You may also request a new run manually.

Broken links are all links that match the following criteria:

- The HTTP status code is not a `HTTP/2xx` or `HTTP/3xx`.
- The page took longer than 5 seconds to load.

**Pro tip:** Oh Dear can crawl internal *and* external links found on your site. You can enable external link crawling on the Oh Dear settings page for the specific site.

You may have a look into the [Oh Dear documentation about the Broken Links check](https://ohdear.app/docs/general/broken-links) for further information.

<a href="https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/broken-links.jpg?raw=true">
<img alt="Broken Links" src="https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/broken-links.jpg">
</a>

# Mixed Content

Read about Mixed Content on [MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content).

Similar to the Broken Links report this list shows all occurrences of Mixed Content found on your site along with the content type and the corresponding element edit page, where you may fix the Mixed Content issue.

You may have a look into the [Oh Dear documentation about the Mixed Content check](https://ohdear.app/docs/general/mixed-content) for further information.

<a href="https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/mixed-content-empty.jpg?raw=true">
<img alt="Mixed Content" src="https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/mixed-content-empty.jpg">
</a>

# Certificate Health

The Certificate Health report displays information about the certificate and all intermediate certificates. Oh Dear will not only warn you if there is any issue with the certificate but also warn you when the certificate is about to expire.

You may have a look into the [Oh Dear documentation about the Certificate Health check](https://ohdear.app/docs/general/certificate-health) for further information.

<a href="https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/certificate-health.jpg?raw=true">
<img alt="Certificate Health" src="https://github.com/webhubworks/craft-ohdear/blob/master/resources/img/screenshots/certificate-health.jpg">
</a>

# Application health

...

# Performance

...
