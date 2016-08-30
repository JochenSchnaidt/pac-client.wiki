## General
The application is build with  
Eclipse Java EE IDE for Web Developers.  
Version: Neon Release (4.6.0)
![Eclipse about](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_about.png)

## General workspace settings
* Text file encoding: UTF-8
* New text file delimiter: UNIX

![Eclipse workspace settings](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/eclipse_workspace_settings.png)

## Import of Project
The application is an Angular 2 project based on Typescript and can be imported via Eclipse General Import.
* First create a new project. Therefore click right on the Project Explorer and choose "New Project / General / Project"  
   ![New general project](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/client_import_1.png)
* An empty project will be shown in the Project Explorer. Select the project click right on the Project Explorer and choose "Import" navigate to "General / File System"
* Navigate to the git repository folder and add it as "Root Directory". Push "Finish"   
   ![Import project](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/client_import_2.png)
* The imported project is shown as followed in Eclipse  
   ![Imported client project unfiltered](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/client_imported.png)
* Exclude the folder "node_modules" from Eclipse  
   ![Filter client project](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/client_import_filter.png)
* The imported project is shown as followed in Eclipse  
   ![Imported client project](https://github.com/JochenSchnaidt/pac-tools/blob/master/documentation/client_imported_2.png)

**Note:**  
To use Typescript properly in Eclipse, the installation of a plugin is recommended. See "Eclipse Marketplace" for latest developer tools.