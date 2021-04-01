
***Team Members:<br>**
**Wesley Guo<br>**
**Shawn Li<br>**
**Kevin Zhou<br>***

***Instructor: Dr. Jacques Carette<br>**
**Course: COMPSCI 4ZP6*<br>**

# 1. Document Purpose & Overview
This document describes the details based on different aspects of the Unity Runtime Importer, which includes some of the modifications and decisions we made after the initial version of the SRS during the development, purpose and workflow of each modules, as well as some issues we met with the corresponding methods for solving them. The whole document is more of a refined version of the original SRS, and most of the contents are based on the SRS, with small tweaks.

# 2. Anticipated Changes & Rationale
Below is a list of things that might change in the future, either during the implementation, or in some potential future life for the application. The references are for tracing back to the original SRS of this application.

## 2.1 The main use case of the application
 The Unity Runtime Importer is originally focused on building an application specifically for ~~*Artspark*~~ users to better manage and import their content into the ~~*Artspark*~~ asset library, or preview and modify the animation contents (ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#21-product-perspective): “Since Unity does not support runtime animation import, adding this feature for ~~Arkspark~~ will greatly ease the way of uploading artworks and improve user experiences.”). We have had several meetings and we decided to make our app suitable for not only Artspark, but also suitable for importing animation content into the existing and compiled Unity projects with specific version numbers, and acts like a mod manager for those projects.

We made this decision because we found it to be helpful for not only Artspark, but also some of the other existing Unity projects, such as some web-hosted mini games for preschool education purposes. With the help of the animation importer, developers are able to import new content into the game in an intuitive way, and simplify the workflow of publishing new content.

  
While some changes on the product scope and user participation since it is no longer an application that only works with the Artspark project (ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#15-user-participation----------------------------------------------------------------------------------------) “The artists will pick a variety of animation models, and import these artworks into ~~Artspark~~.”,  “Artists who want to showcase their artwork at the ~~Artspark~~ platform.”), the main logic and implementation will not change drastically and most of the features will still work after being suitable for all the supported Unity projects.

## 2.2 The interfaces

### User interfaces
 
With the development of the project, we are now trying to implement this application in another way using JavaScript for the frontend and the interface will be a web app that runs on a supported browser instead of a standalone executable that looks like a web browser with many tabs (ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#31-external-interfaces) : “The user interface would look like a web browser. Users can create many objects like open many tabs under a browser and modify them in the page where they are created.”). For this implementation of the user interface, simply create another tab inside the browser for multiple tasks. Also, since it is now an app just for Artspark, the users can choose which Unity project they want to import their animation (ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#31-external-interfaces): “Users would save those changed objects and introduce them into ~~Artspark~~.”).


The user interface of this implementation contains 2 parts. The preview window occupies the whole interface with the option menu floating at the left side of the interface, which contains all the features that the application provides. After loading the animation file, users are able to play / pause the animation at any time by pressing the play button.

### Hardware interfaces

The application is mainly controlled via mouse as well as some keyboard input for adding / removing variables etc (ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#312-hardware-interfaces)“This product is mainly controlled by the mouse. Users would use the mouse to import , modify, preview and export objects.”). ~~Since Artspark can be viewed and interact with Virtual Reality Headsets such as HTC Vive and Oculus Rift, we are still investigating the possibility to port in VR support for previewing although none of us have no access to those VR headsets.~~

### Software Interfaces

The application has the ability to preview, edit and import animation content with the format of Autodesk FBX (ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#313-software-interfaces)  “The product would allow ~~FBX~~ files to be imported and exported. The product can modify the attributes of ~~FBX~~ files. ~~The FBX files can be imported into the Artspark.~~”) . After the adjustment, we are expanding the compatibility of the application to support other Unity projects with particular version numbers.

Also, we decided to go with using our own animation format(plaintext, similar to csv) due to the lack of accessibility of the proprietary format(FBX), and we managed to achieve better results with our own animation format, which is much easy to understand and for perform certain adjustments.

### Performance

~~Previously, we stated that the performance is not a thing to concern for using the application since it is one of the main benefits of it instead of using Unity Editor. We encountered performance issues while performing certain tasks (adjusting light effects can cause a short glitch and a drop of frame rates) even on a machine with high performance CPU and GPU. While optimizing the performance of the application in certain tasks, we raised the recommended hardware to Core i5 with a discrete GPU for using the application in order to achieve a high level of user experiences. (ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#23-product-constraints)  “For importing, it is able to process on any modern PC/Laptop running 6-Gen Intel Core i3 or better, with a RAM usage based on the animation project.”)~~

We have tested the sample project to apply an animation file with thousands lines of animation data, and it runs flawlessly on a MacBook Pro, so performance should not be an issue to consider while previewing animation. The bottleneck is always caused by the Unity project.
### Installation & Distribution

The SRS states that the application can be opened by running the main.exe inside a packed zip file. With the latest implementation, Users run the application by opening the index.html instead of the executable. For the runtime import module, users have to manually place the scripts inside the desired folder, which listed under the installation guidelines on the `readme.md`.

## 3. Unlikely Changes & Rationale
Below is a list of things that are basically imposed on the externally that they will not change in the future basically.

### Interface Design Goals

Previously we specifically stated that our interface design will follow the rules of simplicity and functionality. i.e. the user interface of the application should not cause a huge learning curve and brings complication to users. The buttons should be well laid out and the text should be understood by users with no issue at all. The size of the texts and buttons should also suitable and the UI should be responsive and act differently on different kinds of devices. (Ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#351-usability-ease-of-use), The design of the interface should follow a logic and with great simplicity to bring a better User experiences.)

### Input Devices
We will keep the way of interaction of the interface with keyboard and mouse, even though touchscreen is also supported for some tasks.(Ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#351-usability-ease-of-use), Users must be able to operate the interface with basic input device(mouse, keyboard))


### Product Functions
    
We mentioned that the application will serve as a helpful tool for not only Artspark, but also other Unity Projects with the need of importing animation into them. It does not represent a whole refresh of the application, instead, all the basic features that are not related to Artspark are still available when working with other Unity projects as long as the animation file can be successfully loaded. (ref. [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#22-product-functions-overview) “Make adjustments with a set of options to the animation, Preview the content.”)

### Product Use Cases

The PUCs are different from the initial version since the way of implementation is different which causes some differences compared to its origin. 

Below are the current PUCs.

| PUC No. | PUC Name                         | Actors | Input/Output                     |
|:-------:|----------------------------------|:------:|----------------------------------|
|    1    | Import animation file to the animation editor       |  User  | Mouse input, Animation file            |
|    2    | Play the animation                |  User  | Mouse input            |
|    3    | Pause the animation                |  User  | Mouse input            |
|    4    | Adding / Remove keyframe to the animation file  |  User  | Mouse input, Key input, Animation file |
|    5    | Preview the animation  |  User  | Mouse input, Animation file     |
|    6    | Set the frametime      |  User  | Mouse input, key input, Animation file |
|    7    | Adding rotation data to the animation    |  User  | Mouse input, key input, Animation file            |
|    8    | Adding object scale data to the animation     |  User  | Mouse input, key input, Animation file                      |
|    9    | Adding object position data to the animation     |  User  | Mouse input, key input, Animation file       |
|    10   | Export the animation file from the animation editor   |  User  | Mouse input, Animation file           |
|    11   | Read the animation file |  User  |  Animation file           |
|    12   | Attach the animation as specified in the animation file to the 3d object |  User  |  Animation file           |
|    13   | Auto Re-attach the animation to the 3d object at the runtime |  User  |  Animation file           |
### Quality of Services & Compliance

The concern of security, reliability and availability remains the same since it keeps all the features described in the [SRS](https://github.com/lix229/UnityRuntimeImport/wiki/Software-Requirement-Specifications#353-legal--security). The design strategies are always related to the ease of use and security. Users are able to preview & edit animations with just a browser, and the import feature is available for desktop OS.

## Concepts & Relations

This part lists the concepts related to the problem domain of the project, and states whether these concepts are design-time entities or run-time entities.

### Rendering Animation Files (Run-Time)

To achieve rendering animation files in a web interface, we took advantage of JavaScript with CSS for rendering the animation to keep the resource usage and the size of the application as low as possible, while having the ability to do the same task as a complete rendering engine does.

### Easy to Use for Non-Unity Editor Users(Design-Time)

With the simplistic UI design as well as the intuitive feature sets, users can preview and modify their animation with a variety of options, and are able to import the animation to their Unity project without any use of Unity Editor, which not only saves time and effort on learning Unity Editor, but also saves computing power on recompilation of the project.

### Lightweight but Functional(Design-Time)

This is also the motivation of making this project. Since no one has published an application that does the same thing, building such an application can easily be targeted to those Unity users who do not really need such a complete and multifunctional editor for just doing simple tasks. For comparison, the latest Unity build takes up 1.6G of space, while our application only takes about a couple megabytes. So, it is lightweight, but still functional for target users.

### Importing animation into an 3D Object in Unity Project(Run-time)

The current procedure of importing animation content into an existing Unity project is using Mono, which is a development framework that has a C# compiler, a runtime and some useful libraries. Since the integration of C# inside every single Unity Project, we are currently working on to find an efficient and intuitive method to avoid resource wasting by only recompiling the part that was added or changed, and building up a Unity extension for handling the import.

## Modules & Interfaces

The project is divided into 2 parts, the modules included are listed below respectively.

### 1. A standalone animation editor that allows the user to edit, preview, and save animations.

- Read File(FR-01)

	The module takes a string path, a file type, and an optional format version as arguments, and reads the target file specified with the path provided into meshes of data, then processes these data for further use. The process of reading the file, and the temporary data generated while processing the data are only available locally. The secret of this module is to validate and protect the local files from getting modified while processing I/O.

- Write File(FR-09)

	The module takes an optional file path as argument, then processes the data currently loaded, and writes the data into the file specified by path. The module collects all the animation data in the cache and write them into a file called `output.txt`, then it prompts users to download the file. If the specified path already exists, the module will rename the output file to avoid potential data overwrite. The secret of this module is to validate and protect the local files from getting modified while processing I/O.

- Operation Log(FR-09)

	The module logs the last n* operations as a JSON file for further traceback if something is wrong.

- Backup restore(NFR-03)

	The module takes a string file path to a backup file (.bk) as argument, and attempts to load the file into memory as restoration. This happens automatically if the last entry in the operation log is a faulty exit.

- Live Animation renderer(FR-05)

	This module is an embedded JavaScript module for rendering the loaded animation in real time. The module will be reloaded if a change is made to the animation, thus the cache in memory will be cleaned. This boosts performance, and avoids potential data alias and re-introduction in the process.

- Animation Editor(FR-04)

	The module reads the data in memory, and reports back to it if some data is changed. Every update attempt is set to trigger the update of the live animation renderer module.

- User interface(NFR-01)

	The module creates a graphic user interface to allow user interaction and inputs to control other modules listed. Elements connected by this module are completely modular so they can be easily swapped or updated.

### 2. A Unity extension to be compiled into an existing Unity project

- Unity Runtime File Loader(FR-10)

	The module when built, allows a Unity project to recursively read files specified by a string path, and returns data contained if the files are eligible for animation import. Data is only loaded into memory when demanded, and is restricted in local memory to avoid corrupting the rest of the project assets. The loader does not permanently change the existing project, and the files loaded are hot swappable as it will refresh the file list on activation. 

- Unity Runtime Animation Importer(FR-10, 11)

	This module, when built in, allows a Unity project to render additional models and animations given data imported by runtime file loader. The rendered assets will stay in memory until the process is terminated. The shaders used in this process are generated by Unity Engine, this module serves as an interface to allow the Unity Engine to “see” these new data.

- Unity Compatibility module(FR-10, 11)

	The compatibility module is a Unity plugin packaging the other 2 modules. This module provides an API for the Unity project developer to take advantage of runtime importing in a way that suits their project, thus it only provides barebone functionalities of allowing runtime importing to happen, the choice of how this is implemented is up to the project developer. As this is a Unity plugin, it needs to be compiled into the project before use, however, this module does not communicate with the rest of the project directly, thus omitting any potential compatibility issues.

- Activity Log(FR-09)

	The module is to keep a log of past n* activities in the background when the runtime import is happening, and is also expected to handle errors elegantly. If an error occurred, this module will keep a copy of the error message and abort the current importing procedure, so it can be further looked at in the future.


## Changes

-   The preview module was originally implemented with OpenGL, but later changed to JavaScript due to compatibility issues with legacy OpenGL libraries, and performance issues caused by regularly reloading animations in runtime.

    ~~[Update] The current implementation of the preview & edit takes advantages of *three.js* for runtime rendering objects for previewing. We are still working on the edit portion to make the renderer adapt with adjustments of animation.~~


-   There was originally planned to be an export module to allow users to directly export an edited animation into the target Unity project. This was canceled, and the project was split into 2 separate parts, as the runtime import part of the project requires some extent of modification of the original Unity project, hence rendering the “direct export” idea impractical. Thus we choose to leave this choice open to the Unity project developer.
 
  

-   ~~The animation format we had in mind is FBX, a format owned by AutoDesk, as it is the mainstream animation format for Unity projects. As the development progresses, we later learn that a significant proportion of the Artspark users are using GLB format, thus the addition of multi-format support but be made.~~
    

  

-   The runtime importing module was designed to be hot swappable, meaning the user is free to remove or add files in the import directory, and this change will be reflected in runtime. We originally designed the module to update the files per n* frames, as Unity tends to update in-game properties based on frames rendered. After some prototyping and field testing, we realized that this approach will hit the performance of the parent Unity project significantly, as all files must be verified before loaded into the memory to avoid data corruption and memory leak, as if the rendering process does not exit correctly, the faulty meta data for that file will likely be left in the memory until the project terminates. So we added a manual reload API to allow the user manually reload the file list.
    

  

-   Logs and backup tracebacks are added due to potential file corruption, as one of the testing files was permanently damaged when being overwritten.
    

  

-   In the animation editor, some parameters of the preview environment are added so the animation can be better inspected in an environment that is similar to the one they are intended to be used in. This is imported because due to the nature of Unity shaders, additional models and animations do not necessarily play nicely with existing scenes.
    

-   Newly loaded models are now default to Rigidbody with collision and visibility enabled, as in testing the models will often not show up at all.

## Dependency & Relationship

Relationship between the modules:
    

-   The Unity Runtime Importer is separated by two parts: one of which is a web app that provides GUI front-end for users to interact with(the right part of the diagram), and integrated Unity scripts for handling the import feature(the left part of the diagram).
    

-   The front-end includes a live animation renderer and an editor for displaying and previewing the animation for users. The renderer takes the animation file specified by users, renders the animation file and plays the animation at the run-time. Users can decide between either saving (overwrite) their animation files or fire up their Unity project and import the animation content into the project.
    


-   If users import the animation into an object in their Unity project, the saved animation file will be taken by the Unity Runtime File Loader. The loaded animation content will be passed to the Unity Runtime Animation importer for processing the import. After that, the Unity Compatibility Module will check if there are any compilation errors or warnings.


![Dependency Diagram](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/DependencyDiagram.png)