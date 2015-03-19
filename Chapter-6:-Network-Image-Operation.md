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

Command-U. Test passes. Let's build our test-double classes.

`NetworkImageOperationTestCase.swift`
```
var NetworkImageOperation_ImageHandlerTestDouble_Error: NSError?

var NetworkImageOperation_ImageHandlerTestDouble_Image: NSObject?

var NetworkImageOperation_ImageHandlerTestDouble_Response: TDD_NetworkResponse?

final class NetworkImageOperation_ImageHandlerTestDouble: NSObject, TDD_NetworkImageOperation_ImageHandlerType {
    
    class func imageWithResponse(response: TDD_NetworkResponse, error: NSErrorPointer) -> AnyObject? {
        
        NetworkImageOperation_ImageHandlerTestDouble_Response = response
        
        if error != nil {
            
            error.memory = NetworkImageOperation_ImageHandlerTestDouble_Error
            
        }
        
        return NetworkImageOperation_ImageHandlerTestDouble_Image
        
    }
    
}

var NetworkImageOperation_TaskTestDouble_Self: NetworkImageOperation_TaskTestDouble?

final class NetworkImageOperation_TaskTestDouble: NSObject, TDD_NetworkImageOperation_TaskType {
    
    override init() {
        
        super.init()
        
        NetworkImageOperation_TaskTestDouble_Self = self
        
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

final class NetworkImageOperationTestDouble: TDD_NetworkImageOperation {
    
    override class func imageHandlerClass() -> AnyClass {
        
        return NetworkImageOperation_ImageHandlerTestDouble.self
        
    }
    
    override class func taskClass() -> AnyClass {
        
        return NetworkImageOperation_TaskTestDouble.self
        
    }
    
}
```

Let's work on our test.

`NetworkImageOperationTestCase.swift`
```
final class NetworkImageOperationTestCase: XCTestCase {
    
    lazy var operation = NetworkImageOperationTestDouble()
    
    lazy var request = RequestTestDouble()
    
    override func tearDown() {
        
        NetworkImageOperation_ImageHandlerTestDouble_Error = nil
        
        NetworkImageOperation_ImageHandlerTestDouble_Image = nil
        
        NetworkImageOperation_ImageHandlerTestDouble_Response = nil
        
        NetworkImageOperation_TaskTestDouble_Self = nil
        
    }
    
}

extension NetworkImageOperationTestCase {
    
    func assertTask() {
        
        XCTAssert(NetworkImageOperation_TaskTestDouble_Self!.request! === self.request)
        
    }
    
    func testStart() {
        
        self.operation.startWithRequest(self.request, completionHandler: nil)
        
        self.assertTask()
        
    }
    
}
```

Command-U. Test crashes. Write an implementation.

`TDD_NetworkImageOperation.m`
```
@implementation TDD_NetworkImageOperation

- (id <TDD_NetworkImageOperation_TaskType>)task {
    
    return [[[[self class] taskClass] alloc] init];
    
}

@end

@implementation TDD_NetworkImageOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkImageOperation_CompletionHandler)completionHandler {
    
    [[self task] startWithRequest: request completionHandler: 0];
    
}

@end
```

Command-U. Test passes. Let's focus our attention on the completion handler.

`NetworkImageOperationTestCase.swift`
```
final class NetworkImageOperationTestCase: XCTestCase {
    
    lazy var data = DataTestDouble()
    
    lazy var error = ErrorTestDouble()
    
    lazy var operation = NetworkImageOperationTestDouble()
    
    lazy var request = RequestTestDouble()
    
    lazy var response = ResponseTestDouble()
    
    override func tearDown() {
        
        NetworkImageOperation_ImageHandlerTestDouble_Error = nil
        
        NetworkImageOperation_ImageHandlerTestDouble_Image = nil
        
        NetworkImageOperation_ImageHandlerTestDouble_Response = nil
        
        NetworkImageOperation_TaskTestDouble_Self = nil
        
    }
    
}

extension NetworkImageOperationTestCase {
    
    func assertImageHandler() {
        
        XCTAssert(NetworkImageOperation_ImageHandlerTestDouble_Response!.data! === self.data)
        
        XCTAssert(NetworkImageOperation_ImageHandlerTestDouble_Response!.error! === self.error)
        
        XCTAssert(NetworkImageOperation_ImageHandlerTestDouble_Response!.response! === self.response)
        
    }
    
    func assertTask() {
        
        XCTAssert(NetworkImageOperation_TaskTestDouble_Self!.request! === self.request)
        
        NetworkImageOperation_TaskTestDouble_Self!.completionHandler!(self.data, self.response, self.error)
        
    }
    
    func testStart() {
        
        self.operation.startWithRequest(self.request, completionHandler: nil)
        
        self.assertTask()
        
        self.assertImageHandler()
        
    }
    
}
```

Command-U. Test fails. Let's write the implementation.

`TDD_NetworkImageOperation.m`
```
@implementation TDD_NetworkImageOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkImageOperation_CompletionHandler)completionHandler {
    
    TDD_NetworkImageOperation *__weak weakSelf = self;
    
    [[self task] startWithRequest: request completionHandler: ^void (NSData *data, NSURLResponse *response, NSError *error) {
        
        TDD_NetworkImageOperation *strongSelf = weakSelf;
        
        if (strongSelf) {
            
            TDD_NetworkResponse *imageResponse = [[TDD_NetworkResponse alloc] init];
            
            [imageResponse setData: data];
            
            [imageResponse setResponse: response];
            
            [imageResponse setError: error];
            
            [[[strongSelf class] imageHandlerClass] imageWithResponse: imageResponse error: 0];
            
        }
        
    }];
    
}

@end
```

Command-U. Test passes. Let's write the next test.

`NetworkImageOperationTestCase.swift`
```
extension NetworkImageOperationTestCase {
    
    func assertImage(image: AnyObject, error: NSError) {
        
        XCTAssert(image === NetworkImageOperation_ImageHandlerTestDouble_Image)
        
        XCTAssert(error === NetworkImageOperation_ImageHandlerTestDouble_Error)
        
    }
    
    func testStart() {
        
        NetworkImageOperation_ImageHandlerTestDouble_Image = NSObject()
        
        NetworkImageOperation_ImageHandlerTestDouble_Error = ErrorTestDouble()
        
        var didAssertImage = false
        
        self.operation.startWithRequest(self.request) {(image, error) in
            
            self.assertImage(image, error: error)
            
            didAssertImage = true
            
        }
        
        self.assertTask()
        
        self.assertImageHandler()
        
        XCTAssert(didAssertImage)
        
    }
    
}
```

Command-U. Test fails. Let's make it pass.

`TDD_NetworkImageOperation.m`
```
@implementation TDD_NetworkImageOperation (Start)

- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkImageOperation_CompletionHandler)completionHandler {
    
    TDD_NetworkImageOperation *__weak weakSelf = self;
    
    [[self task] startWithRequest: request completionHandler: ^void (NSData *data, NSURLResponse *response, NSError *error) {
        
        TDD_NetworkImageOperation *strongSelf = weakSelf;
        
        if (strongSelf) {
            
            TDD_NetworkResponse *imageResponse = [[TDD_NetworkResponse alloc] init];
            
            [imageResponse setData: data];
            
            [imageResponse setResponse: response];
            
            [imageResponse setError: error];
            
            NSError *imageError = 0;
            
            completionHandler([[[strongSelf class] imageHandlerClass] imageWithResponse: imageResponse error: &imageError], imageError);
            
        }
        
    }];
    
}

@end
```

Command-U. Test passes. Let's add a method to cancel our operation.

`INV_NetworkImageOperation.h`
```
@interface INV_NetworkImageOperation (Cancel)

- (void)cancel;

@end
```

Write a failing test.

`NetworkImageOperationTestCase.swift`
```
extension NetworkImageOperationTestCase {
    
    func testCancel() {
        
        self.operation.startWithRequest(nil, completionHandler: nil)
        
        let task = NetworkImageOperation_TaskTestDouble_Self!
        
        self.operation.cancel()
        
        XCTAssert(task.didCancel)
        
    }
    
}
```

Command-U. Test crashes. Write an implementation.

`TDD_NetworkImageOperation.m`
```
@interface TDD_NetworkImageOperation ()

@property (nonatomic, strong) id <TDD_NetworkImageOperation_TaskType> task;

@end

@implementation TDD_NetworkImageOperation

@synthesize task = _task;

- (id <TDD_NetworkImageOperation_TaskType>)task {
    
    return TDD_LazyPropertyWithClass((self->_task), [[self class] taskClass]);
    
}

@end

@implementation TDD_NetworkImageOperation (Cancel)

- (void)cancel {
    
    [[self task] cancel];
    
}

@end
```

Command-U. Test passes. Remember our last test from the previous chapter.

`NetworkJSONOperationTestCase.swift`
```
func testCancelByItself() {
    
    self.operation.cancel()
    
    XCTAssert(NetworkImageOperation_TaskTestDouble_Self == nil)
    
}
```

Command-U. Test fails. Write an implementation to pass.

`TDD_NetworkImageOperation.m`
```
@implementation TDD_NetworkImageOperation

- (void)setTask:(id<TDD_NetworkImageOperation_TaskType>)task {
    
    TDD_PropertySetter((self->_task), task, {
        
        [(self->_task) cancel];
        
    }, {
        
        
        
    });
    
}

@end

@implementation TDD_NetworkImageOperation (Cancel)

- (void)cancel {
    
    [self setTask: 0];
    
}

@end
```

Command-U. Test passes. You might notice that we have some shared functionality between `TDD_NetworkJSONOperation` and `TDD_NetworkImageOperation`. Let's leave our tests in place and try refactoring our library code to improve the design. Create a new Objective-C library class called `TDD_NetworkOperation`. Make `TDD_NetworkJSONOperation` and `TDD_NetworkImageOperation` inherit from this new class.

`TDD_NetworkOperation.h`
```
#import "TDD_NetworkTask.h"

@interface TDD_NetworkOperation: NSObject

@end
```

`TDD_NetworkImageOperation.h`
```
@interface TDD_NetworkImageOperation: TDD_NetworkOperation

@end
```

`TDD_NetworkJSONOperation.h`
```
@interface TDD_NetworkJSONOperation: TDD_NetworkOperation

@end
```

Command-U. Tests pass. Let's start moving some of the common functionality from our subclasses up to our superclass.

`TDD_NetworkOperation.h`
```
@protocol TDD_NetworkOperation_TaskType <NSObject>

+ (id <TDD_NetworkOperation_TaskType>)alloc;

- (void)cancel;
- (id <TDD_NetworkOperation_TaskType>)init;
- (void)startWithRequest:(NSURLRequest *)request completionHandler:(TDD_NetworkTask_CompletionHandler)completionHandler;

@end

@interface TDD_NetworkOperation (Class)

+ (Class <TDD_NetworkOperation_TaskType>)taskClass;

@end
```

`TDD_NetworkOperation.m`
```
#import "TDD_NetworkOperation.h"
#import "TDD_Shared.h"

@implementation TDD_NetworkOperation

@end

@implementation TDD_NetworkOperation (Class)

+ (Class <TDD_NetworkOperation_TaskType>)taskClass {
    
    return [TDD_NetworkTask class];
    
}

@end
```

`TDD_NetworkImageOperation.h`
```
@interface TDD_NetworkImageOperation (Class)

+ (Class <TDD_NetworkImageOperation_ImageHandlerType>)imageHandlerClass;

@end
```

`TDD_NetworkImageOperation.m`
```
@implementation TDD_NetworkImageOperation (Class)

+ (Class <TDD_NetworkImageOperation_ImageHandlerType>)imageHandlerClass {
    
    return [TDD_NetworkImageHandler class];
    
}

@end
```

`TDD_NetworkJSONOperation.h`
```
@interface TDD_NetworkJSONOperation (Class)

+ (Class <TDD_NetworkJSONOperation_JSONHandlerType>)jsonHandlerClass;

@end
```

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation (Class)

+ (Class <TDD_NetworkJSONOperation_JSONHandlerType>)jsonHandlerClass {
    
    return [TDD_NetworkJSONHandler class];
    
}

@end
```

Command-U. Tests pass. Let's continue.

`TDD_NetworkOperation.h`
```
@interface TDD_NetworkOperation: NSObject

@property (nonatomic, strong) id <TDD_NetworkOperation_TaskType> task;

@end
```

`TDD_NetworkOperation.m`
```
@implementation TDD_NetworkOperation

@synthesize task = _task;

- (void)setTask:(id<TDD_NetworkOperation_TaskType>)task {
    
    TDD_PropertySetter((self->_task), task, {
        
        [(self->_task) cancel];
        
    }, {
        
        
        
    });
    
}

- (id <TDD_NetworkOperation_TaskType>)task {
    
    return TDD_LazyPropertyWithClass((self->_task), [[self class] taskClass]);
    
}

@end
```

`TDD_NetworkImageOperation.m`
```
@interface TDD_NetworkImageOperation ()

@end

@implementation TDD_NetworkImageOperation

@end
```

`TDD_NetworkJSONOperation.m`
```
@interface TDD_NetworkJSONOperation ()

@end

@implementation TDD_NetworkJSONOperation

@end
```

Command-U. Our tests still pass. We can remove `TDD_NetworkJSONOperation_TaskType` and `TDD_NetworkImageOperation_TaskType`. Refactor your test-doubles to conform to `TDD_NetworkOperation_TaskType`.

Let's work on the `cancel` method.

`TDD_NetworkOperation.h`
```
@interface TDD_NetworkOperation (Cancel)

- (void)cancel;

@end
```

`TDD_NetworkOperation.m`
```
@implementation TDD_NetworkOperation (Cancel)

- (void)cancel {
    
    [self setTask: 0];
    
}

@end
```

`TDD_NetworkImageOperation.h`
```
@interface TDD_NetworkImageOperation (Cancel)

@end
```

`TDD_NetworkImageOperation.m`
```
@implementation TDD_NetworkImageOperation (Cancel)

@end
```

`TDD_NetworkJSONOperation.h`
```
@interface TDD_NetworkJSONOperation (Cancel)

@end
```

`TDD_NetworkJSONOperation.m`
```
@implementation TDD_NetworkJSONOperation (Cancel)

@end
```

Command-U. Our tests still pass. We have significantly cleaned up the design of our operation classes with all the confidence that comes with watching our original tests pass. Good times.

That does it for our basic networking stack. Our next job will be to switch gears and build the MVC components of our library.