![iCloud Logo](http://upload.wikimedia.org/wikipedia/en/thumb/f/f1/Apple_iCloud.png/64px-Apple_iCloud.png) iCloud is a cloud service provided by Apple that lets users sync all of their content across all of their devices. iCloud was introduced with iOS 5 on October 12, 2011. The service has over 150 million users (July 2012). iCloud is now available on all iPhones, iPads, iPod Touches, and Macs running iOS 5+ or OSX 10.7+.

As a developer it's a genius idea to integrate iCloud with your app, however Apple doesn't provide any easy, semi-easy, straightforward, or even a somewhat-straightforward way to integrate iCloud into your app.

There are three ways your app can use iCloud:
1. Key Value Storage - Store up to 1MB of user preferences and settings and sync them
2. Document Storage - Store and sync documents and files between devices
3. CoreDate Storage - Sync core-data and database-related things

The iCloud Document Sync focuses on **Document Storage**. If you are not interested in using document storage, this class will not be useful to you, but maybe you could star it and come back to it later if another one of your apps requires it? If you're looking for an easy way to use key-value storage, try out the [MKiCloudSync](https://github.com/MugunthKumar/MKiCloudSync) project on GitHub.

If you're still interested, read these two articles before continuing so you can fully grasp what iCloud is and how it works:
* [Wikipedia Article](http://en.wikipedia.org/wiki/Icloud)
* [Apple Documentation](https://developer.apple.com/icloud/index.php)