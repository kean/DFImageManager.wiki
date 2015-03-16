#### Caching
* [Is there some additional configuration needed to make the cache persist across app launches?](#cache_q01)

#### GIF
* [I don't want animated GIF support, how do I disable it?](#gif_q01)
* [I don't want automatic animated GIF playback on a specific view, how do I disable it?](#gif_q02)
* [I use `-requestImageForResource:...` method to request a GIF, how do I display it?](#gif_q03)

***

## Caching

##### <a name="cache_q01"></a>Is there some additional configuration needed to make cache persist across app launches?

There is a separate memory cache (`NSCache`) that stores decompressed images while your app is running. And there is a persistent `NSURLCache`, which is controlled entirely on the system framework level by [NSURLSession](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE), DFImageManager doesn't override any of the system behaviors regarding disk caching.

The default image manager initialized `NSURLSession` with `NSURLRequestUseProtocolCachePolicy` which enables HTTP cache policy for HTTP or HTTPS requests. There is no additional configuration required to make cache persist across app launched. However, make sure that HTTP caching is implemented properly by your server.

HTTP caching is a universal standard that should be adapted in any possible case. However, if you don't have control over the sever with misconfigured HTTP caching you can force `NSURLSession` to always use cached results, regardless of age or expiration date. To do that you need to initialize `NSURLSession` with `NSURLRequestReturnCacheDataElseLoad` request policy:

```objective-c
NSURLSessionConfiguration *configuration = /* Your configuration, can be copied from DFImageManager+DefaultManager.m */
configuration.requestCachePolicy = NSURLRequestReturnCacheDataElseLoad;

DFURLImageFetcher *fetcher = [[DFURLImageFetcher alloc] initWithSessionConfiguration:configuration];
DFImageManager *imageManager = [[DFImageManager alloc] initWithConfiguration:[DFImageManagerConfiguration configurationWithFetcher:fetcher processor:[DFImageProcessor new] cache:[DFImageCache new]]];

[DFImageManager addSharedManager:imageManager];
```

**References**

1. [Original Question](https://github.com/kean/DFImageManager/issues/8)
2. [RFC 7234. HTTP/1.1 Caching](https://tools.ietf.org/html/rfc7234)
3. [URL Loading System Programming Guide. Understanding cache control.](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE)
4. [When NSURLSession caches responses](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSessionDataDelegate_protocol/index.html#//apple_ref/occ/intfm/NSURLSessionDataDelegate/URLSession:dataTask:willCacheResponse:completionHandler:)
5. Beginners HTTP caching [guide #1](http://betterexplained.com/articles/how-to-optimize-your-site-with-http-caching/) and beginners HTTP caching [guide #2](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching?hl=en).

## GIF

##### <a name="gif_q01"></a>I don't want animated GIF support, how do I disable it?

Animated GIF support in `DFImageManager` is implemented as a [subspec](http://guides.cocoapods.org/syntax/podspec.html#subspec), which is installed by default. Modify your Podfile to include only `Core` subspec:

```ruby
pod 'DFImageManager/Core'
```

##### <a name="gif_q02"></a>I don't want automatic animated GIF playback on a specific view, how do I disable it?

The `DFImageManager` automatically starts GIF playback on `DFImageView`. To disable automatic playback use a `allowsGIFPlayback` property:

```objective-c
DFImageView *imageView = ...;
imageView.allowsGIFPlayback = NO;
```

##### <a name="gif_q03"></a>I use `-requestImageForResource:...` method to request a GIF, how do I display it?

The `DFImageManager` will give you an instance of `DFAnimatedImage : UIImage` class for an image when request is complete. The `DFAnimatedImage` object represents a poster image for the underlying animated image. It is a regular `UIImage` that doesn't override any of the native `UIImage` behaviors and it can be used anywhere where a regular `UIImage` can be used.

The underlying animated image is an instance of`FLAnimatedImage : NSObject` class that can be used for GIF playback in the `FLAnimatedImageView : UIImageView` object. To start playback set the `animatedImage` property of `FLAnimatedImageView`. For more info on `FLAnimatedImage` see [FLAnimatedImage](https://github.com/Flipboard/FLAnimatedImage) library.

The `DFImageView` class is a subclass of `FLAnimatedImageView` (only when `GIF` subspec is installed) and can also be used for GIF playback. The `DFImageView` doesn't override any of the `FLAnimatedImageView` methods so should get the same experience as when using the `FLAnimatedImageView` class directly. The only addition is a new `- (void)displayImage:(UIImage *)image` method that supports `DFAnimatedImage` objects and will automatically start GIF playback when passed an object of that class.