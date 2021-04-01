***Team Members:<br>**
**Wesley Guo<br>**
**Shawn Li<br>**
**Kevin Zhou<br>***

***Instructor: Dr. Jacques Carette<br>**
**Course: COMPSCI 4ZP6*<br>**

The purpose of this document is to teach other developer’s about our project hierarchy, architecture, and script usages.

## Design Overview
The project is divided into 2 parts, the modules included are listed below respectively.

1. An animation editor that allows the user to edit, preview, and save animations.
2. A series of C# scripts that are to be compiled into an existing Unity project to achieve runtime animation import with a specific animation format which has a similar data structure to a CSV file.

Users are able to import the animation plaintext file into the preview & edit module to apply specific animations to the object and play the animation with different options. Then, they can either export the modified animation file to their local machine or import into the Unity project via the runtime importer.
## Roadmap
The brief description, usage and current development of our project are written on the readme at the project's [Github repo](https://github.com/lix229/UnityRuntimeImport/blob/master/README.md). 
For the runtime import, a custom animation controller is needed for loading a specific animation file to interpret via `LoadAnim.cs`. The controller calls an update method at each frame to update all the states of objects managed by the controller. In Unity, simply drag the animation object above the object you want to animate to apply the animation. Comments are made inside the C# scripts.

~~The preview & edit tool takes advantages of [_three.js_](https://github.com/mrdoob/three.js/), [GLTFLoader.js](https://github.com/mrdoob/three.js/blob/master/examples/js/loaders/GLTFLoader.js) and [OrbitControls.js](https://github.com/mrdoob/three.js/blob/master/examples/js/controls/OrbitControls.js) library for runtime rendering objects for previewing and moving around. We are still working on the edit portion to make the renderer adapt with adjustments of animation. The demo model inside the directory(scene.gltf) is based on ["(FREE) 1972 Datsun 240k GT" ](https://sketchfab.com/3d-models/free-1972-datsun-240k-gt-b2303a552b444e5b8637fdf5169b41cb) by [Karol Miklas](https://sketchfab.com/karolmiklas) licensed under [CC-BY-SA-4.0](http://creativecommons.org/licenses/by-sa/4.0/))The current state of the tool still needs further steps to run properly, and it looks like this:~~

The Animation Editor provides a graphical user interface for users to preview and make further modifications to the animation file in a much more intuitive way rather than modifying the animation txt files. The animation playback is done through pure CSS and JavaScript, and it will changed along with the added keyframes. This is the final version of the Animation Editor and we will not make any big design changes anymore.

![Animation Editor UI](https://github.com/lix229/UnityRuntimeImport/raw/master/TestCases/pic/2_4.png)


## Directory summaries

### Animation Editor

| Directory/Files  | Summary                                                             |
|------------------|---------------------------------------------------------------------|
| Animation Editor_files  | Some dependencies/js libraries of the module                 |
| css              | Contains css files for UI styling                                   |
| index.html       | Homepage of the Animation Editor                                    |
| script           | Functions for controlling the animation                             |
| assets           | Some logos                                                          |


### Assets

| Directory                                   | Summary                                                                                      |
|---------------------------------------------|----------------------------------------------------------------------------------------------|
| /Assets                                     | Stores the essential scripts for loading animation and scenes                                |
| /Assets/Scenes/SampleScene.unity            | Default scene                                                                                |
| /Assets/Scenes/SampleScene.unity.meta       | Unity stores settings and information in meta files                                          |
| /Assets/Scripts/AnimationObj.cs             | Default object for applying animation.                                                       |
| /Assets/Scripts/AnimationObj.cs.meta        | Unity stores settings and information in meta files                                          |
| /Assets/Scripts/LoadAnim.cs                 | Scripts for loading animations                                                               |
| /Assets/Scripts/LoadAnim.cs.meta            | Unity stores settings and information in meta files                                          |
| /Assets/StreamingAssets/SampleAnim.txt      | The animation plaintext file that contains the properties of animations(scale, effects etc.) |
| /Assets/StreamingAssets/SampleAnim.txt.meta | Unity stores settings and information in meta files                                          |
| /Assets/Concrete.mat                        | Files that tells Unity how shader/texture loads                                              |
| /Assets/Concrete.mat.meta                   | Unity stores settings and information in meta files                                          |
| /Assets/Head.mat                            | Files that tells Unity how shader/texture loads                                              |
| /Assets/Head.mat.meta                       | Unity stores settings and information in meta files                                          |
| /Assets/Scene.meta                          | Unity stores settings and information in meta files                                          |
| /Assets/Scripts.meta                        | Unity stores settings and information in meta files                                          |
| /Assets/StreamingAssets.meta                | Unity stores settings and information in meta files                                          |
| /Assets/Wall.mat                            | Files that tells Unity how shader/texture loads                                              |
| /Assets/Wall.mat.meta                       | Unity stores settings and information in meta files                                          |

### Scripts

| Directory       | Summary                                              |
|-----------------|------------------------------------------------------|
| AnimationObj.cs | Loading the animation details with the controller.   |
| LoadAnim.cs     | Parse and apply the animation to the selected object |

### Logs
The log file contains every actions and executions of the runtime importer.


