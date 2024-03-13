## About GameShield Core Classes
[WIP]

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
[WIP]

## Cheating Reporting
[WIP]

## Configuration Web Updates
[WIP]

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)