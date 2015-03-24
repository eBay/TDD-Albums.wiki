Here we go. It's time to use everything we have learned and put these albums on the screen. Let's do this. Create a new Objective-C library class named `TDD_TableViewController`. Inherit from `UIViewController`. Create a new Swift test case class named `TableViewControllerTestCase`. We will need a few points for dependency-injection. Let's start with our view. Here's the protocol we need.

`TDD_TableViewController.h`
```
#import "TDD_TableModel.h"
#import "TDD_TableViewCell.h"

@protocol TDD_TableViewController_ViewType <NSObject>

+ (id <TDD_TableViewController_ViewType>)alloc;

@property (nonatomic, assign) id dataSource;

- (id <TDD_TableViewController_ViewType>)initWithFrame:(CGRect)frame style:(UITableViewStyle)style;
- (void)reloadData;

@end

@interface TDD_TableViewController: UIViewController

@end

@interface TDD_TableViewController (Class)

+ (Class <TDD_TableViewController_ViewType>)viewClass;

@end
```

Write a failing test. Our production class will use `UITableView`.

`TableViewControllerTestCase.swift`
```
import XCTest

final class TableViewControllerTestCase: XCTestCase {
    
    
    
}

extension TableViewControllerTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_TableViewController.viewClass()! === UITableView.self)
        
    }
    
}
```

Command-U. Test crashes. Make it pass.

`TDD_TableViewController.m`
```
#import "TDD_Shared.h"
#import "TDD_TableViewController.h"

@implementation TDD_TableViewController

@end

@implementation TDD_TableViewController (Class)

+ (Class <TDD_TableViewController_ViewType>)viewClass {
    
    return [UITableView class];
    
}

@end
```

Command-U. Test passes. Let's build a test-double for this protocol. Unlike our previous test-double classes, this one will not inherit directly from `NSObject`.

`TableViewControllerTestCase.swift`
```
var TableViewController_ViewTestDouble_Self: TableViewController_ViewTestDouble?

final class TableViewController_ViewTestDouble: UIView, TDD_TableViewController_ViewType {
    
    weak var dataSource: AnyObject?
    
    var tddDidReloadData = false
    
    var tddFrame: CGRect?
    
    var tddStyle: UITableViewStyle?
    
    convenience init(frame: CGRect, style: UITableViewStyle) {
        
        self.init(frame: frame)
        
        TableViewController_ViewTestDouble_Self = self
        
        self.tddFrame = frame
        
        self.tddStyle = style
        
    }
    
    func reloadData() {
        
        self.tddDidReloadData = true
        
    }
    
}

final class TableViewControllerTestDouble: TDD_TableViewController {
    
    override class func viewClass() -> AnyClass {
        
        return TableViewController_ViewTestDouble.self
        
    }
    
}
```

We will be creating our UI programmatically. That means we need to override `loadView` to create an instance of this class. Let's write the test. We will trust our controller to create the view lazily.

`TableViewControllerTestCase.swift`
```
final class TableViewControllerTestCase: XCTestCase {
    
    lazy var controller = TableViewControllerTestDouble()
    
    var controllerView: TableViewController_ViewTestDouble {
        
        return (self.controller.view as! TableViewController_ViewTestDouble)
        
    }
    
    override func tearDown() {
        
        TableViewController_ViewTestDouble_Self = nil
        
    }
    
}

extension TableViewControllerTestCase {
    
    func testLoadView() {
        
        XCTAssert(self.controllerView.tddFrame == CGRectZero)
        
        XCTAssert(self.controllerView.tddStyle == UITableViewStyle.Plain)
        
        XCTAssert(self.controllerView.dataSource! === self.controller)
        
    }
    
}
```

Command-U. Test crashes. Let's write our implementation.

`TDD_TableViewController.m`
```
@implementation TDD_TableViewController (ViewController)

- (void)loadView {
    
    id <TDD_TableViewController_ViewType> view = [[[[self class] viewClass] alloc] initWithFrame: CGRectZero style: UITableViewStylePlain];
    
    [view setDataSource: self];
    
    [self setView: view];
    
}

@end
```

Command-U. Tests pass. Let's work on the model class our controller will need to load albums. We will create a new protocol.

`TDD_TableViewController.h`
```
@protocol TDD_TableViewController_ModelType <NSObject>

+ (id <TDD_TableViewController_ModelType>)alloc;

- (void)cancel;
- (id <TDD_TableViewController_ModelType>)init;
- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler;

@end

@interface TDD_TableViewController (Class)

+ (Class <TDD_TableViewController_ModelType>)modelClass;
+ (Class <TDD_TableViewController_ViewType>)viewClass;

@end
```

Write a failing test.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_TableViewController.modelClass()! === TDD_TableModel.self)
        
        XCTAssert(TDD_TableViewController.viewClass()! === UITableView.self)
        
    }
    
}
```

Command-U. Test crashes. Let's write the implementation.

`TDD_TableViewController.m`
```
@implementation TDD_TableViewController (Class)

+ (Class <TDD_TableViewController_ModelType>)modelClass {
    
    return [TDD_TableModel class];
    
}

+ (Class <TDD_TableViewController_ViewType>)viewClass {
    
    return [UITableView class];
    
}

@end
```

Command-U. Test passes. Let's build a test-double.

`TableViewControllerTestCase.swift`
```
var TableViewController_ModelTestDouble_Self: TableViewController_ModelTestDouble?

final class TableViewController_ModelTestDouble: NSObject, TDD_TableViewController_ModelType {
    
    override init() {
        
        super.init()
        
        TableViewController_ModelTestDouble_Self = self
        
    }
    
    var completionHandler: TDD_TableModel_CompletionHandler?
    
    var didCancel = false;
    
    func cancel() {
        
        self.didCancel = true
        
    }
    
    func startWithCompletionHandler(completionHandler: TDD_TableModel_CompletionHandler) {
        
        self.completionHandler = completionHandler
        
    }
    
}

final class TableViewControllerTestDouble: TDD_TableViewController {
    
    override class func modelClass() -> AnyClass {
        
        return TableViewController_ModelTestDouble.self
        
    }
    
    override class func viewClass() -> AnyClass {
        
        return TableViewController_ViewTestDouble.self
        
    }
    
}
```

We will use `viewWillAppear:` to create our model and request albums. Let's write the test and prove that our table view will reload itself after our model comes back with results.

`TableViewControllerTestCase.swift`
```
final class TableViewControllerTestCase: XCTestCase {
    
    lazy var controller = TableViewControllerTestDouble()
    
    var controllerView: TableViewController_ViewTestDouble {
        
        return (self.controller.view as! TableViewController_ViewTestDouble)
        
    }
    
    override func tearDown() {
        
        TableViewController_ModelTestDouble_Self = nil
        
        TableViewController_ViewTestDouble_Self = nil
        
    }
    
}

extension TableViewControllerTestCase {
    
    func testViewWillAppear() {
        
        self.controller.viewWillAppear(false)
        
        TableViewController_ModelTestDouble_Self!.completionHandler!(true, nil)
        
        XCTAssert(self.controllerView.tddDidReloadData)
        
    }
    
}
```

Command-U. Test crashes. Let's write the implementation.

`TDD_TableViewController.m`
```
@implementation TDD_TableViewController

- (id <TDD_TableViewController_ModelType>)model {
    
    return [[[[self class] modelClass] alloc] init];
    
}

@end

@implementation TDD_TableViewController (ViewController)

- (void)viewWillAppear:(BOOL)animated {
    
    [super viewWillAppear: animated];
    
    TDD_TableViewController *__weak weakSelf = self;
    
    [[self model] startWithCompletionHandler: ^void (BOOL success, NSError *error) {
        
        id <TDD_TableViewController_ViewType> view = [weakSelf view];
        
        [view reloadData];
        
    }];
    
}

@end
```

Command-U. Tests pass. Before we move on, let's make sure that only one model object is being created after our controller displays.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func testViewWillAppearTwice() {
        
        self.controller.viewWillAppear(false)
        
        TableViewController_ModelTestDouble_Self = nil
        
        self.controller.viewWillAppear(false)
        
        XCTAssert(TableViewController_ModelTestDouble_Self == nil)
        
    }
    
}
```

Command-U. Test fails. Let's make it pass.

`TDD_TableViewController.m`
```
@interface TDD_TableViewController()

@property (nonatomic, strong) id <TDD_TableViewController_ModelType> model;

@end

@implementation TDD_TableViewController

@synthesize model = _model;

- (id <TDD_TableViewController_ModelType>)model {
    
    return TDD_LazyPropertyWithClass((self->_model), [[self class] modelClass]);
    
}

@end
```

Command-U. Test passes. Our next step is to test the data-source methods our controller will use to configure our view. Let's start by defining the protocol we want our cells to follow.

`TDD_TableViewController.h`
```
@protocol TDD_TableViewController_CellType <NSObject>

+ (id <TDD_TableViewController_CellType>)alloc;

@property (nonatomic, strong) id <TDD_TableViewCell_AlbumType> album;

- (id <TDD_TableViewController_CellType>)initWithStyle:(UITableViewCellStyle)style reuseIdentifier:(NSString *)reuseIdentifier;

@end

@interface TDD_TableViewController (Class)

+ (Class <TDD_TableViewController_CellType>)cellClass;
+ (Class <TDD_TableViewController_ModelType>)modelClass;
+ (Class <TDD_TableViewController_ViewType>)viewClass;

@end
```

Write a failing test.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func testClass() {
        
        XCTAssert(TDD_TableViewController.cellClass()! === TDD_TableViewCell.self)
        
        XCTAssert(TDD_TableViewController.modelClass()! === TDD_TableModel.self)
        
        XCTAssert(TDD_TableViewController.viewClass()! === UITableView.self)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_TableViewController.m`
```
@implementation TDD_TableViewController (Class)

+ (Class <TDD_TableViewController_CellType>)cellClass {
    
    return [TDD_TableViewCell class];
    
}

+ (Class <TDD_TableViewController_ModelType>)modelClass {
    
    return [TDD_TableModel class];
    
}

+ (Class <TDD_TableViewController_ViewType>)viewClass {
    
    return [UITableView class];
    
}

@end
```

Command-U. Test passes. Let's create a simple test-double class for our cell.

`TableViewControllerTestCase.swift`
```
final class TableViewController_CellTestDouble: NSObject, TDD_TableViewController_CellType {
    
    var album: TDD_TableViewCell_AlbumType?
    
    var reuseIdentifier: String?
    
    var style: UITableViewCellStyle?
    
    convenience init(style: UITableViewCellStyle, reuseIdentifier: String) {
        
        self.init()
        
        self.style = style
        
        self.reuseIdentifier = reuseIdentifier
        
    }
    
}

final class TableViewControllerTestDouble: TDD_TableViewController {
    
    override class func cellClass() -> AnyClass {
        
        return TableViewController_CellTestDouble.self
        
    }
    
    override class func modelClass() -> AnyClass {
        
        return TableViewController_ModelTestDouble.self
        
    }
    
    override class func viewClass() -> AnyClass {
        
        return TableViewController_ViewTestDouble.self
        
    }
    
}
```

Let's create a protocol for the data-source methods our controller will need. We also need to update our view protocol with a method for requesting a cell.

`TDD_TableViewController.h`
```
@protocol TDD_TableViewController_ViewDataSource;

@protocol TDD_TableViewController_ViewType <NSObject>

+ (id <TDD_TableViewController_ViewType>)alloc;

@property (nonatomic, assign) id <TDD_TableViewController_ViewDataSource> dataSource;

- (id <TDD_TableViewController_CellType>)dequeueReusableCellWithIdentifier:(NSString *)identifier;
- (id <TDD_TableViewController_ViewType>)initWithFrame:(CGRect)frame style:(UITableViewStyle)style;
- (void)reloadData;

@end

@protocol TDD_TableViewController_ViewDataSource <NSObject>

- (NSInteger)numberOfSectionsInTableView:(id <TDD_TableViewController_ViewType>)tableView;
- (id <TDD_TableViewController_CellType>)tableView:(id <TDD_TableViewController_ViewType>)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath;
- (NSInteger)tableView:(id <TDD_TableViewController_ViewType>)tableView numberOfRowsInSection:(NSInteger)section;

@end

@interface TDD_TableViewController (ViewDataSource) <TDD_TableViewController_ViewDataSource>

@end
```

Let's update our test-double class.

`TableViewControllerTestCase.swift`
```
final class TableViewController_ViewTestDouble: UIView, TDD_TableViewController_ViewType {
    
    weak var dataSource: TDD_TableViewController_ViewDataSource?
    
    var tddCell: TDD_TableViewController_CellType?
    
    var tddDidReloadData = false
    
    var tddFrame: CGRect?
    
    var tddIdentifier: String?
    
    var tddStyle: UITableViewStyle?
    
    convenience init(frame: CGRect, style: UITableViewStyle) {
        
        self.init(frame: frame)
        
        TableViewController_ViewTestDouble_Self = self
        
        self.tddFrame = frame
        
        self.tddStyle = style
        
    }
    
    func dequeueReusableCellWithIdentifier(identifier: String) -> TDD_TableViewController_CellType? {
        
        self.tddIdentifier = identifier
        
        return self.tddCell
        
    }
    
    func reloadData() {
        
        self.tddDidReloadData = true
        
    }
    
}
```

Let's begin with a simple test to prove that our controller is built to display only one section.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func testNumberOfSectionsInTableView() {
        
        XCTAssert(self.controller.numberOfSectionsInTableView(nil) == 1)
        
    }
    
}
```

Command-U. Test crashes. Write your implementation.

`TDD_TableViewController.m`
```
@implementation TDD_TableViewController (ViewDataSource)

- (NSInteger)numberOfSectionsInTableView:(id <TDD_TableViewController_ViewType>)tableView {
    
    return 1;
    
}

@end
```

Command-U. Test passes. Our next challenge is to prove that the number of rows we are building matches the number of albums returned by the server. Let's start by adding a property to our model protocol.

`TDD_TableViewController.h`
```
@protocol TDD_TableViewController_ModelType <NSObject>

+ (id <TDD_TableViewController_ModelType>)alloc;

@property (nonatomic, readonly) NSArray *albums;

- (void)cancel;
- (id <TDD_TableViewController_ModelType>)init;
- (void)startWithCompletionHandler:(TDD_TableModel_CompletionHandler)completionHandler;

@end
```

Give your test-double a new instance variable. The number of albums is arbitrary. Let's choose three.

`TableViewControllerTestCase.swift`
```
final class TableViewController_ModelTestDouble: NSObject, TDD_TableViewController_ModelType {
    
    override init() {
        
        super.init()
        
        TableViewController_ModelTestDouble_Self = self
        
    }
    
    lazy var albums = ([TDD_Album(), TDD_Album(), TDD_Album()] as [AnyObject])
    
    var completionHandler: TDD_TableModel_CompletionHandler?
    
    var didCancel = false;
    
    func cancel() {
        
        self.didCancel = true
        
    }
    
    func startWithCompletionHandler(completionHandler: TDD_TableModel_CompletionHandler) {
        
        self.completionHandler = completionHandler
        
    }
    
}
```

Let's write our next test.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func testTableViewNumberOfRowsInSection() {
        
        XCTAssert(self.controller.tableView(nil, numberOfRowsInSection: 0) == TableViewController_ModelTestDouble_Self!.albums.count)
        
    }
    
}
```

Command-U. Test crashes. Write the implementation.

`TDD_TableViewController.m`
```
- (NSInteger)tableView:(id <TDD_TableViewController_ViewType>)tableView numberOfRowsInSection:(NSInteger)section {
    
    return [[[self model] albums] count];
    
}

@end
```

Command-U. Test passes. Let's write the test to configure our cells. We'll start with the case where our table view has never created a cell before. We want our controller to create a new cell and configure it with the correct album.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func assertTableViewCellForRowAtIndexPath(row: Int) {
        
        let cell = (self.controller.tableView(self.controllerView, cellForRowAtIndexPath: NSIndexPath(forRow: row, inSection: 0)) as! TableViewController_CellTestDouble)
        
        XCTAssert(cell.style == UITableViewCellStyle.Subtitle)
        
        XCTAssert(cell.reuseIdentifier == "TableViewController")
        
        XCTAssert(cell.album! === TableViewController_ModelTestDouble_Self!.albums[row])
        
    }
    
    func testTableViewCellForRowAtIndexPath() {
        
        self.assertTableViewCellForRowAtIndexPath(0)
        
    }
    
}
```

Command-U. Test crashes. Write the implementation.

`TDD_TableViewController.m`
```
@implementation TDD_TableViewController (ViewDataSource)

- (id <TDD_TableViewController_CellType>)tableView:(id <TDD_TableViewController_ViewType>)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    
    id <TDD_TableViewController_CellType> cell = [[[[self class] cellClass] alloc] initWithStyle: UITableViewCellStyleSubtitle reuseIdentifier: @"TableViewController"];
    
    [cell setAlbum: [[[self model] albums] objectAtIndex: [indexPath row]]];
    
    return cell;
    
}

@end
```

Command-U. Tests pass. Let's try two more albums. This time, we want to make sure that our controller tries to fetch a recycled cell from our view. Let's pretend that our view does not have one available. We still have to create a new cell.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func assertTableViewCellForRowAtIndexPath(row: Int) {
        
        let cell = (self.controller.tableView(self.controllerView, cellForRowAtIndexPath: NSIndexPath(forRow: row, inSection: 0)) as! TableViewController_CellTestDouble)
        
        XCTAssert(self.controllerView.tddIdentifier == "TableViewController")
        
        XCTAssert(cell.style == UITableViewCellStyle.Subtitle)
        
        XCTAssert(cell.reuseIdentifier == "TableViewController")
        
        XCTAssert(cell.album! === TableViewController_ModelTestDouble_Self!.albums[row])
        
    }
    
    func testTableViewCellForRowAtIndexPath() {
        
        self.assertTableViewCellForRowAtIndexPath(0)
        
        self.assertTableViewCellForRowAtIndexPath(1)
        
        self.assertTableViewCellForRowAtIndexPath(2)
        
    }
    
}
```

Command-U. Test fails. Let's fix the implementation. Write very simple code to make your test pass.

`TDD_TableViewController.m`
```
- (id <TDD_TableViewController_CellType>)tableView:(id <TDD_TableViewController_ViewType>)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    
    [tableView dequeueReusableCellWithIdentifier: @"TableViewController"];
    
    id <TDD_TableViewController_CellType> cell = [[[[self class] cellClass] alloc] initWithStyle: UITableViewCellStyleSubtitle reuseIdentifier: @"TableViewController"];
    
    [cell setAlbum: [[[self model] albums] objectAtIndex: [indexPath row]]];
    
    return cell;
    
}
```

Command-U. That makes your test pass. Will will write one more test to see what we need to fix. Test for what happens when our view does have a cell available to recycle.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func testTableViewCellForRowAtIndexPathWithCell() {
        
        self.controllerView.tddCell = TableViewController_CellTestDouble()
        
        let cell = (self.controller.tableView(self.controllerView, cellForRowAtIndexPath: NSIndexPath(forRow: 0, inSection: 0)) as! TableViewController_CellTestDouble)
        
        XCTAssert(cell === self.controllerView.tddCell)
        
        XCTAssert(self.controllerView.tddIdentifier == "TableViewController")
        
        XCTAssert(cell.album! === TableViewController_ModelTestDouble_Self!.albums[0])
        
    }
    
}
```

Command-U. Test fails. Write your implementation.

`TDD_TableViewController.m`
```
- (id <TDD_TableViewController_CellType>)tableView:(id <TDD_TableViewController_ViewType>)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    
    id <TDD_TableViewController_CellType> cell = [tableView dequeueReusableCellWithIdentifier: @"TableViewController"];
    
    if (cell == 0) {
        
        cell = [[[[self class] cellClass] alloc] initWithStyle: UITableViewCellStyleSubtitle reuseIdentifier: @"TableViewController"];
        
    }
    
    [cell setAlbum: [[[self model] albums] objectAtIndex: [indexPath row]]];
    
    return cell;
    
}
```

Command-U. Tests pass. Let's work on one more piece before we finish. Our controller has some cleaning up to do before it is deallocated. Let's start with the model. We want our controller to cancel any network activity if it has been released. Let's write a test.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func testDeallocModel() {
        
        var controller: TableViewControllerTestDouble? = TableViewControllerTestDouble()
        
        controller!.viewWillAppear(false)
        
        controller = nil
        
        XCTAssert(TableViewController_ModelTestDouble_Self!.didCancel)
        
    }
    
}
```

Command-U. Test fails. Write an implementation.

`TDD_TableViewController.m`
```
@implementation TDD_TableViewController (Object)

- (void)dealloc {
    
    [[self model] cancel];
    
}

@end
```

Command-U. Tests pass. Write one more test to prove that `dealloc` is not creating a model when one does not exist.

`TableViewControllerTestCase`
```
extension TableViewControllerTestCase {
    
    func testDeallocModelByItself() {
        
        var controller: TableViewControllerTestDouble? = TableViewControllerTestDouble()
        
        controller = nil
        
        XCTAssert(TableViewController_ModelTestDouble_Self == nil)
        
    }
    
}
```

Command-U. Test fails. Let's fix our implementation.

`TDD_TableViewController.m`
```
@implementation TDD_TableViewController

- (void)setModel:(id<TDD_TableViewController_ModelType>)model {
    
    TDD_PropertySetter((self->_model), model, {
        
        [(self->_model) cancel];
        
    }, {
        
        
        
    });
    
}

@end

@implementation TDD_TableViewController (Object)

- (void)dealloc {
    
    [self setModel: 0];
    
}

@end
```

Command-U. Tests pass. Our controller is currently set as a data source of our view. The `UITableView` property for `dataSource` is marked as `assign`. We should clean up that reference before our controller is released. Let's write a test. We'll also write a test to make sure our `dealloc` is not creating a view.

> Swift does not come with a way to mark an object variable as `assign` in the sense of what we are used to from Objective-C. We will need to test against the original Objective-C Cocoa classes when we really want to test against these specific kinds of variables.

`TableViewControllerTestCase.swift`
```
extension TableViewControllerTestCase {
    
    func testDeallocView() {
        
        var controller: TDD_TableViewController? = TDD_TableViewController()
        
        let controllerView = (controller!.view as! UITableView)
        
        controller = nil
        
        XCTAssert(controllerView.dataSource == nil)
        
    }
    
    func testDeallocViewByItself() {
        
        var controller: TableViewControllerTestDouble? = TableViewControllerTestDouble()
        
        controller = nil
        
        XCTAssert(TableViewController_ViewTestDouble_Self == nil)
        
    }
    
}
```

Command-U. Test crashes. Here's the implementation.

`TDD_TableViewController.m`
```
- (void)dealloc {
    
    [self setModel: 0];
    
    if ([self isViewLoaded]) {
        
        id <TDD_TableViewController_ViewType> view = [self view];
        
        [view setDataSource: 0];
        
    }
    
}
```

Command-U. Tests pass. That does it. We've completed our controller. This is the final piece we need to put our application on the screen. This tutorial was originally conceived as a static library. Every step that we completed was the result of passing a test. We built a networking stack without ever connecting to our network. We built an MVC stack without ever looking at UI. When we test for the right thing, we have confidence that our application will do the right thing.

It's time to finally run this application. This part does not have to be TDD. Go ahead and import the classes to a new application project. You can link the static library target. You can import the code directly. It's up to you. All you have to do is put the `TDD_TableViewController` on screen. You should see the table load with the correct albums. You should also see the correct artwork. You should be able to scroll up and down. You should see cells display correctly as they are being recycled by Cocoa. Congratulations! You've just completed a TDD iPhone application!

> Time for a little role-playing. Pretend you are a new developer on your team. You have never seen this project before. Pretend you are new to Objective-C and Cocoa. Open your library classes and break things. Delete lines of code. Call different methods. Make mistakes. Run your tests. What happens? At least one test will fail when you make a change that breaks the behavior you have defined your tests to require. TDD is not just about driving the design of your application code. TDD is security and insurance for the future. Your tests will protect you against new changes that break your functionality. TDD is peace-of-mind.