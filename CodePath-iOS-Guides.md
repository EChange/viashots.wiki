CodePath iOS Guides
===================
Welcome to the open-source CodePath iOS Guides! Our goal is to become the central crowdsourced resource for complete and up-to-date iOS content and tutorials. If you are a designer learning iOS you may want to start with the [CodePath iOS Guides for Designers](https://github.com/codepath/ios_guides/wiki/Designer-Guides).

see more https://github.com/codepath/ios_guides/wiki

Data Storage
-----------------
iphone 沙箱模型的有四个文件夹，分别是什么，永久数据存储一般放在什么位置，得到模拟器的路径的简单方式是什么.
documents，tmp，app，Library。
手动保存的文件在 documents 文件里,Nsuserdefaults 保存的文件在 Library/Preferences 目录文件夹里;
* Documents 目录：您应该将所有的应用程序数据文件写入到这个目录下。这个目录用于存储用户数据或其它应该定期备份的信息。
* AppName.app 目录：这是应用程序的程序包目录，包含应用程序的本身。由于应用程序必须经过签名，所以您在运行时不能对这个目录中的内容进行修改，否则可能会使应用程序无法启动。
* Library：这个目录下有两个子目录：Caches 和 Preferences
* Library/Preferences：包含应用程序的偏好设置文件。您不应该直接创建偏好设置文件，而是应该使用 NSUserDefaults 类来取得和设置应用程序的偏好
* Library/Caches：用于存放应用程序专用的支持文件，保存应用程序再次启动过程中需要的信息。
* tmp：这个目录用于存放临时文件，保存应用程序再次启动过程中不需要的信息。