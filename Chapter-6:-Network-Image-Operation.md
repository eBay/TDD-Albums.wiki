Let's build our asynchronous image loader. We'll create a new Objective-C library class named `TDD_NetworkImageOperation`. Create a new Swift test case class named `NetworkImageOperationTestCase`. We'll create one method interface.

`TDD_NetworkImageOperation.h`
```
#import "TDD_NetworkImageHandler.h"
#import "TDD_NetworkTask.h"

typedef void (^TDD_NetworkImageOperation_CompletionHandler)(id, NSError *);

@interface TDD_NetworkImageOperation: NSObject

@end

@interface TDD_NetworkImageOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkImageOperation_CompletionHandler)completionHandler;

@end
```

Write a failing test.

`NetworkImageOperationTestCase.swift`
```
import XCTest

final class NetworkImageOperationTestCase: XCTestCase {
    
    lazy var operation = TDD_NetworkImageOperation()
    
}

extension NetworkImageOperationTestCase {
    
    func testStart() {
        
        self.operation.startWithRequest(nil, completionHandler: nil)
        
    }
    
}
```

Command-U. Test crashes. Write an implementation.

`TDD_NetworkImageOperation.m`
```
#import "TDD_NetworkImageOperation.h"

@implementation TDD_NetworkImageOperation

@end

@implementation TDD_NetworkImageOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkImageOperation_CompletionHandler)completionHandler {
    
    
    
}

@end
```

Command-U. Test passes. Let's build the first protocol we will need.

`TDD_NetworkImageOperation.h`
```
@protocol TDD_NetworkImageOperation_ImageHandlerType <NSObject>

+ (id)imageWithResponse:(TDD_NetworkResponse *)response error:(NSError *__autoreleasing*)error;

@end

@interface TDD_NetworkImageOperation (Class)

+ (Class <TDD_NetworkImageOperation_ImageHandlerType>)imageHandlerClass;

@end
```

Write a failing test.

`NetworkImageOperationTestCase.swift`
```
extension NetworkImageOperationTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_NetworkImageOperation.imageHandlerClass()! === TDD_NetworkImageHandler.self)
        
    }
    
}
```

Command-U. Test fails. Write an implementation.

`TDD_NetworkImageOperation.m`
```
@implementation TDD_NetworkImageOperation (Class)

+ (Class <TDD_NetworkImageOperation_ImageHandlerType>)imageHandlerClass {
    
    return [TDD_NetworkImageHandler class];
    
}

@end
```

Command-U. Test passes. Let's build our next protocol.

`TDD_NetworkImageOperation.h`
```
@protocol TDD_NetworkImageOperation_TaskType <NSObject>

+ (id <TDD_NetworkImageOperation_TaskType>)alloc;

- (void)cancel;
- (id <TDD_NetworkImageOperation_TaskType>)init;
- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler;

@end

@interface TDD_NetworkImageOperation (Class)

+ (Class <TDD_NetworkImageOperation_ImageHandlerType>)imageHandlerClass;
+ (Class <TDD_NetworkImageOperation_TaskType>)taskClass;

@end
```

Write a failing test.

`NetworkImageOperationTestCase.swift`
```
extension NetworkImageOperationTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_NetworkImageOperation.imageHandlerClass()! === TDD_NetworkImageHandler.self)
        
        XCTAssert(TDD_NetworkImageOperation.taskClass()! === TDD_NetworkTask.self)
        
    }
    
}
```

Command-U. Test crashes. Make it pass.

`TDD_NetworkImageOperation.m`
```
@implementation TDD_NetworkImageOperation (Class)

+ (Class <TDD_NetworkImageOperation_ImageHandlerType>)imageHandlerClass {
    
    return [TDD_NetworkImageHandler class];
    
}

+ (Class <TDD_NetworkImageOperation_TaskType>)taskClass {
    
    return [TDD_NetworkTask class];
    
}

@end
```

Command-U. Test passes.