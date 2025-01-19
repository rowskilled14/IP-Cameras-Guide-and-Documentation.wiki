This guide aims to focus on prerequisite knowledge for IP Cameras.  

## Types of IP Cameras
There are several types of IP cameras which exist.  Differences exist in form factor, in functionality, in design, and in purpose.  Here's a few highlights:

### Form factors:
Form factor differences are largely aesthetic in nature, with some differences due to space and hardware specifications.  Eg Bullet cameras *may* offer stronger zooming options, dome cameras have better physical durability, while turrets are typically more compact.
* Bullet Cameras
  * Bullet cameras are probably the stereotypical form factor when most people think of a CCTV/Surveillance camera.  Typically they have a circular mounting plate, with an articulable arm for proper aiming/installation.  Then, the hardware resides in a somewhat elongated shape, thus the namesake.  Historically these cameras offered additional space for camera hardware, but due to advancements in technology this is less often a practical concern.  Today, bullet cameras are more compact than older designs, but still may offer tighter optical zoom options over other more compact form factors.  
* Dome Cameras
  * Dome cameras are probably the second most common form factor for what people imagine as a CCTV/Surveillance camera.  They're relatively compact devices, somewhat resembling an, "upside down UFO."  The dome is a thin plastic or glass shield to protect the hardware from vandalism.  The primary use case for these cameras is for facing threats of vandalism such as rocks and thrown debris, as well as chemical/spray attacks.  The protective coatings can present issues with glare in some situations (internal IR reflections, etc).  Even so, these are useful if the camera is physically accessible to potential vandals and attackers which makes them a consideration for businesses.
* Turret Cameras
  * Turret cameras are very similar to dome cameras, but without the protective dome.  As such, they lose some protection but also do not have the same proclivity to glare issues.  This form factor of cameras are likely the, "standard go-to default" for most home user needs.

### Feature Differences
Different features which categorize some cameras more appropriately than form factor alone
* PTZ Cameras
  * PTZ cameras are cameras which offer Pan, Tilt, and Zoom options.  They can come in many form factors, but many will resemble a spherical device suspended from a bracket, usually distinct from the above form factor categories.  These cameras can be controlled remotely to adjust where the camera is pointed by panning, tilting, and zooming the camera around via servos/motors on the camera.  Most quality cameras will follow existing standards for this control, but proprietary implementations also exist.  Some PTZ cameras support advanced features which can automatically detect motion/objects/events and track them around.  These cameras can make great supplemental cameras, but a single PTZ shouldn't replace multiple distinct cameras.  PTZ automatic tracking can be great, but isn't likely to tell the whole story in as great of detail as multiple, dedicated cameras.  Most home networks won't require PTZ cameras, but they have their place.  
* Fisheye Cameras
  * These cameras will typically resemble dome cameras visually, but are designed to capture a "360" degree sphere of information.  Like PTZ cameras, they can supplement other cameras for general information, but shouldn't be relied upon to replace multiple separate cameras.  A common use-case is for monitoring general activity in a hall.  They won't do as good of a job as more standard cameras will for giving great detail, but they can give you an at-a-distance idea of what is happening.
* Dual Lens Cameras
  * These cameras can come in multiple varieties, but the most common type is effectively a 2 in 1 camera design.  Think of these devices as two standard turret cameras side by side.  They typically will take two fixed cameras which splice their feed together as one in software.  They'll typically provide a full 180 degrees of coverage, and can be decent options when this is needed.  Instead of buying two cameras, you buy one.  Instead of running two cables, you run one.  They aren't appropriate in all situations, but have a place.
* Zoom Cameras
  * These cameras can come in most any form factor, but are most common in bullet cameras.  While they share the Z in PTZ, they don't share the use case at all.  These cameras have an optical zoom, but aren't intended to be adjusted in real time or automatically.  Think of it as a fixed zoom camera where you get to pick the focal length once it's in your hands.  They are sometimes called Varifocal, Varizoom, or similar terms.  There's no substitute for optical zoom when it is required.  These cameras can make great dedicated License Plate Readers (LPRs) and serve similar use cases well.


## Connectivity and Networking

### Basic networking information
IPs vs MACs, Switch, Router, intranet vs internet, short discussion of security with link to more detailed info in Intermediate


### Connectivity on the Physical Layer
Connectivity options for cameras
The IP in IP cameras refers to Internet Protocol.  It simply means a networked camera as opposed to an analog device.  A more technical way of looking at it is that the device operates on the network/internet layer of the TCP/IP and OSI networking models.  
* PoE Devices
  * PoE devices are devices which are Powered over Ethernet.  PoE utilizes the [Power Over Ethernet](https://en.wikipedia.org/wiki/Power_over_Ethernet) standards, allowing for devices to receive power and transmit data over the same cable.  The vast majority of quality IP Cameras are PoE devices, and allow for each device to run off of a single cable.  PoE devices plug into Ethernet just like any other Ethernet device.  The Ethernet cable can be standard, but the network must support PoE.  This can be accomplished by using a PoE switch to connect and power the PoE devices, or inline PoE injectors can be used.  PoE switches are preferred for simplicity when possible, especially whenever setting up a new installation. Hardwired devices are much more reliable than their wireless counterparts, and are always recommended whenever remotely feasible.  
* Wi-Fi Devices
  * Wi-Fi devices are devices which communicate over Wi-Fi as opposed to a hardwired Ethernet connection. These devices typically require an external power source such as a 12V Barrel plug, doorbell power leads, etc.  A very small amount will have onboard batteries and/or solar panels, but they come with additional limitations.  These cameras are often what most people initially seek out, thinking they will be easier to install than running new cables.  However, you have to get power to the device one way or another, and that usually would mean you're hassling over power connections anyways with Wi-Fi devices.  Wi-Fi cameras often have connectivity problems ranging from intermittent data loss, range issues, hidden and exposed node networking issues, Wi-Fi network congestion issues, and are generally a hassle.  They should be avoided at all costs in favor of PoE devices whenever possible.  That being said, they have a place.  A common example is a doorbell camera powered by doorbell 12-24V power leads.  
* Should probably mention these too, but they're not IP Cameras
  * BNC analog cameras exist, and adapters exist to convert analog signals into digital data.  Largely speaking, these cameras are very outdated.
  * Many camera options exist for recording to a local storage device such as an SD card.  Some require dedicated power sources, some are battery operated.  With each setup comes different limitations in quality, detection accuracy, and response time.  Many hunting cameras fall under this category, as well as some popular consumer targeted surveillance devices.  

### Connectivity on the Application Layer
Most IP cameras offer [RTSP streams.](https://en.wikipedia.org/wiki/Real-Time_Streaming_Protocol)  Less common is [RTMP](https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol), and occasionally others are also found.  RTSP and RTMP streams are accessed using a URL specific to your device's specifications.  For example, many Dahua devices can have their RTSP stream accessed via the following format: 

`rtsp://{username}:{password}@{ip_address}:554/cam/realmonitor?channel=1&subtype=0`

These protocols are typically supported by most modern media players, such as MPV (plus frontends like SMPlayer, ImPlay, mpv.net, etc) and VLC.  You can test this yourself by parsing the complete RTSP URL as a file/path, or using the, "Network Stream" / "Open URL" etc features within your chosen media player.  

You'll use one of these streams to connect to your IP Camera for NVR purposes.  In the case of go2rtc/Frigate, go2rtc will connect to the RTSP stream and forward it along so that you can record and detect on it.  

## Camera Information
### Sensor Size
### Resolution
### FOV
### Impact on Night Performance
### 

### Media Codecs and Containers

## NVR and Management Options
Short bit on different methods - Software vs Physical NVR, etc
### Frigate
### go2rtc
### Shinobi
### BlueIris
### ZoneMinder

