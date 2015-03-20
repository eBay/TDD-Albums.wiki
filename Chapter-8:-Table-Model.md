We're really cooking with gas now. Our networking stack is complete and we have also defined a custom object to represent every album in our table. Let's put this together and work on a new class that can make a network request and return an array of album objects. Create a new Objective-C library class named `TDD_TableModel` and a new Swift test case class named `TableModelTestCase`. Here is your first public method.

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

Command-U. Tests pass.