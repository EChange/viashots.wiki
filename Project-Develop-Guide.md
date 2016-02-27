### Project Architecture Guide
Just like software, this document will rot unless we take care of it. We encourage everyone to help us on that – just open an issue or send a pull request!

* Application   
  `specific application related stuff like AppDelegate, .plist etc`
    * XXXXAppDelegate.swift
    * XXXX-Info.plist
    * etc
* Controllers
   `view controller stuff`
    * Common
    * Biz-Category
* Views
    * Common
    * Biz-Category
* Services
    * Entities
     `application domain models and entities,core data models too`
        * Common
        * Biz-Category
    * Services
        * Common
        * Biz-Category
* Resources
  `assets like images, fonts, sounds,videos,strings,etc`
    * Data
    * Images
    _if app support multiple themes, please create a hierarchy_

        buttons
            Name images files based on state (if no assets catalog)
            btn_blue_normal.png
            btn_blue_highlighted.png
        backgrounds
        logos
        icons
        etc
    * Localizations
* Framework
    * Vendors
      `third part libraries and frameworks`
        * Network
        * Cache
        * SQLit
    * XXXFramework `specific application classess like helpers, base classes,etc.`
        * Extensions
        * Controllers
            * xxxTabbarController
            * xxxBaseViewController
            * xxxTableViewController
        * Views
        