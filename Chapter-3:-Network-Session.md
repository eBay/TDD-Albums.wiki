We've built the classes to serialize an arbitrary network response to the objects we will need to build our table view controller. Let's look at how we plan to fetch that response from the network. We will build on top of `NSURLSession` and `NSURLSessionTask` for our networking stack. There is a little boilerplate code we need to deal with instances of these classes. Let's work on wrapper objects to manage each of these Cocoa classes for us. Let's start with `NSURLSession`. Create a new Objective-C library class called `TDD_NetworkSession` and a new Swift test case class called `NetworkSessionTestCase`. Let's start by declaring one public instance method for our library class.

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
        
        XCTAssert(self.session.taskWithRequest(nil, completionHandler: nil) == nil)
        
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

Command-U. Test passes. There are two more Cocoa classes our class will need to work from. We need to talk to `NSURLSession` and `NSURLSessionConfiguration`. We will continue with the pattern of dependency-injection and test-double classes. We will fake these Cocoa classes when we test. Let's start with `NSURLSessionConfiguration`. We'll create a protocol that we expect our test-double class to conform to.

`TDD_NetworkSession.h`
```
@protocol TDD_NetworkSession_ConfigurationType <NSObject>

+ (id <TDD_NetworkSession_ConfigurationType>)defaultSessionConfiguration;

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
        
        XCTAssert(TDD_NetworkSession.configurationClass()! === NSURLSessionConfiguration.self)
        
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
        
        XCTAssert(TDD_NetworkSession.configurationClass()! === NSURLSessionConfiguration.self)
        
        XCTAssert(TDD_NetworkSession.sessionClass()! === NSURLSession.self)
        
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
let NetworkSession_ConfigurationTestDouble_DefaultSessionConfiguration = NetworkSession_ConfigurationTestDouble()

final class NetworkSession_ConfigurationTestDouble: NSObject, TDD_NetworkSession_ConfigurationType {
    
    class func defaultSessionConfiguration() -> TDD_NetworkSession_ConfigurationType {
        
        return NetworkSession_ConfigurationTestDouble_DefaultSessionConfiguration
        
    }
    
}
```

Here is the session class.

`NetworkSessionTestCase.swift`
```
var NetworkSession_SessionTestDouble_Configuration: TDD_NetworkSession_ConfigurationType?

var NetworkSession_SessionTestDouble_Delegate: AnyObject?

var NetworkSession_SessionTestDouble_DelegateQueue: NSOperationQueue?

var NetworkSession_SessionTestDouble_Session: NetworkSession_SessionTestDouble?

final class NetworkSession_SessionTestDouble: NSObject, TDD_NetworkSession_SessionType {
    
    var completionHandler: TDD_NetworkSession_CompletionHandler?
    
    var dataTask: NSObject?
    
    var request: NSURLRequest?
    
    class func sessionWithConfiguration(configuration: TDD_NetworkSession_ConfigurationType, delegate: AnyObject?, delegateQueue: NSOperationQueue?) -> TDD_NetworkSession_SessionType {
        
        NetworkSession_SessionTestDouble_Configuration = configuration
        
        NetworkSession_SessionTestDouble_Delegate = delegate
        
        NetworkSession_SessionTestDouble_DelegateQueue = delegateQueue
        
        NetworkSession_SessionTestDouble_Session = NetworkSession_SessionTestDouble()
        
        return NetworkSession_SessionTestDouble_Session!
        
    }
    
    func dataTaskWithRequest(request: NSURLRequest, completionHandler: TDD_NetworkSession_CompletionHandler) -> AnyObject {
        
        self.request = request
        
        self.completionHandler = completionHandler
        
        self.dataTask = NSObject()
        
        return self.dataTask!
        
    }
    
}
```

Remember, we are not going to test Cocoa. We will test that our class speaks to our test-doubles correctly. When we assume that Cocoa works, speaking to Cocoa correctly will imply that our class will work. These functions do no work of their own other than save references to the objects passed.

Create a testing subclass of our session class. We will define this subclass to speak to our new test-double classes.

`NetworkSessionTestCase.swift`
```
final class NetworkSessionTestDouble: TDD_NetworkSession {
    
    override class func configurationClass() -> AnyClass {
        
        return NetworkSession_ConfigurationTestDouble.self
        
    }
    
    override class func sessionClass() -> AnyClass {
        
        return NetworkSession_SessionTestDouble.self
        
    }
    
}
```

It's time to return to our original test. Let's add some details that we expect our session class to follow. We will add a helper method to group a series of tests together. Use your experience with Cocoa to walk you through the tests you will need to write. We want to create an `NSURLSession` based on an `NSURLSessionConfiguration`. We will use that `NSURLSession` to create an `NSURLSessionTask`.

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
        
        NetworkSession_SessionTestDouble_Session = nil
        
    }
    
}

extension NetworkSessionTestCase {
    
    func assertSession() {
        
        XCTAssert(NetworkSession_SessionTestDouble_Configuration! === NetworkSession_ConfigurationTestDouble_DefaultSessionConfiguration)
        
        XCTAssert(NetworkSession_SessionTestDouble_Delegate == nil)
        
        XCTAssert(NetworkSession_SessionTestDouble_DelegateQueue == nil)
        
        XCTAssert(self.task! === NetworkSession_SessionTestDouble_Session!.dataTask)
        
        XCTAssert(NetworkSession_SessionTestDouble_Session!.request! === self.request)
        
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
    
    id <TDD_NetworkSession_ConfigurationType> defaultSessionConfiguration = [[[self class] configurationClass] defaultSessionConfiguration];
    
    return [[[self class] sessionClass] sessionWithConfiguration: defaultSessionConfiguration delegate: 0 delegateQueue: 0];
    
}

@end

@implementation TDD_NetworkSession (Task)

- (id)taskWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkSession_CompletionHandler)completionHandler {
    
    return [[self session] dataTaskWithRequest: request completionHandler: 0];
    
}

@end
```

Command-U. Test passes. It looks like our class is making correct use of `NSURLSessionConfiguration` to create an `NSURLSession`. Let's work on the completion handler. We want to prove that the network response generated by Cocoa is the same network response returned by our session class. In production, Cocoa will fire our completion handler at an arbitrary point in the future. In testing, we used dependency-injection to link our test against a test-double. We can fire our completion handler serially in our test.

`NetworkSessionTestCase.swift`
```
final class NetworkSessionTestCase: XCTestCase {
    
    lazy var data = DataTestDouble()
    
    lazy var error = ErrorTestDouble()
    
    lazy var request = RequestTestDouble()
    
    lazy var response = ResponseTestDouble()
    
    lazy var session = NetworkSessionTestDouble()
    
    var task: AnyObject?
    
    override func tearDown() {
        
        NetworkSession_SessionTestDouble_Configuration = nil
        
        NetworkSession_SessionTestDouble_Delegate = nil
        
        NetworkSession_SessionTestDouble_DelegateQueue = nil
        
        NetworkSession_SessionTestDouble_Session = nil
        
    }
    
}

extension NetworkSessionTestCase {
    
    func assertData(data: NSData, response: NSURLResponse, error: NSError) {
        
        XCTAssert(data === self.data)
        
        XCTAssert(response === self.response)
        
        XCTAssert(error === self.error)
        
    }
    
    func assertSession() {
        
        XCTAssert(NetworkSession_SessionTestDouble_Configuration! === NetworkSession_ConfigurationTestDouble_DefaultSessionConfiguration)
        
        XCTAssert(NetworkSession_SessionTestDouble_Delegate == nil)
        
        XCTAssert(NetworkSession_SessionTestDouble_DelegateQueue == nil)
        
        XCTAssert(self.task! === NetworkSession_SessionTestDouble_Session!.dataTask)
        
        XCTAssert(NetworkSession_SessionTestDouble_Session!.request! === self.request)
        
        NetworkSession_SessionTestDouble_Session!.completionHandler!(self.data, self.response, self.error)
        
    }
    
    func testTask() {
        
        var didAssertData = false
        
        self.task = self.session.taskWithRequest(self.request) {(data, response, error) in
            
            self.assertData(data, response: response, error: error)
            
            didAssertData = true
            
        }
        
        self.assertSession()
        
        XCTAssert(didAssertData)
        
    }
    
}
```

Command-U. Test fails. The completion handler is `nil` when we try to use it. Let's fix that.

> The `didAssertData` boolean is a trap to prove to us that the completion handler fired when we expected it to. If the completion handler never fires, we might never know if the tests that executed in the completion handler failed. Adding the boolean is just a trick to make it extra clear that we had a chance to run these tests.

`TDD_NetworkSession.m`
```
- (id)taskWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkSession_CompletionHandler)completionHandler {
    
    return [[self session] dataTaskWithRequest: request completionHandler: completionHandler];
    
}
```

Command-U. Test passes! Let's pause for a moment to see what we have. We started with the assumption that `NSURLSession` and `NSURLSessionConfiguration` behave properly. We then prove that our class is communicating correctly to those Cocoa classes. We are then confident that our class will behave correctly. We are building a networking stack without communicating across our network. This abstracts away all the nondeterministic realities of dealing with network activity and gives us something deterministic, fast, and simple.

> Our library class is about 40 lines of code. Our test case class is almost 160 lines of code, including test-double classes. This is OK. Remember that our test code is not linked against our library target. We do not have to worry about our test code bulking up our final product. We might have written a lot of test code, but it serves to clearly document exactly what kind of behavior we expect from this library class.

Our final goal with networking is to load objects for our user-interface. That implies that we will need to work on the main queue. This class is a handy place to make that happen. Let's create a new test-double class to prove that we are calling our completion handler on the main queue. We will start with a new protocol.

`TDD_NetworkSession.h`
```
@protocol TDD_NetworkSession_QueueType <NSObject>

+ (id <TDD_NetworkSession_QueueType>)mainQueue;

- (void)addOperationWithBlock:(dispatch_block_t)block;

@end

@interface TDD_NetworkSession (Class)

+ (Class <TDD_NetworkSession_ConfigurationType>)configurationClass;
+ (Class <TDD_NetworkSession_QueueType>)queueClass;
+ (Class <TDD_NetworkSession_SessionType>)sessionClass;

@end
```

Write a failing test.

`NetworkSessionTestCase.swift`
```
extension NetworkSessionTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_NetworkSession.configurationClass()! === NSURLSessionConfiguration.self)
        
        XCTAssert(TDD_NetworkSession.queueClass()! === NSOperationQueue.self)
        
        XCTAssert(TDD_NetworkSession.sessionClass()! === NSURLSession.self)
        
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

+ (Class <TDD_NetworkSession_QueueType>)queueClass {
    
    return [NSOperationQueue class];
    
}

+ (Class <TDD_NetworkSession_SessionType>)sessionClass {
    
    return [NSURLSession class];
    
}

@end
```

Command-U. Test passes. Let's make a simple test-double class based on this protocol.

`NetworkSessionTestCase.swift`
```
let NetworkSession_QueueTestDouble_MainQueue = NetworkSession_QueueTestDouble()

final class NetworkSession_QueueTestDouble: NSObject, TDD_NetworkSession_QueueType {
    
    var block: dispatch_block_t?
    
    class func mainQueue() -> TDD_NetworkSession_QueueType {
        
        return NetworkSession_QueueTestDouble_MainQueue
        
    }
    
    func addOperationWithBlock(block: dispatch_block_t) {
        
        self.block = block
        
    }
    
}

final class NetworkSessionTestDouble: TDD_NetworkSession {
    
    override class func configurationClass() -> AnyClass {
        
        return NetworkSession_ConfigurationTestDouble.self
        
    }
    
    override class func queueClass() -> AnyClass {
        
        return NetworkSession_QueueTestDouble.self
        
    }
    
    override class func sessionClass() -> AnyClass {
        
        return NetworkSession_SessionTestDouble.self
        
    }
    
}
```

Let's write a test to prove that our main queue is responsible for calling our completion handler.

```
func assertQueue() {
    
    NetworkSession_QueueTestDouble_MainQueue.block!()
    
}

func testTask() {
    
    var didAssertData = false
    
    self.task = self.session.taskWithRequest(self.request) {(data, response, error) in
        
        self.assertData(data, response: response, error: error)
        
        didAssertData = true
        
    }
    
    self.assertSession()
    
    self.assertQueue()
    
    XCTAssert(didAssertData)
    
}
```

Command-U. Test crashes. The test-double has no block to fire. There is a subtle issue working here that we will soon see. Let's start by writing the dumbest library code we can think of to make this test pass.

`TDD_NetworkSession.m`
```
- (id)taskWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkSession_CompletionHandler)completionHandler {
    
    [[[[self class] queueClass] mainQueue] addOperationWithBlock: ^void (void) {
        
        
        
    }];
    
    return [[self session] dataTaskWithRequest: request completionHandler: completionHandler];
    
}
```

Command-U. This code makes our test pass, but is clearly not correct. Let's look at our test a little more closely. We want to make our test explicit about when we expect our completion handler to fire.

`NetworkSessionTestCase.swift`
```
func testTask() {
    
    var didAssertData = false
    
    self.task = self.session.taskWithRequest(self.request) {(data, response, error) in
        
        self.assertData(data, response: response, error: error)
        
        didAssertData = true
        
    }
    
    self.assertSession()
    
    XCTAssert(didAssertData == false)
    
    self.assertQueue()
    
    XCTAssert(didAssertData)
    
}
```

Command-U. Test fails. Our test tries to prove that our completion handler is not firing until after the main queue has fired. Let's fix our implementation.

`TDD_NetworkSession.m`
```
- (id)taskWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkSession_CompletionHandler)completionHandler {
    
    TDD_NetworkSession *__weak weakSelf = self;
    
    return [[self session] dataTaskWithRequest: request completionHandler: ^void (NSData *data, NSURLResponse *response, NSError *error) {
        
        [[[[weakSelf class] queueClass] mainQueue] addOperationWithBlock: ^void (void) {
            
            completionHandler(data, response, error);
            
        }];
        
    }];
    
}
```

Command-U. Test passes. This exercise demonstrates an important point. Practicing TDD does not imply your code will be free of any bugs. Writing app code to pass your test code does not mean very much when your test code is testing for the wrong thing. You still have to be alert and rigorous when writing your test code. Experience will be your guide.

Let's take care of one more detail before we move on. We'll add a method to our class for canceling a network session after it has been created. Start by updating your `TDD_NetworkSession_SessionType` protocol to include the method we will use to cancel our `NSURLSession`.

`TDD_NetworkSession.h`
```
@protocol TDD_NetworkSession_SessionType <NSObject>

+ (id <TDD_NetworkSession_SessionType>)sessionWithConfiguration:(id <TDD_NetworkSession_ConfigurationType>)configuration delegate:(id)delegate delegateQueue:(NSOperationQueue *)delegateQueue;

- (id)dataTaskWithRequest:(NSURLRequest *)request completionHandler:(void (^)(NSData *, NSURLResponse *, NSError *))completionHandler;
- (void)invalidateAndCancel;

@end
```

Let's update our test-double class to keep track of this new method.

`NetworkSessionTestCase.swift`
```
final class NetworkSession_SessionTestDouble: NSObject, TDD_NetworkSession_SessionType {
    
    var completionHandler: TDD_NetworkSession_CompletionHandler?
    
    var dataTask: NSObject?
    
    var didInvalidateAndCancel = false
    
    var request: NSURLRequest?
    
    class func sessionWithConfiguration(configuration: TDD_NetworkSession_ConfigurationType, delegate: AnyObject?, delegateQueue: NSOperationQueue?) -> TDD_NetworkSession_SessionType {
        
        NetworkSession_SessionTestDouble_Configuration = configuration
        
        NetworkSession_SessionTestDouble_Delegate = delegate
        
        NetworkSession_SessionTestDouble_DelegateQueue = delegateQueue
        
        NetworkSession_SessionTestDouble_Session = NetworkSession_SessionTestDouble()
        
        return NetworkSession_SessionTestDouble_Session!
        
    }
    
    func dataTaskWithRequest(request: NSURLRequest, completionHandler: TDD_NetworkSession_CompletionHandler) -> AnyObject {
        
        self.request = request
        
        self.completionHandler = completionHandler
        
        self.dataTask = NSObject()
        
        return self.dataTask!
        
    }
    
    func invalidateAndCancel() {
        
        self.didInvalidateAndCancel = true
        
    }
    
}
```

The only job for our test-double is to remember if this function was called. All we have to do is keep a simple boolean instance variable. We can now update our test to cancel our network session after it was created. Let's start by adding a public method to our session class.

`TDD_NetworkSession.h`
```
@interface TDD_NetworkSession (Cancel)

- (void)cancel;

@end
```

Here is the test.

> We stated earlier that we will try to architect our tests to each test one public method from our library class. We want to test the effects of canceling a network session after we have requested a task. It is acceptable for us to call both methods in sequence for our test.

```
extension NetworkSessionTestCase {
    
    func testCancel() {
        
        self.session.taskWithRequest(nil, completionHandler: nil)
        
        self.session.cancel()
        
        XCTAssert(NetworkSession_SessionTestDouble_Session!.didInvalidateAndCancel)
        
    }
    
}
```

Command-U. Test crashes. Let's write some implementation code to make this test pass.

`TDD_NetworkSession.m`
```
@implementation TDD_NetworkSession (Cancel)

- (void)cancel {
    
    [[self session] invalidateAndCancel];
    
}

@end
```

Command-U. Test passes. There is a problem with this approach. Let's modify our test to see where the trouble is.

`
NetworkSessionTestCase.swift
```
func testCancel() {
    
    self.session.taskWithRequest(nil, completionHandler: nil)
    
    let session = NetworkSession_SessionTestDouble_Session!
    
    self.session.cancel()
    
    XCTAssert(session.didInvalidateAndCancel)
    
}
```

Command-U. Test fails. The trouble is that the `TDD_NetworkSession` is creating a new `NetworkSession_SessionTestDouble`. What `TDD_NetworkSession` should really be doing is canceling the same instance it used to request its task. We will update `TDD_NetworkSession` to keep a reference to this object.

There are a few handy Objective-C macro functions we will use through this tutorial. Go ahead and attach these to your project.

`TDD_Shared.h`
```
#ifndef Albums_TDD_Shared_h
#define Albums_TDD_Shared_h

#define TDD_LazyPropertyWithClass(property, class) TDD_LazyPropertyWithExpression(property, property = [[class alloc] init])

#define TDD_LazyPropertyWithExpression(property, expression) ({ if (property == 0) { expression; } property; })

#define TDD_PropertySetter(property, value, willSet, didSet) ({ if (property != value) { willSet; property = value; didSet; } })

#endif
```

Let's update our session class.

`TDD_NetworkSession.m`
```
@interface TDD_NetworkSession ()

@property (nonatomic, strong) id <TDD_NetworkSession_SessionType> session;

@end

@implementation TDD_NetworkSession

@synthesize session = _session;

- (id <TDD_NetworkSession_SessionType>)session {
    
    return TDD_LazyPropertyWithExpression((self->_session), {
        
        id <TDD_NetworkSession_ConfigurationType> defaultSessionConfiguration = [[[self class] configurationClass] defaultSessionConfiguration];
        
        (self->_session) = [[[self class] sessionClass] sessionWithConfiguration: defaultSessionConfiguration delegate: 0 delegateQueue: 0];
        
    });
    
}

@end
```

Command-U. Test passes. There is another subtle issue with our implementation that should be fixed. Here is a quick test to show us where the problem is.

`NetworkSessionTestCase.swift`
```
extension NetworkSessionTestCase {
    
    func testCancelByItself() {
        
        self.session.cancel()
        
        XCTAssert(NetworkSession_SessionTestDouble_Session == nil)
        
    }
    
}
```

Command-U. Test fails. Calling our `cancel` method is causing our session to create an `NSURLSession`. This is more work than necessary. We should write our implementation so that calling `cancel` when no `NSURLSession` has been created means that we do not create one. Here is a new implementation.

`TDD_NetworkSession.m`
```
@implementation TDD_NetworkSession

- (void)setSession:(id <TDD_NetworkSession_SessionType>)session {
    
    TDD_PropertySetter((self->_session), session, {
        
        [(self->_session) invalidateAndCancel];
        
    }, {
        
        
        
    });
    
}

@end

@implementation TDD_NetworkSession (Cancel)

- (void)cancel {
    
    [self setSession: 0];
    
}

@end
```

Command-U. Test passes! We now feel safe that our session class is behaving correctly. We are canceling the same `NSURLSession` instance that we use to create our `NSURLSessionTask`. We are ready to move on. Our `TDD_NetworkSession` class is built to handle the task of creating an `NSURLSession` and an `NSURLSessionTask`. Our next goal will be to work with `NSURLSessionTask` more closely.