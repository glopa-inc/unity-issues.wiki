https://docs.unity3d.com/ScriptReference/BuildPipeline.BuildPlayer.html

No explicit switch to a platform is needed for the version before 5.4, however it is needed by 5.5.

With 5.5, the following line is needed for switching a platform explicitly before using `BuildPipeline.BuildPlayer`.

```csharp
EditorUserBuildSettings.SwitchActiveBuildTarget(BuildTarget.iOS); // for iOS
```

This change causes critical issues for handling a project with a homemade script to build a player.

Although many of error message would be shown with the failure to build a player, no helpful message is there.