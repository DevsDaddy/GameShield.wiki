![image](https://github.com/DevsDaddy/GameShield/assets/147835900/82258501-1017-461c-8e24-cce435fd8f0e)

## About Secured Types
**Secured Types** allow you to hide the **real value of variables from users** in memory by embedding **symmetric encryption** in **basic types**. In turn, Memory Detector reports on attempts to swap values, because each assignment checks the real and fake value of the variable.

**Usage:**
```csharp
SecuredInt myInt = 32; // Yeah, it's that simple. Now you can use it in your game objects / serialization
```

**Note! Turn-On Memory Protector to get events of cheating detection for any secured type!**

## Available Types
**Currently Available Secured Types:**
- **SecuredInt** (Int);
- **SecuredBool** (Boolean);
- **SecuredByte** (Byte);
- **SecuredChar** (Char);
- **SecuredColor** (Color);
- **SecuredColor32** (Color32);
- **SecuredDecimal** (Decimal);
- **SecuredFloat** (Float);
- **SecuredInt** (Int);
- **SecuredLong** (Long);
- **SecuredQuaternion** (Quaternion);
- **SecuredVector2** (Vector2);
- **SecuredVector3** (Vector3);
- **SecuredVector4** (Vector4);
- **SecuredSByte** (SByte);
- **SecuredShort** (Short);
- **SecuredString** (String);
- **SecuredUInt** (UInt);
- **SecuredULong** (ULong);
- **SecuredUShort** (UShort);

## API Reference
**You can use this types just like a basic types, but if you need to change some encryption keys or something else you can use our API for Any Type:**
<table>
  <tr><th>Method</th><th>Usage</th></tr>
  <tr>
    <td>SetNewCryptoKey (static)</td>
    <td>Setup new Crypto Key for current type</td>
  </tr>
  <tr>
    <td>ApplyNewCryptoKey</td>
    <td>Apply new Crypto Key for current variable of this type</td>
  </tr>
  <tr>
    <td>SetEncrypted</td>
    <td>Set new encrypted value for current variable of this type</td>
  </tr>
  <tr>
    <td>GetEncrypted</td>
    <td>Get current encrypted value of this variable</td>
  </tr>
</table>


![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)