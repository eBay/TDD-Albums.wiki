Our next task is to create a class that will serialize a network response to `UIImage`. This is how we will fetch the album artwork for our table view. Let's follow the pattern from our JSON handler. We will create an image handler class that makes use of our data handler class from before. Create a new Objective-C library class called `TDD_NetworkImageHandler`. Create a new Swift test class called `NetworkImageHandlerTestCase`. Add one method declaration to `TDD_NetworkImageHandler`.

`TDD_NetworkImageHandler.h`
```
@import UIKit;

#import "TDD_NetworkDataHandler.h"

@interface TDD_NetworkImageHandler: NSObject

@end

@interface TDD_NetworkImageHandler (Image)

+ (id)imageWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error;

@end
```

Let's write the test code for this method.

`NetworkImageHandlerTestCase.swift`
```
import XCTest

final class NetworkImageHandlerTestCase: XCTestCase {
    
    
    
}

extension NetworkImageHandlerTestCase {
    
    func test() {
        
        XCTAssert(TDD_NetworkImageHandler.imageWithResponse(nil, error: nil) == nil)
        
    }
    
}
```

Command-U. Test crashes. Write a simple implementation to make your test pass.

`TDD_NetworkImageHandler.m`
```
#import "TDD_NetworkImageHandler.h"

@implementation TDD_NetworkImageHandler

@end

@implementation TDD_NetworkImageHandler (Image)

+ (id)imageWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing *)error {
    
    return 0;
    
}

@end
```

Command-U. Test passes. Let's put a little thought to how our class is going to function. We want to take our network response and determine if valid data exists. That is the job of our data handler. If that data exists, we want to create an image out of that data. It looks like we can use the existing functionality of the `UIImage` class to serialize an image from data. Let's start by confirming that our image handler is speaking correctly to its data handler. We will use the dependency-injection techniques again for this task. Let's start by creating a protocol that we expect our data handler class to conform to.

`TDD_NetworkImageHandler.h`
```
@protocol TDD_NetworkImageHandler_DataHandlerType <NSObject>

+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error;

@end
```

We will add a class method for our image handler to return the data handler class it will be using.

`TDD_NetworkImageHandler.h`
```
@interface TDD_NetworkImageHandler (Class)

+ (Class <TDD_NetworkImageHandler_DataHandlerType>)dataHandlerClass;

@end
```

Let's write the test for what we expect this method to return.

`NetworkImageHandlerTestCase.swift`
```
extension NetworkImageHandlerTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_NetworkImageHandler.dataHandlerClass()! === TDD_NetworkDataHandler.self)
        
    }
    
}
```

Command-U. Test crashes. Let's write a method implementation that will pass this test.

`TDD_NetworkImageHandler.m`
```
@implementation TDD_NetworkImageHandler (Class)

+ (Class <TDD_NetworkImageHandler_DataHandlerType>)dataHandlerClass {
    
    return [TDD_NetworkDataHandler class];
    
}

@end
```

Command-U. Test passes. Our production image handler will be speaking to our production data handler. Let's create a data handler test-double for our testing purposes.

`NetworkImageHandlerTestCase.swift`
```
var NetworkImageHandler_DataHandlerTestDouble_Data: NSData?

var NetworkImageHandler_DataHandlerTestDouble_Error: NSError?

var NetworkImageHandler_DataHandlerTestDouble_Response: TDD_NetworkResponse?

final class NetworkImageHandler_DataHandlerTestDouble: NSObject, TDD_NetworkImageHandler_DataHandlerType {
    
    class func dataWithResponse(response: TDD_NetworkResponse, error: NSErrorPointer) -> NSData? {
        
        NetworkImageHandler_DataHandlerTestDouble_Response = response
        
        if error != nil {
            
            error.memory = NetworkImageHandler_DataHandlerTestDouble_Error
            
        }
        
        return NetworkImageHandler_DataHandlerTestDouble_Data
        
    }
    
}
```

This should look familiar. We are creating a simple class that conforms to the protocol we defined. The only job that class performs is to hold a reference to the objects that our function was called with and the object our function returns. Let's create a subclass of our image handler class that we will use for testing. This new subclass will use our data handler test-double.

`NetworkImageHandlerTestCase.swift`
```
final class NetworkImageHandlerTestDouble: TDD_NetworkImageHandler {
    
    override class func dataHandlerClass() -> AnyClass {
        
        return NetworkImageHandler_DataHandlerTestDouble.self
        
    }
    
}
```

We can now make use of a test against this test-double. Let's start with renaming `test` to `testError`. We will test for the case when no valid data is returned by our data handler.

```
final class NetworkImageHandlerTestCase: XCTestCase {
    
    var error: NSError?
    
    lazy var response = TDD_NetworkResponse()
    
    override func tearDown() {
        
        NetworkImageHandler_DataHandlerTestDouble_Data = nil
        
        NetworkImageHandler_DataHandlerTestDouble_Error = nil
        
        NetworkImageHandler_DataHandlerTestDouble_Response = nil
        
    }
    
}

extension NetworkImageHandlerTestCase {
    
    func testError() {
        
        NetworkImageHandler_DataHandlerTestDouble_Error = ErrorTestDouble()
        
        XCTAssert(NetworkImageHandlerTestDouble.imageWithResponse(self.response, error: &self.error) == nil)
        
        XCTAssert(NetworkImageHandler_DataHandlerTestDouble_Response! === self.response)
        
        XCTAssert(self.error! === NetworkImageHandler_DataHandlerTestDouble_Error)
        
    }
    
}
```

Command-U. Test crashes. We need to write implementation code for our image handler to speak to our data handler.

`TDD_NetworkImageHandler.m`
```
+ (id)imageWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing *)error {
    
    [[self dataHandlerClass] dataWithResponse: response error: error];
    
    return 0;
    
}
```

Command-U. Test passes. Our next step is to pass our valid data to `UIImage` for serialization. Remember our principle of dependency-injection. We do not need to pass data to a production `UIImage` class for testing. We will create a test-double class and test that we are speaking to this test-double correctly. Let's define a protocol with the methods we need from `UIImage`.

`TDD_NetworkImageHandler.h`
```
@protocol TDD_NetworkImageHandler_ImageType <NSObject>

+ (id <TDD_NetworkImageHandler_ImageType>)alloc;

- (id <TDD_NetworkImageHandler_ImageType>)initWithData:(NSData *)data scale:(CGFloat)scale;

@end
```

Define a class method to return the image class our image handler class is speaking to.

`TDD_NetworkImageHandler.h`
```
@interface TDD_NetworkImageHandler (Class)

+ (Class <TDD_NetworkImageHandler_DataHandlerType>)dataHandlerClass;
+ (Class <TDD_NetworkImageHandler_ImageType>)imageClass;

@end
```

Write your test for the behavior you expect from your production image handler.

`NetworkImageHandlerTestCase.swift`
```
func testClass() {
    
    XCTAssert(TDD_NetworkImageHandler.dataHandlerClass()! === TDD_NetworkDataHandler.self)
    
    XCTAssert(TDD_NetworkImageHandler.imageClass()! === UIImage.self)
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_NetworkImageHandler.m`
```
@implementation TDD_NetworkImageHandler (Class)

+ (Class <TDD_NetworkImageHandler_DataHandlerType>)dataHandlerClass {
    
    return [TDD_NetworkDataHandler class];
    
}

+ (Class <TDD_NetworkImageHandler_ImageType>)imageClass {
    
    return [UIImage class];
    
}

@end
```

Command-U. Your test passes. You have confirmed that your production image handler will speak to a production `UIImage`. Let's build a test-double image class that we will use for testing.

`NetworkImageHandlerTestCase.swift`
```
final class NetworkImageHandler_ImageTestDouble: NSObject, TDD_NetworkImageHandler_ImageType {
    
    var data: NSData?
    
    var scale: CGFloat?
    
    convenience init(data: NSData, scale: CGFloat) {
        
        self.init()
        
        self.data = data
        
        self.scale = scale
        
    }
    
}
```

Remember, all we are concerned about is proving that our image handler is speaking to this class correctly. We do not need to replicate the image serialization logic that comes with `UIImage`. Update your image handler testing subclass to use this new test-double image class.

`NetworkImageHandlerTestCase.swift`
```
final class NetworkImageHandlerTestDouble: TDD_NetworkImageHandler {
    
    override class func dataHandlerClass() -> AnyClass {
        
        return NetworkImageHandler_DataHandlerTestDouble.self
        
    }
    
    override class func imageClass() -> AnyClass {
        
        return NetworkImageHandler_ImageTestDouble.self
        
    }
    
}
```

We can now write the test for our image serialization. Let's simulate a network response with valid data.

`NetworkImageHandlerTestCase.swift`
```
func testSuccess() {
    
    NetworkImageHandler_DataHandlerTestDouble_Data = DataTestDouble()
    
    NetworkImageHandler_DataHandlerTestDouble_Error = ErrorTestDouble()
    
    NetworkImageHandlerTestDouble.imageWithResponse(self.response, error: &self.error)
    
    XCTAssert(NetworkImageHandler_DataHandlerTestDouble_Response! === self.response)
    
    XCTAssert(self.error! === NetworkImageHandler_DataHandlerTestDouble_Error)
    
}
```

Command-U. This test passes. Let's add two tests to check for the data passed to our image class.

`NetworkImageHandlerTestCase.swift`
```
func testSuccess() {
    
    NetworkImageHandler_DataHandlerTestDouble_Data = DataTestDouble()
    
    NetworkImageHandler_DataHandlerTestDouble_Error = ErrorTestDouble()
    
    let image = (NetworkImageHandlerTestDouble.imageWithResponse(self.response, error: &self.error) as! NetworkImageHandler_ImageTestDouble)
    
    XCTAssert(image.data! === NetworkImageHandler_DataHandlerTestDouble_Data)
    
    XCTAssert(image.scale == 0)
    
    XCTAssert(NetworkImageHandler_DataHandlerTestDouble_Response! === self.response)
    
    XCTAssert(self.error! === NetworkImageHandler_DataHandlerTestDouble_Error)
    
}
```

Command-U. Our test crashes because we did not create a new image instance. Let's fix our implementation.

`TDD_NetworkImageHandler.m`
```
+ (id)imageWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing *)error {
    
    NSData *data = [[self dataHandlerClass] dataWithResponse: response error: error];
    
    if (data) {
        
        return [[[self imageClass] alloc] initWithData: data scale: 0];
        
    }
    
    return 0;
    
}
```

Command-U. Our test passes. Let's look at one more detail before we finish. We are creating our image with zero scale. It looks like the Cocoa documentation is not clear if this is acceptable. Let's assume that we must know our screen scale before we serialize our data. We will query `UIScreen` for this value. Instead of speaking to `UIScreen` for testing, let's follow with our techniques of dependency-injection and speak to a test-double class pretending to be `UIScreen`. First, create the protocol we need our test-double to follow.

`TDD_NetworkImageHandler.h`
```
@protocol TDD_NetworkImageHandler_ScreenType <NSObject>

+ (id <TDD_NetworkImageHandler_ScreenType>)mainScreen;

@property (nonatomic, readonly) CGFloat scale;

@end
```

Add a class method for returning the screen class we plan to use.

`TDD_NetworkImageHandler.h`
```
@interface TDD_NetworkImageHandler (Class)

+ (Class <TDD_NetworkImageHandler_DataHandlerType>)dataHandlerClass;
+ (Class <TDD_NetworkImageHandler_ImageType>)imageClass;
+ (Class <TDD_NetworkImageHandler_ScreenType>)screenClass;

@end
```

Write your failing test.

`NetworkImageHandlerTestCase.swift`
```
func testClass() {
    
    XCTAssert(TDD_NetworkImageHandler.dataHandlerClass()! === TDD_NetworkDataHandler.self)
    
    XCTAssert(TDD_NetworkImageHandler.imageClass()! === UIImage.self)
    
    XCTAssert(TDD_NetworkImageHandler.screenClass()! === UIScreen.self)
    
}
```

Command-U. Test crashes. Write the implementation code to make your test pass.

`TDD_NetworkImageHandler.m`
```
@implementation TDD_NetworkImageHandler (Class)

+ (Class <TDD_NetworkImageHandler_DataHandlerType>)dataHandlerClass {
    
    return [TDD_NetworkDataHandler class];
    
}

+ (Class <TDD_NetworkImageHandler_ImageType>)imageClass {
    
    return [UIImage class];
    
}

+ (Class <TDD_NetworkImageHandler_ScreenType>)screenClass {
    
    return [UIScreen class];
    
}

@end
```

Command-U. Test passes. Construct a test-double class that conforms to the protocol we have defined.

`NetworkImageHandlerTestCase.swift`
```
let NetworkImageHandler_ScreenTestDouble_MainScreen = NetworkImageHandler_ScreenTestDouble()

final class NetworkImageHandler_ScreenTestDouble: NSObject, TDD_NetworkImageHandler_ScreenType {
    
    let scale = (3.14 as CGFloat)
    
    class func mainScreen() -> TDD_NetworkImageHandler_ScreenType {
        
        return NetworkImageHandler_ScreenTestDouble_MainScreen
        
    }
    
}
```

Make sure our testing subclass uses this test-double screen.

`NetworkImageHandlerTestCase.swift`
```
final class NetworkImageHandlerTestDouble: TDD_NetworkImageHandler {
    
    override class func dataHandlerClass() -> AnyClass {
        
        return NetworkImageHandler_DataHandlerTestDouble.self
        
    }
    
    override class func imageClass() -> AnyClass {
        
        return NetworkImageHandler_ImageTestDouble.self
        
    }
    
    override class func screenClass() -> AnyClass {
        
        return NetworkImageHandler_ScreenTestDouble.self
        
    }
    
}
```

Let's go back to `testSuccess` and test for the correct scale being passed to our image class.

> The value returned by our fake screen class is arbitrary. Our only goal is to prove that the value returned by our screen class is the same value passed to our image class.

`NetworkImageHandlerTestCase.swift`
```
func testSuccess() {
    
    NetworkImageHandler_DataHandlerTestDouble_Data = DataTestDouble()
    
    NetworkImageHandler_DataHandlerTestDouble_Error = ErrorTestDouble()
    
    let image = (NetworkImageHandlerTestDouble.imageWithResponse(self.response, error: &self.error) as! NetworkImageHandler_ImageTestDouble)
    
    XCTAssert(image.data! === NetworkImageHandler_DataHandlerTestDouble_Data)
    
    XCTAssert(image.scale == 3.14)
    
    XCTAssert(NetworkImageHandler_DataHandlerTestDouble_Response! === self.response)
    
    XCTAssert(self.error! === NetworkImageHandler_DataHandlerTestDouble_Error)
    
}
```

Command-U. Test fails. Let's write the implementation code to query the scale value from our screen class.

`TDD_NetworkImageHandler.m`
```
+ (id)imageWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing *)error {
    
    NSData *data = [[self dataHandlerClass] dataWithResponse: response error: error];
    
    if (data) {
        
        CGFloat scale = [[[self screenClass] mainScreen] scale];
        
        return [[[self imageClass] alloc] initWithData: data scale: scale];
        
    }
    
    return 0;
    
}
```

Command-U. Test passes! We should now feel confident that our image handler class is doing the correct work to return an image from valid data.

You might notice some similarity between `TDD_NetworkJSONHandler` and `TDD_NetworkImageHandler`. Both classes contain similar code to speak to `TDD_NetworkDataHandler`. Let's see if we can factor out some common functionality to improve the design of what we have built. Create a new Objective-C library class called `TDD_NetworkHandler`.

`TDD_NetworkHandler.h`
```
#import "TDD_NetworkDataHandler.h"

@interface TDD_NetworkHandler: NSObject

@end
```

Have our JSON handler and image handler inherit from this new class.

`TDD_NetworkImageHandler.h`
```
#import "TDD_NetworkHandler.h"

@interface TDD_NetworkImageHandler: TDD_NetworkHandler

@end
```

`TDD_NetworkJSONHandler.h`
```
#import "TDD_NetworkHandler.h"

@interface TDD_NetworkJSONHandler: TDD_NetworkHandler

@end
```

Command-U. Tests pass. It looks like our refactoring has not broken any of our functionality. Let's keep going.

`TDD_NetworkHandler.h`
```
@protocol TDD_NetworkHandler_DataHandlerType <NSObject>

+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error;

@end

@interface TDD_NetworkHandler (Class)

+ (Class <TDD_NetworkHandler_DataHandlerType>)dataHandlerClass;

@end
```

`TDD_NetworkHandler.m`
```
@implementation TDD_NetworkHandler (Class)

+ (Class <TDD_NetworkHandler_DataHandlerType>)dataHandlerClass {
    
    return [TDD_NetworkDataHandler class];
    
}

@end
```

Command-U. Tests pass. Let's remove the code from our image handler and JSON handler to return a data handler class.

`TDD_NetworkImageHandler.h`
```
@interface TDD_NetworkImageHandler (Class)

+ (Class <TDD_NetworkImageHandler_ImageType>)imageClass;
+ (Class <TDD_NetworkImageHandler_ScreenType>)screenClass;

@end
```

`TDD_NetworkImageHandler.m`
```
@implementation TDD_NetworkImageHandler (Class)

+ (Class <TDD_NetworkImageHandler_ImageType>)imageClass {
    
    return [UIImage class];
    
}

+ (Class <TDD_NetworkImageHandler_ScreenType>)screenClass {
    
    return [UIScreen class];
    
}

@end
```

`TDD_NetworkJSONHandler.h`
```
@interface TDD_NetworkJSONHandler (Class)

+ (Class <TDD_NetworkJSONHandler_JSONSerializationType>)jsonSerializationClass;

@end
```

`TDD_NetworkJSONHandler.m`
```
@implementation TDD_NetworkJSONHandler (Class)

+ (Class <TDD_NetworkJSONHandler_JSONSerializationType>)jsonSerializationClass {
    
    return [NSJSONSerialization class];
    
}

@end
```

Command-U. Tests pass. We can now remove the data handler protocols that we defined in our image handler and our JSON handler. Just make your two data handler test-double classes conform to `TDD_NetworkHandler_DataHandlerType`.

You are beginning to see how TDD enables you to feel confident when you refactor your application. You are still using the same tests that you always have. Run those tests at each step of your refactoring. Your tests will tell you when your refactoring has broken the functionality that your tests expected.

A good idea now would be to take a breath and look at the architecture of what we have just completed. We started with a class that determines whether or not data is valid from a network response. We then made use of that class in two more classes. There is an alternative approach we could have gone for. Suppose that our JSON handler and our image handler inherited from a common superclass. This superclass is where we wrote the logic to determine if network data was valid. Instead of giving our JSON handler a class to use for data handling, our JSON handler already knows how to handler data on its own. Let's consider the implications for our tests. You write test code for arbitrary classes you define. As far as your test code is concerned, it needs to test that arbitrary class with confidence. This would imply that your tests for your JSON handler and your image handler would both need to test the functionality of your data handler. Any additional class we create to serialize network data to a new object would also need to test this functionality. By breaking the data handling to a distinct class and using dependency-injection, we only have to test the data handling functionality in one place. The rest of the time, we only have to test that our new classes are speaking correctly to our data handler.

This is an example of creating clean test code that influences the design decisions you make in your app code. Many developers who never practice or study TDD create software where class hierarchies are narrow, but deep. After learning TDD, those developers will create software where class hierarchies are wide, but shallow.