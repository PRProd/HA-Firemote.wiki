## Why CEC?
In many cases, your physical remote control sends commands for volume, mute, power, and other commands to your TV, soundbar, or receiver using the IR emitter on the front of the physical remote control. The communication between your physical remote control and the device it is controlling is accomplished using light that is invisible to the human eye (infrared light).  Firemote and the base install of Home Assistant do not have the ability to mimic this type of physical light communication, but they do have the ability to send commands over your network, and out to your playback devices.  This is where CEC comes in handy.

Enabling CEC controls in some devices (check with your device's manufacturer) will allow your Firemote controlled device to send the volume, mute, power, and other commands that are normally sent via IR to be sent through the HDMI cable instead.  This offers a huge advantage by adding the ability to control TVs and accessories that wouldn't normally be able to be controlled through Home Assistant alone.

Learn more about IR remote controls
 - [https://www.lifewire.com/what-is-an-ir-remote-control-5194485](https://www.lifewire.com/what-is-an-ir-remote-control-5194485)
 - [https://www.youtube.com/watch?v=LAz9YC7reWs](https://www.youtube.com/watch?v=LAz9YC7reWs)

Learn more about CEC
 - [https://www.lifewire.com/hdmi-cec-4158343](https://www.lifewire.com/hdmi-cec-4158343)
 - [https://www.youtube.com/watch?v=jxl9qpto5Es](https://www.youtube.com/watch?v=jxl9qpto5Es)

<br>

## Enabling CEC
Depending on your Amazon Fire or Android TV device, the process for enabling CEC controls might differ. Here are some step by step tutorials to help you get started.

Jump to:
 - [Amazon FireTV](https://github.com/PRProd/HA-Firemote/wiki/Using-CEC-Controls#firetv-stick)
 - [Chromecast](https://github.com/PRProd/HA-Firemote/wiki/Using-CEC-Controls#chromecast)
 - [NVIDIA Shield](https://github.com/PRProd/HA-Firemote/wiki/Using-CEC-Controls#nvidia-shield)

 At this time, there doesn't appear to be a way to use CEC controls for volume when operating a Xiaomi Android device.
<br>
<br>

### FireTV Stick
From the home screen, navigate over to the gear icon
![Amazon FireTV Stick gear icon](https://github.com/PRProd/HA-Firemote/assets/25486599/b8dadb3c-bffe-4a1b-810b-7233d8eb5c08)

From here, press the down button, navigate over to Display & Sounds and select it
![Amazon Fire TV Stick Settings menu](https://github.com/PRProd/HA-Firemote/assets/25486599/6bcf5b9f-4268-4dda-9ad1-ba1d121569c3)

Scroll down to HDMI CEC Device Control.  Press the center button to toggle this on or off
![Amazon Fire TV Stick CEC Control](https://github.com/PRProd/HA-Firemote/assets/25486599/3d518128-8707-491d-ae1f-c6b2fd8357e4)

Optionally, to access some additional controls, press the back button to return to the settings menu.  From here navigate over to Equipment Control, and select it
![Amazon Fire TV Stick Settings menu](https://github.com/PRProd/HA-Firemote/assets/25486599/b91d7470-d601-4ab0-9835-69ae9e02f9f3)

Use the two menu options here to configure the CEC controls in a way that best fits your situation
![Amazon Fire TV Stick Equipment Control](https://github.com/PRProd/HA-Firemote/assets/25486599/8b42cd31-62a3-4c50-866e-3ddeb1416d56)

<br>
<br>

### Chromecast
From the home screen, navigate over to the gear icon
![Chromecast Select Gear Icon](https://github.com/PRProd/HA-Firemote/assets/25486599/a51eae65-87fc-4df6-9169-aaa34e86f7bd)

When you do, you'll see another menu pop over the top of it. Select the gear icon here. This will open the settings menu.
![Chromecast Open Settings Menu](https://github.com/PRProd/HA-Firemote/assets/25486599/84a13118-7910-4074-8e8b-9f8c861cbd29)

In the settings menu, scroll down until you find the option "Remotes & Accessories", and select it
![Chromecast Remotes and Accessories](https://github.com/PRProd/HA-Firemote/assets/25486599/6ea75ced-ef33-4d4f-a6a3-a6541450e73a)

Next, select "Set up remote buttons"
![Chromecast Set up remote buttons](https://github.com/PRProd/HA-Firemote/assets/25486599/67377127-1eb4-4c91-be92-4cda8489824d)

Inside the blue square, you can see the current configuration of your device.  In the example pictured above, CEC is selected which enables the Firemote to use your Chromecast to send CEC commands to other devices.
<br>
<br>


### NVIDIA Shield
From the home screen, navigate to the gear icon in the upper right hand corner and select it
![NVIDIA Shield Gear Icon](https://github.com/PRProd/HA-Firemote/assets/25486599/d241dbfd-f167-447e-9460-b184ab37fc7b)

Scroll down to Device Preferences, and select it
![NVIDIA Shield Settings Menu](https://github.com/PRProd/HA-Firemote/assets/25486599/ea3cbf44-9a93-4191-9d37-3e5acad71f8a)

In this menu, select Display & Sound
![NVIDIA Shield Device Preferences](https://github.com/PRProd/HA-Firemote/assets/25486599/0c65a017-fd09-48e8-9991-f82a6c7a3503)

Scroll down to find the HDMI-CEC Enable option.  Press the select button to toggle this setting on or off
![NVIDIA Shield HDMI-CEC Enable](https://github.com/PRProd/HA-Firemote/assets/25486599/a8fa38ad-9cee-430e-a500-f3871eeef275)

With this option enabled, CEC can be selected or de-selected for Power Control and Volume Control from this same menu
![NVIDIA Shield CEC options](https://github.com/PRProd/HA-Firemote/assets/25486599/a03a4504-0bf5-4c03-ab1b-93d519b853de)
