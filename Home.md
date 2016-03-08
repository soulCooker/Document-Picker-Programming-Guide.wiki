#文档选择器  
文档选择器特性使得用户可以从你的应用外部挑选文档。这些文档包括存储在iCloud或者由第三方扩展提供的文档。用户可以直接打开这些文档并方便地对它们进行编辑。这种途径简化了不同应用之间的文件共享并支持更复杂的工作流。例如，用户可以方便地在多个应用上编辑同一个文档。  
![Picker](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/DocumentPickerProgrammingGuide/Art/Document%20Picker_2x.png)  
##概括  
文档选择器特性在用户在获取和分享他们的文件提供了很大的自由。 
###**文档选择器**支持在不同应用间的文档分享  
文档菜单视图控制器显示出设备上可用的文档提供者列表。每个文档提供者提供了对应用外部的文档容器的访问途径。例如，iCloud Drive让用户可以访问公共的iCloud容器或其他应用的iCloud容器并获取存储在那里的文档。  
  
文档选择视图控制器让你的应用可以从一个特定的文档提供者导入或打开文档，上传或者在需要时下载本地备份。应用也可以把它们自己的文档导出或移动到这些外部存储区域。  

相关章节：[获取文档](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/DocumentPickerProgrammingGuide/AccessingDocuments/AccessingDocuments.html#//apple_ref/doc/uid/TP40014451-CH2-SW4)  

###文档共享引入了你的应用必须处理的额外的复杂性  
许多这样的共享操作让用户以一种全新的方式和文档进行互动。因此，用户在进行文档相关的工作时具有更大的灵活性。这种灵活性也会引入更多的复杂性，因此你的应用需要能够优雅并稳定地处理这些格外的复杂性。  

相关章节：[创造一种出色的用户体验](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/DocumentPickerProgrammingGuide/CreatinganOutstandingUserExperience/CreatinganOutstandingUserExperience.html#//apple_ref/doc/uid/TP40014451-CH3-SW1)  

###启用iCloud Drive支持来提供访问你的文档的途径  
如果你想让其他应用访问存储在你的iCloud容器中的文档，你必须启用iCloud Drive支持  

相关章节：[启用iCloud Drive支持](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/DocumentPickerProgrammingGuide/EnablingiCloudDriveSupport/EnablingiCloudDriveSupport.html#//apple_ref/doc/uid/TP40014451-CH4-SW1)  

##前提条件  
在你的应用可以使用**文档选择器**之前，你必须打开Xcode的iCloud文档的配置项。更多关于iCloud文档的信息，参考[iCloud中文档的设计](https://developer.apple.com/library/ios/documentation/General/Conceptual/iCloudDesignGuide/Chapters/DesigningForDocumentsIniCloud.html#//apple_ref/doc/uid/TP40012094-CH2)  

![iCloud文档配置](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/DocumentPickerProgrammingGuide/Art/Enabling%20iCloud%20Documents_2x.png)  

导入和导出操作仅仅是拷贝以存在的文件。它们用起来相对简单，只要求标准的应用开发技术：同文件系统的协作，读写文档，以及显示视图控制器。  

相反，打开和移动操作引入了相当大的复杂性。这些操作允许你获取你应用外部的资源，并且可能有不止一个进程同时尝试去读写这些文档。在实现这些功能前，你要熟悉**文件协调器（file coordinators）**、**文件展示器（file presenters）**以及**安全域 URLs（security-scoped URLs）**。  

更多关于**安全域 URLs**的信息，参考[标记、安全域和开始／结束语义](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSURL_Class/index.html#//apple_ref/doc/uid/20000301-SW110)  
  
更多关于**文件协调器**、**文件展示器**的信息，参考[文件系统编程指导](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40010672)中的[文件协调器和展示器的作用](https://developer.apple.com/library/ios/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileCoordinators/FileCoordinators.html#//apple_ref/doc/uid/TP40010672-CH11)  
  
如果你希望了解更多关于创建你自己的**文档提供器**扩展，参考[应用扩展开发指导](https://developer.apple.com/library/ios/documentation/General/Conceptual/ExtensibilityPG/index.html#//apple_ref/doc/uid/TP40014214)中的[文档提供器](https://developer.apple.com/library/ios/documentation/General/Conceptual/ExtensibilityPG/FileProvider.html#//apple_ref/doc/uid/TP40014214-CH18)