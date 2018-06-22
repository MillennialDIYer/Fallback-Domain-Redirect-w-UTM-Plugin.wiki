[![Fallback Domain Redirect with UTM Parameters Plugin](https://millennialdiyer.com/wp1/wp-content/uploads/2018/06/Fallback-Domain-Redirect-with-UTM-Parameters-Title-Thumbnail.jpg#2)](https://github.com/MillennialDIYer/Fallback-Domain-Redirect-w-UTM-Plugin/)

Here are a few details on this plugin, should you have any questions about what it does or needs to work. If there is anything else you'd like to know that isn't answered here, feel free to [contact](https://millennialdiyer.com/contact/) me.

Requirements
------------
1. A working [YOURLS](http://yourls.org/) installation.
2. This plugin was built on YOURLS v1.7.2. The latest version it has been tested on is YOURLS v1.7.2 It may work on previous or future versions, but it has not been tested nor is it guaranteed. Though given the nature of the code, it is unlikely to create major conflicts.
3. This plugin is made for PHP 5.4 or greater. It may or may not work on lesser versions.
4.Your YOURLS service needs to be installed in the root directory. That is, it should be installed in "www.sho.rt". Not "www.sho.rt/**yourls**/" or any other subfolder.

FAQ - Frequently Asked Questions
------------
Nothing sucks like having to go through the hassle of installing a new program just to find out if it does what you want it to. To help remedy that, here's an overview with potential questions and answers.

### Functionality
- **What if I don't want to redirect the hompage?** - Then simply don't move the plugin's `index.html` file to your YOURLS domain root.
- **Do I have to set a fallback domain in the settings?** - Yes. Without it the plugin won't do anything, even if it's active.
- **What type of redirect does the plugin use?** - Any redirects to the fallback domain are done via a 301 redirect for the maximum SEO benefit.
- **What if a URL on my fallback site has the same path as a keyword in YOURLS?** - Then the keyword in YOURLS takes priority. However, the cases where that may present an issue are most likely few and far between.
- **And if I type in a URL path that doesn't exist on my fallback domain?** . Then your fallback domain will serve the 404 "Not Found" error message, not your YOURLS domain.

### Compatibility
- **Does it work with YOURLS installed in both the root folder or in a subfolder?** - Currently, it does not work installed in a subfolder. This plugin is designed to do a quick wildcard redirect. For it to work in a subfolder, the YOURLS subfolder would have to be stripped from the outgoing URL before redirecting. At the time of programming, this wasn't deemed worth the extra effort. Also, plugins like [YOURLS Short Swap URL](https://github.com/gerbz/Yourls-Swap-Short-Url) don't seem to make it work in a subfolder, either.
- **Does the redirect conserve any query strings?** - If the ingoing link has query strings, they are preserved in the outgoing redirect to the fallback domain. If UTM parameters are set in the plugin, they will be added to the end of the existing query string.
- **Does this plugin work with anchor links?** - Yup. If the ingoing link has an anchor link, it should be preserved at the end of the outgoing link to the fallback domain, after the query string (if any).
- **What URL characters does it work with?** - It should work with all URLs with both safe and unsafe characters. How it works with non-encoded URLs containing other weird characters will depend on your server and site. This plugin will not encode the outgoing URL. Also, this plugin doesn't modify the YOURLS character set used for keywords.

### UTM Parameters
- **What's the UTM thingy about?** - The [UTM Parameters](https://support.google.com/analytics/answer/1033863)? It's just for tracking. If you don't have [Google Analytics](https://analytics.google.com/analytics/web/) installed on your fallback domain, don't worry about it. Just leave the fields blank. Nonetheless, if you do use Google analytics, you might wanna consider if it could be useful.
- **Do I need to set the UTM Parameters?** - No, feel free to leave them blank.
- **Can I use this to set UTM Parameters _without_ setting a fallback domain?** - No, that's not what this plugin is for and wouldn't really make much sense.
- **Does this plugin add the UTM Source Parameters to the long URLs redirected by YOURLS?** - No, that's not what this plugin is for. This plugin will only add the UTM Source to links redirected to the fallback domain for which no keyword exists, including the homepage. If what you want is to set UTM parameters on your outgoing links, check out the other [YOURLS plugins](https://github.com/YOURLS/YOURLS/wiki/Plugins) for that.
- **Why would I want to set UTM parameters?** - Basically it's just to let you know how many people are clicking on your fallback domain redirected links. It will distinguish this type of traffic from direct traffic if typed in manually, or from the foreign referrer if the link is placed on another site. In [Google Analytics](https://analytics.google.com/analytics/web/) you'll be able to see that by how many hits your redirect is getting via the utm_source. If the number is low your links aren't being clicked. If it's high, you know that your fallback domain redirect is worth keeping around.
- **What UTM Parameters can I set?** - You can set a UTM Source, UTM Medium and UTM Campaign. If all you want is to know how many people have used your redirected short link, just set a UTM Source and leave the rest blank.
- **Aren't utm_medium and utm_campaign also required?** - They aren't necessary, but they are certainly encouraged. Only utm_source is _truly necessary_. If you feel like the other parameters could provide you insight, use them. If not, either just set a UTM Source or none at all.
- **What if the URL already had UTM parameters?** - If you have set up UTM parameters in the plugin settings, it will delete any UTM parameters the ingoing link already has before adding yours. If you haven't set up any UTM parameters, it will leave the current  UTM parameters untouched.

### Troubleshooting
- **Why doesn't the plugin work?** - This plugin will only work if the plugin is activated in your `/admin/plugins.php` page. It will also not work _unless_ a fallback domain is configured in the plugin settings page (`/admin/plugins.php?page=fallback_url_config`). It will however work regardless of UTM paramters being set or not.
- **Why doesn't the homepage redirect?** - You probably forgot to move the `index.html` file from the plugin folder to the root folder. If that isn't missing, then either the plugin isn't active or the fallback domain hasn't been configured yet.

### Other questions 
- **Are translations available?** - No, only English. But if you are willing to translate it, feel free to request the plugin be made translation-compatible.
- **Is the plugin free?** - Yup, and it always will be.

Versioning
------------
This plugin is maintained under the [Semantic Versioning](http://semver.org/) principles, to the extent possible. Releases are numbered with the following format: `<major>.<minor>.<patch>` and the following guidelines:

- Breaking backward-compatibility bumps the major version (and resets the minor and patch).
- New additions without breaking backward-compatibility bumps the minor version (and resets the patch).
- Bug fixes and misc changes bumps the patch version.

License
------------
[MIT License](../blob/master/LICENSE) - Do whatever you want with it. Just don't try to sue me later. 

Found the plugin useful?
------------
Consider [donating](https://millennialdiyer.com/donate/). I promise that all proceeds from this project will go directly to my vice fund.