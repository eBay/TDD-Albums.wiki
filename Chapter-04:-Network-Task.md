Our previous class was built to return an `NSURLSessionTask` from an `NSURLSession`. Let's create a new class to manage some behavior of that `NSURLSessionTask`. Create an Objective-C library class called `TDD_NetworkTask`. Create a Swift test case class called `NetworkTaskTestCase`. Add a method declaration to your interface.

`TDD_NetworkTask.h`
```
#import "TDD_NetworkSession.h"

typedef void (^TDD_NetworkTask_CompletionHandler)(NSData *, NSURLResponse *, NSError *);

@interface TDD_NetworkTask: NSObject

@end

@interface TDD_NetworkTask (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler;

@end
```

Write your failing test.

`NetworkTaskTestCase.swift`
```
import XCTest

final class NetworkTaskTestCase: XCTestCase {
    
    lazy var task = TDD_NetworkTask()
    
}

extension NetworkTaskTestCase {
    
    func testStart() {
        
        self.task.startWithRequest(nil, completionHandler: nil)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_NetworkTask.m`
```
#import "TDD_NetworkTask.h"

@implementation TDD_NetworkTask

@end

@implementation TDD_NetworkTask (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler {
    
    
    
}

@end
```

Command-U. Test passes. There are two protocols our class needs to know about. We will create test-double classes based on `TDD_NetworkSession` and `NSURLSessionTask`.

`TDD_NetworkTask.h`
```
@protocol TDD_NetworkTask_TaskType;

@protocol TDD_NetworkTask_SessionType <NSObject>

+ (id <TDD_NetworkTask_SessionType>)alloc;

- (void)cancel;
- (id <TDD_NetworkTask_SessionType>)init;
- (id <TDD_NetworkTask_TaskType>)taskWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkSession_CompletionHandler)completionHandler;

@end

@protocol TDD_NetworkTask_TaskType <NSObject>

- (void)cancel;
- (void)resume;

@end
```

Let's add a class method to inject the session type.

`TDD_NetworkTask.h`
```
@interface TDD_NetworkTask (Class)

+ (Class <TDD_NetworkTask_SessionType>)sessionClass;

@end
```

Write your failing test.

`NetworkTaskTestCase.swift`
```
extension NetworkTaskTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_NetworkTask.sessionClass()! === TDD_NetworkSession.self)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_NetworkTask.m`
```
@implementation TDD_NetworkTask (Class)

+ (Class <TDD_NetworkTask_SessionType>)sessionClass {
    
    return [TDD_NetworkSession class];
    
}

@end
```

Command-U. Test passes. Let's write the test-double classes based on these protocols.

`NetworkTaskTestCase.swift`
```
var NetworkTask_SessionTestDouble_Self: NetworkTask_SessionTestDouble?

final class NetworkTask_SessionTestDouble: NSObject, TDD_NetworkTask_SessionType {
    
    override init() {
        
        super.init()
        
        NetworkTask_SessionTestDouble_Self = self
        
    }
    
    var completionHandler: TDD_NetworkSession_CompletionHandler?
    
    var didCancel = false
    
    var request: NSURLRequest?
    
    var task: NetworkTask_TaskTestDouble?
    
    func cancel() {
        
        self.didCancel = true
        
    }
    
    func taskWithRequest(request: NSURLRequest, completionHandler: TDD_NetworkSession_CompletionHandler) -> TDD_NetworkTask_TaskType {
        
        self.request = request
        
        self.completionHandler = completionHandler
        
        self.task = NetworkTask_TaskTestDouble()
        
        return self.task!
        
    }
    
}

final class NetworkTask_TaskTestDouble: NSObject, TDD_NetworkTask_TaskType {
    
    var didCancel = false
    
    var didResume = false
    
    func cancel() {
        
        self.didCancel = true
        
    }
    
    func resume() {
        
        self.didResume = true
        
    }
    
}

final class NetworkTaskTestDouble: TDD_NetworkTask {
    
    override class func sessionClass() -> AnyClass {
        
        return NetworkTask_SessionTestDouble.self
        
    }
    
}
```

Let's work on our test. We want our class to create a new instance of `NetworkTask_SessionTestDouble` and ask that session for a `NetworkTask_TaskTestDouble`.

`NetworkTaskTestCase.swift`
```
final class NetworkTaskTestCase: XCTestCase {
    
    lazy var request = RequestTestDouble()
    
    lazy var task = NetworkTaskTestDouble()
    
    override func tearDown() {
        
        NetworkTask_SessionTestDouble_Self = nil
        
    }
    
}

extension NetworkTaskTestCase {
    
    func assertSession() {
        
        XCTAssert(NetworkTask_SessionTestDouble_Self!.request! === self.request)
        
    }
    
    func testStart() {
        
        self.task.startWithRequest(self.request, completionHandler: nil)
        
        self.assertSession()
        
    }
    
}
```

Command-U. Test crashes. Let's fix our implementation.

`TDD_NetworkTask.m`
```
@implementation TDD_NetworkTask

- (id <TDD_NetworkTask_SessionType>)session {
    
    return [[[[self class] sessionClass] alloc] init];
    
}

@end

@implementation TDD_NetworkTask (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler {
    
    [[self session] taskWithRequest: request completionHandler: 0];
    
}

@end
```

Command-U. Test passes. We know that newly created `NSURLSessionTask` objects must be told to begin loading. Let's write a test to make sure that happens.

`NetworkTaskTestCase.swift`
```
func assertSession() {
    
    XCTAssert(NetworkTask_SessionTestDouble_Self!.request! === self.request)
    
    XCTAssert(NetworkTask_SessionTestDouble_Self!.task!.didResume)
    
}
```

Command-U. Test fails. We'll fix the implementation.

`TDD_NetworkTask.m`
```
@implementation TDD_NetworkTask (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler {
    
    [[[self session] taskWithRequest: request completionHandler: 0] resume];
    
}

@end
```

Command-U. Test passes. Let's work on the completion handler. We want to test that the completion handler passed to our session is correctly firing the completion handler passed to our task.

`NetworkTaskTestCase.swift`
```
final class NetworkTaskTestCase: XCTestCase {
    
    lazy var data = DataTestDouble()
    
    lazy var error = ErrorTestDouble()
    
    lazy var request = RequestTestDouble()
    
    lazy var response = ResponseTestDouble()
    
    lazy var task = NetworkTaskTestDouble()
    
    override func tearDown() {
        
        NetworkTask_SessionTestDouble_Self = nil
        
    }
    
}

extension NetworkTaskTestCase {
    
    func assertData(data: NSData, response: NSURLResponse, error: NSError) {
        
        XCTAssert(data === self.data)
        
        XCTAssert(response === self.response)
        
        XCTAssert(error === self.error)
        
    }
    
    func assertSession() {
        
        XCTAssert(NetworkTask_SessionTestDouble_Self!.request! === self.request)
        
        XCTAssert(NetworkTask_SessionTestDouble_Self!.task!.didResume)
        
        NetworkTask_SessionTestDouble_Self!.completionHandler!(self.data, self.response, self.error)
        
    }
    
    func testStart() {
        
        var didAssertData = false
        
        self.task.startWithRequest(self.request) {(data, response, error) in
            
            self.assertData(data, response: response, error: error)
            
            didAssertData = true
            
        }
        
        self.assertSession()
        
        XCTAssert(didAssertData)
        
    }
    
}
```

Command-U. Test crashes. We'll work on the implementation.

`TDD_NetworkTask.m`
```
@implementation TDD_NetworkTask (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler {
    
    [[[self session] taskWithRequest: request completionHandler: completionHandler] resume];
    
}

@end
```

Command-U. Test passes. Let's think about how we expect this class to behave. We would like to be able to call `startWithRequest:completionHandler:` and have this object manage an `NSURLSessionTask` instance. What happens if we make another call to the ``startWithRequest:completionHandler:` method? A reasonable expectation would be that our class cancels the previous `NSURLSessionTask` and starts a new instance. Let's formalize this with a test.

`NetworkTaskTestCase.swift`
```
extension NetworkTaskTestCase {
    
    func assertCancel() {
        
        let task = NetworkTask_SessionTestDouble_Self!.task!
        
        self.task.startWithRequest(nil, completionHandler: nil)
        
        XCTAssert(task.didCancel)
        
    }
    
    func testStart() {
        
        var didAssertData = false
        
        self.task.startWithRequest(self.request) {(data, response, error) in
            
            self.assertData(data, response: response, error: error)
            
            didAssertData = true
            
        }
        
        self.assertSession()
        
        XCTAssert(didAssertData)
        
        self.assertCancel()
        
    }
    
}
```

Command-U. Test fails. Let's work on some library code to pass this test. We'll need an instance variable to keep track of our task instance.

`TDD_NetworkTask.m`
```
@interface TDD_NetworkTask ()

@property (nonatomic, strong) id <TDD_NetworkTask_TaskType> task;

@end

@implementation TDD_NetworkTask

- (id <TDD_NetworkTask_SessionType>)session {
    
    return [[[[self class] sessionClass] alloc] init];
    
}

- (void)setTask:(id <TDD_NetworkTask_TaskType>)task {
    
    TDD_PropertySetter((self->_task), task, {
        
        [(self->_task) cancel];
        
    }, {
        
        [(self->_task) resume];
        
    });
    
}

@end

@implementation TDD_NetworkTask (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler {
    
    id <TDD_NetworkTask_TaskType> task = [[self session] taskWithRequest: request completionHandler: completionHandler];
    
    [self setTask: task];
    
}

@end
```

Command-U. Test passes. Let's add one more method to our task class. The session class we created has a public method to cancel the `NSURLSession`. We'll add a cancel method to our task. This gives both classes a public option to cancel the Cocoa networking that was requested.

`TDD_NetworkTask.h`
```
@interface TDD_NetworkTask (Cancel)

- (void)cancel;

@end
```

Write a failing test.

`NetworkTaskTestCase.swift`
```
extension NetworkTaskTestCase {
    
    func testCancel() {
        
        self.task.startWithRequest(nil, completionHandler: nil)
        
        let session = NetworkTask_SessionTestDouble_Self!
        
        let task = NetworkTask_SessionTestDouble_Self!.task!
        
        self.task.cancel()
        
        XCTAssert(session.didCancel)
        
        XCTAssert(task.didCancel)
        
    }
    
}
```

Command-U. Test crashes. What would our implementation look like?

`TDD_NetworkTask`
```
@implementation TDD_NetworkTask (Cancel)

- (void)cancel {
    
    [[self session] cancel];
    
    [self setTask: 0];
    
}

@end
```

Command-U. We are still failing one test. We need to keep a reference to the session object we create.

`TDD_NetworkTask.m`
```
@interface TDD_NetworkTask ()

@property (nonatomic, strong) id <TDD_NetworkTask_SessionType> session;
@property (nonatomic, strong) id <TDD_NetworkTask_TaskType> task;

@end

@implementation TDD_NetworkTask

@synthesize session = _session;

- (id <TDD_NetworkTask_SessionType>)session {
    
    return TDD_LazyPropertyWithClass((self->_session), [[self class] sessionClass]);
    
}

@end
```

Command-U. Test passes. Let's write one more test. We want to check for the last issue we saw when creating the session class in our last chapter.

`NetworkTaskTestCase.swift`
```
extension NetworkTaskTestCase {
    
    func testCancelByItself() {
        
        self.task.cancel()
        
        XCTAssert(NetworkTask_SessionTestDouble_Self == nil)
        
    }
    
}
```

Command-U. Test fails. How can we correct this?

`TDD_NetworkTask.m`
```
@implementation TDD_NetworkTask

- (void)setSession:(id<TDD_NetworkTask_SessionType>)session {
    
    TDD_PropertySetter((self->_session), session, {
        
        [(self->_session) cancel];
        
    }, {
        
        
        
    });
    
}

@end

@implementation TDD_NetworkTask (Cancel)

- (void)cancel {
    
    [self setSession: 0];
    
    [self setTask: 0];
    
}

@end
```

Command-U. Test passes! Our networking stack is really taking shape. Our next job is to join our task object together with the object handlers we started with. This will fetch a network response and serialize it to JSON for us.