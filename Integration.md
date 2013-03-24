Adding iCloud Document sync to your project is easy. Follow these steps to get everything up and running:  
1. Drag the iCloud Framework into your project  
2. Add #import <iCloud/iCloud.h> to the header file of any class with which you wish to use iCloud Document Sync  
3. Add the <iCloudDelegate> delegate to all of the files that import <iCloud/iCloud.h> Here's what your document should look like:  

    #import <iCloud/iCloud.h>
    @interface ViewController : UIViewController < iCloudDelegate >  
This next step is very important. Don't skip it!  
4. In your viewDidLoad or viewDidAppear make sure to call the following functions to setup iCloud:

    iCloud *cloud = [[iCloud alloc] init];
    [cloud setDelegate:self];  
It is important that you set the iCloud delegate, otherwise some methods may not be called. This also help to begin the sync process.  
5. Add the following required delegate methods: `- (void)fileListChangedWithFiles:(NSMutableArray *)files andFileNames:(NSMutableArray *)fileNames` and `- (void)cloudError:(NSError *)error`. If you like, you can add other optional delegate methods.