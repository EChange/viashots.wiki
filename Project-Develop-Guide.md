Project Architecture Guide
==========================
Just like software, this document will rot unless we take care of it. We encourage everyone to help us on that – just open an issue or send a pull request!

Project Structure
------------------
To keep all those hundreds of source files from ending up in the same directory, it's a good idea to set up some folder structure depending on your architecture. For instance, you can use the following:
* Application 
  
  >specific application related stuff like AppDelegate, .Constant etc
  > - XXXXAppDelegate.swift
  > - Constant.swift
  > - etc
* ViewControllers

 >view controller stuff

    * Common
       * xxxBaseViewController
    * Extensions
    * Biz-Category
* Views
    * Common
    * Extensions
    * Biz-Category
* Models

     >application domain models and entities,core data models too

    * Common
    * Biz-Category
* Services
    * Common
    * Biz-Category
    * Crash Logs
* Resources

  >assets like images, fonts, sounds,videos,strings,etc

    * Data
    * Images
        * Buttons

            >Name images files based on state (if no assets catalog)

            * btn_blue_normal.png
            * btn_blue_highlighted.png
        * Backgrounds
        * Logos
        * Icons
        * Etc
    * Localizations

    >Keep all user strings in localization files right from the beginning. This is good not only for translations, but also for finding user-facing text quickly. You can add a launch argument to your build scheme to launch the app in a certain language, e.g. such as: AppleLanguages (Finnish)

* Storyboards
* Frameworks
    * Vendors
      >third part libraries and frameworks

        * Networking
        * Caching
        * FacebookSDK
        * Serializer
        * Stores
            * SQLit
            * Core Data
    * XXXFramework

     >specific application classess like helpers, base classes,etc.

        * Extensions
            * Foundation
                * StringExtensions
                    * StringAssertExtensions.swift
            * UIKit
                * UIColorExtensions
            

>**NOTE:**You would utilize a framework if you want to re-use code across projects, and especially if you want others to reuse your code. The advantage of a framework is that you can import it (as opposed to what most people do which is think about a previous project you used that code in, open it, find the code, copy-paste-and-adapt it into your current project.). That's perfectly fine to do if you are a solo programmer. If you are wworking on a team, that is pretty much impossible, so reusable code has to be bundled somewhere. A framework is just a bundle of reusable code that is organized and documented (hopefully).

Project vendors
----------------
### Networking
* [Alamofire](https://github.com/Alamofire/Alamofire)

### Serialization
* [SwiftyJSON](https://github.com/SwiftyJSON/SwiftyJSON)

Credits 
------------
* [iOS Good Practices](https://github.com/futurice/ios-good-practices)
* [iOS Architecture Patterns](https://medium.com/ios-os-x-development/ios-architecture-patterns-ecba4c38de52#.u5vmkrm1a)
* [How should I structure my iOS app?](https://www.quora.com/How-should-I-structure-my-iOS-app)