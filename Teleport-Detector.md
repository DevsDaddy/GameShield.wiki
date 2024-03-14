![image](https://github.com/DevsDaddy/GameShield/assets/147835900/d143764f-68cf-457c-b9ce-a90b25cfb581)

## About Module
Teleport Detector is a small module that allows you to compare the speed and position of targets to the maximum allowed values to check for possible player teleportation. Works well in conjunction with SpeedHack Detector.

![image](https://github.com/DevsDaddy/GameShield/assets/147835900/e099614a-9567-48cb-8d1e-30a4ca128802)

The detector checks the distance of positions between ticks of a game cycle to make sure that it is not greater than the maximum allowed distance for that tick. The check is based on the formula of the distance between two vectors and the maximum speed variable. It also supports tracking multiple targets in the game.

## Get Started
You can provide auto-configuration using <a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules">Setup Wizzard</a> or setup module manual:
```csharp
// Initialize Module
Core.GameShield.Main.AddModule<TeleportDetector>();

// Get Module for API Requests
Core.GameShield.Main.GetModule<TeleportDetector>().PauseDetector(true);
```

**Unified for all modules Cheating Detection Event:**
```csharp
// Get Information when cheating detected
EventMessenger.Main.Subscribe<SecurityWarningPayload>(payload => {
    // Work with payload
});
```

**Add / Remove Targets for Teleport Detection:**
```csharp
// Target Data
TeleportTargetChecker currentTarget = new TeleportTargetChecker {
   Target = transform,  // Target Transform
   LastPosition = transform.position,  // Last / Initial position
   MaxSpeed = 30f // Units per checking interval
};

// Add Target
Core.GameShield.Main.GetModule<TeleportDetector>().AddTarget(currentTarget);

// Remove Target
Core.GameShield.Main.GetModule<TeleportDetector>().RemoveTarget(currentTarget);
```

## API Reference
**This module provide IShieldModule interface methods with own functional extension:**
<table>
   <tr><th>Method</th><th>Usage</th></tr>
   <tr>
      <td>SetupModule</td>
      <td>Setup Current Module with configuration and force reinitialization if it needed</td>
   </tr>
   <tr>
      <td>Disconnect</td>
      <td>Disconnect Current Module</td>
   </tr>
   <tr>
      <td>PauseDetector</td>
      <td>Pause / Resume cheating detection for current module</td>
   </tr>
   <tr>
      <td>IsPaused</td>
      <td>Check if current module is paused</td>
   </tr>
   <tr>
      <td>GetModuleInfo</td>
      <td>Get Current Module info (used in assemblies searching)</td>
   </tr>
   <tr>
      <td>AddTarget</td>
      <td>Add Target for Teleport Detector Checking</td>
   </tr>
   <tr>
      <td>RemoveTarget</td>
      <td>Remove Target from Teleport Detector Checking</td>
   </tr>
</table>

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)