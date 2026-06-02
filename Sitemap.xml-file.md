Sitemap files help search engines find and index your site's pages.

WeeWX does not create a sitemap automatically.

You can use the [sitemap generator script](https://github.com/poblabs/sitemap-generator) to crawl your site and generate `sitemap.xml`. Run it on the same server as your web server, then schedule it with cron if you want automatic updates.

You can also use an [online sitemap generator](https://www.xml-sitemaps.com). Download the generated `sitemap.xml` file and place it in your `HTML_ROOT` directory.

**Note:** NOAA reports update frequently. If SEO matters for your site, decide how often you want to regenerate the sitemap.

You can then submit the full URL to your sitemap to search engine tools. Example:

* [Google Search Console](https://search.google.com/search-console)
* [Bing Webmaster Tools](https://www.bing.com/webmasters/about)
* [Yandex](https://webmaster.yandex.com/)
* [Baidu](https://ziyuan.baidu.com/)

Then add this line to the bottom of `skins/new-belchertown/robots.txt`, using your sitemap URL:

```
Sitemap: http://YOURWEBSITE/sitemap.xml
```

Restart WeeWX so the updated `robots.txt` is generated.
