All of our work has been at the model level. We're ready to build our first view. We will build a custom `UITableViewCell` subclass to display an `INV_Album` instance. Create a new Objective-C library class named `TDD_TableViewCell`. Create a new Swift test case class named `TableViewCellTestCase`. We will use a protocol to define the form our albums must follow.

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

Let's create two different test-double classes that each conform to this protocol.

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

final class TableViewCellTestCase: XCTestCase {
    
    
    
}
```

We want the artist name to be displayed as the title of the cell. We want the album name to be displayed as the subtitle. We want the image to remain `nil` for now. Let's write a series of tests to define this behavior. Table view cells are frequently reused by Cocoa. We should test in a way that every cell can display a new album if it has to. Let's also make sure our cell works when we give it a `nil` album.

`TableViewCellTestCase.swift`
```
final class TableViewCellTestCase: XCTestCase {
    
    lazy var beachBoys = TableViewCell_BeachBoysAlbumTestDouble()
    
    lazy var beatles = TableViewCell_BeatlesAlbumTestDouble()
    
    lazy var cell = TDD_TableViewCell(style: UITableViewCellStyle.Subtitle, reuseIdentifier: nil)
    
}

extension TableViewCellTestCase {

    func assertAlbumBeachBoys() {
        
        self.cell.album = self.beachBoys
        
        self.assertCell(self.beachBoys)
        
    }
    
    func assertAlbumBeatles() {
        
        self.cell.album = self.beatles
        
        self.assertCell(self.beatles)
        
    }
    
    func assertAlbumNil() {
        
        self.cell.album = nil
        
        self.assertCell(nil)
        
    }
    
    func assertCell(album: TDD_TableViewCell_AlbumType?) {
        
        XCTAssert(self.cell.textLabel!.text == album?.artist)
        
        XCTAssert(self.cell.detailTextLabel!.text == album?.name)
        
        XCTAssert(self.cell.imageView!.image == nil)
        
    }
    
    func testAlbum() {
        
        self.assertAlbumBeachBoys()
        
        self.assertAlbumBeatles()
        
        self.assertAlbumNil()
        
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

Command-U. Tests pass. Our next challenge is to test that each cell is requesting an image when we give it a valid album. Our cell will make use of `TDD_NetworkImageOperation`. Let's make a test-double class we will use for testing. Start with a protocol.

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

Let's start by testing that cells are starting image operations for album objects. Let's also test that passing a `nil` album object cancels an active image operation.

`TableViewCellTestCase.swift`
```
extension TableViewCellTestCase {
    
    func assertAlbumBeachBoys() {
        
        self.cell.album = self.beachBoys
        
        self.assertCell(self.beachBoys)
        
        self.assertOperationStart(self.beachBoys)
        
    }
    
    func assertAlbumBeatles() {
        
        self.cell.album = self.beatles
        
        self.assertCell(self.beatles)
        
        self.assertOperationStart(self.beatles)
        
    }
    
    func assertAlbumNil() {
        
        self.cell.album = nil
        
        self.assertCell(nil)
        
        self.assertOperationCancel()
        
    }
    
    func assertOperationCancel() {
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.didCancel)
        
    }
    
    func assertOperationStart(album: TDD_TableViewCell_AlbumType) {
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.URL!.absoluteString == album.image)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.cachePolicy == NSURLRequestCachePolicy.UseProtocolCachePolicy)
        
        XCTAssert(TableViewCell_ImageOperationTestDouble_Self!.request!.timeoutInterval == 60.0)
        
    }
    
}
```

Command-U. Test crashes. Let's work on making this pass.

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

- (void)reloadAlbum {
    
    [[self textLabel] setText: [[self album] artist]];
    
    [[self detailTextLabel] setText: [[self album] name]];
    
    [self reloadImage];
    
}

- (void)reloadImage {
    
    if ([[self album] image]) {
        
        [[self imageOperation] startWithRequest: [self request] completionHandler: 0];
        
    } else {
        
        [[self imageOperation] cancel];
        
    }
    
}

- (NSURLRequest *)request {
    
    NSURL *url = [[NSURL alloc] initWithString: [[self album] image]];
    
    return [[NSURLRequest alloc] initWithURL: url];
    
}

@end
```

Command-U. Tests pass.