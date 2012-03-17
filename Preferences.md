# Preferences

There are some settings in the prefrences.

## Compass

![Preference - Compass](assets/preference-compass.png)

**Preferred Syntax**: Sass has two kinds of syntaxes: SCSS(.scss) and indented syntax(.sass). Fire.app support both syntaxes, but you can choose which kind of syntax you want when it generates files from templates.

**Compass Version**: Fire.app always use [the latest stable release of Compass](http://compass-style.org/CHANGELOG/) by default. If you want to use other Sass/Compass versions, or use RubyGems to mange Compass extensions manually, you should use "Custom" option. **WARNING: It is for advanced users only.** Please also check [[Use Compass Extensions]] section.

## Notification

![Preference - Notification](assets/preference-notification.png)

Fire.app supports [Growl](http://growl.info/), and you can decide which types of notifications you want. Fire.app can also generate log file for debugging purpose.

## Services

![Preference - Services](assets/preference-services.png)

**Enable Web Server**: If you have enabled this option, Fire.app will start a tiny web server (WEBrick) from your project path. You can open `http://localhost:24680` in your browser, and check your design instantly. 

**Enable livereload**: Fire.app has builtin livereload support, so you can stop refreshing your browser manually. You have to install browser extensions to make it works. If you have enabled both web server and livereload, you can even use [livereload-js](https://github.com/livereload/livereload-js) feature. BTW, you should definitely check [LiveReload 2](http://livereload.com/).

* [Browser extensions from LiveReload](http://help.livereload.com/kb/general-use/browser-extensions)
* Older version:
  * Safari: [Download LiveReload 1.6.2 extension](https://github.com/downloads/mockko/livereload/LiveReload-1.6.2.safariextz). Double-click it and confirm installation.
  * [Chrome](https://chrome.google.com/extensions/detail/jnihajbhpnppcggbcgedagnkighmdlei)
  * [Firefox](https://addons.mozilla.org/zh-TW/firefox/addon/livereload/)


## History

![Preference - History](assets/preference-history.png)

Someone needs to clean up history list for privacy issue, so we made it…
