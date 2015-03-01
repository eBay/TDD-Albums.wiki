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

```