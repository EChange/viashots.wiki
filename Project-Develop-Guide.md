### Project architecture Guide
* Application   
  _specific application related stuff like AppDelegate, .plist etc_

    * XXXXAppDelegate.swift
    * XXXX-Info.plist
    * etc
* Controllers
   _view controller stuff_
    * Common
    * Biz-Category
* Views
    * Common
    * Biz-Category
* Services
    * Entities
     _application domain models and entities,core data models too_
        * Common
        * Biz-Category
    * 
* Resources
  _assets like images, fonts, sounds,videos,strings,etc_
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
      _third part libraries and frameworks_
        * Network
        * Cache
        * SQLit
    * XXXFramework _specific application classess like helpers, base classes,etc._
        * Extensions
        * Controllers
            * xxxTabbarController
            * xxxBaseViewController
            * xxxTableViewController
        * Views
        