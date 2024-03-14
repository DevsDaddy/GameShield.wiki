![image](https://github.com/DevsDaddy/GameShield/assets/147835900/bd366bf9-e1a8-4f30-a106-462107d33f74)

## About Module
This module allows you to track the tick rate in the game and compare it to the actual CPU tick time that has passed on the device to detect game speed spoofing - aka SpeedHack Cheat. When detected, it sends an event.

![image](https://github.com/DevsDaddy/GameShield/assets/147835900/5e1d643b-b83c-4cfc-b6ca-c0f83c0e6017)

At each interval, the module checks how many game ticks and real device ticks have passed, requesting a specific number of ticks per interval from the processor. This allows you to synchronize Update in Unity and lets you know where the speed has changed.

## Get Started
You can provide auto-configuration using <a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules">Setup Wizzard</a> or setup module manual:
```csharp
// Initialize Module
Core.GameShield.Main.AddModule<SpeedHackDetector>();

// Get Module for API Requests
Core.GameShield.Main.GetModule<SpeedHackDetector>().PauseDetector(true);
```

**Unified for all modules Cheating Detection Event:**
```csharp
// Get Information when cheating detected
EventMessenger.Main.Subscribe<SecurityWarningPayload>(payload => {
    // Work with payload
});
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
</table>

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)