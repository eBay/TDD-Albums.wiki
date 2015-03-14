Let's make an app!

At this point, I will assume that you have all seen the arguments for why you should be using TDD. I will also assume that you agree with those arguments. The goal of this tutorial is not to persuade you to use TDD. There are plenty of resources already out there from developers like [Uncle Bob](http://blog.8thlight.com/uncle-bob/archive.html) and [Jon Reid](http://qualitycoding.org) that do a great job of arguing why TDD is a good idea.

The goal of this tutorial is to walk you through building a small application, using TDD every step of the way. We'll build an iPhone application for displaying the top 100 albums on the iTunes Store. Our application will make a network request to the iTunes server, then display the response in a table view. We will see how to build a TDD networking stack. We will also practice some simple model-view-controller patterns with TDD.

We'll start with some low-level jobs in our networking stack: data serialization. We will handle three tasks:

* Serializing a network response to NSData
* Serializing a network response to JSON
* Serializing a network response to UIImage

Let's start with NSData. Our job is to take a typical network response from Cocoa and return an NSData instance if that network response is valid. We want to take into consideration the HTTP status code: if a server returns 404, we want to return a nil data instance.

Cocoa network responses typically come in a group of three objects:

* NSData
* NSURLResponse
* NSError

We'll be working with these a lot. It will save us a little trouble if we create a simple wrapper class to group these three together. Create a new Objective-C library class called `TDD_NetworkResponse`.

> When you add a new library class, add this class to both your library target and your test target. As of this writing, it seems that the Swift compiler will not always see your library classes unless they are explicitly added to your test target. On the other hand, select only your test target when you add a new test class. Keeping your test resources out of your shipping product keeps your application, or library, smaller and more efficient. We do not need to ship our test code.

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

> Make sure your new library class is included in your Swift bridging header. Your test target will refuse to build if Swift is not able to find your Objective-C code. For the rest of this tutorial, you should go ahead and always add your new Objective-C classes to your bridging header.

`NetworkDataHandlerTestCase.swift`
```
import XCTest

final class NetworkDataHandlerTestCase: XCTestCase {
    
    
}

extension NetworkDataHandlerTestCase {
    
    func test() {
        
        XCTAssert(TDD_NetworkDataHandler.dataWithResponse(nil, error: nil) == nil)
        
    }
    
}
```

Go ahead and hit Command-U to run your tests. Your test should fail because of an unrecognized selector. This makes sense. We declared the method in our interface. We never wrote any implementation. Let's fix that and make our test pass. Here is an important point: we are going to write the least amount of code necessary to make this test pass.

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

Before discovering TDD, your first instinct might be to to start writing this code in `TDD_NetworkDataHandler`. Practicing TDD means that you write app code to make your test code pass. Your test code is what comes first. Let's stick with this approach and see how it works.

> The `XCTAssert` function will evaluate the expression passed and will fail your test when the value is false. There is a whole family of test functions that offer functionality for common tasks, like checking if two objects are equal. This tutorial is built strictly using `XCTAssert`. This gives us a consistent approach for learning. There is also value in the clarity of being able to see, and control, exactly what is being tested.

There are going to be many places where we want to instantiate an empty set of data. There are going to be a few more repetitive tasks we do in our test code. Let's create some helper functions that will come in handy as we move along.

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

Let's start testing our data handler object with responses that simulate real network conditions. We will start with the condition where our network returns with a status code that is not 200. This condition will create an error object. Let's add some constant values to describe that error.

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

Let's write a test that makes sure this error is being returned when the network response matches this pattern.

`NetworkDataHandlerTestCase.swift`
```
final class NetworkDataHandlerTestCase: XCTestCase {
    
    var error: NSError?
    
    lazy var response = TDD_NetworkResponse()
    
}

extension NetworkDataHandlerTestCase {
    
    func test() {
        
        self.response.error = ErrorTestDouble()
        
        XCTAssert(TDD_NetworkDataHandler.dataWithResponse(self.response, error: &self.error) == nil)
        
        XCTAssert(self.error!.domain == TDD_NetworkDataHandler_ErrorDomain)
        
        XCTAssert(self.error!.code == TDD_NetworkDataHandler_ResponseError)
        
        XCTAssert(self.error!.userInfo![NSUnderlyingErrorKey]! === self.response.error)
        
    }
    
}
```

We have here a scenario where no network status code is provided. Our network did return an error object. Our network did not return a data object. We now want to check that the error returned by the data handler was built with the correct domain and error code. We would also like for the original network error to be included as an underlying error of the data handler error returned to us.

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

> TDD developers encourage that every one of your test functions should only be testing one thing. That does not necessarily imply that every test function should call only one `XCTAssert`. In the case that we just saw, we made four calls of `XCTAssert`. However, each of these calls was made to check the result of one call of the `dataWithResponse:error:` method. When we say that we try to "test one thing" we will take that to imply that every one of our test functions is designed to test the result of calling only one public method defined in our library code. If the cleanest way to test that result is by calling `XCTAssert` multiple times, that is what we will do. If a situation ever arises where you feel that one test function needs to call multiple library methods sequentially, it might be a sign that your library is not architected in the cleanest way possible. Your test code is not there to support your application code. Your application code is there to support your test code. Start with clean test code, and this will frequently lead you to clean application code.

You might notice something dangerous about the library code that we just wrote. Let's create a new test to show what we have to be worried about.

`NetworkDataHandlerTestCase.swift`
```
func testResponseError() {
    
    XCTAssert(TDD_NetworkDataHandler.dataWithResponse(self.response, error: &self.error) == nil)
    
    XCTAssert(self.error!.domain == TDD_NetworkDataHandler_ErrorDomain)
    
    XCTAssert(self.error!.code == TDD_NetworkDataHandler_ResponseError)
    
    XCTAssert(self.error!.userInfo![NSUnderlyingErrorKey] == nil)
    
}

func testResponseErrorWithUnderlyingError() {
    
    self.response.error = ErrorTestDouble()
    
    XCTAssert(TDD_NetworkDataHandler.dataWithResponse(self.response, error: &self.error) == nil)
    
    XCTAssert(self.error!.domain == TDD_NetworkDataHandler_ErrorDomain)
    
    XCTAssert(self.error!.code == TDD_NetworkDataHandler_ResponseError)
    
    XCTAssert(self.error!.userInfo![NSUnderlyingErrorKey]! === self.response.error)
    
}
```

We will rename our original test from `test` to `testResponseErrorWithUnderlyingError`. We will create a new test called `testResponseError`. This new test assumes that our network did not bother to create an error object for our response. We will expect the data handler to return the same error domain and code. There should not be an underlying error because the original network response did not provide an error.

> There are a few rules to follow when naming your test methods. Test methods must always start with `test`. Test methods must take no parameters and return no values. Other than that, you are free to be creative when naming your tests. Unambiguous names can make it very easy to quickly determine what functionality has broken in your app if you make a change that causes a test to fail.

Command-U. Your new test should crash. Why would this test fail when the other test passed? Your response error is nil. Looking back at your data handler shows that you did not check if the response error was nil before trying to create a dictionary literal. Let's fix that.

`TDD_NetworkDataHandler.m`
```
+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    if (error) {
        
        NSDictionary *userInfo = ([response error] ? @{NSUnderlyingErrorKey:[response error]} : 0);
        
        *error = [[NSError alloc] initWithDomain: TDD_NetworkDataHandler_ErrorDomain code: TDD_NetworkDataHandler_ResponseError userInfo: userInfo];
        
    }
    
    return 0;
    
}
```

Command-U. Your tests pass!

> Our data handler code contains two logical steps to check if objects are not nil before proceeding. The first check is to see if the error reference passed in is not nil. The next check is to see if the network response error is not nil. The first check was written automatically by us without a corresponding test method that explicitly passed in a nil error reference. The second check was not written automatically by us. The second check was written to make a new test method pass. Would it have been appropriate to only have included the first check after writing a failing test? Would it have been appropriate to automatically write the second test without waiting for a failing test? It is a matter of personal taste. As Jon Reid used to say: "Whatever makes you sleep better at nights." The first check is a low-level detail of the C language: pointers may only be dereferenced if they are not equal to nil. The second check is not quite so clear what the logic should be. Writing a test before creating this check feels appropriate.

Let's take a look at the next scenario for our data handler: a 200 status code with empty data. First, we'll create a new error status code for the data handler to indicate this situation.

`TDD_NetworkDataHandler.h
```
FOUNDATION_EXTERN const NSInteger TDD_NetworkDataHandler_DataError;
```

`TDD_NetworkDataHandler.m
```
const NSInteger TDD_NetworkDataHandler_DataError = 1;
```

Now, let's construct a new test for how we expect our data handler to deal with this problem.

`NetworkDataHandlerTestCase.swift
```
func testDataErrorWithUnderlyingError() {
    
    self.response.error = ErrorTestDouble()
    
    self.response.response = ResponseTestDouble()
    
    XCTAssert(TDD_NetworkDataHandler.dataWithResponse(self.response, error: &self.error) == nil)
    
    XCTAssert(self.error!.domain == TDD_NetworkDataHandler_ErrorDomain)
    
    XCTAssert(self.error!.code == TDD_NetworkDataHandler_DataError)
    
    XCTAssert(self.error!.userInfo![NSUnderlyingErrorKey]! === self.response.error)
    
}
```

Command-U. Your test should fail. It looks like the error code being returned is not equal to `TDD_NetworkDataHandler_DataError`. It should be clear why this is happening. Our data handler is only returning one type of error. The status of the response is not being considered. Let's work on this and make our test pass. When the status code is 200, we want our new branch of code to execute. When the status code is not 200, we want our original code to execute.

`TDD_NetworkDataHandler.m
```
@implementation NSHTTPURLResponse (TDD_NetworkDataHandler)

- (NSInteger)tdd_statusCode {
    
    return [self statusCode];
    
}

@end

@implementation NSURLResponse (TDD_NetworkDataHandler)

- (NSInteger)tdd_statusCode {
    
    return 0;
    
}

@end

@implementation TDD_NetworkDataHandler

@end

@implementation TDD_NetworkDataHandler (Data)

+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    switch ([[response response] tdd_statusCode]) {
            
        case 200:
        {
            if (error) {
                
                NSDictionary *userInfo = @{NSUnderlyingErrorKey:[response error]};
                
                *error = [[NSError alloc] initWithDomain: TDD_NetworkDataHandler_ErrorDomain code: TDD_NetworkDataHandler_DataError userInfo: userInfo];
                
            }
            
            break;
        }
        default:
        {
            if (error) {
                
                NSDictionary *userInfo = ([response error] ? @{NSUnderlyingErrorKey:[response error]} : 0);
                
                *error = [[NSError alloc] initWithDomain: TDD_NetworkDataHandler_ErrorDomain code: TDD_NetworkDataHandler_ResponseError userInfo: userInfo];
                
            }
            
            break;
        }
            
    }
    
    return 0;
    
}

@end
```

Command-U. Your tests pass, including the original tests that we previously wrote. This is an important benefit of TDD. We have the ability to add new functionality while also making sure that the original functionality has not been compromised.

> The Objective-C category is implemented as a matter of personal style. Our `TDD_NetworkResponse` has an instance variable of type `NSURLResponse`. We want a safe way to query that object for `statusCode` when it is an `NSHTTPURLResponse`. You are free to choose an alternative method -- as long as your tests pass. TDD developers have a name for this pattern: *Red-Green-Refactor*. The first step is to write a failing test making it clear what behavior you are expecting your application to perform. The next step is to write the least amount of application code it takes to make that test pass. The final step is to turn what might have been clunky, or smelly, application code, and try to write an elegant, well-designed solution.

You might notice a problem we saw before. Let's write a new test to see what that is.

`NetworkDataHandlerTestCase.swift`
```
func testDataError() {
    
    self.response.response = ResponseTestDouble()
    
    XCTAssert(TDD_NetworkDataHandler.dataWithResponse(self.response, error: &self.error) == nil)
    
    XCTAssert(self.error!.domain == TDD_NetworkDataHandler_ErrorDomain)
    
    XCTAssert(self.error!.code == TDD_NetworkDataHandler_DataError)
    
    XCTAssert(self.error!.userInfo![NSUnderlyingErrorKey] == nil)
    
}
```

Command-U. Test crashes. We remember how to fix this. We need to check if the network error is nil before we try to build a dictionary literal.

`TDD_NetworkDataHandler.m`
```
+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    switch ([[response response] tdd_statusCode]) {
            
        case 200:
        {
            if (error) {
                
                NSDictionary *userInfo = ([response error] ? @{NSUnderlyingErrorKey:[response error]} : 0);
                
                *error = [[NSError alloc] initWithDomain: TDD_NetworkDataHandler_ErrorDomain code: TDD_NetworkDataHandler_DataError userInfo: userInfo];
                
            }
            
            break;
        }
        default:
        {
            if (error) {
                
                NSDictionary *userInfo = ([response error] ? @{NSUnderlyingErrorKey:[response error]} : 0);
                
                *error = [[NSError alloc] initWithDomain: TDD_NetworkDataHandler_ErrorDomain code: TDD_NetworkDataHandler_ResponseError userInfo: userInfo];
                
            }
            
            break;
        }
            
    }
    
    return 0;
    
}
```

Command-U. That test will now pass. Let's try to solve the final network scenario we want to deal with. Let's write a test to describe the behavior we want when the network returns a 200 status code with valid data.

`NetworkDataHandlerTestCase.swift`
```
func testSuccess() {
    
    self.response.data = DataTestDouble()
    
    self.response.response = ResponseTestDouble()
    
    XCTAssert(TDD_NetworkDataHandler.dataWithResponse(self.response, error: &self.error)! === self.response.data)
    
    XCTAssert(self.error == nil)
    
}
```

This time, we want to test that the data returned from our data handler is the same data object that was originally returned by our network. We also want to make sure that our data handler is not generating an error object.

Command-U. Our test crashes. We told Swift to unwrap a value that was nil. Let's update the data handler to return our correct data.

`TDD_NetworkDataHandler.m`
```
+ (NSData *)dataWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error {
    
    switch ([[response response] tdd_statusCode]) {
            
        case 200:
        {
            if ([response data]) {
                
                return [response data];
                
            }
            
            if (error) {
                
                NSDictionary *userInfo = ([response error] ? @{NSUnderlyingErrorKey:[response error]} : 0);
                
                *error = [[NSError alloc] initWithDomain: TDD_NetworkDataHandler_ErrorDomain code: TDD_NetworkDataHandler_DataError userInfo: userInfo];
                
            }
            
            break;
        }
        default:
        {
            if (error) {
                
                NSDictionary *userInfo = ([response error] ? @{NSUnderlyingErrorKey:[response error]} : 0);
                
                *error = [[NSError alloc] initWithDomain: TDD_NetworkDataHandler_ErrorDomain code: TDD_NetworkDataHandler_ResponseError userInfo: userInfo];
                
            }
            
            break;
        }
            
    }
    
    return 0;
    
}
```

Command-U. Our test passes. This wraps up our work for the data handler class. We now have a class, built from the ground-up using TDD, that we can trust to behave correctly. This class will come in very handy when we need to serialize JSON objects from a network response. This will be our next job.

> Uncle Bob believes that no function should be more than four lines of code. Can you refactor `dataWithResponse:error:` using helper methods so that each method is no more than four lines? Remember to run your tests frequently. If your refactoring breaks your functionality, your tests will make that clear.