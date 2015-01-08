## facebook integration

We are [facebook App](https://developers.facebook.com/apps/110412772419214/) appId =```110412772419214```.
[Facebook demographics](http://chinwag.com/blogs/kat-kardamaki/facebook-value) still seem to be a reasonable match for a UK audience even if it [doesn't reach school-kids](http://mashable.com/2013/08/11/teens-facebook/) [or college students](https://medium.com/backchannel/a-teenagers-view-on-social-media-1df945c09ac6) as much as we'd like.

We use [facebook](https://developers.facebook.com/docs/reference/api/) to
[oAuth users](https://developers.facebook.com/docs/authentication),
[store and retrieve](https://developers.facebook.com/docs/distribution_channels) [[Good Deed]] 
[open-graph](https://developers.facebook.com/docs/opengraph/tutorial/) objects in facebook
and hold [facebook conversations](https://developers.facebook.com/docs/reference/plugins/comments/)
on each [[Good Deed]].
All our [data is stored by facebook](http://developers.facebook.com/docs/opengraph/using-object-api/)
_for free_; we have no desire to maintain a backend of our own when we can benefit from these free
[tools](http://developers.facebook.com/tools/):

* [Moderate Good Deeds](http://developers.facebook.com/tools/object-browser/?viewer_id=110412772419214)
* [Moderate conversations about Good Deeds](http://developers.facebook.com/tools/comments/?id=110412772419214)

### from Javascript

Good [Javascript SDK](https://developers.facebook.com/docs/reference/javascript/) examples:
* [Hello World](https://developers.facebook.com/docs/guides/mobile/web/)
* [Example game](https://developers.facebook.com/docs/tutorials/canvas-games/)
* [Video tour](https://developers.facebooklive.com/videos/59/publishing-open-graph-actions-using-the-javascript-sdk) of [Simon's Food App](/sicross/Simon-s-Food-App)
* [Real-world example](http://gocarshare.com/)
* [Video presentation of the Object API](https://developers.facebooklive.com/videos/340/mobile-devcon-new-york-implementing-open-graph-with-the-object-api)
* [Comprehensive working example](/fbsamples/web-hackbook)


We might use [Backbone.js](http://backbonejs.org/) as our [Model-View-Controller (MVC)](http://todomvc.com/) so all these seem like they could be useful:
- [Tutorial](https://leanpub.com/rapid-prototyping-with-js/read)
- [Intro to backbone worked examples](/timruffles/backbone-ga-class)
- [Backbone.API.Facebook](/backbone-api/facebook)
- [Offline local storage](/ask11/backbone-offline) (because mobiles are not always connected to the Internet)
- [Infinite scrolling lists](/wyuenho/backbone-pageable)
- [bidirectional DOM bindings](/theironcook/Backbone.ModelBinder)
- [Parse](/ParsePlatform/Todo) - one of the best [Backend-as-a-Service](http://www.raywenderlich.com/20482/how-to-choose-the-best-backend-provider-for-your-ios-app-parse-vs-stackmob-vs-appcelerator-cloud-and-more)s

## Alternatives to evaluate

- Maybe we could use [Disqus](http://disqus.com/for-websites/awesome-ux) for our conversations instead?
- [Programmable Web](http://www.programmableweb.com/api/facebook-graph) lists lots of other APIs

![Facebook demographics 2013](http://chinwag.com/files/facebook-infographicedit.png)