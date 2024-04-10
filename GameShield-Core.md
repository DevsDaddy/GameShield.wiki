## About GameShield Core Classes
**GameShield Core Classes** allow you to work with the core core of the toolkit - catching cheating behavior on specific modules, starting and stopping them. The following describes detailed documentation on how to work with the kernel, its methods and events.

## Manual Registering GameShield
To get started - **add the GameShield prefab** to your initial scene, after which you can manually connect and configure modules (if your config was added via Setup Wizzard - it should be initially removed from Resources/Config).

**Setup Configuration:**
```csharp
Core.GameShield.Main.LoadConfig(ScriptableObject.CreateInstance<GameShieldConfig>());
```

**Add Module:**
```csharp
Core.GameShield.Main.AddModule<MemoryProtector>(new MemoryProtector.Options {
    // Module Options Here
});
```

## Modules Management at Runtime
While GameShield is running, you can add or remove modules on the fly. To do this, you can access the GameShield internal API:
```csharp
Core.GameShield.Main.AddModule<MemoryProtector>();
```

**API Reference:**
<table>
   <tr>
      <th>Method</th>
      <th>Usage</th>
   </tr>
   <tr>
      <td>AddModule (generic)</td>
      <td>Add new module with custom configuration and type</td>
   </tr>
   <tr>
      <td>AddModule</td>
      <td>Add new module with custom configuration and type assembly name</td>
   </tr>
   <tr>
      <td>GetModule (generic)</td>
      <td>Get module by type</td>
   </tr>
   <tr>
      <td>RemoveModule (generic)</td>
      <td>Remove module by type</td>
   </tr>
   <tr>
      <td>RemoveAllModules</td>
      <td>Remove all active modules</td>
   </tr>
   <tr>
      <td>GetDeveloperKey</td>
      <td>Get Developer Key from Configuration</td>
   </tr>
   <tr>
      <td>LoadConfig</td>
      <td>Load Configuration with Rewrite and Force Modules Reload (if it needs)</td>
   </tr>
   <tr>
      <td>PauseAllModules</td>
      <td>Pause Detection for All Modules</td>
   </tr>
   <tr>
      <td>StartAllModules</td>
      <td>Unpause / Start All Detection Modules</td>
   </tr>
   <tr>
      <td>ToggleAllModulesDetection</td>
      <td>Pause / Unpause All Detection Modules</td>
   </tr>
</table>

## Core Events
You can use Core Events using included in GameShield Pub/Sub Container:
```csharp
EventMessenger.Main.Subscribe<ApplicationLoopUpdated>(payload => {
    // Work with payload
});
```

**Cheating Detected Event:**
```csharp
EventMessenger.Main.Subscribe<SecurityWarningPayload>(payload => {
    // Work with payload
});
```

You can read <a href="https://github.com/DevsDaddy/UnityEventFramework">about Event messenger here</a>.

**Available Core Events Reference:**
<table>
   <tr>
      <th>Event (Payload)</th>
      <th>Usage</th>
   </tr>
   <tr>
      <td>ApplicationClosePayload</td>
      <td>On Application Quit</td>
   </tr>
   <tr>
      <td>ApplicationPausePayload</td>
      <td>On Application Paused / Unpaused (Focus / Unfocus)</td>
   </tr>
   <tr>
      <td>ApplicationStartedPayload</td>
      <td>On Application Started</td>
   </tr>
   <tr>
      <td>ApplicationLoopUpdated</td>
      <td>On Application Loop Updated (GameShield Mono Update)</td>
   </tr>
   <tr>
      <td>ApplicationFixedLoopUpdated</td>
      <td>On Application FixedLoop Updated (GameShield Mono FixedUpdate)</td>
   </tr>
   <tr>
      <td>RequestCoroutine</td>
      <td>Request Coroutine at GameShield Mono</td>
   </tr>
   <tr>
      <td>StopCoroutine</td>
      <td>Stop Coroutine at GameShield Mono</td>
   </tr>
   <tr>
      <td>SecurityWarningPayload</td>
      <td>Fired When Cheating Detected at Module</td>
   </tr>
   <tr>
      <td>SecurityModuleConfigChanged</td>
      <td>Fired when some security module configuration is changed</td>
   </tr>
   <tr>
      <td>SecurityModuleInitialized</td>
      <td>Fired when some security module is initialized</td>
   </tr>
   <tr>
      <td>SecurityModuleDisconnected</td>
      <td>Fired when some security module is disconnected</td>
   </tr>
   <tr>
      <td>SecurityModulePause</td>
      <td>Fired when some security module is paused</td>
   </tr>
   <tr>
      <td>GetPausedDetectorsCount</td>
      <td>Get Number of Paused Detectors</td>
   </tr>
</table>

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)