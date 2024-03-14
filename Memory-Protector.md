![image](https://github.com/DevsDaddy/GameShield/assets/147835900/fa7fe4ef-80cc-4a12-affb-5aebf26c9cd1)

## About Module
The Memory Protection module allows you to protect your application from external access to RAM. In this way you can organize a simple and fast protection against software like CheatEngine.

![image](https://github.com/DevsDaddy/GameShield/assets/147835900/535a116e-86c8-4932-8113-ed6ad62b0e6e)

This module includes [SecuredTypes](https://github.com/DevsDaddy/GameShield/wiki/Secured-Types), which serve as a protected island for basic types in your game or application.

## Get Started
You can provide auto-configuration using <a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules">Setup Wizzard</a> or setup module manual:
```csharp
// Initialize Module
Core.GameShield.Main.AddModule<MemoryProtector>();

// Get Module for API Requests
Core.GameShield.Main.GetModule<MemoryProtector>().PauseDetector(true);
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