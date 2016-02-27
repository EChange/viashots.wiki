Swift Language
================
Swift 2.0 takes the advanced object-oriented Swift programming language and extends it:

* Error handling. Throw, catch, manage, and handle errors in Swift. Interoperate seamlessly with NSError.
* Availability. Adopt new APIs while still deploying back to older OS versions, with compile-time errors to catch situations when you’ve used an API that isn’t available on the deployment target.
* Protocol extensions. Add methods and properties to any class that conforms to a protocol. Reuse more of your code.
* Testability. Write tests of Swift 2.0 frameworks and apps with access to all your public and internal routines.
Swift 1.2 to 2.0 migrator. Efficiently upgrade your existing Swift source code to take advantage of Swift 2.0.
See [Swift Language](https://developer.apple.com/library/prerelease/ios/documentation/Swift/Conceptual/Swift_Programming_Language/index.html#//apple_ref/doc/uid/TP40014097-CH3-ID0).

### Playgrounds
With Swift 2.0, you can document how to use an API or demonstrate a concept more effectively.
* Rich-text comments. Explain what is going on in the Swift code with a simple markdown-like syntax.
* Inline results. Show your code’s results directly below the code that produces them for more effective display.
* Resources. Easily add resources like images to your playground using the project navigator.
* Auxiliary sources. Move supporting code out of a playground to help you keep the message of the playground clear. Auxiliary sources are compiled so they execute more quickly.
* Pages. Bundle related concepts together with multiple, targeted pages that let you thread a narrative together.
See [Learn the Essentials of Swift](https://developer.apple.com/library/ios/referencelibrary/GettingStarted/DevelopiOSAppsSwift/Lesson1.html#//apple_ref/doc/uid/TP40015214-CH3-SW1)

### iOS Human Interface Guidelines
Human interface guidelines (HIG) are software development documents which offer application developers a set of recommendations.
* See [iOS Human Interface Guidelines](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/MobileHIG/index.html#//apple_ref/doc/uid/TP40006556)

### UIKit Framework Reference
****************Controller****************
* [UIViewController](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UIViewController_Class/index.html#//apple_ref/occ/cl/UIViewController)
* [UINavigationController](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UINavigationController_Class/index.html#//apple_ref/occ/cl/UINavigationController)
* [UITabBarController](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITabBarController_Class/index.html#//apple_ref/occ/cl/UITabBarController)
    * [iOS & Swift Tutorial: UITableViewController](https://www.ralfebert.de/tutorials/ios-swift-uitableviewcontroller/)
* [UITableViewController](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITableViewController_Class/index.html#//apple_ref/occ/cl/UITableViewController)

****************View****************
* [UITableView](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITableView_Class/index.html#//apple_ref/occ/cl/UITableView)
    * [UITableViewCell](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/cl/UITableViewCell)
    * [UITableViewDelegate](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/index.html#//apple_ref/occ/intf/UITableViewDelegate)
    * [UITableViewDataSource](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITableViewDataSource_Protocol/index.html#//apple_ref/occ/intf/UITableViewDataSource)
    * [UITableViewHeaderFooterView](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITableViewHeaderFooterView_class/index.html#//apple_ref/occ/cl/UITableViewHeaderFooterView)
    * [UITableViewRowAction](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UITableViewRowAction_class/index.html#//apple_ref/occ/cl/UITableViewRowAction)
* See more [Views](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/UIKitUICatalog/UITabBar.html)

* See more [UIKit Framework Reference](https://developer.apple.com/library/prerelease/ios/documentation/UIKit/Reference/UIKit_Framework/index.html#//apple_ref/doc/uid/TP40006955)

### File System Programming Guide
The file systems in OS X and iOS handle the persistent storage of data files, apps, and the files associated with the operating system itself. Therefore, the file system is one of the fundamental resources used by all processes.
* See more [File System Programming Guide](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html)

### Xcode Overview
See [Xcode Overview](https://developer.apple.com/library/ios/documentation/ToolsLanguages/Conceptual/Xcode_Overview/index.html#//apple_ref/doc/uid/TP40010215)
* [Architectures设置](http://git.devzeng.com/blog/ios-xcode-architectures-config.html)
* [Architectures和Valid Architectures](http://foggry.com/blog/2014/05/09/xcodeshe-zhi-xiang-zhi-architectureshe-valid-architectures/)
* [About 64-Bit Cocoa Touch Apps](https://developer.apple.com/library/ios/documentation/General/Conceptual/CocoaTouch64BitGuide/Introduction/Introduction.html)
* [Best Wishes for a 2015](http://www.xmcgraw.com/20-essential-tools-and-libraries-for-ios-developers/)
* [75 Essential Tools for iOS Developers](http://benscheirman.com/2013/08/the-ios-developers-toolbelt/)
* 比较常用的第三方插件如下
    * [Alcatraz](http://www.jianshu.com/p/00410d75b83f)是一个帮你管理Xcode插件、模版以及颜色配置的工具。它可以直接集成到Xcode的图形界面中，让你感觉就像在使用Xcode自带的功能一样。

### iOS Developer Library
Search keywords [iOS Developer Library](https://developer.apple.com/library/ios/navigation/)

### IOS Application Lifecycle
* [App Programming Guide for iOS](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/TheAppLifeCycle/TheAppLifeCycle.html)
* [iOS应用程序的生命周期](http://www.jianshu.com/p/aa50e5350852)
* [深入理解RunLoop](http://blog.ibireme.com/2015/05/18/runloop/)

### iOS Framework
How to create, develop, and distribute iOS Static Frameworks quickly and efficiently.
See [iOS Frameworks](https://developer.apple.com/library/ios/documentation/Miscellaneous/Conceptual/iPhoneOSTechOverview/iPhoneOSFrameworks/iPhoneOSFrameworks.html)
* [How to create, develop, and distribute iOS Static Frameworks quickly and efficiently](https://github.com/jverkoey/iOS-Framework)
* [Xcode 6制作动态及静态Framework](http://www.cocoachina.com/ios/20141126/10322.html)
* [Creating your first iOS Framework](https://robots.thoughtbot.com/creating-your-first-ios-framework)
* [How to Create a Framework for iOS](http://www.raywenderlich.com/65964/create-a-framework-for-ios)
* [creating-a-static-library-in-ios-tutorial](http://www.raywenderlich.com/41377/creating-a-static-library-in-ios-tutorial)

### WebSite
http://www.raywenderlich.com/

### Blog
http://www.cnblogs.com/kenshincui/
http://www.devtalking.com/archives/
http://blog.yetanotherjosh.com/
http://onevcat.com/#blog
http://petersteinberger.com/

### Open source collection 
http://www.iosappx.com/code/4242/
http://www.henishuo.com/ios-dev-resources/
http://www.cocoachina.com/swift/20150126/11016.html
https://github.com/Tim9Liu9/TimLiu-iOS
https://github.com/vsouza/awesome-ios