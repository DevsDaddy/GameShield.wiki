<a href="https://github.com/DevsDaddy/GameShield/wiki/">![Welcome to GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/docsHeader.png?raw=true)</a>

# GameShield Modules
**GameShield for Unity** uses a modular architecture that allows you to connect/disconnect only the components necessary for your application, such as **Memory Protection**, **SpeedHack Detector** and others.

You can connect modules either **manually in Runtime** (by activating modules in code) or **automatically** by selecting what you need **using Setup Wizzard**.

**Connecting modules in Setup Wizzard is easier than it seems:**<br/>
![Setup Wizzard](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/wizzard.jpg?raw=true)

***

## Memory Protection
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/717a4735-93bb-4821-a72c-167b9a06f679)

### About
**The Memory Protection** module allows you to protect your application from external access to RAM. In this way you can organize a simple and fast protection against software like **CheatEngine**.

This module includes <a href="https://github.com/DevsDaddy/GameShield/wiki/Secured-Types">SecuredTypes</a>, which serve as a protected island for basic types in your game or application.

### How it works
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/dccfba9a-5e63-471d-9e84-a2a9f076faa7)

**GameShield** and the **Memory Protection** module adds many basic types that, when a value is assigned or received, compare its real value to its encrypted value using simple symmetric encryption. You can also use this module to save your game data by combining it with the **Secured Game Saves** module.

<a href="https://github.com/DevsDaddy/GameShield/wiki/Memory-Protector">View Documentation</a>

***

## Injection Scanner
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/3349a8ad-c9f7-404f-a712-4308f6c1066f)

### About
The injection scanning module allows you to **protect your application from external access** when malware attempts to tamper with or inject its own libraries.

### How it works
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/7d0a148f-0cd0-43c5-b765-e3b1a8a6ecde)

During the application development process, you specify a list of valid libraries that will be used after the product is built. Thus, during the application build process, GameShield captures the internal hashes of the libraries and their build versions to scan for spoofing at runtime or at startup.

<a href="https://github.com/DevsDaddy/GameShield/wiki/Injection-Scanner">View Documentation</a>

***

## Secured Saves
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/4c372f3d-7acb-4d13-a085-30f66911eacc)

### About
The **Secured Saves** module allows you to store your data on the user's device in encrypted form. It is also recommended to use it together with **Memory Protector** - which simplifies working with objects in memory.

### How it works
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/7a7036db-f488-4f6d-8717-9042a25609cc)

Module serialize your objects using **JSON and Encryption Providers** such as **AES, DES, and other popular encryption methods** available to you. The module uses the Unity Crypto Library, which is already included in **GameShield**. Standard .Net methods are used for serialization/deserialization to files

<a href="https://github.com/DevsDaddy/GameShield/wiki/Secured-Game-Saves">View Documentation</a>

***

## SpeedHack Detector
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/726e7a29-520f-42b7-89b7-d1b4eb645d98)

### About
This module allows you to track the tick rate in the game and compare it to the actual CPU tick time that has passed on the device to detect game speed spoofing - aka SpeedHack Cheat. When detected, it sends an event.

### How it works
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/0cbf8686-bd89-4ff5-a24f-c9314610a6fb)

At each interval, the module checks how many game ticks and real device ticks have passed, requesting a specific number of ticks per interval from the processor. This allows you to synchronize Update in Unity and lets you know where the speed has changed.

<a href="https://github.com/DevsDaddy/GameShield/wiki/SpeedHack-Detector">View Documentation</a>

***

## Teleport Detector
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/94dbe154-74b8-483e-9526-63b3f385c037)

### About
**Teleport Detector** is a small module that allows you to compare the speed and position of targets to the maximum allowed values to check for possible player teleportation. Works well in conjunction with **SpeedHack Detector**.

### How it works
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/a49c5195-527d-4c19-bf63-d353aecf2b5e)

The detector checks the distance of positions between ticks of a game cycle to make sure that it is not greater than the maximum allowed distance for that tick. The check is based on the formula of the distance between two vectors and the maximum speed variable. It also supports tracking multiple targets in the game.

<a href="https://github.com/DevsDaddy/GameShield/wiki/Teleport-Detector">View Documentation</a>

***

## Wallhack Protector
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/df907a53-940f-4914-8e04-6516ddce7162)

### About
This module allows you to use physics simulation to check the presence of Wallhack in the game. It simulates the behavior of both **Rigidbody** and **Character Controller** for both types of player controllers

### How it works
When passing the next physics tick - check modules are created on the basis of **Rigidbody and Character Controller**, if these components were detected a change in Velocity on the Z-axis more than the maximum allowable value, then most likely **WallHack was used**.

<a href="https://github.com/DevsDaddy/GameShield/wiki/WallHack-Detector">View Documentation</a>

***

## TimeSkip Protector
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/1d3f3b6e-2e4a-4326-a939-ceb3de07ea6a)

### About
This module checks the system time by comparing it with the network time to see if the time in the game has been rewound. It also checks local time rewind from the previous value. The server of choice is used for operation. You can also run your own time check server.

<a href="https://github.com/DevsDaddy/GameShield/wiki/Time-Skip-Detector">View Documentation</a>

***

## Rewarded Captcha
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/8f9402e6-8bf9-4844-9ee1-52daecc7240a)

### About
This simple module allows you to run client captcha when you suspect a game using automated scripts. To do this, the user will be given a small task after which you can give them a reward for completing it.

<a href="https://github.com/DevsDaddy/GameShield/wiki/Rewarded-Captcha">View Documentation</a>

***

## Secured Requests
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/805ac9d0-9984-4337-9395-5590c96859c5)

### About
This module is a **wrapper over Unity Web Request** - it handles encrypted data both sending and receiving. It uses one of the crypto providers of your choice, which will perform encryption/decryption. It uses **Unity Crypto Library** already embedded in GameShield for its operation.

![image](https://github.com/DevsDaddy/GameShield/assets/147835900/a5844562-1aad-4662-92e2-9e42736163b9)

<a href="https://github.com/DevsDaddy/GameShield/wiki/Secured-Web-Request">View Documentation</a>

***

## Cheating Reporting
![image](https://github.com/DevsDaddy/GameShield/assets/147835900/bb169501-e886-44ad-8162-0fb64a2e01ec)

### About
With this module you can receive cheating reports, as well as display a contact form to contact you if something goes wrong. Also user can generate a report about cheating of other players and send it to you. The server side example are included in GameShield.

<a href="https://github.com/DevsDaddy/GameShield/wiki/Cheating-Reporting">View Documentation</a>

![GameShield Wiki](https://github.com/DevsDaddy/GameShield/blob/wiki_visuals/footerImage.png?raw=true)