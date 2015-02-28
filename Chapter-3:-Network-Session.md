We've built the classes to serialize an arbitrary network response to the objects we will need to build our table view controller. Let's look at how we plan to fetch that data from the network. We will build on top of `NSURLSession` and `NSURLSessionTask` for our networking stack. There is a little boilerplate code we need to deal with instances of these classes. Let's work on wrapper objects to manage each of these Cocoa classes for us. Let's start with `NSURLSession`. Create a new Objective-C library class called `TDD_NetworkSession` and a new Swift test case class called `NetworkSessionTestCase`. Let's start by declaring one public instance method for our library class.

`TDD_NetworkSession.h`
```
@import Foundation;

typedef void (^TDD_NetworkSession_CompletionHandler)(NSData *, NSURLResponse *, NSError *);

@interface TDD_NetworkSession: NSObject

@end

@interface TDD_NetworkSession (Task)

- (id)taskWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkSession_CompletionHandler)completionHandler;

@end
```

Write a failing test.

`NetworkSessionTestCase.swift`
```
import XCTest

final class NetworkSessionTestCase: XCTestCase {
    
    lazy var session = TDD_NetworkSession()
    
}

extension NetworkSessionTestCase {
    
    func testTask() {
        
        self.session.taskWithRequest(nil) {(data, response, error) in
            
            
            
        }
        
    }
    
}
```

Command-U. Test crashes. Write the implementation.

`TDD_NetworkSession.m`
```
@implementation TDD_NetworkSession (Task)

- (id)taskWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkSession_CompletionHandler)completionHandler {
    
    return 0;
    
}

@end
```

Command-U. Test passes. There are a couple of Cocoa classes our class will need to work from. We need to talk to `NSURLSession` and `NSURLSessionConfiguration`. We will continue with the pattern of dependency-injection and test-double classes. We will fake these Cocoa classes when we test. Let's start with `NSURLSessionConfiguration`. We'll create a protocol that we expect our test-double class to conform to.

`TDD_NetworkSession.h`
```
@protocol TDD_NetworkSession_ConfigurationType <NSObject>

+ (id <TDD_NetworkSession_ConfigurationType>)ephemeralSessionConfiguration;

@end
```

Let's add a class method for us to inject the dependency.

`TDD_NetworkSession.h`
```
@interface TDD_NetworkSession (Class)

+ (Class <TDD_NetworkSession_ConfigurationType>)configurationClass;

@end
```

Write a failing test against this method.

`NetworkSessionTestCase.swift`
```
extension NetworkSessionTestCase {
    
    func testClass() {
        
        XCTAssertTrue(TDD_NetworkSession.configurationClass()! === NSURLSessionConfiguration.self)
        
    }
    
}
```

Command-U. Test crashes. Write our implementation.

`TDD_NetworkSession.m`
```
@implementation TDD_NetworkSession (Class)

+ (Class <TDD_NetworkSession_ConfigurationType>)configurationClass {
    
    return [NSURLSessionConfiguration class];
    
}

@end
```

Command-U. Test passes. Let's create the protocol we need our next test-double to conform to.

`TDD_NetworkSession.h`
```
@protocol TDD_NetworkSession_SessionType <NSObject>

+ (id <TDD_NetworkSession_SessionType>)sessionWithConfiguration:(id <TDD_NetworkSession_ConfigurationType>)configuration delegate:(id)delegate delegateQueue:(NSOperationQueue *)delegateQueue;

- (id)dataTaskWithRequest:(NSURLRequest *)request completionHandler:(void (^)(NSData *, NSURLResponse *, NSError *))completionHandler;

@end
```

You should recognize this pattern. Add your class method to inject your dependency.

`TDD_NetworkSession.h`
```
@interface TDD_NetworkSession (Class)

+ (Class <TDD_NetworkSession_ConfigurationType>)configurationClass;
+ (Class <TDD_NetworkSession_SessionType>)sessionClass;

@end
```

Write a failing test.

`NetworkSessionTestCase.swift`
```
extension NetworkSessionTestCase {
    
    func testClass() {
        
        XCTAssertTrue(TDD_NetworkSession.configurationClass()! === NSURLSessionConfiguration.self)
        
        XCTAssertTrue(TDD_NetworkSession.sessionClass()! === NSURLSession.self)
        
    }
    
}
```

Command-U. Test crashes. Write the implementation.

`TDD_NetworkSession.m`
```
@implementation TDD_NetworkSession (Class)

+ (Class <TDD_NetworkSession_ConfigurationType>)configurationClass {
    
    return [NSURLSessionConfiguration class];
    
}

+ (Class <TDD_NetworkSession_SessionType>)sessionClass {
    
    return [NSURLSession class];
    
}

@end
```

Command-U. Test passes. Let's build the test-double classes we will use to move forward. We'll start with the configuration class.

`NetworkSessionTestCase.swift`
```
let NetworkSession_ConfigurationTestDouble_EphemeralSessionConfiguration = NetworkSession_ConfigurationTestDouble()

final class NetworkSession_ConfigurationTestDouble: NSObject, TDD_NetworkSession_ConfigurationType {
    
    class func ephemeralSessionConfiguration() -> TDD_NetworkSession_ConfigurationType {
        
        return NetworkSession_ConfigurationTestDouble_EphemeralSessionConfiguration
        
    }
    
}
```

Here is the session class.

`NetworkSessionTestCase.swift`
```
var NetworkSession_SessionTestDouble_Configuration: TDD_NetworkSession_ConfigurationType?

var NetworkSession_SessionTestDouble_Delegate: AnyObject?

var NetworkSession_SessionTestDouble_DelegateQueue: NSOperationQueue?

let NetworkSession_SessionTestDouble_Session = NetworkSession_SessionTestDouble()

final class NetworkSession_SessionTestDouble: NSObject, TDD_NetworkSession_SessionType {
    
    var completionHandler: TDD_NetworkSession_CompletionHandler?
    
    lazy var dataTask = NSObject()
    
    var request: NSURLRequest?
    
    class func sessionWithConfiguration(configuration: TDD_NetworkSession_ConfigurationType, delegate: AnyObject?, delegateQueue: NSOperationQueue?) -> TDD_NetworkSession_SessionType {
        
        NetworkSession_SessionTestDouble_Configuration = configuration
        
        NetworkSession_SessionTestDouble_Delegate = delegate
        
        NetworkSession_SessionTestDouble_DelegateQueue = delegateQueue
        
        return NetworkSession_SessionTestDouble_Session
        
    }
    
    func dataTaskWithRequest(request: NSURLRequest, completionHandler: TDD_NetworkSession_CompletionHandler) -> AnyObject {
        
        self.request = request
        
        self.completionHandler = completionHandler
        
        return self.dataTask
        
    }
    
}
```

Remember, we are not going to test Cocoa. We will test that our class speaks to our test-doubles correctly. When we assume that Cocoa works, speaking to Cocoa correctly will imply that our class will work. These functions do no work of their own other than save references to the objects passed.

Create a testing subclass of our session class. We will define this subclass to speak to our new test-double classes.

`NetworkSessionTestCase.swift`
```
final class NetworkSessionTestCase: XCTestCase {
    
    lazy var session = NetworkSessionTestDouble()
    
    override func tearDown() {
        
        NetworkSession_SessionTestDouble_Configuration = nil
        
        NetworkSession_SessionTestDouble_Delegate = nil
        
        NetworkSession_SessionTestDouble_DelegateQueue = nil
        
    }
    
}

final class NetworkSessionTestDouble: TDD_NetworkSession {
    
    override class func configurationClass() -> AnyClass {
        
        return NetworkSession_ConfigurationTestDouble.self
        
    }
    
    override class func sessionClass() -> AnyClass {
        
        return NetworkSession_SessionTestDouble.self
        
    }
    
}
```

It's time to return to our original test. Let's add some details that we expect our session class to follow. We will add a helper method to group a series of tests together.

`NetworkSessionTestCase.swift`
```
final class NetworkSessionTestCase: XCTestCase {
    
    lazy var request = RequestTestDouble()
    
    lazy var session = NetworkSessionTestDouble()
    
    var task: AnyObject?
    
    override func tearDown() {
        
        NetworkSession_SessionTestDouble_Configuration = nil
        
        NetworkSession_SessionTestDouble_Delegate = nil
        
        NetworkSession_SessionTestDouble_DelegateQueue = nil
        
    }
    
}

extension NetworkSessionTestCase {
    
    func assertSession() {
        
        XCTAssertTrue(NetworkSession_SessionTestDouble_Configuration! === NetworkSession_ConfigurationTestDouble_EphemeralSessionConfiguration)
        
        XCTAssertTrue(NetworkSession_SessionTestDouble_Delegate == nil)
        
        XCTAssertTrue(NetworkSession_SessionTestDouble_DelegateQueue == nil)
        
        XCTAssertTrue(self.task! === NetworkSession_SessionTestDouble_Session.dataTask)
        
        XCTAssertTrue(NetworkSession_SessionTestDouble_Session.request! === self.request)
        
    }
    
    func testTask() {
        
        self.task = self.session.taskWithRequest(self.request) {(data, response, error) in
            
            
            
        }
        
        self.assertSession()
        
    }
    
}
```

Command-U. Test crashes. Let's work on some implementation code to make this test pass.

`TDD_NetworkSession.m`
```
@implementation TDD_NetworkSession

- (id <TDD_NetworkSession_SessionType>)session {
    
    id <TDD_NetworkSession_ConfigurationType> ephemeralSessionConfiguration = [[[self class] configurationClass] ephemeralSessionConfiguration];
    
    return [[[self class] sessionClass] sessionWithConfiguration: ephemeralSessionConfiguration delegate: 0 delegateQueue: 0];
    
}

@end

@implementation TDD_NetworkSession (Task)

- (id)taskWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkSession_CompletionHandler)completionHandler {
    
    return [[self session] dataTaskWithRequest: request completionHandler: 0];
    
}

@end
```

Command-U. Test passes. It looks like our class is making correct use of `NSURLSessionConfiguration` to create a `NSURLSession`.