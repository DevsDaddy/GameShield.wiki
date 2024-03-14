## Util Classes
**GameShield** has different utils class useful for modules developers.

**Here is a list of Utils Classes:**
<table>
   <tr>
      <th>Class</th>
      <th>Usage</th>
   </tr>
   <tr>
      <td>ModuleManager</td>
      <td>Simplify work with assembly list of modules</td>
   </tr>
   <tr>
      <td>Generator</td>
      <td>Useful generators for encryption / decryption</td>
   </tr>
</table>

## Depedencies
**GameShield** has internal dependencies libraries:
- [Unity Event Framework](https://github.com/DevsDaddy/UnityEventFramework) (Included);
- [Unity Crypto Library](https://github.com/DevsDaddy/UnityCrypto) (Included);

## API Reference
**Modules Util Class (ModuleManager.cs):**
<table>
   <tr>
      <th>Method</th>
      <th>Usage</th>
   </tr>
   <tr>
      <td>GetAllModules</td>
      <td>Get list of all modules based on IShieldModule</td>
   </tr>
   <tr>
      <td>ByName</td>
      <td>Get module instance by assembly name</td>
   </tr>
   <tr>
      <td>FindDerivedTypes</td>
      <td>Get type in assembly</td>
   </tr>
</table>

**Generator Util Class (Generator.cs):**
<table>
   <tr>
      <th>Method</th>
      <th>Usage</th>
   </tr>
   <tr>
      <td>GenerateRandomKey</td>
      <td>Generate Random String key for encryption/decryption purposes</td>
   </tr>
</table>

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)