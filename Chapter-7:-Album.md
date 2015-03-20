We've seen what it takes to serialize a network response to a JSON dictionary. Our response from the iTunes Server contains an array of dictionaries representing the top 100 albums. Let's create an object that can describe each of these albums. We will then add the functionality to serialize a JSON dictionary object to our new custom album object. Create a new Objective-C library class named `TDD_Album`. Create a new Swift test case class named `AlbumTestCase`. Add one public method to your header.

`TDD_Album.h`
```
@import Foundation;

@interface TDD_Album: NSObject

@end

@interface TDD_Album (Album)

- (instancetype)initWithDictionary:(NSDictionary *)dictionary;

@end
```

Write your failing test.

`AlbumTestCase.swift`
```
import XCTest

final class AlbumTestCase: XCTestCase {
    
    
    
}

extension AlbumTestCase {
    
    func testAlbum() {
        
        TDD_Album(dictionary: nil)
        
    }
    
}
```

Command-U. Test crashes. Write an implementation.

`TDD_Album.m`
```
#import "TDD_Album.h"

@implementation TDD_Album

@end

@implementation TDD_Album (Album)

- (instancetype)initWithDictionary:(NSDictionary *)dictionary {
    
    self = [self init];
    
    if (self) {
        
        
        
    }
    
    return self;
    
}

@end
```

Command-U. Test passes. We're going to want to run our test against some real iTunes Server data. That does not mean we need to make a network request every time we test. We are going to fetch the data once and include that in our testing bundle. Each time the test executes, we will test it against that data we already retrieved.

Go ahead and open the iTunes feed located [here](https://itunes.apple.com/us/rss/topalbums/limit=100/json). Save this result to a plain-text JSON file. Import this JSON file to your project and make sure it is attached to your test bundle target.

Let's write a little code in our test class to serialize this JSON to an object.

> Make sure the bundle identifier you pass to `NSBundle` matches what you have defined for your test bundle. You will also want to make sure that the resource name you pass to `NSBundle` matches the name of your JSON file.

`AlbumTestCase.swift`
```
final class AlbumTestCase: XCTestCase {
    
    lazy var json: NSDictionary = {
        
        let url = NSBundle(identifier: "com.ebay.AlbumsTests")!.URLForResource("Albums", withExtension: "json")!
        
        let data = NSData(contentsOfURL: url, options: nil, error: nil)!
        
        return (NSJSONSerialization.JSONObjectWithData(data, options: nil, error: nil)! as! NSDictionary)
        
        }()
    
}
```

Let's define a few properties for the critical data our album objects need to persist.

`TDD_Album.h`
```
@interface TDD_Album: NSObject

@property (nonatomic, readonly) NSString *artist;
@property (nonatomic, readonly) NSString *image;
@property (nonatomic, readonly) NSString *name;

@end
```

Let's update our test to prove that creating an album with a dictionary correctly sets these property values. Inspecting the structure of the JSON shows us where to find the values we need. We will define this structure in our test.

`AlbumTestCase.swift`
```
func testAlbum() {
    
    let feed = (self.json["feed"] as! [NSObject:AnyObject])
    
    let entry = (feed["entry"] as! [[NSObject:AnyObject]])
    
    for dictionary in entry {
        
        let album = TDD_Album(dictionary: dictionary)
        
        XCTAssert(album.artist == ((dictionary["im:artist"] as! [NSObject:AnyObject])["label"] as! String))
        
        XCTAssert(album.image == ((dictionary["im:image"] as! [[NSObject:AnyObject]])[2]["label"] as! String))
        
        XCTAssert(album.name == ((dictionary["im:name"] as! [NSObject:AnyObject])["label"] as! String))
        
    }
    
}
```

Command-U. Test crashes. Let's fix our implementation.

`TDD_Album.m`
```
- (instancetype)initWithDictionary:(NSDictionary *)dictionary {
    
    self = [self init];
    
    if (self) {
        
        (self->_artist) = [[dictionary objectForKey: @"im:artist"] objectForKey: @"label"];
        
        (self->_image) = [[[dictionary objectForKey: @"im:image"] objectAtIndex: 2] objectForKey: @"label"];
        
        (self->_name) = [[dictionary objectForKey: @"im:name"] objectForKey: @"label"];
        
    }
    
    return self;
    
}
```

Command-U. Test passes. That's all we need for this class. Our next goal will be to combine the job of fetching JSON from the network with serializing that JSON to an array of custom album objects.

> You might have noticed a slightly different approach we took for testing this class. This is the first chance we have had to look at two perspectives on TDD: *Classic School* and *London School*. Most of the TDD we have practiced up to this point would fall under the techniques of the London School. The TDD we used for `TDD_Album` would be considered part of the Classic School. A thorough presentation of both perspectives is outside the scope of this tutorial. In simple terms, Classic TDD is about testing *algorithms* and London TDD is about testing *interactions*. To put it another way, Classic TDD is often concerned with testing *value* equality and London TDD is often concerned with testing *reference* equality. This tutorial will skew more to using London TDD when appropriate. That does not mean that London TDD is always the best tool for the job. Experience will be your guide.