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
    
    func assertCell(album: TDD_TableViewCell_AlbumType?) {
        
        XCTAssert(self.cell.textLabel!.text == album?.artist)
        
        XCTAssert(self.cell.detailTextLabel!.text == album?.name)
        
        XCTAssert(self.cell.imageView!.image == nil)
        
    }
    
    func testAlbum() {
        
        self.cell.album = self.beachBoys
        
        self.assertCell(self.beachBoys)
        
        self.cell.album = self.beatles
        
        self.assertCell(self.beatles)
        
        self.cell.album = nil
        
        self.assertCell(nil)
        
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

Command-U. Test passes.