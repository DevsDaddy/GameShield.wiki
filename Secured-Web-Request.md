![image](https://github.com/DevsDaddy/GameShield/assets/147835900/2edd58cf-a0de-4e0b-b4fc-182ef423ab9e)

## About Module

## Get Started
You can provide auto-configuration using <a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules">Setup Wizzard</a> or setup module manual:
```csharp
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