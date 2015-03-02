It's time to start wrapping up our simple networking stack. We have a class that fetches a network response. We have a class that serializes a network response to JSON. Let's put these together and build a class that fetches JSON from the network. Create a new Objective-C library class named `TDD_NetworkJSONOperation`. Create a new Swift test case class named `NetworkJSONOperationTestCase`. Add one method declaration to your interface.

`TDD_NetworkJSONOperation.h`
```
#import "TDD_NetworkJSONHandler.h"
#import "TDD_NetworkTask.h"

typedef void (^TDD_NetworkJSONOperation_CompletionHandler)(id, NSError *);

@interface TDD_NetworkJSONOperation: NSObject

@end

@interface TDD_NetworkJSONOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkJSONOperation_CompletionHandler)completionHandler;

@end
```

Write a failing test.

`NetworkJSONOperationTestCase.swift`
```
import XCTest

final class NetworkJSONOperationTestCase: XCTestCase {
    
    lazy var operation = TDD_NetworkJSONOperation()
    
}

extension NetworkJSONOperationTestCase {
    
    func testStart() {
        
        self.operation.startWithRequest(nil, completionHandler: nil)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkJSONOperation_CompletionHandler)completionHandler {
    
    
    
}

@end
```

Command-U. Test passes. Let's define the first protocol that our class needs to do its job.

`TDD_NetworkJSONOperation.h`
```
@protocol TDD_NetworkJSONOperation_JSONHandlerType <NSObject>

+ (id)jsonWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error;

@end
```

Add a class method for us to define this dependency.

`TDD_NetworkJSONOperation.h`
```
@interface TDD_NetworkJSONOperation (Class)

+ (Class <TDD_NetworkJSONOperation_JSONHandlerType>)jsonHandlerClass;

@end
```

Write a failing test.

`NetworkJSONOperationTestCase.swift`
```
extension NetworkJSONOperationTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_NetworkJSONOperation.jsonHandlerClass()! === TDD_NetworkJSONHandler.self)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation (Class)

+ (Class <TDD_NetworkJSONOperation_JSONHandlerType>)jsonHandlerClass {
    
    return [TDD_NetworkJSONHandler class];
    
}

@end
```

Command-U. Test passes. We need one more protocol for this class.

`TDD_NetworkJSONOperation.h`
```
@protocol TDD_NetworkJSONOperation_TaskType <NSObject>

+ (id <TDD_NetworkJSONOperation_TaskType>)alloc;

- (void)cancel;
- (id <TDD_NetworkJSONOperation_TaskType>)init;
- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler;

@end
```

Add another class method to define our dependency.

`TDD_NetworkJSONOperation.h`
```
@interface TDD_NetworkJSONOperation (Class)

+ (Class <TDD_NetworkJSONOperation_JSONHandlerType>)jsonHandlerClass;
+ (Class <TDD_NetworkJSONOperation_TaskType>)taskClass;

@end
```

Write a failing test.

`NetworkJSONOperationTestCase.swift`
```
extension NetworkJSONOperationTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_NetworkJSONOperation.jsonHandlerClass()! === TDD_NetworkJSONHandler.self)
        
        XCTAssert(TDD_NetworkJSONOperation.taskClass()! === TDD_NetworkTask.self)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation (Class)

+ (Class <TDD_NetworkJSONOperation_JSONHandlerType>)jsonHandlerClass {
    
    return [TDD_NetworkJSONHandler class];
    
}

+ (Class <TDD_NetworkJSONOperation_TaskType>)taskClass {
    
    return [TDD_NetworkTask class];
    
}

@end
```

Command-U. Test passes.