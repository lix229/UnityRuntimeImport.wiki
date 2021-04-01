
***Team Members:<br>**
**Wesley Guo<br>**
**Shawn Li<br>**
**Kevin Zhou<br>***

***Instructor: Dr. Jacques Carette<br>**
**Course: COMPSCI 4ZP6*<br>**

# 1 Introduction

## 1.1 Document Purpose

This document provides a detailed overview of different parameters of the Unity Runtime Importer, which is a capstone project of us ---- Team 404, 4th year Computer Science students at McMaster University.

## 1.2 Product Scope

The Unity Runtime Importer,  which is a capstone project for the final year study in Computer Science at McMaster University, aims to bring runtime animation import features into Unity projects. Since Unity does not support runtime animation import, adding this feature will greatly ease the way of attaching animations to 3D objects inside Unity projects which greatly improves user experiences for adjusting the animations.

## 1.3 Corporate Strategies

Our project serves as a standalone application that works with the Unity, and aims to bring a useful feature which can greatly improve the usability for normal users of Unity. Our team will work with Daven Bigelow(Project Supervisor, Artspark Project Leader) and follow any further requirements by Dr. David Harris Smith.

## 1.4 The Stakeholders

### 1.4.1 Clients
* Dr. David Harris Smith, McMaster University

Associate Professor for Department of Communication Studies & Multimedia, the supervisor of this project. Any requirements that he provides must be accommodated.



* Dr. Jacques Carette, McMaster University

Professor for the Computer Science capstone course (COMPSCI 4ZP6). Dr. Carette approves of the project content and final grades. The project milestones and timeline follows his requirement.

### 1.4.2 Customers
* This project, as well as other related projects, is being developed at McMaster University. Therefore, the clients above as well as the test users (students assigned by Dr. Carette for testing our project) are the customers.

### 1.4.3 Other Stakeholders

* Academic Integrity Officer, McMaster University
Monitors academic work at McMaster University to ensure that it is original work. 

## 1.5 User Participation                                                                                        

* Assigned Testers / Project Developers

The assigned students for testing our project will be given our project [repo](https://github.com/lix229/UnityRuntimeImport) and follow the testing procedure under the [wiki](https://github.com/lix229/UnityRuntimeImport/wiki/Validation-%28Tests-for-Both-Modules%29) page. We provide a sample Unity project with the import module(some `C#` scripts built-in and the animation controller has been attached to the 3D object inside the project, which in our case, a 3D cube attached with the animation file `SampleAnim.txt` under `/Assets/StreamingAssets`).

## 1.6 Maintenance Users and Service Technicians
The Unity Runtime Importer is made for the capstone course, so it will receive no maintenance or support after it is demonstrated to the stakeholders in April. Also, there will be no maintenance users or service technicians.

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

The intention of making a runtime animation importer for Unity Projects is the lack of this feature of Unity, which makes it almost impossible for attaching / changing the animation for the objects easily for the Unity project that is currently running if needed. Since then, every Unity projects inherited the characteristics and also some of the disadvantages of a Unity. i.e. lacking support of  runtime animation import, users have to follows the normal way of animating 3d object(initiate the states of the objects and editing the properties in Visual Studio etc.). Since the main feature of a portion of Unity projects is to model and arrange animation models for making an art museum on the Internet or VR world, the limitation causes a excess amount of work of these projects for every animation edit / import at the current state, which brings a huge problem and inconvenience for their use cases. The Unity Runtime Animation Importer is designed to be a standalone app with two modules (Animation Editor & Runtime Importer) that brings the previewing & editing as well as runtime animation import feature to the Unity projects. It takes the animation file with a minimalistic format from the users, and attaches the animation with the existing Unity projects, so that there is no need for using Unity Editor and modify loads of code just for importing animation content anymore.

## 2.2 Product Functions Overview

 -  Import the animation to the 3D objects in the Unity projects.
    
-   Make adjustments with a set of options to the animation with the animation editor.
    
-   Preview the animation with the animation editor.

-   Make further modifications to the animation (can be done via the animation editor or simply changing the values of the animation file).

-   Adding, Updating / Deleting keyframes of the animation.

## 2.3 Product Constraints

- Solution Constraints

	Any requirements that Daven and Dr. Smith describes must be met. At the current state, there are no specific requirements for the software we used to develop and the file format, as long as the application works with the Unity projects and serves the purpose of importing animation content to current Unity projects without the use of Unity Editor.

-   Anticipated Workplace Environment:
    
	The Unity Runtime Animation Importer will be first compiled for systems that runs Google Chrome browser as well as Unity `v2019.4.8f1`. ~~other OS supports such as macOS are still under investigation.~~ Both animation editor and importer will use a mouse and keyboard as input device and a computer monitor as the primary output device for simplicity and ease of use.

	The usage of this application can be varied based on different tasks.

-   For runtime importing, it is able to process on any modern PC/Laptop running 6-Gen Intel Core i3 or better, with a RAM usage based on the animation project. We have a test cases that contains thousands of lines of animation code, and they are able to attached to the 3D cube in the sample project that runs on a MacBook Pro with intel Core i7-6700HQ and Radeon 450 without any issue.
    
-   For previewing and editing, since the animation is rendered through runtime CSS, the animation editor runs smoothly on all the test machines we tried.
    

-   Schedule Constraints

There are approximately six months to develop the project. It must be completed by April 2021 with no extensions. This is mandatory to pass the course as stated by Dr. Carette.

-   Budget Constraint

Since it is being developed as a course project, there are no budget constraints.

-   Enterprise Constraint

Since it is being developed as a course project, there are no enterprise constraints.

## 2.4 Assumptions and Dependencies

### 2.4.1 Relevant Facts
 - The project serves as a useful tool for the Unity projects. All the requirements, methods and functions specifications are made based on the currently most used version of the Unity projects (v2019.4.8f1). Any further design changes will be made to adapt the further changes of the Unity Engine.

 - The project will be implemented using Unity suite and other IDEs for C and C#, which are available for Windows and macOS free of charge and the developers can have either a Windows PC or a Mac for the development.
    
-   Since the easiest way to accomplish the tasks of our application is to use Unity Editor, it is not suggested to make a standalone app specifically for this task due to the complexity and the way Unity interacts with the external assets, the resources and existing solution for this project is almost empty on the Internet.

### 2.4.2 Business Rules

 - All requirements described by stakeholders must be met.
    
-   The project must follow the milestone and timeline described by Dr. Carette and the finished project will be showcased in some form in April, 2020.

### 2.4.3 Assumptions and Context of the Work
-   The application will be used as a tool for the Unity project only and it will not be commercially released.
    
-   Some of the described functions in this document may not be on the final version of the software except the core feature (importing animation to 3D objects in Unity projects).
    
-   The application will be demonstrated by videos due to the current situation.

-   The application is being developed as a final-year capstone project of *Team 404*. Further development of this application is not required after finishing this course.

-   The final grades are calculated based on all the assessments with different weights for each of them.

# 3. Requirements

## 3.1 External Interfaces

### 3.1.1 User interfaces
-   The user interface would look like a web ~~browser~~ interface.
    
-   ~~Users can create many objects like open many tabs under a browser and modify them in the page where they are created.~~
    
-   For the animation editor, users would expect a side menu contains different options for editing animations and a navigation bar at the top of the page. For the runtime importer, since it is made bu some `C#` scripts, users can just import those scripts to the Unity project and attach the animation controller to the scripts.

### 3.1.2 Hardware interfaces
- This product is mainly controlled by the mouse. Users would use the mouse and keyboard to import, modify, preview and export objects.

### 3.1.3 Software interfaces
-  The animation editor would allow animation files to be imported and exported.
    
-   The animation editor can modify the attributes of animation files.
    
-   The animation files can be imported into the Unity project at runtime by the runtime import module.

## 3.2 Product Use Case(PUC) Table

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

## 3.3 Individual Product Use Cases

| PUC No.1      | Event: Import animation file to the animation editor                       |
|---------------|---------------------------------------------------------|
| Trigger       | Users choose an animation file and click import      |
| Preconditions | The animation file has to be the animation format we specified  |
| Procedure     | 1.Click the import button 2.Choose an animation file in the pop-up menu 3.Click “Import” and the animation file will be read into the cache|
| Outcome       | The animation applies to the 3D object    |
<br>

| PUC No.2      | Event: Play the animation                                                                    |
|---------------|---------------------------------------------------------------------------------------------|
| Trigger       | Users click the Play button                               |
| Preconditions | There is at least one keyframe in the cache                                                    |
| Procedure     | Click the Play button                                                                   |
| Outcome       | The applied animation will be shown as the movement of the 3D object |

<br>

| PUC No.3      | Event: Pause the animation                                  |
|---------------|-----------------------------------------------------------|
| Trigger       | Users click the Pause button.   |
| Preconditions | The animation is playing |
| Procedure     | Click the Pause button                               |
| Outcome       | The animation pauses and the 3D object stops moving        |

<br>

| PUC No.4      | Event: Adding / Remove keyframe to the animation file               |
|---------------|-----------------------------------------------------------------------------------|
| Trigger       | Users input the values into the option field and click Add Keyframe                                         |
| Preconditions | The option field must contain valid values                              |
| Procedure     | 1.Enter desired values to the option field 2. Click Add / Remove Keyframe           |
| Outcome       | The keyframe on that frametime will be added / deleted |

<br>

| PUC No.5      | Event: Preview the animation                                            |
|---------------|------------------------------------------------------------------------------------|
| Trigger       | The user wants to see what the animation of the object look like before the import |
| Preconditions | The valid animation file is imported                                                         |
| Procedure     | Click the Play button                                              |
| Outcome       | The applied animation will be shown as the movement of the 3D object                           |

<br>


| PUC No.6      | Event: Adding rotation data to the animation                                           |
|---------------|-------------------------------------------------------------------------------------------------|
| Trigger       | The corresponding data is typed in the Rotation field                                                             |
| Preconditions | The Frametime field is not blank                                                      |
| Procedure     | 1.Type in the values corresponding to the x,y,z axis as well as the degree field. 2.Click the Add Keyframe button at the bottom |
| Outcome       | The rotation is applied to the 3D object                                                       |

<br>

| PUC No.7      | Event: Adding object scale data to the animation                                                                      |
|---------------|-----------------------------------------------------------------------------------------------|
| Trigger       | The corresponding data is typed in the Scale field                                                             |
| Preconditions | The Frametime field is not blank                                                      |
| Procedure     | 1.Type in the values corresponding to the x,y,z axis. 2.Click the Add Keyframe button at the bottom |
| Outcome       | The rotation is applied to the 3D object                                                       |

<br>

| PUC No.8      | Event: Adding object position data to the animation                           |
|---------------|------------------------------------------------|
| Trigger       | The corresponding data is typed in the Translate field                                                             |
| Preconditions | The Frametime field is not blank                                                      |
| Procedure     | 1.Type in the values corresponding to the x,y,z axis. 2.Click the Add Keyframe button at the bottom |
| Outcome       | The rotation is applied to the 3D object                                                       |

<br>

| PUC No.9     | Event: Export the animation file from the animation editor                                           |
|---------------|-------------------------------------------------------------------------------------|
| Trigger       | Users want to apply the animation to their 3d object  |
| Preconditions | Users finish previewing and editing the animation                             |
| Procedure     | Click the export button placed at the navigation bar of the animation editor |
| Outcome       | The modified animation file will be download to a local directory                       |

<br>


| PUC No.10     | Event: Read the animation file                                           |
|---------------|-------------------------------------------------------------------------------------|
| Trigger       | The Unity project that has the runtime importer scripts is being opened  |
| Preconditions | User opens the project with the runtime importer                                                              |
| Procedure     | Open the Unity project |
| Outcome       | The runtime import module reads the animation file                       |

<br>


| PUC No.11     | Event: Attach the animation as specified in the animation file to the 3d object                                           |
|---------------|-------------------------------------------------------------------------------------|
| Trigger       | The Unity project that has the runtime importer scripts is being opened  |
| Preconditions | Users open the project with the runtime importer                                                             |
| Procedure     | Open the Unity project |
| Outcome       | The animation attaches to the assigned 3D object                       |

<br>


| PUC No.12     | Event: Auto Re-attach the animation to the 3d object at the runtime                                           |
|---------------|-------------------------------------------------------------------------------------|
| Trigger       | The animation file is modified while the project is running |
| Preconditions | The Unity project is running                                                             |
| Procedure     | Modify the animation file and save the file while the project is running |
| Outcome       | The animation is refreshed and the newer animation will be attached to the object                       |

## 3.4 Functional Requirements

|   ID: FR-01   |                                                                                 Type: Functional                                                                                |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to import animation file to the animation editor.                                                                                                              |
| Rationale     | To provide a straight-forward experience on the detail appearance of the animation while using the animation editor, users must have the ability to import the animation file. |
| Fit Criterion | Users should be able to preview the live rendered animation in details.                                                                                                                  |
| Priority      | Very High                                                                                                                                                                       |

<br>

|   ID: FR-02   |                                                                           Type: Functional                                                                          |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to play the animation.                                                                                 |
| Rationale     | To provide a straight-forward experience on the detail appearance of the animation while using the animation editor, users must have the ability to play and pause the animation. |
| Fit Criterion | Users should be able to see the live render animation.                                                                                         |
| Priority      | Very High                                                                                                                                                           |

<br>

|   ID: FR-03   |                                                          Type: Functional                                                         |
|:-------------:|:---------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to pause the animation.                                                      |
| Rationale     | In order to watch the detail movements of the animation object, users must have the ability to pause the animation anytime while it is playing. |
| Fit Criterion | Users should be able to see the live render animation.                                                         |
| Priority      | Very High                                                                                                                         |

<br>

|   ID: FR-04   |                                                            Type: Functional                                                            |
|:-------------:|:--------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to add / remove keyframes to the animation file.                                                                                  |
| Rationale     | The animation contains many frames to provide precise movement. |
| Fit Criterion | Users should be able to add / remove the animation at each frametime.                                                                    |
| Priority      | Very High                                                                                                                              |

<br>

|   ID: FR-05   |                                                Type: Functional                                               |
|:-------------:|:-------------------------------------------------------------------------------------------------------------:|
| Description   | Users should be able to preview the animation.                                           |
| Rationale     | This function is crucial since users use it to edit the animation. |
| Fit Criterion | The animation should be rendered at the runtime.                           |
| Priority      | High                                                                                                          |

<br>

|   ID: FR-06   |                               Type: Functional                               |
|:-------------:|:----------------------------------------------------------------------------:|
| Description   | Users should be able to add rotation data to the animation.         |
| Rationale     | The animation movement can be easily improved by adding rotation data.           |
| Fit Criterion | Users should be able to add or delete animation data. |
| Priority      | High                                                                         |

<br>

|   ID: FR-07   |                                      Type: Functional                                     |
|:-------------:|:-----------------------------------------------------------------------------------------:|
| Description   | Users should be able to add scale data to the animation. |
| Rationale     | The animation movement can be easily improved by adding scale data.            |
| Fit Criterion | Users should be able to add or delete animation data.                |
| Priority      | Very High                                                                                 |

<br>

|   ID: FR-08   |                                       Type: Functional                                      |
|:-------------:|:-------------------------------------------------------------------------------------------:|
| Description   | Users should be able to add position data to the animation. |
| Rationale     | The animation movement can be easily improved by adding position data.   |
| Fit Criterion | Users should be able to add or delete animation data.    |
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
| Description   | Users should able to runtime attach the animation with specified animation file to a 3D object.                                     |
| Rationale     | The main feature and purpose of building this application is to runtime import animation objects into existing Unity project without a lot of work. |
| Fit Criterion | Users should be able to runtime attach the animation without a lot of coding and work.                                                                         |
| Priority      | Very High                                                                                                                                                     |

<br>

|   ID: FR-11   |                                                                        Type: Functional                                                                       |
|:-------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Description   | The runtime import module should re-attach the animation file after the animation file is changed                                     |
| Rationale     | The main feature and purpose of building this application is to runtime import animation objects into existing Unity project without a lot of work. |
| Fit Criterion | Users should be able to runtime attach the animation without a lot of coding and work.                                                                         |
| Priority      | Very High                                                                                                                                                     |

<br>

## 3.5 Non-Functional Requirements
### 3.5.1 Usability (Ease of Use)

|   ID: NFR-01  |                                               Type: Non-Functional                                              |
|:-------------:|:---------------------------------------------------------------------------------------------------------------:|
| Description   | Users must be able to learn the animation editor's interface in a short amount of time without any trouble         |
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
| Description   | The animation editor module should be supported on a browser with Chromium kernel.                                     |
| Rationale     | The module is coded with html and JavaScript, with the testing browser of Google Chrome and Microsoft Edge Chromium. |
| Fit Criterion | The module guarantees to run well with browsers with Chromium kernel on different platform.                          |
| Priority      | Very High                                                                                                            |

<br>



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
The installation and usage guidelines is at the readme of the project repo, see the guidelines [here](https://github.com/lix229/UnityRuntimeImport#installation) .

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
| Final Application                   | 30-Mar-21 |
| Capstone Expo                       | 5-Apr-21  |

# 4. Validation & Verification
We will test the functionality of the program by the following parameters and conditions.

| Functional   Requirement | Test Case                                                                                                                                                                                                     |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FR-01                    | Run the animation editor, select an animation file and play the animation after import it. Check if the animation is the same as the animation file.                                                                                                                                   |
| FR-02                    | Import an animation file or add a keyframe, click the play button and check if the object is moving.                                                                                                              |
| FR-03                    | Click the pause button while playing, check if the animation stops playing.                                                                                                             |
| FR-04                    | Putting values inside each field and click `add keyframe` after that. Next, play the animation to see if the frame was added. Then, delete the frame by clicking the `Delete Keyframe` button and check if that frame was removed by playing the animation again.                                                                                                          |
| FR-05                    | Import an animation file or add a keyframe, click the play button and check if the object is moving along with the animation data.                                                                                                                                                |
| FR-06                    | Import an animation file or add a keyframe, click the play button and check if the object is moving along with the animation data.                                                                                                        |
| FR-07                    | Import an animation file or add a keyframe, click the play button and check if the object is moving along with the animation data.                                                                                |
| FR-08                    | Import an animation file or add a keyframe, click the play button and check if the object is moving along with the animation data. |
| FR-09                    | Click the export button at the navigation bar and see if the animation file starts downloading                |
| FR-10                    | Run the sample project and see if the object moves along with the specified animation data inside the `SampleAnim.txt`                |
| FR-11                    | Modify the `SampleAnim.txt` and save the file. Click the play icon at the top of the Unity interface and check if the movement is changed along with the animation file.               |