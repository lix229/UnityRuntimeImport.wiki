***Team Members:<br>**
**Wesley Guo<br>**
**Shawn Li<br>**
**Kevin Zhou<br>***

***Instructor: Dr. Jacques Carette<br>**
**Course: COMPSCI 4ZP6*<br>**

The purpose of this document is to teach other developer’s about our project hierarchy, architecture, and script usages.

## Design Overview
The project is divided into 2 parts, the modules included are listed below respectively.

1. A standalone application that allows the user to edit, preview, and save animations.
2. A Unity extension to be compiled into an existing Unity project

Users are able to import the animation plaintext file into the preview & edit module to apply specific animations to the object and play the animation with different options. Then, they can either export the modified animation file to their local machine or import into the Unity project via the runtime importer.
## Roadmap

## Directory summaries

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

### Library

| Directory                                | Summary |
|------------------------------------------|---------|
| AnnotationManager                        |         |
| APIUpdater                               |         |
| ArtifactDB                               |         |
| ArtifactDB-lock                          |         |
| Artifacts                                |         |
| AssetImportState                         |         |
| BuildPlayer.prefs                        |         |
| BuildSettings.asset                      |         |
| CurrentLayout-default.dwlt               |         |
| EditorInstance.json                      |         |
| EditorOnlyScriptingSettings.json         |         |
| EditorSnapSettings.asset                 |         |
| EditorUserBuildSettings.asset            |         |
| EditorUserSettings.asset                 |         |
| expandedItems                            |         |
| files.txt                                |         |
| InspectorExpandedItems.asset             |         |
| LastSceneManagerSetup.txt                |         |
| LibraryFormatVersion.txt                 |         |
| MonoManager.asset                        |         |
| PackageCache                             |         |
| SceneVisibilityState.asset               |         |
| ScriptAssemblies                         |         |
| ScriptMapper                             |         |
| ShaderCache                              |         |
| ShaderCache.db                           |         |
| shadercompiler-UnityShaderCompiler0.log  |         |
| shadercompiler-UnityShaderCompiler1.log  |         |
| shadercompiler-UnityShaderCompiler10.log |         |
| shadercompiler-UnityShaderCompiler11.log |         |
| shadercompiler-UnityShaderCompiler12.log |         |
| shadercompiler-UnityShaderCompiler13.log |         |
| shadercompiler-UnityShaderCompiler14.log |         |
| shadercompiler-UnityShaderCompiler2.log  |         |
| shadercompiler-UnityShaderCompiler3.log  |         |
| shadercompiler-UnityShaderCompiler4.log  |         |
| shadercompiler-UnityShaderCompiler5.log  |         |
| shadercompiler-UnityShaderCompiler6.log  |         |
| shadercompiler-UnityShaderCompiler7.log  |         |
| shadercompiler-UnityShaderCompiler8.log  |         |
| shadercompiler-UnityShaderCompiler9.log  |         |
| SourceAssetDB                            |         |
| SourceAssetDB-lock                       |         |
| SpriteAtlasDatabase.asset                |         |
| StateCache                               |         |
| Style.catalog                            |         |

### Logs
The log file contains every actions and executions of the runtime importer.

### ProjectSettings

| Directory                  | Summary |
|----------------------------|---------|
| AudioManager.asset         |         |
| ClusterInputManager.asset  |         |
| DynamicsManager.asset      |         |
| EditorBuildSettings.asset  |         |
| EditorSettings.asset       |         |
| files.txt                  |         |
| GraphicsSettings.asset     |         |
| InputManager.asset         |         |
| NavMeshAreas.asset         |         |
| Physics2DSettings.asset    |         |
| PresetManager.asset        |         |
| ProjectSettings.asset      |         |
| ProjectVersion.txt         |         |
| QualitySettings.asset      |         |
| TagManager.asset           |         |
| TimeManager.asset          |         |
| UnityConnectSettings.asset |         |
| VFXManager.asset           |         |
| XRSettings.asset           |         |

