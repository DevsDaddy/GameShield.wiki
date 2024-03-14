![image](https://github.com/DevsDaddy/GameShield/assets/147835900/73d501b1-698a-4809-a297-45b4fcd7d87a)

## About Module
The **Secured Saves** module allows you to store your data on the user's device in encrypted form. It is also recommended to use it together with Memory Protector - which simplifies working with objects in memory.

![image](https://github.com/DevsDaddy/GameShield/assets/147835900/a1aba302-20a6-4fab-b30e-bdcff78faf5f)

Module serialize your objects using JSON and Encryption Providers such as AES, DES, and other popular encryption methods available to you. The module uses the Unity Crypto Library, which is already included in GameShield. Standard .Net methods are used for serialization/deserialization to files

## Get Started
You can provide auto-configuration using <a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules">Setup Wizzard</a> or setup module manual:
```csharp
// Initialize Module
Core.GameShield.Main.AddModule<SecuredSaves>();

// Get Module for API Requests
Core.GameShield.Main.GetModule<SecuredSaves>().PauseDetector(true);
```

**Unified for all modules Cheating Detection Event:**
```csharp
// Get Information when cheating detected
EventMessenger.Main.Subscribe<SecurityWarningPayload>(payload => {
    // Work with payload
});
```

**Working with Save Files:**
```csharp
// Save your Games
Core.GameShield.Main.GetModule<SecuredSaves>().SaveGame("path_to_save", mysaveobj, () => {
   // Save complete
}, error => {
   // Save Error
});

// Load your games            
Core.GameShield.Main.GetModule<SecuredSaves>().LoadGame<TypeOfSave>("path_to_save", (saveData, mysaveobj) => {
   // Load Complete, work with mysaveobj
}, error => {
   // Load Error
});
```

**You can also change default CryptoProvider with ICryptoProvider interface:**
```csharp
Core.GameShield.Main.GetModule<SecuredSaves>().SetCryptoProvider(new AESProvider(new AESEncryptionOptions {}));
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
      <td>SaveGame (generic)</td>
      <td>Save your game (serialize object to encrypted json file using one of encryption provider)</td>
   </tr>
   <tr>
      <td>LoadGame (generic)</td>
      <td>Load your game (deserialize object from encrypted json file using one of encryption provider)</td>
   </tr>
   <tr>
      <td>HasSave</td>
      <td>Check if save file is exists</td>
   </tr>
   <tr>
      <td>SetCryptoProvider</td>
      <td>Set current crypto provider (by default AESProvider)</td>
   </tr>
   <tr>
      <td>GetCryptoProvider</td>
      <td>Get current crypto provider</td>
   </tr>
</table>

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)