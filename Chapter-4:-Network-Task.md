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

Command-U. Test passes. There are two protocols our class needs to know about.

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

Let's work on our test. We want our class to create a new session instance and ask that session for a task.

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

Command-U. Test passes.