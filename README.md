# WindVC – Bedrock Proximity Voice Chat

**Bring real-time proximity voice chat to Minecraft Bedrock Edition!**
![WindVC App](Imgs/Screenshot_20261229-174832.png)

![WindVC App](Imgs/Screenshot_20261229-174822.png)

WindVC is a proximity voice chat project designed for Minecraft Bedrock Edition. It includes an Android application, a Node.js voice server, and a Minecraft addon.

## Features

- Proximity-based voice chat
- Android application
- Dedicated Node.js voice server
- Minecraft Bedrock addon
- Real-time voice communication
- Designed for a more immersive multiplayer experience

## Project Components

- **WindVC.apk** – Android application.
- **WindVCserver.zip** – Node.js voice server files.
- **WindVC.mcaddon** – Minecraft Bedrock addon.

## Platform Availability

Currently, WindVC is available only for **Android**.

If the project receives enough support and positive feedback from the community, I will definitely work on bringing WindVC to **iOS and Windows PC** in the future.

Your support and feedback will help make this possible!

## How to Use / Setup

Follow the steps below to set up WindVC.

### Step 1: Download the Required Files

First, download all three files:

- `WindVC.apk`
- `WindVC.mcaddon`
- `WindVCserver.zip`

### Step 2: Install the Application

1. Open `WindVC.apk`.
2. Install the application on your Android device.
3. Once the installation is complete, continue to the server setup.

### Step 3: Set Up the Node.js Server

You need a Node.js server to run WindVC.

There are two ways to host your server:

**Option A: Local Hosting**

For use on your local network, you can use the Termux app on Android to run your Node.js server.

**Option B: Online Hosting**

To allow players to connect from different networks and locations, you need an online hosting service.

I have personally tested the following free hosting service, and it worked well:

**[Wispibyte.com](https://wispibyte.com/)**

1. Create an account and set up a server.
2. Open the server's File Manager.
![WindVC App](Imgs/file.jpg)
3. Extract `WindVCserver.zip` and upload the server files to your hosting server.
![WindVC App](Imgs/upload.jpg)
4. Start the server.

### Step 4: Get Your Server IP Address

After starting the server, check the console.

You should find a connection command similar to this:

```bash
/connect SERVER_IP:8080
```

Replace `SERVER_IP` with your actual server IP address.
![WindVC App](Imgs/ip.jpg)

Example:

```bash
/connect 192.168.13.21:8080
```

**Note:** This is only an example. Use your own server's IP address.

### Step 5: Connect the Android App to the Server

1. Open the WindVC application.
2. Enter your server's IP address and port.
![WindVC App](Imgs/paste.jpg)
Example:

```text
192.168.13.21:8080
```

3. Tap **Start**.
4. Open the **ME** section in the app and carefully read the instructions.
5. Grant all the required permissions.

### Step 6: Import the Minecraft Addon

1. Open `WindVC.mcaddon` with Minecraft.
2. Wait until the addon has been imported successfully.
3. Open your Minecraft world's settings.
4. Enable the WindVC addon in the appropriate Behavior Packs or Resource Packs section, as required by the addon.

### Step 7: Configure Minecraft Settings

Make sure the following settings are configured:

- **WebSockets:** Enable WebSockets.
- **Require Encrypted WebSockets:** Disable this option.
- **Beta APIs:** Enable Beta APIs in the Experimental settings of your world.

These settings may be required for communication between the addon and the voice server.

### Step 8: Connect to the Voice Server in Minecraft

1. Join your Minecraft world.
2. Open the chat.
3. Enter the connection command using your server's IP address.

Example:

```bash
/connect 192.168.13.21:8080
```

4. Send the command.
5. Click the WindVC floating button.
6. Join using your Minecraft Gamertag.

If everything has been configured correctly, WindVC should now be ready to use.

**Enjoy proximity voice chat in Minecraft Bedrock Edition!**

## Usage & Distribution

Everyone is allowed to:

- Use the original WindVC application and addon.
- Share and redistribute the original files without modification.

The following actions are not allowed:

- Modifying the files and distributing modified versions.
- Claiming ownership or authorship of WindVC.
- Publishing the project under another name.

All rights are reserved by WindX.io.

## Developer

**Created by:** WindX

**Brand:** WindX.io

**GitHub:** [WindXio](https://github.com/WindXio)

**Organization:** WindXBazaar

**Discord:** windx.io

---

© 2026 WindX.io. All Rights Reserved.
