![image](https://github.com/DevsDaddy/GameShield/assets/147835900/2479e808-4e67-4551-b919-77d490ec413f)

## About Module
The injection scanning module allows you to protect your application from external access when malware attempts to tamper with or inject its own libraries.

![image](https://github.com/DevsDaddy/GameShield/assets/147835900/2801e9ce-0f29-4b54-a2a1-a8da310ee327)

During the application development process, you specify a list of valid libraries that will be used after the product is built. Thus, during the application build process, GameShield captures the internal hashes of the libraries and their build versions to scan for spoofing at runtime or at startup.

## Get Started
You can provide auto-configuration using <a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules">Setup Wizzard</a> or setup module manual:
```csharp
// Initialize Module
Core.GameShield.Main.AddModule<InjectionScanner>();

// Get Module for API Requests
Core.GameShield.Main.GetModule<InjectionScanner>().PauseDetector(true);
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