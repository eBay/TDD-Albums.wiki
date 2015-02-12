Let's make an app!

We'll start with some low-level jobs in our networking stack: data serialization. We will handle three tasks:

* Serializing a network response to NSData
* Serializing a network response to JSON
* Serializing a network response to UIImage

Let's start with NSData. Our job is to take a typical network response from Cocoa and return an NSData instance if that network response is valid. We want to take into consideration the HTTP status code: if a server returns 404, we want to return a nil data instance.

Cocoa network responses typically come with a group of three objects:

* NSData
* NSURLResponse
* NSError

We'll be working with these a lot. It will save us a little trouble if we create a simple wrapper class to group these three together. Create a new Objective-C library class called `TDD_NetworkResponse`.

> Select only your library target when you add a new library class. It should not be necessary to explicitly add your new class to your test target. Select only your test target when you add a new test class. Keeping your test resources out of your shipping product keeps your app or library smaller and more efficient. We do not need to ship our test code.

All we need for this class are three properties:

```
@interface TDD_NetworkResponse: NSObject

@property (nonatomic, strong) NSData *data;
@property (nonatomic, strong) NSError *error;
@property (nonatomic, strong) NSURLResponse *response;

@end
```

That's all we need for this class. Why did we not have to write any tests? This class contains no business logic of its own. It's purpose is only to wrap three distinct object instances. We will implicitly test this class when we explicitly test the classes that make use of it.

Now, we'll create the class that will return NSData if this network response is valid. Create a new Objective-C library class called `TDD_NetworkDataHandler`. Create a new Swift test class called `NetworkDataHandlerTestCase`.

> Creating your first Swift test class will trigger Xcode to offer you a Swift bridging header. This is how your Swift test classes will make use of your Objective-C library classes.

