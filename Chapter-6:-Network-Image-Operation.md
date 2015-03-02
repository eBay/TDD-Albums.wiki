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

Command-U. Test passes.