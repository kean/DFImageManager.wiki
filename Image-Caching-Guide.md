Caching is crucial in mobile environment. It's hard to implement it properly, especially when you deal with large objects like images. Every application has it's own requirements for caching. The general list of the requirements might look like this:
* There should be means of both in-memory and persistent caching.
* Memory cache should be able to hold as much data as possible while preventing memory warnings (and most certainly app termination).
* There should be a memory cache that stores decompressed images for current screen.
* Cache should support revalidation mechanisms. Most notably it should support [caching in HTTP](https://tools.ietf.org/html/rfc7234) which is quite complex.
* User should be able to retrieve images from memory/disk cache without network access and without waiting for currently executing network operations (which could be an issue in many older popular libraries that use `NSURLConnection`).
* User should have an easy way to retrieve cached images even if there must be validated before serving, display them and only after that revalidate them.
* Cache should support offline mode.

Fortunately, starting with iOS 7 `Foundation` has everything to fulfill those requirements, specifically `NSURLSession`, `NSURLCache` and `NSCache`.

# Image caching and `NSURLCache`

"The NSURLCache class implements the caching of responses to URL load requests by mapping NSURLRequest objects to NSCachedURLResponse objects. It provides a composite in-memory and on-disk cache." NSURLCache fits perfectly in URL loading system and our requirements:
* It has a persistent storage that is managed by the system.
* It stores `NSURLResponse` alongside with data which means that is has all the information required by protocol cache policy.
* `NSURLCache` and `NSCachedURLResponse` are used automatically by URL loading system including `NSURLSession` and `NSURLProtocol`.
* `NSURLProtocol` subclasses implement protocol cache policies.

The downside is that in-memory cache is not particularly useful because it stores NSCachedURLResponse and we need to have a memory cache somewhere that stores decompressed images.

# Image caching and `NSCache`

`NSCache` is a in-memory cache that is perfect for storing decompressed images. 

Starting iOS 7 NSCache no longer auto-remove objects that is stores. Users need to make sure that you use reasonable total cost limit or count limit, or else NSCache won't be able to evict memory properly.

We need to store `UIImage` objects into `NSCache`. The obvious cost is the size of the object in bytes. The total cost limit may be computed as a proportion of the available memory.
```objective-c
NSProcessInfo *info = [NSProcessInfo processInfo];
CGFloat ratio = info.physicalMemory <= (1024 * 1024 * 512 /* 512 Mb */) ? 0.12 : 0.20;
NSUInteger totalCostLimit = (NSUInteger)MAX(1024 * 1024 * 50 /* 50 Mb */, info.physicalMemory * ratio);
```
The next step is to compute the cost of the `UIImage` object. Most of the space taken by `UIImage` is of course an image bitmap. The cost of the image may be computed as a bitmap size.
```objective-c
CGImageRef imageRef = image.CGImage;
NSUInteger bytesPerPixel = CGImageGetBitsPerPixel(imageRef) / 8;
NSUInteger cost = (CGImageGetWidth(imageRef) * CGImageGetHeight(imageRef) * bytesPerPixel);
```

This configuration will provide arguably the best `NSCache` performance. Memory cache will be able to store a lot of images while still being under the memory limit. However, you can't control the amount of memory usage in the other parts of your application. So in case the application receives a memory warning it should immediately dispose all the decompressed images which are easily reconstructable.

# Image caching and `NSURLSession`

`NSURLSession` is a huge improvement for the Foundation URL loading system. It's main advantages over 'NSURLConnection` are:
* The ability to provide per session cache, cache policy, request options and other parameters rather than sharing them across the app.
* The application no longer have to provide it's own ways of limiting a number of connections per host/application. You can now simply set `HTTPMaximumConnectionsPerHost` property of the `NSURLSessionConfiguration`.
* What even better is that the `HTTPMaximumConnectionsPerHost` property only limits the number of HTTP connections (obviously) and not number of concurrent session tasks (`NSURLSessionTask`). Which means that if there is a cached response in `NSURLCache` and the protocol cache policy states that it can be served to the application without validation it would be served immediately, no matter how many HTTP connections are opened to the server.

# References
1. [RFC 7234. HTTP/1.1 Caching](https://tools.ietf.org/html/rfc7234)
2. [URL Loading System Programming Guide. Understanding cache control.](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE)