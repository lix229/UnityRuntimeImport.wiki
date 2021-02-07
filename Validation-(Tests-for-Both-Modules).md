***Team Members:<br>**
**Wesley Guo<br>**
**Shawn Li<br>**
**Kevin Zhou<br>***

***Instructor: Dr. Jacques Carette<br>**
**Course: COMPSCI 4ZP6*<br>**

# 1 Document Purpose


This document provides a detailed overview of test cases for both Runtime Import module as well as the Preview & Edit module of the Unity Runtime Animation Importer, which is a capstone project of us ---- Team 404, 4th year Computer Science students at McMaster University.

The test cases are listed in tables below with descriptions for convenience. Any files that needed to perform the test will be pushed onto this GitHub repo.

## Testing for Runtime Import Module

Since the functions inside this module  are related to the animation file(SampleAnim.txt) with its own format, all the test cases for functions in this module are made by the module taking different animation files and see if the applied animation matches expectations.

In order to perform the tests, simply import the animation files under the `Test/` directory to the sample project. Or, overwrite the content of the `SampleAnim.txt` inside the sample project folder(`SampleProject/Assets/StreamingAssets/SampleAnim.txt`), and the animation of the object will changed after saving `SampleAnim.txt`.

Below is a table with corresponding test cases, Related Functional Requirements as well as the Expected and actual output of the test cases.

|     Function     | Corresponding FR | Test Files                        | Expected Output                                                                                                                                   |                                                      Actual Output                                                      |
|:----------------:|:----------------:|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
|      Update      |     FR-10, 11    | SampleAnim                        | The object was loaded with specified animation and playing smoothly                                                                               | Same as expected, see Figure 1 for reference                                                                            |
|     loadFile     |     FR-10, 11    | SampleAnim_AddingFrames           | The object was loaded with specified animation as well as the added   frames.                                                                     | Same as expected, see Figure 1 for reference                                                                            |
|    parseLines    |     FR-10, 11    | SampleAnim_AddingFrames           | The object was loaded with specified animation as well as the added   frames.                                                                     | Same as expected, see Figure 1 for reference                                                                            |
|     KeyFrame     |     FR-10, 11    | SampleAnim_AddingFrames           | The object was loaded with specified animation as well as the added   frames.                                                                     | Same as expected, see Figure 1 for reference                                                                            |
|     VarFrame     |     FR-10, 11    | SampleAnim_AddingFramesWithNegVal | It will not crash and the object will still be rendered with animation,   but the rotation should be totally different than those from SampleAnim | Same as expected, see Figure 2 for reference                                                                            |
|   CustAnimator   |     FR-10, 11    | SampleAnim_withCharInside         | It may crash and the parser will not parse the character.                                                                                         | The object is still rendered normally, but with abnormal animation which   may caused by the character is treated as 0. |
|    getVariable   |     FR-10, 11    | SampleAnim_withCharInside         | It may crash and the parser will not parse the character.                                                                                         | The object is still rendered normally, but with abnormal animation which   may caused by the character is treated as 0. |
|    AddKeyFrame   |       FR-06      | SampleAnim_withLongerFrameTime    | The animation is much slower than other test cases.                                                                                               | Same as expected.                                                                                                       |
|    AddVarFrame   |       FR-07      | SampleAnim_withLongerFrameTime    | The animation is much slower than other test cases.                                                                                               | Same as expected.                                                                                                       |
|      rewind      |     FR-04, 05    | SampleAnim_withInstanceValOf1     | The animation jumps frame by frame without any smoothing, same as keep   pausing and playing.                                                     | Same as expected.                                                                                                       |
|       play       |     FR-04, 05    | SampleAnim_withInstanceValOf1     | The animation jumps frame by frame without any smoothing, same as keep   pausing and playing.                                                     | Same as expected.                                                                                                       |
|       stop       |     FR-04, 05    | SampleAnim_withInstanceValOf1     | The animation jumps frame by frame without any smoothing, same as keep   pausing and playing.                                                     | Same as expected.                                                                                                       |
|     duration     |     FR-04, 05    | SampleAnim_withInstanceValOf1     | The animation jumps frame by frame without any smoothing, same as keep   pausing and playing.                                                     | Same as expected.                                                                                                       |
|   getNextFrame   |     FR-04, 05    | SampleAnim_withRelativePosition   | The rotation is the same as SampleAnim but the moving direction is   different with a specific relative position                                  | By tracking its position during the movement, the output is as expected.                                                |
| getPreviousFrame |     FR-04, 05    | SampleAnim_withRelativePosition   | The rotation is the same as SampleAnim but the moving direction is   different with a specific relative position                                  | By tracking its position during the movement, the output is as expected.                                                |
