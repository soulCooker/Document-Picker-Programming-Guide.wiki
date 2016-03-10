#启用iCloud Drive支持  
启用Xcode里的iCloud文档配置来启用iCloud Drive支持。下一步，打开应用的info.plist文件。你将需要为你的iCloud容器添加一个条目，然后定义你想要如何共享每个容器。一个示例条目如下所示：  
```
    <key>NSUbiquitousContainers</key>
    <dict>
        <key>iCloud.com.example.MyApp</key>
        <dict>
            <key>NSUbiquitousContainerIsDocumentScopePublic</key>
            <true/>
            <key>NSUbiquitousContainerSupportedFolderLevels</key>
            <string>Any</string>
            <key>NSUbiquitousContainerName</key>
            <string>MyApp</string>
        </dict>
    </dict>  
```
这些设置让iCloud Drive提供对保存在你的应用的iCloud容器里的文件的访问途径。更详细的对有效的键和值的描述，参考[Information Property List Key Reference](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Introduction/Introduction.html#//apple_ref/doc/uid/TP40009247)中的[Cocoa Keys](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251)章节。