# What is preheating

**Preheating** is one of the most efficient ways to improve user experience for apps that display collections of images. Preheating is a way to anticipate user actions and fetch images that might soon appear on the display and store them in persistent and/or memory caches. 

In order to efficiently preheat images the application should be able to:
 1. Determine which images to preheat and when to stop preheating them
 2. Manage preheat operations priorities so that they do not interfere with images on the screen
 3. Reuse existing operations whenever possible
 4. Carefully manage system resources to keep as many images in caches as possible while preventing memory warnings

Fortunately, `DFImageManager` provides everything to do just that.

# Preheating for collection views

The most common way to display collections of images in iOS is a `UICollectionView` with a `UICollectionViewFlowLayout` or it's subclasses. The first step of preheating is to determine which images to preheat and when to stop preheating them. That's where `DFCollectionViewPreheatingController` comes into play.

Collection view has a viewport (portion of the content that is visible on the screen) and two scroll directions (vertical and horizontal). In order to determine which images to preheat the `DFCollectionViewPreheatingController` calculates a preheat window (`CGRect`) 

// TODO: Complete page!

# Preheating in `DFImageManager`

`<DFImageManager>` protocol provides a set of self-explanatory methods for image preheating:
```objective-c
- (void)startPreheatingImagesForRequests:(NSArray /* DFImageRequest */ *)requests;
- (void)stopPreheatingImagesForRequests:(NSArray /* DFImageRequest */ *)requests;
- (void)stopPreheatingImageForAllAssets;
```

When the application starts preheating images the image manager creates and runs low-priority operations which can be reused later when the application explicitly requests those images. The application is responsible for providing the same requests when preheating and when actually requesting the images or else the preheating might be either partially effective or not effective at all.

Cache implementation is crucial for preheating. In order to manage caches effectively 'DFImageManager' embodies two separate cache layers. The first cache layer is a common in-memory cache for decompressed, resized, cropped (and whatever the application demands) images. The second cache layer is a persistent and/or in-memory cache used by specific image fetchers - like NSURLCache for `DFURLImageFetcher`. The goal of preheating is to effectively warm-up those caches.