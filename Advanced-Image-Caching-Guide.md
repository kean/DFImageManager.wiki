Preliminary: [Image Caching Guide](https://github.com/kean/DFImageManager/wiki/Image-Caching-Guide)

# Memory Cache Revalidation

`DFImageManager` has two separate cache storages (as for URL fetching). The first one is `NSURLCache` for on-disk caching which handles revalidation transparently (via `NSURLSession` classes). The second one is `NSCache` memory storage for decompressed images (instances of `UIImage` class). `NSCache` doesn't have any built-in revalidation techniques, however, it automatically removes cached objects when the cache is full and when the application enters background. For most applications that's all the "revalidation" they need, but there might be cases that require a little more control.

`NSCache` doesn't remove cached objects until the cache is either full or the application enters background. It is possible that the cached object will stay in cache for a very long period of time. However, `DFImageManager` doesn't use just `NSCache` for in-memory caching - it uses `DFImageCache` that adds additional functionality to `NSCache`. One of the `DFImageCache` features is the time-based cached objects expiration. You can set the `expirationAge` property of the `DFImageRequestOptions` to specify the amount of time to elapse before memory-cached images associated with a request are considered to have expired. For example, you might want to revalidate user avatars very frequently, but don't revalidate some static resources at all.

Another thing you can do is remove all cached objects from the memory cache when the user leaves the current screen. That makes all the sense in many situations, chances are those images are not going to be needed on the other screens anyway.

# Custom Revalidation Using `DFCompositeImageFetchOperation`

Here is an example of how you may use `DFCompositeImageFetchOperation` to display cached image ignoring HTTP cache control and then immediately revalidate the image. You might use this behavior for displaying user avatars, for instance.

```objective-c
UIImageView *__weak weakSelf = self;
   
CGSize targetSize = ({
    CGSize size = self.bounds.size;
    CGFloat scale = [UIScreen mainScreen].scale;
    CGSizeMake(size.width * scale, size.height * scale);
});
   
NSURL *avatarURL = [NSURL URLWithString:@"http://...];
   
DFImageRequest *requestForCachedImage = [[DFImageRequest alloc] initWithResource:avatarURL targetSize:targetSize contentMode:DFImageContentModeAspectFill options:({
    DFURLImageRequestOptions *options = [DFURLImageRequestOptions new];
    options.cachePolicy = NSURLRequestReturnCacheDataDontLoad;
    options;
})];
   
DFImageRequest *requestForcingRevalidation = [[DFImageRequest alloc] initWithResource:avatarURL targetSize:targetSize contentMode:DFImageContentModeAspectFill options:({
    DFURLImageRequestOptions *options = [DFURLImageRequestOptions new];
    options.cachePolicy = NSURLRequestReloadIgnoringLocalCacheData;
    options;
})];
   
DFCompositeImageFetchOperation *operation = [DFCompositeImageFetchOperation requestImageForRequests:@[ requestForCachedImage, requestForcingRevalidation ] handler:^(UIImage *image, NSDictionary *info, DFImageRequest *request) {
    weakSelf.image = image;
}];
```

This behavior also works perfectly with `DFImageCache` expiration mechanism which prevents too frequent image revalidation.

For more info on `DFCompositeImageFetchOperation ` and especially the way its completion handler works see `DFCompositeImageFetchOperation ` documentation.