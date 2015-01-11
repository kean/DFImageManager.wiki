# What is preheating

**Preheating** is one of the most efficient ways to improve user experience in apps that display collections of images. Preheating is a way to anticipate user actions and fetch images that might soon appear on the display. Fetched items are stored in persistent and/or memory caches. 

In order to efficiently preheat images the application should:
 1. Determine which images to preheat and when to stop preheating them
 2. Manage preheat operations priorities so that they do not interfere with operations for images on the screen
 3. Reuse existing operations whenever possible
 4. Carefully manage system resources to keep as many images in caches as possible

Fortunately, `DFImageManager` provides everything to do just that.

# Preheating and collection views

The most common way to display collections of images in iOS is a `UICollectionView` with a `UICollectionViewFlowLayout`. The first step is to determine which images in a collection view to preheat and when to stop preheating them. That's where `DFCollectionViewPreheatController` comes into play.

Collection view has a viewport (portion of the content that is visible on the screen) and two scroll directions (vertical and horizontal). In order to determine which images to preheat the `DFCollectionViewPreheatController` calculates a preheat window (`CGRect`) which is marginally larger than the viewport. It then asks collection view layout for the index paths of items in the preheat window.

<img src="https://raw.githubusercontent.com/kean/DFImageManager/master/Wiki/Resources/preheat_window.png" width="200">

Preheat window gets updated when the user scrolls the content. Its only necessary to update preheat window if the change in content offset is significant. Whenever preheat window changes the preheat controller tells its delegate about the change and provides two arrays of index paths (for items that were added and removed from preheat window). The delegate is supposed to start preheating images for items at added index paths and stop preheating images for removed items.

# Preheating in `DFImageManager`

`<DFImageManager>` protocol provides a set of self-explanatory methods for image preheating:
```objective-c
- (void)startPreheatingImagesForRequests:(NSArray /* DFImageRequest */ *)requests;
- (void)stopPreheatingImagesForRequests:(NSArray /* DFImageRequest */ *)requests;
- (void)stopPreheatingImageForAllRequests;
```

When the application starts preheating images the image manager creates and runs low-priority operations which can be reused later when the application explicitly requests those images. The application is responsible for providing the same requests when preheating and when actually requesting the images or else the preheating might be either partially effective or not effective at all.

Cache implementation is crucial for preheating. In order to manage caches effectively 'DFImageManager' embodies two separate cache layers. The first cache layer is a common in-memory cache for decompressed, resized, cropped (and whatever the application demands) images. The second cache layer is a persistent and/or in-memory cache used by specific image fetchers - like NSURLCache for `DFURLImageFetcher`. The goal of preheating is to effectively warm-up those caches.

# Preheating example

Here is an example of how you might implement preheating in you application using `DFImageManager`. There is more to preheating that's described in this guide so make sure to read the documentation.

```objective-c
@interface YourViewController () <DFCollectionViewPreheatingControllerDelegate>

@end

@implementation YourViewController {
    DFCollectionViewPreheatingController *_preheatingController;
}

- (void)viewDidAppear:(BOOL)animated {
    [super viewDidAppear:animated];
    
    _preheatingController = [[DFCollectionViewPreheatingController alloc] initWithCollectionView:self.collectionView];
    _preheatingController.delegate = self;
    [_preheatingController updatePreheatRect];
}

- (void)viewDidDisappear:(BOOL)animated {
    [super viewDidDisappear:animated];
    
    // Preheat controller will tell delegate that all items were removed from preheat window
    [_preheatingController resetPreheatRect];
    _preheatingController = nil;
}

#pragma mark - <DFCollectionViewPreheatControllerDelegate>

- (void)collectionViewPreheatingController:(DFCollectionViewPreheatController *)controller 
        didUpdatePreheatRectWithAddedIndexPaths:(NSArray *)addedIndexPaths 
        removedIndexPaths:(NSArray *)removedIndexPaths {
    // All you need to do is to make sure that use the same requests for currently displayed cells,
    // or else preheating might not be effective
    NSArray *requestsForAddedItems = [self _imageRequestsForItemsAtIndexPaths:addedIndexPaths];
    [[DFImageManager sharedManager] startPreheatingImagesForRequests:requestsForAddedItems];
    
    NSArray *requestsForRemovedItems = [self _imageRequestsForItemsAtIndexPaths:removedIndexPaths];
    [[DFImageManager sharedManager] stopPreheatingImagesForRequests:requestsForRemovedItems];

- (NSArray /* DFImageRequest */ *)_imageRequestsForItemsAtIndexPaths:(NSArray *)indexPaths {
    return @[ /* Your requests */ ];
}
```