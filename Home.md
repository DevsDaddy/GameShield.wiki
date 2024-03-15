<a href="https://github.com/DevsDaddy/GameShield/wiki/">![Welcome to GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/docsHeader.png?raw=true)</a>

## Welcome to Unity Game Shield Documentation
**GameShield** is a complete suite of tools to protect your games and applications on Unity. It includes many ready-to-use modules, is easy to install and configure, and will be useful for both small projects and large games.

## Join Community
- <a href="https://discord.gg/xuNTKRDebx">Discord Community</a>
- <a href="https://boosty.to/devsdaddy">Buy me a Beer (Boosty)</a>

❓**Why GameShield?**<br/>
🔸Easy to install (only 4 steps basic installation);<br/>
🔸Easy to configure each module;<br/>
🔸Reporting system;<br/>
🔸Lightweight;<br/>
🔸Event-based and modular;

## Get Started
**GameShield** installs into your project as easily as possible - basic installation and configuration takes **only 4 steps**. Below we will consider both **automatic initialization** and **manual configuration**.

**Basic Installation:**
* Download <a href="https://github.com/DevsDaddy/GameShield/releases">Latest Release from GitHUB</a>;
* Import **.unitypackage** into your project;
* Run **Setup Wizzard** at Unity Top Menu (**GameShield** -> **Setup Wizzard**);
* Check all settings and press **"Complete"**;
* Done!

**Manual Installation:**
* Download <a href="https://github.com/DevsDaddy/GameShield/releases">Latest Release from GitHUB</a>;
* Import **.unitypackage** into your project;
* Place Prefab with **GameShield** main script at scene;
* Write initialization code at your game installer script (<a href="https://github.com/DevsDaddy/GameShield/wiki/GameShield-Core#manual-registering-gameshield">see how to here</a>);
* Done!

**Dependencies:**
- <a href="https://github.com/DevsDaddy/UnityEventFramework">Unity Event Framework</a> (Included);
- <a href="https://github.com/DevsDaddy/UnityCrypto">Unity Crypto Library</a> (Included);

## Modules Overview
<table>
  <tr>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#memory-protection"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/memory.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#injection-scanner"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/injection.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#secured-saves"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/secured.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#rewarded-captcha"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/rewarded.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#timeskip-protector"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/timehack.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#speedhack-detector"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/speedhack.png?raw=true" /></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#secured-requests"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/requests.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#cheating-reporting"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/reporting.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/installation.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/libraries.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#teleport-detector"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/teleport.png?raw=true" /></a></td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#wallhack-protector"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/wallhack.png?raw=true" /></a></td>
  </tr>
</table>

<a href="https://github.com/DevsDaddy/GameShield/wiki/Modules-Overview#gameshield-modules"><img src="https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/more.png?raw=true" /></a>

## API Reference
**A deeper understanding of how the system works can be gained by studying the API Reference:**
<table>
  <tr>
    <th>Module</th>
    <th>Description</th>
    <th>Documentation</th>
  </tr>
  <tr>
    <td>GameShield Core</td>
    <td>General Core Classes and Management Utils</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/GameShield-Core">Documentation</a></td>
  </tr>
  <tr>
    <td>Cheating Reporting</td>
    <td>Use this module to get reports about cheating and provide contacts for your clients</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Cheating-Reporting">Documentation</a></td>
  </tr>
  <tr>
    <td>Memory Protector</td>
    <td>Protect your application's memory from external access (like CheatEngine tools)</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Memory-Protector">Documentation</a></td>
  </tr>
  <tr>
    <td>Secured Types</td>
    <td>Different base data types for serialization / memory protection in your game with Memory Protector</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Secured-Types">Documentation</a></td>
  </tr>
  <tr>
    <td>Secured Game Saves</td>
    <td>Use our game saves tools to load/save encrypted data files.</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Secured-Game-Saves">Documentation</a></td>
  </tr>
  <tr>
    <td>Injection Scanner</td>
    <td>Protect your application from introducing external assemblies with a list of trusted assemblies.</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Injection-Scanner">Documentation</a></td>
  </tr>
  <tr>
    <td>SpeedHack Detector</td>
    <td>A toolkit that allows you to organize protection against SpeedHack applications.</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/SpeedHack-Detector">Documentation</a></td>
  </tr>
  <tr>
    <td>WallHack Detector</td>
    <td>A toolkit that allows you to organize protection against WallHack applications.</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/WallHack-Detector">Documentation</a></td>
  </tr>
  <tr>
    <td>Teleport Detector</td>
    <td>A toolkit that allows you to organize protection against Player Teleport applications.</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Teleport-Detector">Documentation</a></td>
  </tr>
  <tr>
    <td>Time Skip Detector</td>
    <td>Protect your application from time rewind with interval checking and optional time retrieval from the network.</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Time-Skip-Detector">Documentation</a></td>
  </tr>
  <tr>
    <td>Secured Web Requests</td>
    <td>Send and receive Web requests with encrypted content</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Secured-Web-Request">Documentation</a></td>
  </tr>
  <tr>
    <td>Rewarded Captcha</td>
    <td>Provide additional protection by implementing customer captcha with rewards for completion</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Rewarded-Captcha">Documentation</a></td>
  </tr>
  <tr>
    <td>Utils</td>
    <td>Additional GameShield Classes API Reference</td>
    <td><a href="https://github.com/DevsDaddy/GameShield/wiki/Utils">Documentation</a></td>
  </tr>
</table>

## Support Me
Do you like Game Shield? 
<a href="https://boosty.to/devsdaddy">You can thank me by buying me a beer</a>.

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)