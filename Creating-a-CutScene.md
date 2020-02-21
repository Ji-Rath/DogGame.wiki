There are a set of prebuilt scripts that you can find in the 'CutScene' folder. Using those scripts, you can create a system  to execute the scripts to create a scene.

***

## Current Scripts
* scrCutSceneMove(Object, Speed, XDest, YDest, Relative)
* scrCutScenePath(Object, Path, Speed)
* scrCutSceneEnd()
* scrCutSceneWait(Time)
* scrCutSceneTextBox(TextBoxArray)
* scrCutSceneBattle(Enemy)
* scrCutSceneFinish()
* scrCutSceneEmote(Sprite)
* scrCutSceneCamera(Target)
* scrCutSceneMoveToObject(Object, Speed, ObjectFollow, FinishDistance)

***

First, create an array that will hold the sections of the scene
## Example

```
    CutScene =
    [
    ];
```

***

Next, fill in the array with the scripts in the order you want. Make sure to include the required arguments

## Format
```
[ScriptName, Argument0, Argument1, Argument2, etc]
```
## Example
```
CutScene = //A group of scenes
[
    [scrCutSceneMove, instance_find(oDogPaddler,0), 3, 2440, 1152, false],
    [scrCutSceneWait, 1],
    [scrCutSceneMove, instance_find(oCrab,0), 3, 2540, 1152, false],
    [scrCutSceneTextBox, ["Hey its a crab", "look ok we get it, u were bullied as a kid, i really dont care"],[sDogpaddlerface,sCrab],[0,0]],
    [scrCutSceneWait, 0.5],
    [scrCutSceneBattle, oCrab],
    [scrCutSceneFinish]
];
```
**Note: Make sure to include the 'scrCutSceneFinish' to finish the cutscene. If you don't, the cutscene will never end.**

***

That is it! To execute the cutscene, run the 'scrCreateCutScene' script and enter the cutscene array as one of the arguments.

## Example
```
 scrCreateCutScene(CutScene);
```