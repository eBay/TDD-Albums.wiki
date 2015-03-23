All of our work has been at the model level. We're ready to build our first view. We will build a custom `UITableViewCell` subclass to display a `TDD_Album` instance. Create a new Objective-C library class named `TDD_TableViewCell`. Create a new Swift test case class named `TableViewCellTestCase`. We will use a protocol to define the form our albums must follow.

> From the perspective of our cell, every album is immutable. We'll define a protocol for album objects to follow that makes this explicit. Try not to give your classes more power than they need.

`TDD_TableViewCell.h`
```
@import UIKit;

#import "TDD_Album.h"
#import "TDD_NetworkImageOperation.h"

@protocol TDD_TableViewCell_AlbumType <NSObject>

@property (nonatomic, readonly) NSString *artist;
@property (nonatomic, readonly) NSString *image;
@property (nonatomic, readonly) NSString *name;

@end

@interface TDD_TableViewCell: UITableViewCell

@property (nonatomic, strong) id <TDD_TableViewCell_AlbumType> album;

@end
```

Let's create two different test-double classes that conform to this protocol.

`TableViewCellTestCase.swift`
```
import XCTest

final class TableViewCell_BeachBoysAlbumTestDouble: NSObject, TDD_TableViewCell_AlbumType {
    
    let artist = "Beach Boys"
    
    let image = "http://localhost/pet-sounds.jpeg"
    
    let name = "Pet Sounds"
    
}

final class TableViewCell_BeatlesAlbumTestDouble: NSObject, TDD_TableViewCell_AlbumType {
    
    let artist = "Beatles"
    
    let image = "http://localhost/rubber-soul.jpeg"
    
    let name = "Rubber Soul"
    
}
```

We want the artist name to be displayed as the title of the cell. We want the album name to be displayed as the subtitle. We want the image to remain `nil` for now. Let's write a series of tests to define this behavior. Cells are frequently reused by Cocoa. We should test to prove that every cell can display a new album if it is asked to.

`TableViewCellTestCase.swift`
```
final class TableViewCellTestCase: XCTestCase {
    
    lazy var beachBoys = TableViewCell_BeachBoysAlbumTestDouble()
    
    lazy var beatles = TableViewCell_BeatlesAlbumTestDouble()
    
    lazy var cell = TDD_TableViewCell(style: UITableViewCellStyle.Subtitle, reuseIdentifier: nil)
    
}

extension TableViewCellTestCase {

    func assertAlbumBeachBoys() {
        
        self.assertCell(self.beachBoys)
        
    }
    
    func assertAlbumBeatles() {
        
        self.assertCell(self.beatles)
        
    }
    
    func assertCell(album: TDD_TableViewCell_AlbumType) {
        
        self.cell.album = album
        
        XCTAssert(self.cell.textLabel!.text == album.artist)
        
        XCTAssert(self.cell.detailTextLabel!.text == album.name)
        
        XCTAssert(self.cell.imageView!.image == nil)
        
    }
    
    func testAlbum() {
        
        self.assertAlbumBeachBoys()
        
        self.assertAlbumBeatles()
        
    }
    
}
```

Command-U. Test fails. Let's write an implementation.

`TDD_TableViewCell.m`
```
#import "TDD_Shared.h"
#import "TDD_TableViewCell.h"

@implementation TDD_TableViewCell

- (void)reloadAlbum {
    
    [[self textLabel] setText: [[self album] artist]];
    
    [[self detailTextLabel] setText: [[self album] name]];
    
}

- (void)setAlbum:(id <TDD_TableViewCell_AlbumType>)album {
    
    TDD_PropertySetter((self->_album), album, {
        
        
        
    }, {
        
        [self reloadAlbum];
        
    });
    
}

@end
```

Command-U. Tests pass. Our next challenge is to test that our cell class is requesting an image when we give it a valid album. Our production cell will make use of `TDD_NetworkImageOperation`. Let's make a test-double class we will use for testing. Start with a protocol.

`TDD_TableViewCell.h`
```
@protocol TDD_TableViewCell_ImageOperationType <NSObject>

+ (id <TDD_TableViewCell_ImageOperationType>)alloc;

- (void)cancel;
- (id <TDD_TableViewCell_ImageOperationType>)init;
- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkImageOperation_CompletionHandler)completionHandler;

@end

@interface TDD_TableViewCell (Class)

+ (Class <TDD_TableViewCell_ImageOperationType>)imageOperationClass;

@end
```

Write a failing test.

`TableViewCellTestCase.swift`
```
extension TableViewCellTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_TableViewCell.imageOperationClass()! === TDD_NetworkImageOperation.self)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_TableViewCell.m`
```
@implementation TDD_TableViewCell (Class)

+ (Class <TDD_TableViewCell_ImageOperationType>)imageOperationClass {
    
    return [TDD_NetworkImageOperation class];
    
}

@end
```

Command-U. Test passes. Let's build the test-double class.

`TableViewCellTestCase.swift`
```
var TableViewCell_ImageOperationTestDouble_Self: TableViewCell_ImageOperationTestDouble?

final class TableViewCell_ImageOperationTestDouble: NSObject, TDD_TableViewCell_ImageOperationType {
    
    override init() {
        
        super.init()
        
        TableViewCell_ImageOperationTestDouble_Self = self
        
    }
    
    var didCancel = false
    
    var completionHandler: TDD_NetworkImageOperation_CompletionHandler?
    
    var request: NSURLRequest?
    
    func cancel() {
        
        self.didCancel = true
        
    }
    
    func startWithRequest(request: NSURLRequest, completionHandler: TDD_NetworkImageOperation_CompletionHandler) {
        
        self.request = request
        
        self.completionHandler = completionHandler
        
    }
    
}

final class TableViewCellTestDouble: TDD_TableViewCell {
    
    override class func imageOperationClass() -> AnyClass {
        
        return TableViewCell_ImageOperationTestDouble.self
        
    }
    
}
```

Let's begin by testing that cells are starting image operations for valid album objects.

`TableViewCellTestCase.swift`
```
final class TableViewCellTestCase: XCTestCase {
    
    lazy var beachBoys = TableViewCell_BeachBoysAlbumTestDouble()
    
    lazy var beatles = TableViewCell_BeatlesAlbumTestDouble()
    
    lazy var cell = TableViewCellTestDouble(style: UITableViewCellStyle.Subtitle, reuseIdentifier: nil)
    
    override func tearDown() {
        
        TableViewCell_ImageOperationTestDouble_Self = nil
        
    }
    
}

extension TableViewCellTestCase {
    
    func assertAlbumBeachBoys() {
        
        self.assertCell(self.beachBoys)
        
        self.assertOperation(self.beachBoys)
        
    }
    
    func assertAlbumBeatles() {
        
        self.assertCell(self.beatles)
        
        self.assertOperation(self.beatles)
        
    }
    
    func assertOperation(album: TDD_TableViewCell_AlbumType) {
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.URL!.absoluteString == album.image)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.cachePolicy == NSURLRequestCachePolicy.UseProtocolCachePolicy)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.timeoutInterval == 60.0)
        
    }
    
}
```

Command-U. Test crashes. Let's work on making this pass.

`TDD_TableViewCell.m`
```
@implementation TDD_TableViewCell

- (id <TDD_TableViewCell_ImageOperationType>)imageOperation {
    
    return [[[[self class] imageOperationClass] alloc] init];
    
}

- (void)reloadAlbum {
    
    [[self textLabel] setText: [[self album] artist]];
    
    [[self detailTextLabel] setText: [[self album] name]];
    
    [self reloadImage];
    
}

- (void)reloadImage {
    
    [[self imageOperation] startWithRequest: [self request] completionHandler: 0];
    
}

- (NSURLRequest *)request {
    
    NSURL *url = [[NSURL alloc] initWithString: [[self album] image]];
    
    return [[NSURLRequest alloc] initWithURL: url];
    
}

@end
```

Command-U. Tests pass. Let's test for what happens when an image comes back from the network. We want that image to be set as the image of the cell.

`TableViewCellTestCase.swift`
```
final class TableViewCellTestCase: XCTestCase {
    
    lazy var beachBoys = TableViewCell_BeachBoysAlbumTestDouble()
    
    lazy var beatles = TableViewCell_BeatlesAlbumTestDouble()
    
    lazy var cell = TableViewCellTestDouble(style: UITableViewCellStyle.Subtitle, reuseIdentifier: nil)
    
    lazy var image = UIImage()
    
    override func tearDown() {
        
        TableViewCell_ImageOperationTestDouble_Self = nil
        
    }
    
}

extension TableViewCellTestCase {
    
    func assertOperation(album: TDD_TableViewCell_AlbumType) {
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.URL!.absoluteString == album.image)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.cachePolicy == NSURLRequestCachePolicy.UseProtocolCachePolicy)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.timeoutInterval == 60.0)
        
        TableViewCell_ImageOperationTestDouble_Self!.completionHandler!(self.image, nil)
        
        XCTAssert(self.cell.imageView!.image! === self.image)
        
    }
    
}
```

Command-U. Test crashes. Let's implement a completion handler.

`TDD_TableViewCell.m`
```
- (void)reloadImage {
    
    TDD_TableViewCell *__weak weakSelf = self;
    
    [[self imageOperation] startWithRequest: [self request] completionHandler: ^void (id image, NSError *error) {
        
        [[weakSelf imageView] setImage: image];
        
    }];
    
}
```

Command-U. Our new test passes. An old test fails. Fetching an image from the network will be an asynchronous task in our production application. We want our cell to set its image to `nil` when a new album is set and the image operation is starting. Let's work on that implementation.

`TDD_TableViewCell.m`
```
- (void)reloadImage {
    
    [[self imageView] setImage: 0];
    
    TDD_TableViewCell *__weak weakSelf = self;
    
    [[self imageOperation] startWithRequest: [self request] completionHandler: ^void (id image, NSError *error) {
        
        [[weakSelf imageView] setImage: image];
        
    }];
    
}
```

Command-U. Tests pass. There is one more scenario we need to test for. We want to define what happens when an album with `nil` properties is passed to our cell. Let's define this with tests.

`TableViewCellTestCase.swift`
```
final class TableViewCell_BlankAlbumTestDouble: NSObject, TDD_TableViewCell_AlbumType {
    
    var artist: String?
    
    var image: String?
    
    var name: String?
    
}

final class TableViewCellTestCase: XCTestCase {
    
    lazy var beachBoys = TableViewCell_BeachBoysAlbumTestDouble()
    
    lazy var beatles = TableViewCell_BeatlesAlbumTestDouble()
    
    lazy var blank = TableViewCell_BlankAlbumTestDouble()
    
    lazy var cell = TableViewCellTestDouble(style: UITableViewCellStyle.Subtitle, reuseIdentifier: nil)
    
    lazy var image = UIImage()
    
    override func tearDown() {
        
        TableViewCell_ImageOperationTestDouble_Self = nil
        
    }
    
}

extension TableViewCellTestCase {
    
    func assertAlbumBlank() {
        
        self.assertCell(self.blank)
        
    }
    
    func testAlbum() {
        
        self.assertAlbumBeachBoys()
        
        self.assertAlbumBeatles()
        
        self.assertAlbumBlank()
        
    }
    
}
```

Command-U. Test crashes. It looks like this comes from creating an `NSURL` with a `nil` string. Let's fix our implementation to stop this from happening.

`TDD_TableViewCell.m`
```
- (void)reloadImage {
    
    [[self imageView] setImage: 0];
    
    if ([[self album] image]) {
        
        TDD_TableViewCell *__weak weakSelf = self;
        
        [[self imageOperation] startWithRequest: [self request] completionHandler: ^void (id image, NSError *error) {
            
            [[weakSelf imageView] setImage: image];
            
        }];
        
    }
    
}
```

Command-U. Tests pass. Suppose that our cell starts to download the image for one album and we set a new album before the image operation completes. We want the first album to stop downloading. Let's define that behavior. `TDD_NetworkImageOperation` is built on top of `TDD_NetworkTask`. We already tested that `TDD_NetworkTask` cancels previous downloads when a new request is passed to `startWithRequest:completionHandler:`. We just need to test for the case when an album with `nil` properties is passed to our cell.

`TableViewCellTestCase.swift`
```
func assertAlbumBlank() {
    
    self.assertCell(self.blank)
    
    XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.didCancel)
    
}
```

Command-U. Test fails. Let's work on the implementation.

`TDD_TableViewCell.m`
```
- (void)reloadImage {
    
    [[self imageView] setImage: 0];
    
    if ([[self album] image]) {
        
        TDD_TableViewCell *__weak weakSelf = self;
        
        [[self imageOperation] startWithRequest: [self request] completionHandler: ^void (id image, NSError *error) {
            
            [[weakSelf imageView] setImage: image];
            
        }];
        
    } else {
        
        [[self imageOperation] cancel];
        
    }
    
}
```

Command-U. Tests pass. A closer look at our test shows us that we might need a little more work to prove that the operation being cancelled is the same operation that was started by the previous album. Here's what the new test looks like.

> We've been down this road before. TDD is not very productive if we are not testing for the correct thing. Experience will be your guide. You might also consider pair-programming or submitting your work for a code-review. Another set of eyes on your tests can help you find the traps that are out there.

`TableViewCellTestCase.swift`
```
func assertAlbumBlank() {
    
    let imageOperation = TableViewCell_ImageOperationTestDouble_Self!
    
    self.assertCell(self.blank)
    
    XCTAssert(imageOperation.didCancel)
    
}
```

Command-U. Test fails. It looks like our implementation is not completely correct. Let's define an instance variable to keep a reference to the image operation.

`TDD_TableViewCell.m`
```
@interface TDD_TableViewCell ()

@property (nonatomic, strong) id <TDD_TableViewCell_ImageOperationType> imageOperation;

@end

@implementation TDD_TableViewCell

@synthesize imageOperation = _imageOperation;

- (id <TDD_TableViewCell_ImageOperationType>)imageOperation {

    return TDD_LazyPropertyWithClass((self->_imageOperation), [[self class] imageOperationClass]);

}

@end
```

Command-U. Tests pass. One more optimization would be to prove that passing an album with no defined image to a new cell does not create a new image operation. Let's write the test.

`TableViewCellTestCase.swift`
```
extension TableViewCellTestCase {
    
    func assertAlbumBlankByItself() {
        
        self.assertCell(self.blank)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self == nil)
        
    }
    
    func testAlbum() {
        
        self.assertAlbumBlankByItself()
        
        self.assertAlbumBeachBoys()
        
        self.assertAlbumBeatles()
        
        self.assertAlbumBlank()
        
    }
    
}
```

Command-U. Test fails. Let's fix our implementation to prevent our instance variable from being created.

`TDD_TableViewCell.m`
```
@implementation TDD_TableViewCell

- (void)reloadImage {
    
    [[self imageView] setImage: 0];
    
    if ([[self album] image]) {
        
        TDD_TableViewCell *__weak weakSelf = self;
        
        [[self imageOperation] startWithRequest: [self request] completionHandler: ^void (id image, NSError *error) {
            
            [[weakSelf imageView] setImage: image];
            
        }];
        
    } else {
        
        [self setImageOperation: 0];
        
    }
    
}

- (void)setImageOperation:(id<TDD_TableViewCell_ImageOperationType>)imageOperation {
    
    TDD_PropertySetter((self->_imageOperation), imageOperation, {
        
        [(self->_imageOperation) cancel];
        
    }, {
        
        
        
    });
    
}

@end
```

Command-U. Tests pass. There's one more issue we need to deal with before this class is ready. It seems that setting an image on a cell that has not had an image displayed leads to layout problems. We have to tell the cell to lay itself out after setting the image. That should not be too difficult. Let's look at the tests.

> Ideally, all your tests will be written against the production version of your application class. There are cases where it is very handy to override your production class just for testing. Try to keep the work in these subclasses to the very minimum you need to move forward. If there is a different way to gather the information you need for your tests, it will usually lead to a more durable and robust solution.

`TableViewCellTestCase.swift`
```
extension TableViewCellTestCase {
    
    func assertOperation(album: TDD_TableViewCell_AlbumType) {
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.URL!.absoluteString == album.image)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.cachePolicy == NSURLRequestCachePolicy.UseProtocolCachePolicy)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.timeoutInterval == 60.0)
        
        self.cell.didSetNeedsLayout = false
        
        TableViewCell_ImageOperationTestDouble_Self!.completionHandler!(self.image, nil)
        
        XCTAssert(self.cell.imageView!.image! === self.image)
        
        XCTAssert(self.cell.didSetNeedsLayout)
        
    }
    
}

final class TableViewCellTestDouble: TDD_TableViewCell {
    
    var didSetNeedsLayout = false
    
    override func setNeedsLayout() {
        
        super.setNeedsLayout()
        
        self.didSetNeedsLayout = true
        
    }
    
}
```

Command-U. Test fails. Let's write the implementation.

`TDD_TableViewCell.m`
```
- (void)reloadImage {
    
    [[self imageView] setImage: 0];
    
    if ([[self album] image]) {
        
        TDD_TableViewCell *__weak weakSelf = self;
        
        [[self imageOperation] startWithRequest: [self request] completionHandler: ^void (id image, NSError *error) {
            
            [[weakSelf imageView] setImage: image];
            
            [weakSelf setNeedsLayout];
            
        }];
        
    } else {
        
        [self setImageOperation: 0];
        
    }
    
}
```

Command-U. Tests pass. We now have a functioning cell ready to display albums. Our final step is to build our view controller and put these cells on a screen.