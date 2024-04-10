![image](https://github.com/DevsDaddy/GameShield/assets/147835900/fa47e5e9-11e0-49cf-9205-08b2c34b721f)

## About Module
This module allows you to send cheating / custom reports to your server where you can track and manage them.
You can easily use it for normal user feedback as well.

> **Note that for this module to work, you need to implement your own message reception on your server side.** You can also see how it works in the server side examples [here](https://github.com/DevsDaddy/GameShield/wiki/Get-Started-with-Backend).

## Get Started
**Setup Backend URL at GameShield Wizzard or in Config scriptable object:**<br/>
![Game Shield Wizzard](https://github.com/DevsDaddy/GameShield/assets/147835900/eef8e904-311e-4dd4-87ae-b2861a73544c)

**To send custom requests - use an event call:**
```csharp
EventMessenger.Main.Publish(new ReportingPayload {
    Data = new ReportData {
        // Your Data Here
    },
    OnComplete = response => {
        // Response Processing
    },
    OnError = error => {
        // Error Processing
    }
});
```

**You can Manage and Extend Data Model at ReportData.cs:**
```csharp
// Basic Model
[System.Serializable]
public class ReportData
{
    public string Gateway = "";
    public bool IsUserReport = false;
    public DateTime LocalTime = DateTime.Now;
    public string Message = "";
    public string ModuleType = "";
    public string Code = "";
}
```

**Or just see the example scene (ReportView.prefab):**<br/>
![Cheat Reporting Example Scene](https://github.com/DevsDaddy/GameShield/assets/147835900/28b920b3-a400-4266-b481-f4bc9504e2e8)

## API Reference

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)