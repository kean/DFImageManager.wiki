Caching is crucial in mobile environment. Many third-party libraries are trying to reinvent caching. `DFImageManager` is different because instead of reinventing a caching methodology it relies on HTTP cache as defined in [HTTP specification](https://tools.ietf.org/html/rfc7234) and an excellent caching implementation provided by Foundation URL Loading System. If you are trying to implement your own HTTP caching methodology you are probably doing it wrong.

# Image Caching and `NSURLCache`

_The NSURLCache class implements the caching of responses to URL load requests by mapping NSURLRequest objects to NSCachedURLResponse objects. It provides a composite in-memory and on-disk cache._ NSURLCache fits perfectly in URL loading system and has everything for a proper caching:
* It has a persistent storage that is managed by the system
* It stores metadata (`NSURLResponse`) alongside response data
* `NSURLCache` is used automatically by URL loading system, including `NSURLSession` family of classes and `NSURLProtocol` subclasses that implement protocol-specific cache policies, including HTTP caching
* `NSURLSession` handles revalidation transparently by returning (for HTTP) cached data and response with an original status code (users never see the status code 304 - not modified, it's handled transparently by the session). 

According to the [Apple documentation](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSURLSessionDataDelegate_protocol/index.html#//apple_ref/occ/intfm/NSURLSessionDataDelegate/URLSession:dataTask:willCacheResponse:completionHandler:), as a rule, responses are cached only when all of the following are true:
- The request is for an HTTP or HTTPS URL (or your own custom networking protocol that supports caching).
- The request was successful (with a status code in the 200–299 range).
- The provided response came from the server, rather than out of the cache.
- The session configuration’s cache policy allows caching.
- The provided `NSURLRequest` object's cache policy (if applicable) allows caching.
- The cache-related headers in the server’s response (if present) allow caching.
- The response size is small enough to reasonably fit within the cache. (For example, if you provide a disk cache, the response must be no larger than about 5% of the disk cache size.)

Make sure to follow those rules!

The downside of `NSURLCache` is that its in-memory cache is not very useful because it stores instances of `NSCachedURLResponse` class and we need to have a memory cache somewhere that stores decompressed images that are prepared for immediate display. We also might want to create different versions of originally received images by resizing them (and adjusting them if other ways). Those processed images should be stores in memory cache too.

# Image Caching and `NSCache`

`NSCache` is a `Foundation` class that provides in-memory caching. `DFImageManager` uses instance of `NSCache` class to store decompressed images.

Starting with iOS 7 `NSCache` will no longer remove cached objects automatically unless you explicitly set either its `totalCostLimit` or `countLimit`. The total cost limit is more flexible than the count limit. However, it also requires clients to provide a reasonable cost with which to associate the cached objects, or else `NSCache` won't be able to remove cached objects properly.

The obvious total cost limit is the number of bytes in memory that are available for caching. The total cost limit may be computed as a proportion of available memory:
```objective-c
NSProcessInfo *info = [NSProcessInfo processInfo];
CGFloat ratio = info.physicalMemory <= (1024 * 1024 * 512 /* 512 Mb */) ? 0.12 : 0.20;
NSUInteger totalCostLimit = (NSUInteger)MAX(1024 * 1024 * 50 /* 50 Mb */, info.physicalMemory * ratio);
```
However, it's hard to compute the actual cost for the `UIImage` object. Most of the space taken by `UIImage` is a bitmap. So the cost can be computed as a size of a bitmap:
```objective-c
CGImageRef imageRef = image.CGImage;
NSUInteger bytesPerPixel = CGImageGetBitsPerPixel(imageRef) / 8;
NSUInteger cost = CGImageGetWidth(imageRef) * CGImageGetHeight(imageRef) * bytesPerPixel;
```

This configuration will provide arguably the best `NSCache` performance. Memory cache will hold a lot of images while still being under the certain limit. However, it's hard to control the amount of memory usage in other parts of your application. When you receive a memory warning you should immediately dispose of all the decompressed images.

The downside of a separate memory cache is that it doesn't have revalidation mechanisms. It's fine for most use cases, because `NSCache` evicts objects very frequently. Apart from cost-based eviction policy `NSCache` will also automatically remove all the cached objects when the application enters background. For more info on how [DFImageManager](https://github.com/kean/DFImageManager) controls memory cache revalidation see [an advanced guide](https://github.com/kean/DFImageManager/wiki/Advanced-Image-Caching-Guide#memory-cache-revalidation).

# Image Caching and `NSURLSession`

`NSURLSession` is a huge improvement for the Foundation URL loading system. It's main advantages over 'NSURLConnection` considering image fetching/caching are:
* The ability to provide per session cache, cache policy, request options and other parameters rather than sharing them across the app.
* The application no longer have to provide its own way of limiting a number of concurrent connections. You can now simply set `HTTPMaximumConnectionsPerHost` property of the `NSURLSessionConfiguration`. The `HTTPMaximumConnectionsPerHost` property only limits the number of HTTP connections and not the number of concurrent session tasks (`NSURLSessionTask`). Given that, if there is a cached response in `NSURLCache` and the protocol cache policy states that it can be served to the application without validation it would be served immediately, no matter how many HTTP connections are opened to the server.

# References
1. [RFC 7234. HTTP/1.1 Caching](https://tools.ietf.org/html/rfc7234)
2. [URL Loading System Programming Guide. Understanding cache control.](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE)
3. Beginners HTTP caching [guide #1](http://betterexplained.com/articles/how-to-optimize-your-site-with-http-caching/) and beginners HTTP caching [guide #2](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/http-caching?hl=en).