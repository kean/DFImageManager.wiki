Caching is crucial in mobile environment. It's hard to implement it properly, especially when you deal with large objects like images. Every application has it's own list of requirements for caching. The general requirements that should fit most of the mobile apps could be:
* There should be means of both in-memory and persistent caching.
* Memory cache should be able to hold as much data as possible while preventing memory warnings (and most certainly crashes).
* There should be a memory cache that stores decompressed images.
* Cache should support revalidation mechanisms. Most notably it should support [caching in HTTP](https://tools.ietf.org/html/rfc7234).
* User should have a fine grained control over revalidation mechanisms.
* User should be able to retrieve images from memory/disk cache without network access and without waiting for other network operations (which could be an issue in many popular libraries that use NSURLConnection).
* User should have an easy way to retrieve cached image, display it and then immediately revalidate it with a server.
* Cache should support offline mode.

Fortunately, starting with iOS 7 `Foundation` framework has everything to fulfill those requirements, specifically `NSURLSession`, `NSURLCache` and `NSCache`.

# References
1. [RFC 7234. HTTP/1.1 Caching](https://tools.ietf.org/html/rfc7234)
2. [URL Loading System Programming Guide. Understanding cache control.](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/URLLoadingSystem/Concepts/CachePolicies.html#//apple_ref/doc/uid/20001843-BAJEAIEE)