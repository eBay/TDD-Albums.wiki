We're really cooking with gas now. Our networking stack is complete and we have also defined a custom object to represent every album in our table. Let's put this together and work on a new class that can make a network request and return an array of album objects. Create a new Objective-C library class named `TDD_TableModel` and a new Swift test case class named `TableModelTestCase`. Here is your first public method.

`TDD_TableModel.h`
```
#import "TDD_Album.h"
#import "TDD_NetworkJSONOperation.h"

typedef void (^TDD_TableModel_CompletionHandler)(BOOL, NSError *);

@interface TDD_TableModel: NSObject

@end

@interface TDD_TableModel (Start)

- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler;

@end
```

Write your failing test.

`TableModelTestCase.swift`
```
import XCTest

final class TableModelTestCase: XCTestCase {
    
    lazy var model = TDD_TableModel()
    
}

extension TableModelTestCase {
    
    func testStart() {
        
        self.model.startWithCompletionHandler(nil)
        
    }
    
}
```

Command-U. Test crashes. Let's write an implementation.

`TDD_TableModel.m`
```
#import "TDD_TableModel.h"

@implementation TDD_TableModel

@end

@implementation TDD_TableModel (Start)

- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler {
    
    
    
}

@end
```

Command-U. Test passes.