We're really cooking with gas now. Our networking stack is complete and we have defined a custom object to represent every album in our table. Let's put this together and work on a new class that can make a network request and return an array of album objects. Create a new Objective-C library class named `TDD_TableModel` and a new Swift test case class named `TableModelTestCase`. Here is your first public method.

`TDD_TableModel.h`
```
#import "TDD_Album.h"
#import "TDD_NetworkJSONOperation.h"

typedef void (^TDD_TableModel_CompletionHandler)(BOOL, NSError *);

@interface TDD_TableModel: NSObject

@end

@interface TDD_TableModel (Start)

- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler;

@end
```

Write your failing test.

`TableModelTestCase.swift`
```
import XCTest

final class TableModelTestCase: XCTestCase {
    
    lazy var model = TDD_TableModel()
    
}

extension TableModelTestCase {
    
    func testStart() {
        
        self.model.startWithCompletionHandler(nil)
        
    }
    
}
```

Command-U. Test crashes. Let's write an implementation.

`TDD_TableModel.m`
```
#import "TDD_Shared.h"
#import "TDD_TableModel.h"

@implementation TDD_TableModel

@end

@implementation TDD_TableModel (Start)

- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler {
    
    
    
}

@end
```

Command-U. Test passes. Our production `TDD_TableModel` will make use of `TDD_Album` and `TDD_NetworkJSONOperation`. We will continue with our pattern of dependency-injection and test against test-double classes. Let's define the protocols we will need.

`TDD_TableModel.h`
```
@protocol TDD_TableModel_AlbumType <NSObject>

+ (id <TDD_TableModel_AlbumType>)alloc;

- (id <TDD_TableModel_AlbumType>)initWithDictionary:(NSDictionary *)dictionary;

@end

@protocol TDD_TableModel_JSONOperationType <NSObject>

+ (id <TDD_TableModel_JSONOperationType>)alloc;

- (void)cancel;
- (id <TDD_TableModel_JSONOperationType>)init;
- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkJSONOperation_CompletionHandler)completionHandler;

@end

@interface TDD_TableModel (Class)

+ (Class <TDD_TableModel_AlbumType>)albumClass;
+ (Class <TDD_TableModel_JSONOperationType>)jsonOperationClass;

@end
```

Write your failing test.

`TableModelTestCase.swift`
```
extension TableModelTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_TableModel.albumClass()! === TDD_Album.self)
        
        XCTAssert(TDD_TableModel.jsonOperationClass()! === TDD_NetworkJSONOperation.self)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_TableModel.m`
```
@implementation TDD_TableModel (Class)

+ (Class <TDD_TableModel_AlbumType>)albumClass {
    
    return [TDD_Album class];
    
}

+ (Class <TDD_TableModel_JSONOperationType>)jsonOperationClass {
    
    return [TDD_NetworkJSONOperation class];
    
}

@end
```

Command-U. Tests pass. Let's define the test-double classes that will conform to these protocols.

`TableModelTestCase.swift`
```
final class TableModel_AlbumTestDouble: NSObject, TDD_TableModel_AlbumType {
    
    var dictionary: NSDictionary?
    
    convenience init(dictionary: [NSObject:AnyObject]) {
        
        self.init()
        
        self.dictionary = dictionary
        
    }
    
}

var TableModel_JSONOperationTestDouble_Self: TableModel_JSONOperationTestDouble?

final class TableModel_JSONOperationTestDouble: NSObject, TDD_TableModel_JSONOperationType {
    
    override init() {
        
        super.init()
        
        TableModel_JSONOperationTestDouble_Self = self
        
    }
    
    var completionHandler: TDD_NetworkJSONOperation_CompletionHandler?
    
    var didCancel = false
    
    var request: NSURLRequest?
    
    func cancel() {
        
        self.didCancel = true
        
    }
    
    func startWithRequest(request: NSURLRequest, completionHandler: TDD_NetworkJSONOperation_CompletionHandler) {
        
        self.request = request
        
        self.completionHandler = completionHandler
        
    }
    
}

final class TableModelTestDouble: TDD_TableModel {
    
    override class func albumClass() -> AnyClass {
        
        return TableModel_AlbumTestDouble.self
        
    }
    
    override class func jsonOperationClass() -> AnyClass {
        
        return TableModel_JSONOperationTestDouble.self
        
    }
    
}
```

We can now return to our test. Let's start by testing that we are correctly creating a `TableModel_JSONOperationTestDouble`.

`TableModelTestCase.swift`
```
final class TableModelTestCase: XCTestCase {
    
    lazy var model = TableModelTestDouble()
    
    override func tearDown() {
        
        TableModel_JSONOperationTestDouble_Self = nil
        
    }
    
}

extension TableModelTestCase {
    
    func assertJSONOperation() {
        
        XCTAssert(TableModel_JSONOperationTestDouble_Self!.request!.URL!.absoluteString == "https://itunes.apple.com/us/rss/topalbums/limit=100/json")
        
        XCTAssert(TableModel_JSONOperationTestDouble_Self!.request!.cachePolicy == NSURLRequestCachePolicy.UseProtocolCachePolicy)
        
        XCTAssert(TableModel_JSONOperationTestDouble_Self!.request!.timeoutInterval == 60.0)
        
    }
    
    func testStart() {
        
        self.model.startWithCompletionHandler(nil)
        
        self.assertJSONOperation()
        
    }
    
}
```

Command-U. Test crashes. Let's write a simple implementation.

`TDD_TableModel.m`
```
@implementation TDD_TableModel

- (id <TDD_TableModel_JSONOperationType>)jsonOperation {
    
    return [[[[self class] jsonOperationClass] alloc] init];
    
}

@end

@implementation TDD_TableModel (Start)

- (NSURLRequest *)request {
    
    NSURL *url = [[NSURL alloc] initWithString: @"https://itunes.apple.com/us/rss/topalbums/limit=100/json"];
    
    return [[NSURLRequest alloc] initWithURL: url];
    
}

- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler {
    
    [[self jsonOperation] startWithRequest: [self request] completionHandler: 0];
    
}

@end
```

Command-U. Test passes. We have two basic scenarios to test. The first scenario is when our `TDD_NetworkJSONOperation` returns no JSON. The second scenario is when our `TDD_NetworkJSONOperation` returns valid JSON. Let's rename `testStart` to `testStartError` and define the behavior when no JSON is returned.

`TableModelTestCase.swift`
```
final class TableModelTestCase: XCTestCase {
    
    lazy var error = ErrorTestDouble()
    
    lazy var model = TableModelTestDouble()
    
}

extension TableModelTestCase {
    
    func assertJSONOperationError() {
        
        self.assertJSONOperation()
        
        TableModel_JSONOperationTestDouble_Self!.completionHandler!(nil, self.error)
        
    }
    
    func testStartError() {
        
        var didAssertError = false
        
        self.model.startWithCompletionHandler {(success, error) in
            
            XCTAssert(success == false)
            
            XCTAssert(error! === self.error)
            
            didAssertError = true
            
        }
        
        self.assertJSONOperationError()
        
        XCTAssert(didAssertError)
        
    }
    
}
```

Command-U. Test crashes. Let's write an implementation.

`TDD_TableModel.m`
```
@implementation TDD_TableModel (Start)

- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler {
    
    [[self jsonOperation] startWithRequest: [self request] completionHandler: ^void (id json, NSError *error) {
        
        completionHandler(NO, error);
        
    }];
    
}

@end
```

Command-U. Test passes. Our class will define a property for its array of album objects. Let's add that array and test that it is `nil` when no JSON is returned.

`TDD_TableModel.h`
```
@interface TDD_TableModel: NSObject

@property (nonatomic, readonly) NSArray *albums;

@end
```

`TableModelTestCase.swift`
```
func testStartError() {
    
    var didAssertError = false
    
    self.model.startWithCompletionHandler {(success, error) in
        
        XCTAssert(success == false)
        
        XCTAssert(error! === self.error)
        
        XCTAssert(self.model.albums == nil)
        
        didAssertError = true
        
    }
    
    self.assertJSONOperationError()
    
    XCTAssert(didAssertError)
    
}
```

Command-U. Test passes. Let's define what happens when valid JSON is returned. We will test using the same JSON file we saved from the previous chapter.

`TableModelTestCase.swift`
```
final class TableModelTestCase: XCTestCase {
    
    lazy var error = ErrorTestDouble()
    
    lazy var json: NSDictionary = {
        
        let url = NSBundle(identifier: "com.ebay.AlbumsTests")!.URLForResource("Albums", withExtension: "json")!
        
        let data = NSData(contentsOfURL: url, options: nil, error: nil)!
        
        return (NSJSONSerialization.JSONObjectWithData(data, options: nil, error: nil)! as! NSDictionary)
        
        }()
    
    lazy var model = TableModelTestDouble()
    
    override func tearDown() {
        
        TableModel_JSONOperationTestDouble_Self = nil
        
    }
    
}

extension TableModelTestCase {
    
    func assertJSONOperationSuccess() {
        
        self.assertJSONOperation()
        
        TableModel_JSONOperationTestDouble_Self!.completionHandler!(self.json, self.error)
        
    }
    
    func testStartSuccess() {
        
        var didAssertSuccess = false
        
        self.model.startWithCompletionHandler {(success, error) in
            
            XCTAssert(success)
            
            XCTAssert(error == nil)
            
            didAssertSuccess = true
            
        }
        
        self.assertJSONOperationSuccess()
        
        XCTAssert(didAssertSuccess)
        
    }
    
}
```

Command-U. Test fails. Let's work on our implementation.

`TDD_TableModel.m`
```
- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler {
    
    [[self jsonOperation] startWithRequest: [self request] completionHandler: ^void (id json, NSError *error) {
        
        if (json) {
            
            completionHandler(YES, 0);
            
        } else {
            
            completionHandler(NO, error);
            
        }
        
    }];
    
}
```

Command-U. Test passes. The challenge now is to test that our class is correctly creating an array of albums from this JSON. Let's start by testing that our array is created with the correct number of objects. Let's then test if the dictionary that was used to create each album matches what came from our JSON.

`TableModelTestCase.swift`
```
func testStartSuccess() {
    
    var didAssertSuccess = false
    
    self.model.startWithCompletionHandler {(success, error) in
        
        XCTAssert(success)
        
        XCTAssert(error == nil)
        
        let feed = (self.json["feed"] as! [NSObject:AnyObject])
        
        let entry = (feed["entry"] as! [[NSObject:AnyObject]])
        
        XCTAssert(self.model.albums.count == entry.count)
        
        for index in 0..<entry.count {
            
            XCTAssert(self.model.albums[index].dictionary == entry[index])
            
        }
        
        didAssertSuccess = true
        
    }
    
    self.assertJSONOperationSuccess()
    
    XCTAssert(didAssertSuccess)
    
}
```

Command-U. Test crashes. Let's work on an implementation.

`TDD_TableModel.m`
```
@interface TDD_TableModel ()

@property (nonatomic, strong) NSArray *albums;

@end

@implementation TDD_TableModel (Start)

- (void)json:(id)json {
    
    NSMutableArray *newArray = [[NSMutableArray alloc] init];
    
    [[[json objectForKey: @"feed"] objectForKey: @"entry"] enumerateObjectsUsingBlock: ^void (NSDictionary *dictionary, NSUInteger index, BOOL *stop) {
        
        id <TDD_TableModel_AlbumType> album = [[[[self class] albumClass] alloc] initWithDictionary: dictionary];
        
        [newArray addObject: album];
        
    }];
    
    [self setAlbums: newArray];
    
}

- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler {
    
    TDD_TableModel *__weak weakSelf = self;
    
    [[self jsonOperation] startWithRequest: [self request] completionHandler: ^void (id json, NSError *error) {
        
        TDD_TableModel *strongSelf = weakSelf;
        
        if (strongSelf) {
            
            if (json) {
                
                [strongSelf json: json];
                
                completionHandler(YES, 0);
                
            } else {
                
                completionHandler(NO, error);
                
            }
            
        }
        
    }];
    
}

@end
```

Command-U. Tests pass. It looks like our class is correctly serializing JSON from the network to an array of album objects. Let's wrap things up with a way to cancel our network activity after we started.

`TDD_TableModel.h`
```
@interface TDD_TableModel (Cancel)

- (void)cancel;

@end
```

Write a failing test.

`TableModelTestCase.swift`
```
extension TableModelTestCase {
    
    func testCancel() {
        
        self.model.startWithCompletionHandler(nil)
        
        let jsonOperation = TableModel_JSONOperationTestDouble_Self!
        
        self.model.cancel()
        
        XCTAssert(jsonOperation.didCancel)
        
    }
    
}
```

Command-U. Test crashes. Let's write an implementation.

`TDD_TableModel.m`
```
@interface TDD_TableModel ()

@property (nonatomic, strong) NSArray *albums;
@property (nonatomic, strong) id <TDD_TableModel_JSONOperationType> jsonOperation;

@end

@implementation TDD_TableModel

@synthesize jsonOperation = _jsonOperation;

- (id <TDD_TableModel_JSONOperationType>)jsonOperation {
    
    return TDD_LazyPropertyWithClass((self->_jsonOperation), [[self class] jsonOperationClass]);
    
}

@end

@implementation TDD_TableModel (Cancel)

- (void)cancel {
    
    [[self jsonOperation] cancel];
    
}

@end
```

Command-U. That passes our test. Remember to test for what happens when `cancel` is called before `startWithCompletionHandler:`.

`TableModelTestCase.swift`
```
extension TableModelTestCase {
    
    func testCancelByItself() {
        
        self.model.cancel()
        
        XCTAssert(TableModel_JSONOperationTestDouble_Self == nil)
        
    }
    
}
```

Command-U. Test crashes. Let's fix our implementation.

`TDD_TableModel.m`
```
@implementation TDD_TableModel

- (void)setJsonOperation:(id<TDD_TableModel_JSONOperationType>)jsonOperation {
    
    TDD_PropertySetter((self->_jsonOperation), jsonOperation, {
        
        [(self->_jsonOperation) cancel];
        
    }, {
        
        
        
    });
    
}

@end

@implementation TDD_TableModel (Cancel)

- (void)cancel {
    
    [self setJsonOperation: 0];
    
}

@end
```

Command-U. That passes our test! We're done with this class. Our next step is to work on the user-interface elements of our table view.