https://docs.unity3d.com/ScriptReference/BuildPipeline.BuildPlayer.html

No explicit switch to a platform is needed for the version before 5.4.

With 5.5, the following line is needed before using `BuildPipeline.BuildPlayer` for switching a platform explicitly.

```csharp
EditorUserBuildSettings.SwitchActiveBuildTarget(BuildTarget.iOS); // for iOS
```