# A small step towards playing together with friends

Once you have a game in the works the you're going to want to share with friends. This will give you an overview of how to prepare your game for distribution and tell you which files you should send to your players.

## Preparing

Before sending your game to someone you need to fill in your host ip address or domain and port in the `Client and Editor/Resources/Config.json` file.

> The host and port can generally be found on your server console.
<img width="312" height="50" alt="image" src="https://github.com/user-attachments/assets/fcd89056-e09d-4532-9a5c-6e6178899ae1" />

If players are unable to connect to your server please [read this topic regarding firewalls and port fowarding](https://www.ascensiongamedev.com/topic/3432-read-first-getting-your-game-online/), it contains extra information on how to get help if necessary.

### To ensure that other players can connect, several conditions must be met

> [!Warning]
> Please note that the process of configuring port forwarding may vary depending on the specific router you are using and its configuration. Therefore, it is recommended to consult the router’s documentation or contact your internet service provider for assistance.

> [!WARNING]
> You must forward all required ports on your router so that they forward connections to your server. If the server has the address 192.168.0.103, then Port Forwarding or Virtual Servers must be enabled.

**Example:**

<img width="521" height="257" alt="image" src="https://github.com/user-attachments/assets/ad5b68b4-298d-4367-9573-84e7bc92d3df" />

> [!WARNING]
> If you have another device, such as a modem, or simply want to redirect ALL traffic, use DMZ. Not recommended.

> ❕The DMZ (Demilitarized Zone) host feature allows a local host to be exposed to the Internet for a special-purpose service, such as Internet gaming or video conferencing. Basically, the DMZ allows a single computer on your LAN to open all its ports.

<img width="310" height="116" alt="image" src="https://github.com/user-attachments/assets/58d918a0-de11-41ba-8018-de05ce29f143" />

* Enable UPnP on your network devices so that the server opens the required ports itself.

<img width="233" height="80" alt="image" src="https://github.com/user-attachments/assets/e386912d-f264-41a6-a09f-921639a75f62" />

* Using my router as an example, you can see that Intersect Engine indicated the protocol and port on its local address.

<img width="517" height="134" alt="image" src="https://github.com/user-attachments/assets/1f4b88d6-cfa0-4867-b081-9541d199c0aa" />

> [!WARNING]
> Please note (if available) any firewalls and other security measures on your network devices. They may block or restrict access to the service in their default configuration.

<img width="224" height="71" alt="image" src="https://github.com/user-attachments/assets/9dd2572c-5b47-45ba-bceb-c57081866540" />


## Public IP address from your service provider

> [!CAUTION]
> 🚩 Most service providers (especially for private customers) do not provide an exclusive public IP address. Your IP address may be shared and point, for example, to your service provider's data center. In my case, I had to purchase an additional public address for my network.

> [!TIP]
> 📗 If you are unable to run a public IP, you must use other solutions such as VPN or virtual local networks (Hamachi, Radmin, playit.gg, etc.).\
> You can find these programs in the 🧰[List of Tools](https://github.com/Sh4d0v/dbo3/wiki/List-of-Tools#network-tools).


