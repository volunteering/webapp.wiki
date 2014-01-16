## Approach
- Write only [HTML5](/h5bp/html5-boilerplate), [CSS and Javascript](http://vanillawebdiet.com/#foundation).
- [Write fast, memory-efficient](http://coding.smashingmagazine.com/2012/11/05/writing-fast-memory-efficient-javascript/), [first-class Javascript](/airbnb/javascript).
- [Lint your code frequently](http://www.jshint.com/).
- Offline use localstorage (and JSON for non-string objects) to cache recent content. Or [Lawnchair](http://brian.io/lawnchair/) works on more platforms?
- Use [mobile web best practices](http://mobilewebbestpractices.com/) and [Mobile-first design](http://speckyboy.com/2013/09/11/responsive-design-is-not-about-screen-sizes-any-more/).
- [xui](http://xuijs.com/) or [zepto](http://zeptojs.com/) are *noticeably faster* than [jQuery](http://jquery.org/) + [Underscore](http://underscorejs.org/) + [Backbone](http://backbonejs.org/). [Bootstrap](http://twitter.github.io/bootstrap/) is also too heavy for mobiles.
- What about using [AngularJS](http://angularjs.org/)?
- Try out [Appery](http://appery.io/appbuilder/) and [Intel XDK](http://www.html5dev-software.intel.com/).
- Try [Six](/matthewrobb/six) as well. And [Ratchet](http://maker.github.io/ratchet/#gettingStarted). Also [moobile](http://moobilejs.com/).
- See [Component package manager](/component/component) & watch their screencasts.

## Targets
- Desktop browsers as
  - a website
  - a Facebook canvas (or page tab) (that [awkwardly is always requested as a POST](http://facebook.stackoverflow.com/questions/10588267/facebook-app-within-canvas-facebook-treats-gets-as-posts))
- iOS 4.3+, Android, BlackBerry 7 & Windows Phone/RT tablet & phone browsers (with a manifest to ensure optimal caching)
- [PhoneGap](http://build.phonegap.com/) [WebView](http://maxogden.com/building-webview-applications.html)
- [Remote debug console for mobile testing](http://jsconsole.com/)
- http://caniuse.com/#feat=json