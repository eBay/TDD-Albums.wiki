The iTunes Music server returns a [json object](https://itunes.apple.com/us/rss/topalbums/limit=100/json). We want a library class that can serialize this data to Cocoa objects for us. Let's see how we can build on the data handler class created previously to give us JSON serialization from a network response.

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

Command-U. Test passes. Where do we go from here? We know that `NSJSONSerialization` is the easiest way for us to serialize Cocoa objects from JSON. We want to retrieve valid data from our network response, taking into account the status code of the response, and pass that data to `NSJSONSerialization`.

Let's focus on the first task. We are going to write a test to verify that our JSON handler object is correctly handing its network response off to our data handler class we created previously. We want to take advantage of the fact that we have already correctly built the logic to parse status codes when determining if data is valid, as well as the error handling. There is an important concept to introduce here: we already spent time writing the tests to verify that our data handler class is behaving correctly. We do not want to have to recreate those tests here in our JSON handler. At this point, we want to take it for granted that our data handler is working correctly. For the purpose of testing our JSON handler, we do not even need for out JSON handler to be speaking to a real data handler. This is an introduction to what TDD developers call *dependency-injection*. Let's see how this works in action.

> Jon Reid wrote an excellent [article](http://www.objc.io/issue-15/dependency-injection.html) on various examples of dependency-injection for Cocoa developers.
