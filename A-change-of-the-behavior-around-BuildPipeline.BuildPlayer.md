https://docs.unity3d.com/ScriptReference/BuildPipeline.BuildPlayer.html

However no explicit switch to a platform is needed for the version before 5.4, it is needed by 5.5.

With 5.5, the following line is needed before using `BuildPipeline.BuildPlayer` for switching a platform explicitly.

```csharp
EditorUserBuildSettings.SwitchActiveBuildTarget(BuildTarget.iOS); // for iOS
```

This change causes critical issue for building a player with a homemade building script.

Although many of error message would be shown, no helpful message are there.
