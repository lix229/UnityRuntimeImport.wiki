***Team Members:<br>**
**Wesley Guo<br>**
**Shawn Li<br>**
**Kevin Zhou<br>***

***Instructor: Dr. Jacques Carette<br>**
**Course: COMPSCI 4ZP6*<br>**

# Document Purpose


This document provides a detailed overview and steps for perform the test and way of interaction for both Runtime Import module as well as the Animation Editor module of the Unity Runtime Animation Importer, which is a capstone project of us ---- Team 404, 4th year Computer Science students at McMaster University.

The test will be divided by two sections with step-by-step procedure for testing the project. Test cases that needed to perform the test(sample animation project & animation files) will be pushed onto this GitHub repo under the `TestCases` Directory.

*Note: The test methods provided below has been tested by us and should work fine if all the steps are followed. Still, just in case for facing any issues during the testing, please create an issue on the project repo, and we will keep tracking the issue page for bugs or fatal errors.*
# 1 Test Procedure for the Runtime Importer

## 1.1 Download and Install Unity Hub 
*Note: Ignore this step if you have it installed already*

Unity dev tools is available on their official website and free to use with a personal license. Click the [Link](https://unity3d.com/get-unity/download) to go to the Unity website and download the Unity hub for further convenience. Install the Unity hub once the download is complete. (Simply run the install wizard to perform the installation, the install may be varied based on different platform, and Unity supports both Windows and macOS).

![1.1 Download and Install Unity Hub](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/1_1.png)
<br>
*1.1 Download and Install Unity Hub*

## 1.2 Install Unity ver. 2019.4.8f1 LTS via Unity Hub

*Note: Ignore this step if you have it installed already*

Once the Unity Hub is running, it may requires you to login or sign up. Just login your existing Unity account or create a personal account. Your Unity Hub should look like below if you sign in successfully.
![1.2_1 Install Unity ver. 2019.4.8f1 LTS via Unity Hub](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/1_2_1.png)
<br>

Next, go to the `Installs` by clicking the tab listed over on the left side. If you have not install Unity with version `2019.4.8f1`, click the `Add` button on the top right corner and select `Unity 2019.4.8f1` to install.
![1.2_2 Install Unity ver. 2019.4.8f1 LTS via Unity Hub](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/1_2_2.png)
<br>

You can double check the installation by looking at the Installs to view the installed Unity versions.

## 1.3 Add the Sample Project to the Unity Hub and open the project

After the installation, download the `SampleProject` and add the project to Unity Hub by navigating to the `Add` button at the top right corner and choose the `SampleProject` folder. 

The sample project is provided for testing and the runtime import module was already placed in the project under `./SampleProject/Assets/Scripts/`.

The sample project will be shown on the project list as below.
![1.3.1](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/1_3_1.png)

Now you can open the project by clicking the sample project, and it will open the project immediately if you have a valid Unity license. 
*Note: You can simply obtain a personal license if you currently don't have one.*

The project will pop up right away after the single click as shown below, and you can play the animation by a single click of the play button at the top. 

![1.3.2](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/1_3_2.png)

## 1.4 Procedure of Testing the Runtime Import Module

The default animation that applied to the 3D object is located under `./SampleProject/Assets/StreamingAssets/`, which specifies how the object is animated.

There are several different animation files under the `TestCases` directory, and you can choose either of them and swap the content of the default animation files with them. The new animation will be rendered immediately after swapping the animation file without reloading the project, which achieves the animation runtime import.

All the test cases are made specifically with different animation content with special cases that may cause errors. The file content are specified on their filenames. You can also create your own test cases with the same format as the provided test cases, and the details of the format is described at the end of  the `readme.md`.

![1.4](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/1_4.png)

The tests pass if the animation is applied correctly onto the object, and you can definitely tell by applying different animation files onto the object as described above.

<br>

***Warning:** Since the `BoxColliders` does NOT support negative values in scale or size, Unity will force the value to be positive if it occurs in the animation file, and by doing so might results in unexpected animation and collision geometry. (e.g. If an animation file contains `1,Default,1000,0,10,10,0,180,180,180,3,3,-10` while attaching it to `BoxColliders`, it results in unexpected collision geometry[Reported by [Mike Tee](https://github.com/teemh)].)*

# 2 Test Procedure for the Animation Editor

The animation editor acts as a preview & edit tool for the animation files. Users are able to see how the animation performs and edit the animation much easier with the graphical user interface rather than editing the animation file with a text editor.

## 2.1 Open the Animation Editor

The animation editor is a web-based interactive tool that made with html5 and JavaScript. To open the Animation Editor, locate to the `AnimationEditor` directory and open the index.html with Google Chrome or Chromium based Microsoft Edge.

*Note: We've tested the Animation Editor on the two Chromium based web browsers, and we do not guarantee the functionality on other browsers.*

![2.1](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/2_1.png)


## 2.2 Interact with the Animation Editor

The interface of the Animation Editor contains three part: the navigation bar, the menu and a slider. 

 - The navigation bar hosts the import and export for users to load and save the animation files from / to their local drive.

 - The Play / Pause button toggles the animation playback.
 - The frame time specifies the current frame of the animation. If users input a frame time into the text field with specified animation details, the animation will be added to the specified frame time.
 - The rotation specifies how the animation is going to rotate from the previous specified frame to the current frame with 3-axis.
 - The Scale specifies how the size of the animation is going to change from the previous specified frame to the current frame with 3-axis.
 - The translate specifies how the location of the animation is going to change from the previous specified frame to the current frame with 3-axis. i.e. moving from `(x1, y1, z1)` to `(x2, y2, z2)`.
 - The slider shows the animation duration along with the playback.

![2.1](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/2_1.png)

## 2.3 Testing the Animation Editor

To perform the testing to the animation editor, we can add any animation with random frame time, rotation, scale, as well as location to the animation, play the animation after adding the frame. Check if the specified animation is successfully applied to the demo object.

During the animation playback, the current frame time is shown in `ms` on the input text box. You can pause at any time and add another frame to the animation as long as you'd like.

Also, users are allow to update the inserted keyframe as well as remove them.

![2.2](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/2_2.png)
<br>
*2.3_1 Insert keyframe*


![2.3](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/2_3.png)
<br>
*2.3_2 Insert keyframe at the middle of the animation*

![2.4](https://github.com/lix229/UnityRuntimeImport/blob/master/TestCases/pic/2_4.png)
<br>
*2.3_3 Update or remove keyframes of the animation*

For the import and export functionality, users can import local animation file with the specified format to the editor, and save the modified file to the local drive after modifying the animation. Choose a file after clicking the import button and the previewer will import the animation file. The animation file can be saved to the local machine by clicking the export button.