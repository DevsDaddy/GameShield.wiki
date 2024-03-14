![image](https://github.com/DevsDaddy/GameShield/assets/147835900/2edd58cf-a0de-4e0b-b4fc-182ef423ab9e)

## About Module
This module is a wrapper over Unity Web Request - it handles encrypted data both sending and receiving. It uses one of the crypto providers of your choice, which will perform encryption/decryption. It uses Unity Crypto Library already embedded in GameShield for its operation.

![image](https://github.com/DevsDaddy/GameShield/assets/147835900/3530dc5b-b874-40d8-9654-b44208b12e97)

## Get Started
You can provide auto-configuration using <a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules">Setup Wizzard</a> or setup module manual:
```csharp
// Initialize Module
Core.GameShield.Main.AddModule<SecuredRequest>();

// Get Module for API Requests
Core.GameShield.Main.GetModule<SecuredRequest>().PauseDetector(true);
```

**Unified for all modules Cheating Detection Event:**
```csharp
// Get Information when cheating detected
EventMessenger.Main.Subscribe<SecurityWarningPayload>(payload => {
    // Work with payload
});
```

**Send Encrypted Request:**
```csharp
Core.GameShield.Main.GetModule<SecuredRequest>().Post("https://example.com/", new AESProvider(), (response) => {
   // Request Complete, Return Response
}, error => {
   // Request Error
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
   <tr>
      <td>SendRequest</td>
      <td>Send any encrypted web-request and return decrypted response in callback or error</td>
   </tr>
   <tr>
      <td>Post</td>
      <td>Send POST encrypted web-request and return decrypted response in callback or error</td>
   </tr>
   <tr>
      <td>Put</td>
      <td>Send PUT encrypted web-request and return decrypted response in callback or error</td>
   </tr>
</table>

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)