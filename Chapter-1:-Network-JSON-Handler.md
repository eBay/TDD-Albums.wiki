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

We will create a new class method for our JSON handler to return the correct class to use when we need a data handler.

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

`NetworkJSONHandlerTestCase.swift`
```
extension TDD_NetworkDataHandler: TDD_NetworkJSONHandler_DataHandlerType {
    
    
    
}

final class NetworkJSONHandler_DataHandlerTestDouble: NSObject, TDD_NetworkJSONHandler_DataHandlerType {
    
    class func dataWithResponse(response: TDD_NetworkResponse, error: NSErrorPointer) -> NSData? {
        
        return nil
        
    }
    
}
```

> The Swift extension is only there to make our complier verify that our production class conforms to our protocol. This would warn us if we made a simple typo when declaring our protocol methods.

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

Now, we will create a special subclass of our production JSON handler. We will only use this subclass for testing. This subclass will make use of our fake data handler.

`NetworkJSONHandlerTestCase.swift`
```
final class NetworkJSONHandlerTestDouble: TDD_NetworkJSONHandler {
    
    override class func dataHandlerClass() -> AnyClass {
        
        return NetworkJSONHandler_DataHandlerTestDouble.self
        
    }
    
}
```

We are ready to continue writing tests for our JSON handler using this new test double data handler. Let's rename `test` to `testError` and handle the case when no valid data is returned from our data handler. We want to verify that the network response passed to our JSON handler is passed to our data handler. We also want to verify that the error generated by our data handler is what is returned by our JSON handler.

`NetworkJSONHandlerTestCase.swift`
```
final class NetworkJSONHandlerTestCase: XCTestCase {
    
    var error: NSError?
    
    lazy var response = TDD_NetworkResponse()
    
    override func tearDown() {
        
        NetworkJSONHandler_DataHandlerTestDouble_Data = nil
        
        NetworkJSONHandler_DataHandlerTestDouble_Error = nil
        
        NetworkJSONHandler_DataHandlerTestDouble_Response = nil
        
    }
    
}

extension NetworkJSONHandlerTestCase {
    
    func testError() {
        
        NetworkJSONHandler_DataHandlerTestDouble_Error = ErrorTestDouble()
        
        XCTAssertTrue(NetworkJSONHandlerTestDouble.jsonWithResponse(self.response, error: &self.error) == nil)
        
        XCTAssertTrue(NetworkJSONHandler_DataHandlerTestDouble_Response! === self.response)
        
        XCTAssertTrue(self.error! === NetworkJSONHandler_DataHandlerTestDouble_Error)
        
    }
    
}
```

> Your test classes will provide a `tearDown` that will be called after every test is executed. This is a convenient place to clean up resources. Our class variables will persist across tests. It is a good idea to clean up these variables after every test executes. You do not want a situation where a test that looks like it should pass is failing because a different test happened to set a global variable to an unexpected value. You may also define a `setUp` function that will be called before every test is executed.

Command-U. Your test crashes from unwrapping a nil value. Let's correct our implementation.

`TDD_NetworkJSONHandler.m`
```
+ (id)jsonWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    [[self dataHandlerClass] dataWithResponse: response error: error];
    
    return 0;
    
}
```

Command-U. Test passes! Let's pause for a moment and see what happened. This is a pattern that will appear many times before our tutorial is complete. We have a situation where our JSON handler class depends on a data handler class that we have already written and tested. Instead of testing our JSON handler class when it is speaking to a production data handler class, we can test our JSON handler class when it is speaking to a fake data handler class that follows the same form.

> Uncle Bob wrote a great [article](http://blog.8thlight.com/uncle-bob/2014/05/14/TheLittleMocker.html) about the various ways that TDD developers use test-double classes.

We have tested what happens when our fake data handler returns no valid data. Now, let's test what happens when our fake data handler does return valid data. We want for our JSON handler to pass that data to `NSJSONSerialization`. Let's follow the same pattern from before. We will create a fake version of `NSJSONSerialization` that follows the same form. We will test that our JSON handler is speaking to this test-double class correctly.

> With apologies to Chuck Palahniuk, the first rule of TDD iPhone Development is: you do not test Cocoa. The second rule of TDD iPhone Development is: you do not test Cocoa. We assume that Cocoa classes work the way they are supposed to. At this point, our biggest concern is that our application classes are communicating correctly to Cocoa. If we take it for granted that Cocoa classes work correctly, and we prove that our application classes are communicating to Cocoa correctly, we have a lot of confidence that our application will work correctly.

We'll start by making a protocol that follows the form of `NSJSONSerialization`.

`TDD_NetworkJSONHandler.h`
```
@protocol TDD_NetworkJSONHandler_JSONSerializationType <NSObject>

+ (id)JSONObjectWithData:(NSData *)data options:(NSJSONReadingOptions)options error:(NSError *__autoreleasing*)error;

@end
```

Now, we'll create a class method to return the correct json serialization class to use.

`TDD_NetworkJSONHandler.h`
```
@interface TDD_NetworkJSONHandler (Class)

+ (Class <TDD_NetworkJSONHandler_DataHandlerType>)dataHandlerClass;
+ (Class <TDD_NetworkJSONHandler_JSONSerializationType>)jsonSerializationClass;

@end
```

It's time to write our failing test. We expect this method to return `NSJSONSerialization` in production. Let's formalize that requirement.

`NetworkJSONHandlerTestCase.swift`
```
    func testClass() {
        
        XCTAssertTrue(TDD_NetworkJSONHandler.dataHandlerClass()! === TDD_NetworkDataHandler.self)
        
        XCTAssertTrue(TDD_NetworkJSONHandler.jsonSerializationClass()! === NSJSONSerialization.self)
        
    }
```

Command-U. Test crashes. We should know how to fix this.

`TDD_NetworkJSONHandler.m`
```
@implementation TDD_NetworkJSONHandler (Class)

+ (Class <TDD_NetworkJSONHandler_DataHandlerType>)dataHandlerClass {
    
    return [TDD_NetworkDataHandler class];
    
}

+ (Class <TDD_NetworkJSONHandler_JSONSerializationType>)jsonSerializationClass {
    
    return [NSJSONSerialization class];
    
}

@end
```

Command-U. Test passes. Let's build the test double class that we will use instead of `NSJSONSerialization` for our tests.

`NetworkJSONHandlerTestCase.swift`
```
extension NSJSONSerialization: TDD_NetworkJSONHandler_JSONSerializationType {
    
    
    
}

final class NetworkJSONHandler_JSONSerializationTestDouble: NSObject, TDD_NetworkJSONHandler_JSONSerializationType {
    
    class func JSONObjectWithData(data: NSData, options: NSJSONReadingOptions, error: NSErrorPointer) -> AnyObject? {
        
        return nil
        
    }
    
}
```

We'll add some global variables for references to the objects used by this new class.

`NetworkJSONHandlerTestCase.swift`
```
var NetworkJSONHandler_JSONSerializationTestDouble_Data: NSData?

var NetworkJSONHandler_JSONSerializationTestDouble_Error: NSError?

var NetworkJSONHandler_JSONSerializationTestDouble_JSON: NSObject?

var NetworkJSONHandler_JSONSerializationTestDouble_Options: NSJSONReadingOptions?

final class NetworkJSONHandler_JSONSerializationTestDouble: NSObject, TDD_NetworkJSONHandler_JSONSerializationType {
    
    class func JSONObjectWithData(data: NSData, options: NSJSONReadingOptions, error: NSErrorPointer) -> AnyObject? {
        
        NetworkJSONHandler_JSONSerializationTestDouble_Data = data
        
        NetworkJSONHandler_JSONSerializationTestDouble_Options = options
        
        if error != nil {
            
            error.memory = NetworkJSONHandler_JSONSerializationTestDouble_Error
            
        }
        
        return NetworkJSONHandler_JSONSerializationTestDouble_JSON
        
    }
    
}
```

Let's make sure that the JSON handler class we use for testing is making use of this new class.

`NetworkJSONHandlerTestCase.swift`
```
final class NetworkJSONHandlerTestDouble: TDD_NetworkJSONHandler {
    
    override class func dataHandlerClass() -> AnyClass {
        
        return NetworkJSONHandler_DataHandlerTestDouble.self
        
    }
    
    override class func jsonSerializationClass() -> AnyClass {
        
        return NetworkJSONHandler_JSONSerializationTestDouble.self
        
    }
    
}
```

We will create a new test called `testSuccess`. This will test for what happens when our data handler returns valid data.

`NetworkJSONHandlerTestCase.swift`
```
final class NetworkJSONHandlerTestCase: XCTestCase {
    
    var error: NSError?
    
    lazy var response = TDD_NetworkResponse()
    
    override func tearDown() {
        
        NetworkJSONHandler_DataHandlerTestDouble_Data = nil
        
        NetworkJSONHandler_DataHandlerTestDouble_Error = nil
        
        NetworkJSONHandler_DataHandlerTestDouble_Response = nil
        
        NetworkJSONHandler_JSONSerializationTestDouble_Data = nil
        
        NetworkJSONHandler_JSONSerializationTestDouble_Error = nil
        
        NetworkJSONHandler_JSONSerializationTestDouble_JSON = nil
        
        NetworkJSONHandler_JSONSerializationTestDouble_Options = nil
        
    }
    
}

extension NetworkJSONHandlerTestCase {
    
    func testError() {
        
        NetworkJSONHandler_DataHandlerTestDouble_Error = ErrorTestDouble()
        
        XCTAssertTrue(NetworkJSONHandlerTestDouble.jsonWithResponse(self.response, error: &self.error) == nil)
        
        XCTAssertTrue(NetworkJSONHandler_DataHandlerTestDouble_Response! === self.response)
        
        XCTAssertTrue(self.error! === NetworkJSONHandler_DataHandlerTestDouble_Error)
        
    }
    
    func testSuccess() {
        
        
        
    }
    
}
```

The first step is to set our global variables to where they need to be. We need our data handler to return valid data. We also want for our JSON serialization to return a valid object.

`NetworkJSONHandlerTestCase.swift`
```
    func testSuccess() {
        
        NetworkJSONHandler_DataHandlerTestDouble_Data = DataTestDouble()
        
        NetworkJSONHandler_JSONSerializationTestDouble_JSON = NSObject()
        
        NetworkJSONHandler_JSONSerializationTestDouble_Error = ErrorTestDouble()
        
    }
```

We will use the error object to prove that the error returned by our JSON handler is the same error generated by our JSON serialization. Let's write the tests we need to prove these two classes are communicating correctly.

`NetworkJSONHandlerTestCase.swift`
```
    func testSuccess() {
        
        NetworkJSONHandler_DataHandlerTestDouble_Data = DataTestDouble()
        
        NetworkJSONHandler_JSONSerializationTestDouble_JSON = NSObject()
        
        NetworkJSONHandler_JSONSerializationTestDouble_Error = ErrorTestDouble()
        
        XCTAssertTrue(NetworkJSONHandlerTestDouble.jsonWithResponse(self.response, error: &self.error)! === NetworkJSONHandler_JSONSerializationTestDouble_JSON)
        
        XCTAssertTrue(NetworkJSONHandler_JSONSerializationTestDouble_Data! === NetworkJSONHandler_DataHandlerTestDouble_Data)
        
        XCTAssertTrue(NetworkJSONHandler_JSONSerializationTestDouble_Options!.rawValue == 0)
        
        XCTAssertTrue(NetworkJSONHandler_DataHandlerTestDouble_Response! === self.response)
        
        XCTAssertTrue(self.error! === NetworkJSONHandler_JSONSerializationTestDouble_Error)
        
    }
```

Command-U. Our test will crash. Let's look at these tests closely. The first test checks if the object returned by our JSON handler is the same object that was returned by our JSON serialization. The second test checks if the data object passed to our JSON serialization is the same object returned by our data handler. The third test checks if we told our JSON serialization to generate data with no custom reading options. The fourth test checks if the network response passed to our JSON handler was passed to our data handler. The final test checks if the error returned by our JSON handler was the same error created by our JSON serialization.

The code to make all these tests pass is not very complicated. If our data handler returns valid data, we want to pass that data to our JSON serialization and return the result.

`TDD_NetworkJSONHandler.m`
```
+ (id)jsonWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    NSData *data = [[self dataHandlerClass] dataWithResponse: response error: error];
    
    if (data) {
        
        return [[self jsonSerializationClass] JSONObjectWithData: data options: 0 error: error];
        
    }
    
    return 0;
    
}
```

Command-U. Tests pass! We now have a class that we feel confident can serialize JSON objects correctly from a network response. This will let us transform the iTunes JSON object to data we can use to populate a table view. The last piece of serialization we need is to be able to serialize a `UIImage` correctly from a network response. This will be our next goal.

> Test classes function a lot like normal classes. We can define instance variables and helper functions to keep our code organized and tidy. Do you see a way that `testSuccess` can be refactored to group pieces of functionality together? Try not to name your private helper functions with `test`. Try something like `setUpSuccess` or `assertSuccessJSONClass`. This will keep your test class from executing these functions on their own. Remember that test code helps to serve as documentation for future developers that work on your project. Take the time to keep your test code legible and unambiguous.