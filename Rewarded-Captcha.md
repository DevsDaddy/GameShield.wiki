![image](https://github.com/DevsDaddy/GameShield/assets/147835900/d76cf573-fa99-4788-b7bc-263b37c9cab0)

## About Module
This module provides functionality to implement a simple client-side captcha. The method of operation is quite simple - the user needs to click on the icons in the sequence indicated at the top of the screen. After successful completion, you can give him a reward:

![Captcha Example](https://github.com/DevsDaddy/GameShield/assets/147835900/f9e65b90-e1ae-4b20-bdee-e4efa8c69854)

## Get Started
You can provide auto-configuration using <a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules">Setup Wizzard</a> or setup module manual:
```csharp
// Initialize Module
Core.GameShield.Main.AddModule<RewardedCaptcha>();

// Get Module for API Requests
Core.GameShield.Main.GetModule<RewardedCaptcha>().PauseDetector(true);
```

**Request Rewarded Captcha using Event:**
```csharp
EventMessenger.Main.Publish(new RequestCaptchaPayload {
    NumOfImages = 5,    // Number of Images for Captcha
    OnError = (error) => {
        // Captcha Solve Error
    },
    OnCanceled = () => {
        // Captcha Canceled by User
    },
    OnComplete = () => {
        // Captcha Completed by User
    }
});
```

**Unified for all modules Cheating Detection Event:**
```csharp
// Get Information when cheating detected
EventMessenger.Main.Subscribe<SecurityWarningPayload>(payload => {
    // Work with payload
});
```

**See Demo Example to learn how to use Captcha UI (CaptchaView.prefab):**<br/>
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/cb2d8af7-9b97-4d7c-abc0-d6507e2e8c9c)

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
      <td>GenerateCaptchaData</td>
      <td>Generates an Array of Captcha orders (required and presented)</td>
   </tr>
   <tr>
      <td>GetData</td>
      <td>Get current captcha data</td>
   </tr>
   <tr>
      <td>IsRightOrder</td>
      <td>Compare an array of clicks with required clicks order generated at captcha data</td>
   </tr>
   <tr>
      <td>GetModuleInfo</td>
      <td>Get Current Module info (used in assemblies searching)</td>
   </tr>
</table>

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)