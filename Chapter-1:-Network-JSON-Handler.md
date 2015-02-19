The iTunes Music server returns a [json object](https://itunes.apple.com/us/rss/topalbums/limit=100/json). We want a library class that can serialize this data to Cocoa objects for us. Let's see how we can build on the data handler class created previously to give us JSON serialization from a network response.

Let's create a new Objective-C library class called `TDD_NetworkJSONHandler`. We'll add a new Swift test class called `NetworkJSONHandlerTestCase`. We will add one method interface to `TDD_NetworkJSONHandler`.

`TDD_NetworkJSONHandler.h`
```
#import "TDD_NetworkDataHandler.h"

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

Let's focus on the first task. We are going to write a test to verify that our JSON handler object is correctly handing its network response off to our data handler class we created previously. We want to take advantage of the fact that we have already correctly built the logic to parse status codes when determining if data is valid, as well as the error handling. There is an important concept to introduce here: we already spent time writing the tests to verify that our data handler class is behaving correctly. We do not want to have to recreate those tests here in our JSON handler. At this point, we want to take it for granted that our data handler is working correctly. For the purpose of testing our JSON handler, we do not even need for our JSON handler to be speaking to a real data handler. Let's look at a technique TDD developers call *dependency-injection*.

> Jon Reid wrote an excellent [article](http://www.objc.io/issue-15/dependency-injection.html) on various examples of dependency-injection for Cocoa developers.

Our first step is going to be to create a protocol that formalizes the methods that our JSON handler expects from our data handler.

`TDD_NetworkJSONHandler.h`
```
@protocol TDD_NetworkJSONHandler_DataHandlerType <NSObject>

+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error;

@end
```

We will create a new class method for our JSON handler.

`TDD_NetworkJSONHandler.h`
```
@interface TDD_NetworkJSONHandler (Class)

+ (Class <TDD_NetworkJSONHandler_DataHandlerType>)dataHandlerClass;

@end
```

Let's create an appropriate test. We want to prove that this class method returns the class of our original data handler.

`NetworkJSONHandlerTestCase.swift`
```
extension NetworkJSONHandlerTestCase {
    
    func testClass() {
        
        XCTAssertTrue(TDD_NetworkJSONHandler.dataHandlerClass()! === TDD_NetworkDataHandler.self)
        
    }
    
}
```

Command-U. Your test crashes because we have not wrote an implementation. Let's write an implementation that will pass our test.

`TDD_NetworkJSONHandler.m`
```
@implementation TDD_NetworkJSONHandler (Class)

+ (Class <TDD_NetworkJSONHandler_DataHandlerType>)dataHandlerClass {
    
    return [TDD_NetworkDataHandler class];
    
}

@end
```

Command-U. Test passes. Our production JSON handler will speak to our production data handler while our application runs. This is more than we need for testing purposes. We already know that our production data handler functions correctly. Let's create our first *test-double*. We want to create a very simple class that conforms to the `TDD_NetworkJSONHandler_DataHandlerType` protocol, without the complex logic of the production `TDD_NetworkDataHandler`.

> Uncle Bob wrote a great [article](http://blog.8thlight.com/uncle-bob/2014/05/14/TheLittleMocker.html) about the various ways that TDD developers use test-double classes.

`NetworkJSONHandlerTestCase.swift`
```
final class NetworkJSONHandler_DataHandlerTestDouble: NSObject, TDD_NetworkJSONHandler_DataHandlerType {
    
    class func dataWithResponse(response: TDD_NetworkResponse, error: NSErrorPointer) -> NSData? {
        
        return nil
        
    }
    
}
```

We want to be able to test that our JSON handler is speaking to this object correctly. We want to keep a reference to the objects that are passed in and the object being returned.

`NetworkJSONHandlerTestCase.swift`
```
var NetworkJSONHandler_DataHandlerTestDouble_Data: NSData?

var NetworkJSONHandler_DataHandlerTestDouble_Error: NSError?

var NetworkJSONHandler_DataHandlerTestDouble_Response: TDD_NetworkResponse?

final class NetworkJSONHandler_DataHandlerTestDouble: NSObject, TDD_NetworkJSONHandler_DataHandlerType {
    
    class func dataWithResponse(response: TDD_NetworkResponse, error: NSErrorPointer) -> NSData? {
        
        NetworkJSONHandler_DataHandlerTestDouble_Response = response
        
        if error != nil {
            
            error.memory = NetworkJSONHandler_DataHandlerTestDouble_Error
            
        }
        
        return NetworkJSONHandler_DataHandlerTestDouble_Data
        
    }
    
}
```

Now, we will create a special subclass of our production JSON handler. We will only user this subclass for testing. This subclass will make use of our fake data handler.

`NetworkJSONHandlerTestCase.swift`
```
final class NetworkJSONHandlerTestDouble: TDD_NetworkJSONHandler {
    
    override class func dataHandlerClass() -> AnyClass {
        
        return NetworkJSONHandler_DataHandlerTestDouble.self
        
    }
    
}
```