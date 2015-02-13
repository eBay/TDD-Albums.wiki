Let's make an app!

We'll start with some low-level jobs in our networking stack: data serialization. We will handle three tasks:

* Serializing a network response to NSData
* Serializing a network response to JSON
* Serializing a network response to UIImage

Let's start with NSData. Our job is to take a typical network response from Cocoa and return an NSData instance if that network response is valid. We want to take into consideration the HTTP status code: if a server returns 404, we want to return a nil data instance.

Cocoa network responses typically come with a group of three objects:

* NSData
* NSURLResponse
* NSError

We'll be working with these a lot. It will save us a little trouble if we create a simple wrapper class to group these three together. Create a new Objective-C library class called `TDD_NetworkResponse`.

> Select only your library target when you add a new library class. It should not be necessary to explicitly add your new class to your test target. Select only your test target when you add a new test class. Keeping your test resources out of your shipping product keeps your app or library smaller and more efficient. We do not need to ship our test code.

All we need for this class are three properties:

`TDD_NetworkResponse.h`
```
@interface TDD_NetworkResponse: NSObject

@property (nonatomic, strong) NSData *data;
@property (nonatomic, strong) NSError *error;
@property (nonatomic, strong) NSURLResponse *response;

@end
```

That's all we need for this class. Why did we not have to write any tests? This class contains no business logic of its own. It's purpose is only to wrap three distinct object instances. We will implicitly test this class when we explicitly test the classes that make use of it.

Now, we'll create the class that will return NSData if this network response is valid. Create a new Objective-C library class called `TDD_NetworkDataHandler`. Create a new Swift test class called `NetworkDataHandlerTestCase`.

> Creating your first Swift test class will trigger Xcode to offer you a Swift bridging header. This is how your Swift test classes will make use of your Objective-C library classes.

Our new class will only need one public method:

`TDD_NetworkDataHandler.h`
```
#import "TDD_NetworkResponse.h"

@interface TDD_NetworkDataHandler: NSObject

@end

@interface TDD_NetworkDataHandler (Data)

+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error;

@end
```

The job of this method is to analyze a network response and determine whether or not valid data should be returned. We will also create an appropriate error object if no data was returned.

It's almost time to write the implementation code for our new method. There is one important step that must happen before that. Let's write our first test!

> Make sure your new library class is included in your Swift bridging header. Your test target will refuse to build if Swift is not able to find your Objective-C code.

`NetworkDataHandlerTestCase.swift`
```
import XCTest

final class NetworkDataHandlerTestCase: XCTestCase {
    
    
}

extension NetworkDataHandlerTestCase {
    
    func test() {
        
        XCTAssertTrue(TDD_NetworkDataHandler.dataWithResponse(nil, error: nil) == nil)
        
    }
    
}
```

Go ahead and hit Command-U to run your tests. Your test should fail because of an unrecognized selector. This makes a lot of sense. We declared the method in our interface. We never wrote any implementation. Let's fix that and make our test pass. Here is an important point: we are going to write the least amount of code necessary to make this test pass.

`TDD_NetworkDataHandler.m`
```
#import "TDD_NetworkDataHandler.h"

@implementation TDD_NetworkDataHandler

@end

@implementation TDD_NetworkDataHandler (Data)

+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    return 0;
    
}

@end
```

Command-U. Your test should pass! This implementation is obviously not going to do the job when we have real network data. There has to be more logic. We will have three basic scenarios to deal with:

* The network returns with a status code that is not 200
* The network returns with a 200 status code, but no valid data
* The network returns with a 200 status code and valid data

Before discovering TDD, your first instinct might to to start writing this code in `TDD_NetworkDataHandler`. Doing TDD means that you write app code to make your test code pass. Your test code is what comes first. Let's stick with this approach and see how it works.

There are going to be a few repetitive tasks we do in our test code. There are going to be many places where we want to instantiate an empty set of data. Let's create some helper functions that will come in handy as we move along.

`Shared.swift`
```
import Foundation

func DataTestDouble() -> NSData {
    
    var bytes = ([0] as [UInt8])
    
    return NSData(bytes: &bytes, length: 1)
    
}

func ErrorTestDouble() -> NSError {
    
    return NSError(domain: "domain", code: 0, userInfo: nil)
    
}

func RequestTestDouble() -> NSURLRequest {
    
    return NSURLRequest(URL: URLTestDouble())
    
}

func ResponseTestDouble() -> NSURLResponse {
    
    return NSHTTPURLResponse(URL: URLTestDouble(), statusCode: 200, HTTPVersion: nil, headerFields: nil)!
    
}

func URLTestDouble() -> NSURL {
    
    return NSURL(string: "http://localhost/")!
    
}
```

We will keep this code only in our test target. We do not need to ship this in our product.

Now we can start testing our data handler object with responses that simulate real network conditions. Let's start with the conditions where our network returns with a status code that is not 200. This condition will create an error object. Let's add some constant values to describe that error.

`TDD_NetworkDataHandler.h`
```
FOUNDATION_EXTERN NSString *const TDD_NetworkDataHandler_ErrorDomain;

FOUNDATION_EXTERN const NSInteger TDD_NetworkDataHandler_ResponseError;
```

`TDD_NetworkDataHandler.m`
```
NSString *const TDD_NetworkDataHandler_ErrorDomain = @"TDD_NetworkDataHandler_ErrorDomain";

const NSInteger TDD_NetworkDataHandler_ResponseError = 2;
```

Let's write a test that makes sure this error is being returned when the network response is appropriate.

`NetworkDataHandlerTestCase.swift`
```
final class NetworkDataHandlerTestCase: XCTestCase {
    
    var error: NSError?
    
    lazy var response = TDD_NetworkResponse()
    
}

extension NetworkDataHandlerTestCase {
    
    func test() {
        
        self.response.error = ErrorTestDouble()
        
        XCTAssertTrue(TDD_NetworkDataHandler.dataWithResponse(self.response, error: &self.error) == nil)
        
        XCTAssertTrue(self.error!.domain == TDD_NetworkDataHandler_ErrorDomain)
        
        XCTAssertTrue(self.error!.code == TDD_NetworkDataHandler_ResponseError)
        
        XCTAssertTrue(self.error!.userInfo![NSUnderlyingErrorKey]! === self.response.error)
        
    }
    
}
```

We have here a scenario where no network status code is provided. Our network did return an error object. We now want to check that the error returned by the data handler was built with the correct domain and error code. We would also like for the original network error to be included as an underlying error of the final error returned to us.

> You might notice that our test class now has instance variables. This is ok. Your test target will build a fresh instance of your test class for each test that executes. Creating instance variables is a handy place to put object instances that you plan to work with across several lines of code.

Command-U. Your test code should crash. This should come from telling Swift to force-unwrap the error instance variable. This makes sense. Our class was counting on the data handler to create this error for us. Let's write the least amount of library code to make these tests pass.

`TDD_NetworkDataHandler.m`
```
+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    if (error) {
        
        NSDictionary *userInfo = @{NSUnderlyingErrorKey:[response error]};
        
        *error = [[NSError alloc] initWithDomain: TDD_NetworkDataHandler_ErrorDomain code: TDD_NetworkDataHandler_ResponseError userInfo: userInfo];
        
    }
    
    return 0;
    
}
```

Command-U. Your tests should pass!