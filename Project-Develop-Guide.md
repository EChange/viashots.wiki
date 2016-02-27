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
* Controllers

 >view controller stuff

    * Common
    * Biz-Category
* Views
    * Common
    * Biz-Category
* Models

     >application domain models and entities,core data models too

    * Common
    * Biz-Category
* Resources

  >assets like images, fonts, sounds,videos,strings,etc

    * Data
    * Images

    >if app support multiple themes, please create a hierarchy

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

* Framework
    * Vendors

      >third part libraries and frameworks

        * Networking
        * Caching
        * FacebookSDK
        * Stores
            * SQLit
            * Core Data
    * XXXFramework 

     >specific application classess like helpers, base classes,etc.

        * Extensions
            * StringExtensions
            * UIColorTextensions
        * Controllers
            * xxxTabbarController
            * xxxBaseViewController
            * xxxTableViewController
        * Views
        * Services
            * Common
            * Biz-Category
            * Crash Logs

###Credits 
* [iOS Good Practices](https://github.com/futurice/ios-good-practices)
* [iOS Architecture Patterns](https://medium.com/ios-os-x-development/ios-architecture-patterns-ecba4c38de52#.u5vmkrm1a)
* []()