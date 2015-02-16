The iTunes albums feed returns a [json object](https://itunes.apple.com/us/rss/topalbums/limit=100/json). We want a library class that can serialize this data to Cocoa objects for us. Let's see how we can build on the data handler class created previously to give us JSON serialization from a network response.

Let's create a new Objective-C library class called `TDD_NetworkJSONHandler`. We'll add a new Swift test class called `NetworkJSONHandlerTestCase`. We will add one method interface to `TDD_NetworkJSONHandler`.

`TDD_NetworkJSONHandler.h`
```
#import "TDD_NetworkResponse.h"

@interface TDD_NetworkJSONHandler: NSObject

@end

@interface TDD_NetworkJSONHandler (JSON)

+ (id)jsonWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error;

@end
```

Remember to write your test code before your implementation.

`NetworkJSONHandlerTestCase.swift`
```
import XCTest

final class NetworkJSONHandlerTestCase: XCTestCase {
    
    
    
}

extension NetworkJSONHandlerTestCase {
    
    func test() {
        
        XCTAssertTrue(TDD_NetworkJSONHandler.jsonWithResponse(nil, error: nil) == nil)
        
    }
    
}
```

Command-U. Test crashes. Let's write a simple implementation to make this test pass.

`TDD_NetworkJSONHandler.m`
```
#import "TDD_NetworkJSONHandler.h"

@implementation TDD_NetworkJSONHandler

@end

@implementation TDD_NetworkJSONHandler (JSON)

+ (id)jsonWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    return 0;
    
}

@end
```

Command-U. Test passes.