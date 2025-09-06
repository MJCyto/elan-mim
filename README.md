# Devices

***gSC10***: The controller, a device that allows a "viewer" to see the UI and take actions like setting volume or source

***SC1***: An RS232 to Via!Net adaptor. Via!Net is Elan's proprietary communication protocol

***s1616A***: A matrix amplifier and controller. Due to its age you would either need all the old equipment that communicates over Via!Net or an adapter (like the **SC1**) that allows a connection from newer equipment (**gSC10**). Connecting the new equipment puts the "controller" responsibility on the connected device.

*Note*: Because the SC1 is the edge device of the amp side, mentions of the SC1 sending or receiving commands implies that such communication is happening with the g1616A as well, but is not a manual process.
# Initial approach
## Packet Sniffing
ELAN provides an app previously known as "G! Viewer", and is now called "Nice Viewer". They also provide G! Tools, which was used by dealers to configure the devices- only available on Windows (the mac one is broken). Sniffing was performed in multiple ways, all including WireShark:
- Android emulator running the app
- Android device on same network running the app
- PC running G! Viewer
- PC running the G! Tools "configurator"
- PC running the G! tools "viewer"

All of these options had the same flow:
1. Discover an ELAN controller on the network
2. Authentication
3. Establish connection
4. Receive data containing PNGs and labels
5. App uses payload to construct a UI
6. User interacts with UI -> sends (touch coordinates? Element IDs? This part was difficult to determine)
7. Controller sends new assets for a UI update

For all the steps above, the communication was using TCP binary
# De-compilation
Because the sniffing showed confusing and inconsistent data, I decompiled the Android app.

The Android app is simply a wrapper for a C library that handles the communication and rendering.

Decompiling the C app revealed that commands to change things like volume or source were UI based - the controller decides what happens.

Thanks ELAN/NICE. What a wonderful approach - we all love e-waste.
## Serial Sniffing
The sniffing was done via only using the RX line of a serial adapter, teed into the connection between the SC1 and gSC10. The issues with this approach:
- You can only listen to one at a time. To change what you're hearing, you need to swap the RX line
    - This also means that any potential handshake would be missed
- No TX means testing captured commands is impossible
- Adding the TX line would only allow us to communicate with one of the devices
  I was able to
# The new approach:

## Sniffer, Logger, Spoofer
![img.png](documentationAssets/img.png)  
(If you want the actual diagram:)  
![[Elan Sniffer Diagram.excalidraw]]


- Each device gets its own dedicated connection to the computer
- The computer opens the serial connection to each, but handled by a single script/app
- The app logs the data coming in, then passes it along.
    - This allows us to get a proper timeline of who sent what and when

So an example flow:
1. gSC10 wants to turn up the volume for a zone
2. Sends a serial command to the app
3. The app logs the data with timestamps
4. The app sends the data, untouched, to the SC1
5. SC1 responds, the app logs it then sends it to the gSC10
6. Repeat

With this logging I hope to be able to reproduce the exact steps that the app takes to send the data to the SC1. This investigation may be needed for your own setup, given that the configuration of the devices may cause different data to be sent.
Unfortunately, the only way you could perform this sniffing is by having an ELAN device that successfully communicates with the SC1. You may be able to brute force it, but that would be a hell of a lot of work.

Other than ELAN devices, I've picked up a set of the following and am waiting for a second set to arrive:
- [USB to RS232 DB9](https://www.amazon.ca/dp/B08B6C1XQN?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1
https://www.amazon.ca/dp/B08MTS13NY?ref=ppx_yo2ov_dt_b_fed_asin_title)
- [DB9 to RJ45](https://www.amazon.ca/dp/B08MTS13NY?ref=ppx_yo2ov_dt_b_fed_asin_title)

You'll also likely need a crimper for RJ45 connectors. I recommend [one like this](https://www.amazon.ca/dp/B08MTS13NY?ref=ppx_yo2ov_dt_b_fed_asin_title) - it allows you to use pass-through plugs which is easier to work with.

I'll keep this document updated as I go. This Repo will eventually (and hopefully) include a lightweight service that continuously listens for data from the ELAN device, exposes it over MQTT, and allows you to send commands to it as well.
