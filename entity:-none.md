Firemote version [v3.4.0](https://github.com/PRProd/HA-Firemote/releases/tag/v3.4.0) introduced a new *bring your own device* feature to allow more savvy Home Assistant users control anything they own.  

This addition was requested by a Firemote user in [Feature Request #305](https://github.com/PRProd/HA-Firemote/issues/305)

<br>

```YAML
entity: none
```
![image](https://github.com/PRProd/HA-Firemote/assets/25486599/89d07932-78cd-422e-932f-872bb547d612)
<br>
<br>

## What does it do?
When you select "none" as your device type, you gain the ability to use any of the Firemote remotes look and feel without having to actually have that specific type of device added to your Home Assistant setup.
<br>
<br>

## What is the use case?
For users of the [Broadlink integration](https://www.home-assistant.io/integrations/broadlink/#remote) or any type of IR blasters, this option provides a way to control any "non-smart" or "not yet supported through the Firemote card" types of devices to be controlled.<br><br>
(If you want your not yet supported media device added to the core of Firemote, make your request known [here](https://github.com/PRProd/HA-Firemote/discussions/41))
<br>
<br>

## How do I use it?

### Build your card
After selecting the **None / Other** option in the **Device Family** menu of the UI, or using ``entity: none`` in the YAML config, many of the menu options that are normally present will disappear.

![image](https://github.com/PRProd/HA-Firemote/assets/25486599/7fbba629-b47c-4514-9808-333de3ccea17)

This is intentional since our goal is to control something that is not currently supported by Firemote.  We will be configuring what the buttons do through YAML.<br>

Feel free to change any options at this point in the process to configure the look and feel of the kind of card you would like to use.  For the purposes of this article, this is how I've configured mine:

![image](https://github.com/PRProd/HA-Firemote/assets/25486599/d50661fe-710f-44da-a11d-5cbe0baba4c8)
```yaml
type: custom:firemote-card
entity: none
device_family: none
device_type: other
compatibility_mode: default
defaultRemoteStyle_override: AL2
scale: '56'
app_launcher_relative_size: 0
hide_button_group_frame: true
useCustomSkin: true
skin: '#4680af'
dpad_style: apple-tv-black
visible_name_text: 🔥 Firemote 🔥
name_position: top
visible_name_text_color: '#4d0000'
```
<br>

### Program your buttons
After saving your new card with the look that you want it to have, we will need to use [Button Overrides](https://github.com/PRProd/HA-Firemote?tab=readme-ov-file#button-overrides) to assign an action for each of the buttons on our Firemote card, and/or [Launcher Button Customizations](https://github.com/PRProd/HA-Firemote?tab=readme-ov-file#launcher-button-customizations) to add additional buttons as well.  It is important that you read the documentation and understand how overrides and customizations work before continuing.


https://github.com/PRProd/HA-Firemote/assets/25486599/95b375de-5cd6-4b44-9bc4-227b8218c9c1

