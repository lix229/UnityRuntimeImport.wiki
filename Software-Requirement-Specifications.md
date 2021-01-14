***Team Members:<br>**
**Wesley Guo<br>**
**Shawn Li<br>**
**Kevin Zhou<br>***

***Instructor: Dr. Jacques Carette<br>**
**Course: COMPSCI 4ZP6*<br>**

# 1 Introduction

## 1.1 Document Purpose

This document provides a detailed overview of different parameters of the Unity Runtime Animation Importer, which is a capstone project of us ---- Team 404, 4th year Computer Science students at McMaster University.

## 1.2 Product Scope

The Unity Runtime Animation Importer,  which is a capstone project for the final year study in Computer Science at McMaster University, aims to bring runtime animation import features into Unity projects. Since Unity does not support runtime animation import, adding this feature will greatly ease the way of uploading animation objects and improve user experiences.

## 1.3 Corporate Strategies

Our project serves as a standalone application that works with the Unity, and aims to bring a useful feature which can greatly improve the usability for normal users of Unity. Our team will work with Daven Bigelow and follow any further requirements by Dr. Smith.

## 1.4 The Stakeholders

### 1.4.1 Clients
* Dr. David Harris Smith, McMaster University

Associate Professor for Department of Communication Studies & Multimedia, the supervisor of this project. Any requirements that he provides must be accommodated.



* Dr. Jacques Carette, McMaster University

Professor for the Computer Science capstone course (COMPSCI 4ZP6). Dr. Carette approves of the project content and final grades. The project milestones and timeline follows his requirement.

### 1.4.2 Customers
* This project, as well as other related projects, is being developed at McMaster University. Therefore, the clients above as well as the test users(Unity developers) are the customers.

### 1.4.3 Other Stakeholders

* Academic Integrity Officer, McMaster University
Monitors academic work at McMaster University to ensure that it is original work. 

## 1.5 User Participation                                                                                        .
* Unity Users / Project Developers

The developers will pick a variety of animation models and import these artworks into their Unity project. The models are varied in terms of size and complexity for showing the usage and performance of the software.

## 1.6 Maintenance Users and Service Technicians
The Unity Runtime Animation Importer is made for the capstone course, so it will receive no maintenance or support after it is demonstrated to the stakeholders in April. Also, there will be no maintenance users or service technicians.

## 1.7 Naming Conventions and Terminology
* Personal Computer (PC)

A personal computer (PC) is a multi-purpose computer whose size, capabilities, and price make it feasible for individual use. Personal computers are intended to be operated directly by an end user, rather than by a computer expert or technician.


* Three Dememsional (3D)

Three-dimensional space is a geometric setting in which three values are required to determine the position of an element.

* User Interface (UI)

User interface is the space where interactions between humans and machines occur.

* Unity Platform or Unity Editor

Unity is a cross-platform game engine developed by Unity Technologies. Unity's real-time 3D development platform lets artists, designers and developers work together to create amazing immersive and interactive experiences. (Available for Windows, Mac, and Linux.)

* Microsoft Windows 7

Microsoft Windows 7 is an operating system that was produced by Microsoft and released as part of the Windows NT family of operating systems.

* macOS

macOS is a series of proprietary graphical operating systems developed and marketed by Apple Inc.

* Input/Output (IN/OUT)

## 1.8 References

~~Artspark: It has been an attempt to bring the best of previous works(OpenSim and SineSpace.) and experiments together into a "all-in-one" design environment for use both with research projects under Dr. Smith, and for external general public use, such as Artasia 2020.~~


* OpenSim and SineSpace: An Unity VR/AR project that simulates the traffic and road design for cities. Here is a [link](https://youtu.be/QxUurvdE0u4) for the video of OpenSim simulations for VirtualHamilton, integrating software like StreetMix and simulating LRT travels and stops accessibility.

* Unity Technologies: [Link](https://unity.com/) to their website.

* Microsoft: [Link](https://www.microsoft.com/en-ca/software-download/windows7) for information about Windows 7.

* macOS: [Link](https://www.apple.com/ca/macos/catalina/) for information about Apple macOS(You cannot run macOS).

* Intel: an American multinational corporation and technology company headquartered in Silicon Valley. [Link](https://www.intel.com/content/www/us/en/products/processors.html) to their CPU product lineup.

* NVidia: It designs graphics processing units for the gaming and professional markets, as well as system on a chip(SoC) units for the mobile computing and automotive market. [Link](https://www.nvidia.com/en-us/geforce/graphics-cards/) to their GPU product lineup.

~~Artasia 2020: Link for the event info.~~

## 1.9 Document Overview

This document briefly introduces our project, lists the perspective, functions, constraints and interfaces. It also contains the different aspects of the properties as a software, including the quality of service, details of design and implementation, as well as verification.

# 2. Product Overview

## 2.1 Product Perspective

The intention of making a runtime animation importer for Unity Projects is the lack of this feature of Unity, which makes it almost impossible for importing animation contents into the compiled Unity project if needed. Since then, every Unity projects inherited the characteristics and also some of the disadvantages of a Unity. i.e. lacking support of  runtime animation import, users have to download a suite of Unity Editor with the corresponding version to import animation into the existing project with an add-in extension inside the Unity Editor. Since the main feature of a portion of Unity projects is to model and arrange animation models for making an art museum on the Internet or VR world, the limitation causes a recompilation of these projects for every animation import at the current state, which brings a huge problem and inconvenience for their use cases. The Unity Runtime Animation Importer is designed to be a standalone app that brings the runtime import feature to the Unity projects. It takes the animation content from the users and integrates the animation with the existing Unity projects, so that there is no need for using Unity Editor just for importing content anymore.

## 2.2 Product Functions Overview

 -  Import the animation objects to the Unity projects.
    
-   Make adjustments with a set of options to the animation.
    
-   Preview the content.

-   Make further modifications to the content.

-   Show/hide and remove the imported content.

## 2.3 Product Constraints

- Solution Constraints

	Any requirements that Daven and Dr. Smith describes must be met. At the current state, there are no specific requirements for the software we used to develop and the file format, as long as the application works with the Unity projects and serves the purpose of importing animation content to current Unity projects without the use of Unity Editor.

-   Anticipated Workplace Environment:
    
	The Unity Runtime Animation Importer will be first compiled for systems that run Microsoft Windows 7 or any newer Windows OS. ~~other OS supports such as macOS are still under investigation.~~ The game will use a mouse and keyboard as input device and a computer monitor as the primary output device for simplicity and ease of use.

	The usage of this application can be varied based on different tasks.

-   For importing, it is able to process on any modern PC/Laptop running 6-Gen Intel Core i3 or better, with a RAM usage based on the animation project.
    
-   For previewing and editing, a discrete GPU is recommended, with a minimum of NVidia GTX 750Ti. The CPU and RAM usage is similar to importing.
    

-   Schedule Constraints

There are approximately six months to develop the project. It must be completed by April 2021 with no extensions. This is mandatory to pass the course as stated by Dr. Carette.

-   Budget Constraint

Since it is being developed as a course project, there are no budget constraints.

-   Enterprise Constraint

Since it is being developed as a course project, there are no enterprise constraints.

## 2.4 Assumptions and Dependencies

### 2.4.1 Relevant Facts
 - The project serves as a useful tool for the Unity projects. All the requirements, methods and functions specifications are made based on the currently most used version of the Unity projects (v2018.4.10). Any further design changes will be made to adapt the further changes of the Unity  Engine.

 - The project will be implemented using Unity suite and other compilers for C and C#, which are available for Windows and macOS free of charge and the developers can have either a Windows PC or a Mac for the development.
    
-   Since the easiest way to accomplish the tasks of our application is to use Unity Editor, it is not suggested to make a standalone app specifically for this task due to the complexity and the way Unity interacts with the external assets, the resources and existing solution for this project is almost empty on the Internet.

### 2.4.2 Business Rules

 - All requirements described by stakeholders must be met.
    
-   The project must follow the milestone and timeline described by Dr. Carette and the finished project will be showcased in some form in April, 2020.

### 2.4.3 Assumptions and Context of the Work
-   The application will be used as a tool for the Unity project only and it will not be commercially released.
    
-   Some of the described functions in this document may not be on the final version of the software except the core feature (importing animation content to Unity projects).
    
-   The application will be demonstrated by videos due to the current situation.

-   The application is being developed as a final-year capstone project of Team 404. Further development of this application is not required after finishing this course.

-   The final grades are calculated based on all the assessments with different weights for each of them.

# 3. Requirements

## 3.1 External Interfaces

### 3.1.1 User interfaces
-   The user interface would look like a web ~~browser~~ interface.
    
-   ~~Users can create many objects like open many tabs under a browser and modify them in the page where they are created.~~
    
-   Users would save those changed objects and introduce them into their own Unity projects.

### 3.1.2 Hardware interfaces
- This product is mainly controlled by the mouse. Users would use the mouse to import , modify, preview and export objects.

### 3.1.3 Software interfaces
-  The product would allow animation files to be imported and exported.
    
-   The product can modify the attributes of animation files.
    
-   The animation files can be imported into the Unity project at runtime.

## 3.2 Product Use Case(PUC) Table

| PUC No. | PUC Name                         | Actors | Input/Output                     |
|:-------:|----------------------------------|:------:|----------------------------------|
|    1    | Import object into product       |  User  | Mouse input,3D object            |
|    2    | Moving the camera                |  User  | Mouse input/3D vector            |
|    3    | Moving the object                |  User  | Mouse input/3D object            |
|    4    | Adding animation to the object*  |  User  | Mouse input, Key input/3D object |
|    5    | Preview the animation of object* |  User  | Mouse input/Object animation     |
|    6    | Create new object*               |  User  | Mouse input, key input/3D Object |
|    7    | Modifying the size of object*    |  User  | Mouse input/3D object            |
|    8    | Save modification                |  User  | Mouse input                      |
|    9    | Export object                    |  User  | Mouse input, key input           |
|    10   | Import object to Unity project   |  User  | Mouse input, 3D object           |

## 3.3 Individual Product Use Cases

| PUC No.1      | Event: Import object into product                       |
|---------------|---------------------------------------------------------|
| Trigger       | The user  starts to modify the object                   |
| Preconditions | None                                                    |
| Procedure     | 1.Starts the product 2.Click the menu 3.Select “Import” |
| Outcome       | The object appears in the product’s interface           |
<br>

| PUC No.2      | Event: Moving the camera                                                                    |
|---------------|---------------------------------------------------------------------------------------------|
| Trigger       | The user  views the whole world from different angles.                                      |
| Preconditions | User enters into the product’s interface                                                    |
| Procedure     | Get the viewing direction                                                                   |
| Outcome       | The viewing angle of the  user has been changed.(The viewing angle can be changed any time) |

<br>

| PUC No.3      | Event: Moving the object                                  |
|---------------|-----------------------------------------------------------|
| Trigger       | The user wants to see the object from different angles.   |
| Preconditions | User already imported this object and selects this object |
| Procedure     | 1.Get the viewing direction                               |
| Outcome       | The viewing angle of this object has been changed.        |

<br>

| PUC No.4      | Event: Adding animation to the object                                             |
|---------------|-----------------------------------------------------------------------------------|
| Trigger       | The user  edits attributes of the objects                                         |
| Preconditions | User selects the object                                                           |
| Procedure     | 1.Select the object 2.Edit the object 3.Adding animation to the object            |
| Outcome       | The object has an animation if it doesn’t have. Otherwise, it will have a new one |

<br>

| PUC No.5      | Event: Preview the animation of object*                                            |
|---------------|------------------------------------------------------------------------------------|
| Trigger       | The user wants to see what the animation of the object look like before the import |
| Preconditions | User  selects the object..                                                         |
| Procedure     | 1.Select the object 2.click “Preview”                                              |
| Outcome       | The screen will display the new animation of the object.                           |

<br>

| PUC No.6      | Event: Create new object                |
|---------------|-----------------------------------------|
| Trigger       | The user  wants to create a new object. |
| Preconditions | User needs to open a new page           |
| Procedure     | 1.Click “Start” 2.Click “New an object” |
| Outcome       | The object is shown in the page         |

<br>

| PUC No.7      | Event: Modifying the size of object                                                             |
|---------------|-------------------------------------------------------------------------------------------------|
| Trigger       | The user wants to resize the object                                                             |
| Preconditions | User imported this object and selected it.                                                      |
| Procedure     | 1.Select the object 2.Click “Edit” 3.Extend or shrink the object based on the direction of axis |
| Outcome       | The object resized is shown on the screen                                                       |

<br>

| PUC No.8      | Event: Save modification                                                                      |
|---------------|-----------------------------------------------------------------------------------------------|
| Trigger       | The user  wants to save the edition on the object for further improvement                     |
| Preconditions | User selected the page where the object is                                                    |
| Procedure     | 1.Click “Export” to export the modified animation 2.Click “Save” after choosing the directory |
| Outcome       | The change on this object has been saved.                                                     |

<br>

| PUC No.9      | Event: Export object                           |
|---------------|------------------------------------------------|
| Trigger       | The user wants to use this object in other 3D |
| Preconditions | User selected the page where the object is     |
| Procedure     | 1.Click “Menu” 2.Click “Export”                |
| Outcome       | The animation data is saved in a plaintext file              |

<br>

| PUC No.10     | Event: Import object to the Unity project                                           |
|---------------|-------------------------------------------------------------------------------------|
| Trigger       | The user wants to fill the object into the world they built in their Unity project  |
| Preconditions | User opens the project                                                              |
| Procedure     | 1.Run the runtime import executable 2.The animation will be rendered in the runtime |
| Outcome       | The animation is rendered at the Unity project in the runtime                       |

## 3.4 Functional Requirements

|   ID: FR-01   |                                                                                 Type: Functional                                                                                |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to preview their animation object in 3D View.                                                                                                              |
| Rationale     | To provide a straight-forward experience on the detail appearance of the animation object, users must have the ability to look at their chosen model with specified animations. |
| Fit Criterion | Users should be able to see the live render object in details.                                                                                                                  |
| Priority      | Very High                                                                                                                                                                       |

<br>

|   ID: FR-02   |                                                                           Type: Functional                                                                          |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to move the object in all different angles during the preview.                                                                                 |
| Rationale     | To provide a straight-forward experience on the detail appearance of the animation object, users must have the ability to look at their chosen model in all angles. |
| Fit Criterion | Users should be able to see the live render object in all different angles.                                                                                         |
| Priority      | Very High                                                                                                                                                           |

<br>

|   ID: FR-03   |                                                          Type: Functional                                                         |
|:-------------:|:---------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to zoom in and out the object without any quality loss.                                                      |
| Rationale     | In order to see the detail appearance of the animation object, users must have the ability to zoom in and out their chosen model. |
| Fit Criterion | Users should be able to zoom in and out the object with mouse or keyboard.                                                        |
| Priority      | Very High                                                                                                                         |

<br>

|   ID: FR-04   |                                                            Type: Functional                                                            |
|:-------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to play and pause the animation.                                                                                  |
| Rationale     | The animation contains many frames and pause the animation playback in any time is crucial to check out a single moment of the object. |
| Fit Criterion | Users should be able to pause the animation with mouse or keyboard.                                                                    |
| Priority      | Very High                                                                                                                              |

<br>

|   ID: FR-05   |                                                Type: Functional                                               |
|:-------------:|:-------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to change the playback speed of the animation.                                           |
| Rationale     | The animation playback speed may defaults too high, which results in hard to catch the details of the object. |
| Fit Criterion | Users should be able to change the animation playback speed with mouse or keyboard.                           |
| Priority      | High                                                                                                          |

<br>

|   ID: FR-06   |                               Type: Functional                               |
|:-------------:|:----------------------------------------------------------------------------:|
| Description   | Users should be able to modify the frames(add/delete) of the animation.         |
| Rationale     | The animation can be easily improved by adding or dropping frames.           |
| Fit Criterion | Users should be able to add or delete a single frame with mouse or keyboard. |
| Priority      | High                                                                         |

<br>

|   ID: FR-07   |                                      Type: Functional                                     |
|:-------------:|:-----------------------------------------------------------------------------------------:|
| Description   | Users should be able to load the animation file(plain text, xml, json) for preview and edit. |
| Rationale     | The animation plain text file specifies the animation options in details.                 |
| Fit Criterion | Users should be able to choose the file and import with mouse or keyboard.                |
| Priority      | Very High                                                                                 |

<br>

|   ID: FR-08   |                                       Type: Functional                                      |
|:-------------:|:-------------------------------------------------------------------------------------------:|
| Description   | Users should be able to modify the animation file(plain text, xml, json) for preview and edit. |
| Rationale     | The variable of animation plain text file can be adjust for getting different animations.   |
| Fit Criterion | Users should be able to modify the file while making adjustments with mouse or keyboard.    |
| Priority      | Very High                                                                                   |

<br>

|   ID: FR-09   |                                                        Type: Functional                                                       |
|:-------------:|:-----------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should able to export(save) the animation file(plain text, xml, json) for runtime import or making further adjustments. |
| Rationale     | The animation plain text file can be exported after adjustments or runtime import.                                            |
| Fit Criterion | Users should be able to export(save) the file after making adjustments with mouse or keyboard.                                |
| Priority      | Very High                                                                                                                     |

<br>

|   ID: FR-10   |                                                                        Type: Functional                                                                       |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should able to runtime import the object with specified animation file(plain text, xml, json) into a Unity project.                                     |
| Rationale     | The main feature and purpose of building this application is to runtime import animation objects into existing Unity project without any use of Unity Editor. |
| Fit Criterion | Users should be able to runtime import the animation without any use of Unity Editor.                                                                         |
| Priority      | Very High                                                                                                                                                     |

<br>

|   ID: FR-11   |                                                                        Type: Functional                                                                       |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | The runtime import module should take the animation file(plain text, xml, json) and runtime import into the Unity project                                     |
| Rationale     | The main feature and purpose of building this application is to runtime import animation objects into existing Unity project without any use of Unity Editor. |
| Fit Criterion | Users should be able to runtime import the animation without any use of Unity Editor.                                                                         |
| Priority      | Very High                                                                                                                                                     |

<br>

## 3.5 Non-Functional Requirements
### 3.5.1 Usability (Ease of Use)

|   ID: NFR-01  |                                               Type: Non-Functional                                              |
|:-------------:|:---------------------------------------------------------------------------------------------------------------:|
| Description   | Users must be able to learn the Preview & Edit interface in a short amount of time without any trouble         |
| Rationale     | The design of the interface should follow a logic and with great simplicity to bring a better User experiences. |
| Fit Criterion | Users successfully use the Preview & Edit tool to play and modify the animation file.                           |
| Priority      | Very High                                                                                                       |

<br>

|   ID: NFR-02  |                                                 Type: Non-Functional                                                |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------:|
| Description   | Users must be able to operate the interface with basic input device(mouse, keyboard)                                |
| Rationale     | The interface should be designed to operate without additional cost for the users.                                  |
| Fit Criterion | Users successfully use keyboard and mouse to operate the Preview & Edit tool to play and modify the animation file. |
| Priority      | Very High                                                                                                           |
<br>

### 3.5.2 Reliability and Availability

|   ID: NFR-03  |                                     Type: Non-Functional                                     |
|:-------------:|:--------------------------------------------------------------------------------------------:|
| Description   | The language of the interface should be in English and the options are described clearly     |
| Rationale     | The interface should be designed to operate without additional learning curve for the users. |
| Fit Criterion | Users successfully recognize and understand the interface and use it without confusions.     |
| Priority      | Very High                                                                                    |

<br>

|   ID: NFR-04  |                                                  Type: Non-Functional                                                 |
|:-------------:|:---------------------------------------------------------------------------------------------------------------------:|
| Description   | The basic functionality should be working fine for most of the time.                                                  |
| Rationale     | The preview & edit as well as the import module should perform stable enough that rarely cause the computer to crash. |
| Fit Criterion | The program works well for users most of the time.                                                                    |
| Priority      | Very High                                                                                                             |

<br>

|   ID: NFR-05  |                                  Type: Non-Functional                                 |
|:-------------:|:-------------------------------------------------------------------------------------:|
| Description   | The I/O of the program should only happens when the user load or save the file.       |
| Rationale     | The risk of crashing the local file of users should be minimal.                       |
| Fit Criterion | The program reads the file to the memory instead of keep loading from the local disk. |
| Priority      | Very High                                                                             |

<br>

|   ID: NFR-06  |                                                 Type: Non-Functional                                                 |
|:-------------:|:--------------------------------------------------------------------------------------------------------------------:|
| Description   | The Preview & Edit module should be supported on a browser with chromium kernel.                                     |
| Rationale     | The module is coded with html and Javascript, with the testing browser of Google Chrome and Microsoft Edge Chromium. |
| Fit Criterion | The module guarantees to run well with browsers with chromium kernel on different platform.                          |
| Priority      | Very High                                                                                                            |

<br>

|   ID: NFR-07  |                                                    Type: Non-Functional                                                   |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------------:|
| Description   | The runtime import should be working without Unity Editor.                                                                |
| Rationale     | This is the motivation and main purpose of this project -- runtime import animation objects into existing Unity projects. |
| Fit Criterion | The module guarantees to run without opening the Unity editor.                                                            |
| Priority      | Very High                                                                                                                 |

### 3.5.3 Legal & Security

|   ID: NFR-08  |                         Type: Non-Functional                         |
|:-------------:|:--------------------------------------------------------------------:|
| Description   | The whole program should not discriminate against any culture.       |
| Rationale     | Team 404 does not and strongly against any cultural discriminations. |
| Fit Criterion | The use of the program should be in a proper way.                    |
| Priority      | High                                                                 |

<br>

|   ID: NFR-09  |                                                      Type: Non-Functional                                                     |
|:-------------:|:-----------------------------------------------------------------------------------------------------------------------------:|
| Description   | The program will not ask or collect any user data.                                                                            |
| Rationale     | For the security and privacy, every application should inform the users why and how they would collect data before the usage. |
| Fit Criterion | The program does not collect any user data. The only I/O is for importing/exporting animation file.                           |
| Priority      | High                                                                                                                          |


<br>

|   ID: NFR-10  |                                        Type: Non-Functional                                        |
|:-------------:|:--------------------------------------------------------------------------------------------------:|
| Description   | The project must obey and follows the development outline and schedule of the COMPSCI 4ZP6 course. |
| Rationale     | The capstone project is developed as coursework for COMPSCI 4ZP6.                                  |
| Fit Criterion | The project obeys and follows the course outline and guidance of COMPSCI 4ZP6 and Dr. Carette.     |
| Priority      | Very High                                                                                          |

### 3.5.4 Performance
|   ID: NFR-11  |                                            Type: Non-Functional                                            |
|:-------------:|:----------------------------------------------------------------------------------------------------------:|
| Description   | The preview and import feature should run efficiently and able to perform well on average modern hardware. |
| Rationale     | The runtime render and import is hardware consuming if implemented in a bad way.                           |
| Fit Criterion | The program runs and perform all the tasks even on a low-end computer.                                     |
| Priority      | Medium                                                                                                     |

## 3.6 Design and Implementation

### 3.6.1 Installation & Distribution
The application will be packed as a zip file. Extract the zip file and follow the guideline to use the application. 

### 3.6.2 Maintainability
The project will no longer be kept maintaining after the end of the course as for now.

## 3.7 Project Schedule

The development and deadline will follow the course arrangement and schedule.

| Tasks                               | Deadline  |
|-------------------------------------|-----------|
| Problem Statement                   | 2-Oct-20  |
| Minutes 1                           | 11-Oct-20 |
| Software Requirement Specifications | 19-Oct-20 |
| Prototype 1                         | 30-Oct-20 |
| Minutes 2                           | 30-Oct-20 |
| Minutes 3                           | 13-Nov-20 |
| Design Document                     | 18-Nov-20 |
| Minutes 4                           | 27-Nov-20 |
| Minutes 5                           | 11-Dec-20 |
| Prototype 2                         | 13-Jan-21 |
| Internal Testing                    | 5-Feb-21  |
| Testable Artifact                   | 22-Feb-21 |

# 4. Validation & Verification
We will test the functionality of the program by the following parameters and conditions.

| Functional   Requirement | Test Case                                                                                                                                                                                                     |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FR-01                    | Run the Preview & Edit module, check if the model is loaded in real   time.                                                                                                                                   |
| FR-02                    | Use the mouse to drag the object, check if the object is moving along   with the mouse movement.                                                                                                              |
| FR-03                    | Scroll the mouse wheel in both directions, check if the object is zoomed   in or out accordingly.                                                                                                             |
| FR-04                    | Deselect the animation on the menu, check if the playback is paused and   the object is not moving.                                                                                                           |
| FR-05                    | Drag the scrollbar to see if the playback changes accordingly.                                                                                                                                                |
| FR-06                    | Pause on a single frame and click "Remove Current Frame", check   if the frame was dropped after then.                                                                                                        |
| FR-07                    | Choose a proper animation plaintext file and load the file, check if the   animation is updated along with the animation file.                                                                                |
| FR-08                    | Make some adjustment to the animation after loading the animation file   into the preview & edit, then export the file and save it locally.   Compare the file with its origin and see if the change is made. |
| FR-10                    | Open the runtime importer along with the Unity project, execute the   runtime importer with the selected animation file and see if the object was   appeared/changed inside the Unity project.                |