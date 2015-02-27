Our next task is to create a class that will serialize a network response to `UIImage`. This is how we will display album artwork for our table view. Let's follow the pattern from our JSON handler. We will create an image handler class that makes use of our data handler from earlier. Create a new Objective-C library class called `TDD_NetworkImageHandler`. Create a new Swift test class called `NetworkImageHandlerTestCase`. Add one method declaration to `TDD_NetworkImageHandler`.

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
        
        XCTAssertTrue(TDD_NetworkImageHandler.imageWithResponse(nil, error: nil) == nil)
        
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
        
        XCTAssertTrue(TDD_NetworkImageHandler.dataHandlerClass()! === TDD_NetworkDataHandler.self)
        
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
extension TDD_NetworkDataHandler: TDD_NetworkImageHandler_DataHandlerType {
    
    
    
}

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
        
        XCTAssertTrue(NetworkImageHandlerTestDouble.imageWithResponse(self.response, error: &self.error) == nil)
        
        XCTAssertTrue(NetworkImageHandler_DataHandlerTestDouble_Response! === self.response)
        
        XCTAssertTrue(self.error! === NetworkImageHandler_DataHandlerTestDouble_Error)
        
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

TDD_NetworkImageHandler.h`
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
        
        XCTAssertTrue(TDD_NetworkImageHandler.dataHandlerClass()! === TDD_NetworkDataHandler.self)
        
        XCTAssertTrue(TDD_NetworkImageHandler.imageClass()! === UIImage.self)
        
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
extension UIImage: TDD_NetworkImageHandler_ImageType {
    
    
    
}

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

Remember, all we are concerned about is proving that our image handler is speaking to this class correctly. We do not need to replication the image serialization logic that comes with `UIImage`. Update your image handler testing subclass to use this new test-double image class.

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
        
        XCTAssertTrue(NetworkImageHandler_DataHandlerTestDouble_Response! === self.response)
        
        XCTAssertTrue(self.error! === NetworkImageHandler_DataHandlerTestDouble_Error)
        
    }
```

Command-U. This test passes. Let's add two tests to check for the data passed to our image class.

`NetworkImageHandlerTestCase.swift`
```
    func testSuccess() {
        
        NetworkImageHandler_DataHandlerTestDouble_Data = DataTestDouble()
        
        NetworkImageHandler_DataHandlerTestDouble_Error = ErrorTestDouble()
        
        let image = (NetworkImageHandlerTestDouble.imageWithResponse(self.response, error: &self.error) as! NetworkImageHandler_ImageTestDouble)
        
        XCTAssertTrue(image.data! === NetworkImageHandler_DataHandlerTestDouble_Data)
        
        XCTAssertTrue(image.scale == 0)
        
        XCTAssertTrue(NetworkImageHandler_DataHandlerTestDouble_Response! === self.response)
        
        XCTAssertTrue(self.error! === NetworkImageHandler_DataHandlerTestDouble_Error)
        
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

Command-U. Our test passes.