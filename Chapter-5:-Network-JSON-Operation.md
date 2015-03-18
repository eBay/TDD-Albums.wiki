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

Command-U. Test passes. Let's define the test-double classes that will conform to this protocol.

`NetworkJSONOperationTestCase.swift`
```
var NetworkJSONOperation_JSONHandlerTestDouble_Error: NSError?

var NetworkJSONOperation_JSONHandlerTestDouble_JSON: NSObject?

var NetworkJSONOperation_JSONHandlerTestDouble_Response: TDD_NetworkResponse?

final class NetworkJSONOperation_JSONHandlerTestDouble: NSObject, TDD_NetworkJSONOperation_JSONHandlerType {
    
    class func jsonWithResponse(response: TDD_NetworkResponse, error: NSErrorPointer) -> AnyObject? {
        
        NetworkJSONOperation_JSONHandlerTestDouble_Response = response
        
        if error != nil {
            
            error.memory = NetworkJSONOperation_JSONHandlerTestDouble_Error
            
        }
        
        return NetworkJSONOperation_JSONHandlerTestDouble_JSON
        
    }
    
}

var NetworkJSONOperation_TaskTestDouble_Self: NetworkJSONOperation_TaskTestDouble?

final class NetworkJSONOperation_TaskTestDouble: NSObject, TDD_NetworkJSONOperation_TaskType {
    
    override init() {
        
        super.init()
        
        NetworkJSONOperation_TaskTestDouble_Self = self
        
    }
    
    var completionHandler: TDD_NetworkTask_CompletionHandler?
    
    var didCancel = false
    
    var request: NSURLRequest?
    
    func cancel() {
        
        self.didCancel = true
        
    }
    
    func startWithRequest(request: NSURLRequest, completionHandler: TDD_NetworkTask_CompletionHandler) {
        
        self.request = request
        
        self.completionHandler = completionHandler
        
    }
    
}

final class NetworkJSONOperationTestDouble: TDD_NetworkJSONOperation {
    
    override class func jsonHandlerClass() -> AnyClass {
        
        return NetworkJSONOperation_JSONHandlerTestDouble.self
        
    }
    
    override class func taskClass() -> AnyClass {
        
        return NetworkJSONOperation_TaskTestDouble.self
        
    }
    
}
```

Let's return to our test. We'll start by proving that our operation is correctly creating a task.

`NetworkJSONOperationTestCase.swift`
```
final class NetworkJSONOperationTestCase: XCTestCase {
    
    lazy var operation = NetworkJSONOperationTestDouble()
    
    lazy var request = RequestTestDouble()
    
    override func tearDown() {
        
        NetworkJSONOperation_JSONHandlerTestDouble_Error = nil
        
        NetworkJSONOperation_JSONHandlerTestDouble_JSON = nil
        
        NetworkJSONOperation_JSONHandlerTestDouble_Response = nil
        
        NetworkJSONOperation_TaskTestDouble_Self = nil
        
    }
    
}

extension NetworkJSONOperationTestCase {
    
    func assertTask() {
        
        XCTAssert(NetworkJSONOperation_TaskTestDouble_Self!.request! === self.request)
        
    }
    
    func testStart() {
        
        self.operation.startWithRequest(self.request, completionHandler: nil)
        
        self.assertTask()
        
    }
    
}
```

Command-U. Test crashes. Let's work on an implementation.

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation

- (id <TDD_NetworkJSONOperation_TaskType>)task {
    
    return [[[[self class] taskClass] alloc] init];
    
}

@end

@implementation TDD_NetworkJSONOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkJSONOperation_CompletionHandler)completionHandler {
    
    [[self task] startWithRequest: request completionHandler: 0];
    
}

@end
```

Command-U. Test passes. We'll work on proving that our operation is passing the network response to our JSON handler.

`NetworkJSONOperationTestCase.swift`
```
final class NetworkJSONOperationTestCase: XCTestCase {
    
    lazy var data = DataTestDouble()
    
    lazy var error = ErrorTestDouble()
    
    lazy var operation = NetworkJSONOperationTestDouble()
    
    lazy var request = RequestTestDouble()
    
    lazy var response = ResponseTestDouble()
    
    override func tearDown() {
        
        NetworkJSONOperation_JSONHandlerTestDouble_Error = nil
        
        NetworkJSONOperation_JSONHandlerTestDouble_JSON = nil
        
        NetworkJSONOperation_JSONHandlerTestDouble_Response = nil
        
        NetworkJSONOperation_TaskTestDouble_Self = nil
        
    }
    
}

extension NetworkJSONOperationTestCase {
    
    func assertJSONHandler() {
        
        XCTAssert(NetworkJSONOperation_JSONHandlerTestDouble_Response!.data! === self.data)
        
        XCTAssert(NetworkJSONOperation_JSONHandlerTestDouble_Response!.error! === self.error)
        
        XCTAssert(NetworkJSONOperation_JSONHandlerTestDouble_Response!.response! === self.response)
        
    }
    
    func assertTask() {
        
        XCTAssert(NetworkJSONOperation_TaskTestDouble_Self!.request! === self.request)
        
        NetworkJSONOperation_TaskTestDouble_Self!.completionHandler!(self.data, self.response, self.error)
        
    }
    
    func testStart() {
        
        self.operation.startWithRequest(self.request, completionHandler: nil)
        
        self.assertTask()
        
        self.assertJSONHandler()
        
    }
    
}
```

Command-U. Test crashes. Write an implementation.

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkJSONOperation_CompletionHandler)completionHandler {
    
    TDD_NetworkJSONOperation *__weak weakSelf = self;
    
    [[self task] startWithRequest: request completionHandler: ^void (NSData *data, NSURLResponse *response, NSError *error) {
        
        TDD_NetworkJSONOperation *strongSelf = weakSelf;
        
        if (strongSelf) {
            
            TDD_NetworkResponse *jsonResponse = [[TDD_NetworkResponse alloc] init];
            
            [jsonResponse setData: data];
            
            [jsonResponse setResponse: response];
            
            [jsonResponse setError: error];
            
            NSError *jsonError = 0;
            
            [[[strongSelf class] jsonHandlerClass] jsonWithResponse: jsonResponse error: &jsonError];
            
        }
        
    }];
    
}

@end
```

Command-U. Test passes. We still need to test that our operation completion handler is firing with the appropriate JSON and error.

`NetworkJSONOperationTestCase.swift`
```
extension NetworkJSONOperationTestCase {
    
    func assertJSON(json: AnyObject, error: NSError) {
        
        XCTAssert(json === NetworkJSONOperation_JSONHandlerTestDouble_JSON)
        
        XCTAssert(error === NetworkJSONOperation_JSONHandlerTestDouble_Error)
        
    }
    
    func testStart() {
        
        NetworkJSONOperation_JSONHandlerTestDouble_JSON = NSObject()
        
        NetworkJSONOperation_JSONHandlerTestDouble_Error = ErrorTestDouble()
        
        var didAssertJSON = false
        
        self.operation.startWithRequest(self.request) {(json, error) in
            
            self.assertJSON(json, error: error)
            
            didAssertJSON = true
            
        }
        
        self.assertTask()
        
        self.assertJSONHandler()
        
        XCTAssert(didAssertJSON)
        
    }
    
}
```

Command-U. Test fails. Fix your implementation.

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkJSONOperation_CompletionHandler)completionHandler {
    
    TDD_NetworkJSONOperation *__weak weakSelf = self;
    
    [[self task] startWithRequest: request completionHandler: ^void (NSData *data, NSURLResponse *response, NSError *error) {
        
        TDD_NetworkJSONOperation *strongSelf = weakSelf;
        
        if (strongSelf) {
            
            TDD_NetworkResponse *jsonResponse = [[TDD_NetworkResponse alloc] init];
            
            [jsonResponse setData: data];
            
            [jsonResponse setResponse: response];
            
            [jsonResponse setError: error];
            
            NSError *jsonError = 0;
            
            completionHandler([[[strongSelf class] jsonHandlerClass] jsonWithResponse: jsonResponse error: &jsonError], jsonError);
            
        }
        
    }];
    
}

@end
```

Command-U. Test passes. Let's add one more piece to this class. We will create a public method to cancel the operation.

`TDD_NetworkJSONOperation.h`
```
@interface TDD_NetworkJSONOperation (Cancel)

- (void)cancel;

@end
```

Write a failing test.

`NetworkJSONOperationTestCase.swift`
```
extension NetworkJSONOperationTestCase {
    
    func testCancel() {
        
        self.operation.startWithRequest(nil, completionHandler: nil)
        
        let task = NetworkJSONOperation_TaskTestDouble_Self!
        
        self.operation.cancel()
        
        XCTAssert(task.didCancel)
        
    }
    
}
```

Command-U. Test crashes. Write an implementation.

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation (Cancel)

- (void)cancel {
    
    [[self task] cancel];
    
}

@end
```

Command-U. Our test is still failing. We need an instance variable to hold a reference to the task object that was created when our operation starts.

`TDD_NetworkJSONOperation.m`
```
@interface TDD_NetworkJSONOperation ()

@property (nonatomic, strong) id <TDD_NetworkJSONOperation_TaskType> task;

@end

@implementation TDD_NetworkJSONOperation

@synthesize task = _task;

- (id <TDD_NetworkJSONOperation_TaskType>)task {
    
    return TDD_LazyPropertyWithClass((self->_task), [[self class] taskClass]);
    
}

@end
```

Command-U. Test passes. Let's remember to test for the case when `cancel` is called before our operation has begun.

`NetworkJSONOperationTestCase.swift`
```
extension NetworkJSONOperationTestCase {
    
    func testCancelByItself() {
        
        self.operation.cancel()
        
        XCTAssert(NetworkJSONOperation_TaskTestDouble_Self == nil)
        
    }
    
}
```

Command-U. Test fails. Let's write an implementation to pass.

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation

- (void)setTask:(id<TDD_NetworkJSONOperation_TaskType>)task {
    
    TDD_PropertySetter((self->_task), task, {
        
        [(self->_task) cancel];
        
    }, {
        
        
        
    });
    
}

@end

@implementation TDD_NetworkJSONOperation (Cancel)

- (void)cancel {
    
    [self setTask: 0];
    
}

@end
```

Command-U. Test passes! We now have a class that will asynchronously load a JSON object from the network. We never once had to make a real network request to test if our class is behaving correctly. Our next job will be to create a class for loading a network image.