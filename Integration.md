Adding iCloud Document sync to your project is easy. Follow these steps to get everything up and running:  
1. Add the `iCloud.framework` to your project  
2. Import iCloud, `#import <iCloud/iCloud.h>`, in the header file of any class with which you wish to use iCloud Document Sync (or your `App.pch` file).  
3. Add the `<iCloudDelegate>` delegate to any classes that you want to use the iCloud delegate with. Below is a properly formatted header:  

    #import <iCloud/iCloud.h>
    @interface ViewController : UIViewController <iCloudDelegate>  
 
4. In your viewDidLoad or viewDidAppear make sure to call the following functions to setup iCloud:

    iCloud *cloud = [[iCloud sharedCloud] init]; // Begins the setup and sync, must be initialized for proper use
    [cloud setDelegate:self]; // Only if you need the delegate  
  
5. Use it!