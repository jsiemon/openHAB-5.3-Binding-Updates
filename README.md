# openHAB-5.3-Binding-Updates
openHAB 3.x Bindings ported to openHAB 5.3.  ISY/Insteon  and Panasonic Viera Bindings

Panasonic TV
# Panasonic TV Binding

This binding is provided on As-Is" basis.  No on-going maintenance or support is offered, although future updates may be provided.
This binding is a fork of the OH 3.1 panasonictv binding 3.0.0.202010250307 provided by J-N-K (Jan N. Klug) and is intended to run on OH 5.3M5 and later.

This binding integrates the [Panasonic TV's](http://www.panasonic.com).

## Supported Things

Most Panasonic Plasma Viera TV models should be supported.  Other more recent Panasonic TV models may also work.
Panasonic TVs do not support full UPnP standard functionalities
Volume and Mute status are updated in real time
Most of the control is provided by sending NRC Key Codes to RemoteControl API.  (see NRC Key Codes below for a complete list)

Source Name (read only) is updated when a Key Code to change the source is sent to tv, otherwise it is Undefined


Tested TV models:

| Model         | State   | Notes                                                                                |
|---------------|---------|--------------------------------------------------------------------------------------|
| Viera VT60      | OK      | Initial contribution is done by this model                                           |
                                         

## Discovery

The TV's are discovered through the UPnP protocol in the local network and all devices are put in the Inbox.
UPnP must be enabled in the TV and the UPnP Control Binding must be installed and active in OH.  For some models use the "Network -> TV Remote App Settings -> TV Remote: ON". This may be different on other models or not required at all as it is the default state.  
Optional: "Network Standby: ON" and "Powered On by Apps: ON" can be set to enable power on via the binding. This is only available on some models.  
Some/Most Models require a WOL for the TV to turn ON.  The Network Binding must be installed in OH and a Network Thing created for the TV. (see the rule examples)
Turning the TV OFF can be accomplished using "NRC_POWER-ONOFF" keyCode.  (see the rule examples)

## Binding Configuration

The binding does not require any special configuration.

## Thing Configuration

The Panasonic TV Thing must be created manually using a .things text file.
The Panasonic TV Thing requires the UPnP UDN of the RemoteController and MediaRenderer as a configuration value in order for the binding to know how to access it. 
Panasonic TV publish several UPnP devices and the manufacturer and service names are used to recognize those UPnP devices.
To discover the UPnP UDN of the RemoteController and MediaRenderer of the TV, install the UPnP Control Binding from openHAB Addon Store.
Insure the TV is ON.  Check the OH Inbox to see if the TV was auto-Discovered by the UNPNP Control Binding.  If not then go to Things -> Add(+) -> UPnP Control and select SCAN. Check the Inbox for the Discovered TV.
The Inbox should have the TV and the UUID should look something like upnpcontrol:upnprenderer:4D454930-0200-1000-8001-A813742A3472.
The number designation is what is needed for the remoteControllerUdn and mediaRendererUdn to create the panasonictv Thing as shown below in the example.

Additionally, a refresh interval can be configured in milliseconds to specify how often TV resources are polled.

E.g.

```
Thing panasonictv:tv:livingroom [ remoteControllerUdn="4D454930-0200-1000-8001-A813742A3472", mediaRendererUdn="4D454930-0100-1000-8001-A813742A3472", refreshInterval=1000 ]
```

## Channels

TVs support the following channels:

| Channel Type ID  | Item Type | Description                                                                                             |
|------------------|-----------|---------------------------------------------------------------------------------------------------------|
| volume           | Dimmer    | Volume level of the TV.                                                                                 |
| mute             | Switch    | Mute state of the TV.                                                                                                                  |
| sourceName       | String    | Name of the current source. Readonly, updated blindly when keyCode to change input is sent                                                                          |                                                                              |
| keyCode          | String    | The key code channel emulates the infrared remote controller and allows to send virtual button presses. |

E.g.

```
Dimmer  TV_Volume   { channel="panasonictv:tv:livingroom:volume" }
Switch  TV_Mute     { channel="panasonictv:tv:livingroom:mute" }
String  TV_KeyCode  { channel="panasonictv:tv:livingroom:keyCode" }
```

## Rules
Here are some basic rule examples.  They can likely be improved upon, but they work as shown.

rule "Display - vPannyPwrProxy changed to ON"
when
    Item vPannyPwrProxy changed to ON
then
    val actions = getActions("network", "network:pingdevice:1909d7575f") //Uses Network Binding
    actions.sendWakeOnLanPacketViaMac() //Uses Network Binding
end

rule "Display - vPannyPwrProxy changed to OFF"
when
    Item vPannyPwrProxy changed to OFF 
then
    vPanasonicTV_KeyCode.sendCommand("NRC_POWER-ONOFF")        
end

rule "Display - vPannyOnline status changed"
when
    Item vPannyOnline changed 
then
    
	if (vPannyOnline.state==ON) {
		vPannyPwrProxy.postUpdate(ON)
    }
    else if (vPannyOnline.state==OFF) {
    	vPannyPwrProxy.postUpdate(OFF)
    }
end

rule "Display -  PannyTV status changed"  //Uses Network Binding to Check ONLINE Status of Panny and sets ON/OFF accordingly
    when
	    Thing "panasonictv:tv:4D454930-0200-1000-8001-A813742A3472" changed
         or System started // <------------------
    then
        var thingStatusInfo = getThingStatusInfo("panasonictv:tv:4D454930-0200-1000-8001-A813742A3472")
        if ((thingStatusInfo !== null) && (thingStatusInfo.getStatus().toString() == "ONLINE")) {
            vPannyPwrProxy.postUpdate(ON)
        }
        else {
            vPannyPwrProxy.postUpdate(OFF)	
        }
end


rule "Display - Panny TV - AV Source Selector"
when
	Item vPannyAVInput received update 
then 
	switch vPannyAVInput.state.toString {
		case "0" : {
			vPanasonicTV_KeyCode.sendCommand("NRC_HDMI1-ONOFF")
            vPannyAVInput.postUpdate('HDMI1')	
		}
		case "1" : {
            vPanasonicTV_KeyCode.sendCommand("NRC_HDMI2-ONOFF")
            vPannyAVInput.postUpdate('HDMI2')	
		}
        case "2" : {
            vPanasonicTV_KeyCode.sendCommand("NRC_HDMI3-ONOFF")
            vPannyAVInput.postUpdate('HDMI3')	
		}
        case "3" : {
            vPanasonicTV_KeyCode.sendCommand("NRC_VIDEO1-ONOFF")
            vPannyAVInput.postUpdate('VIDEO1')	
		}       
	}
	
end

## NRC KeyCodes  (Network Remote Control)

Power & Input Commands

• NRC_POWER-ONOFF: Power toggle (note: most Viera plasma sets drop network connectivity when off and do not support Wake-on-LAN, so this typically only powers the TV off).
• NRC_CHG_INPUT-ONOFF: Cycle AV/input source.
• NRC_TV-ONOFF: Switch to TV tuner.
• NRC_HDMI1-ONOFF, NRC_HDMI2-ONOFF, NRC_HDMI3-ONOFF, NRC_HDMI4-ONOFF: Direct discrete HDMI input selection.
• NRC_SD_CARD-ONOFF: SD card slot.

Volume & Channel Commands

• NRC_VOLUP-ONOFF / NRC_VOLDOWN-ONOFF: Volume up / down (can also be sent with -ON and -OFF suffixes to simulate holding a button down and releasing it).
• NRC_MUTE-ONOFF: Mute toggle.
• NRC_CH_UP-ONOFF / NRC_CH_DOWN-ONOFF: Channel up / down.
• NRC_R_TUNE-ONOFF: Previous/last channel.
• NRC_D0-ONOFF through NRC_D9-ONOFF: Number keys 0–9.

Navigation & Menus

• NRC_UP-ONOFF, NRC_DOWN-ONOFF, NRC_LEFT-ONOFF, NRC_RIGHT-ONOFF: D-pad navigation.
• NRC_ENTER-ONOFF: Select / OK.
• NRC_RETURN-ONOFF: Back / Return.
• NRC_CANCEL-ONOFF: Exit.
• NRC_MENU-ONOFF: Main menu.
• NRC_HOME-ONOFF: Home screen.
• NRC_SUBMENU-ONOFF / NRC_VTOOLS-ONOFF: Option / Viera Tools menu.
• NRC_INFO-ONOFF: Info banner.
• NRC_EPG-ONOFF / NRC_GUIDE-ONOFF: Program guide / e-Help.
• NRC_DISP_MODE-ONOFF: Aspect ratio / display mode.
• NRC_3D-ONOFF: 3D toggle (on 3D-capable plasma models).

Smart Apps & Viera Link

• NRC_INTERNET-ONOFF: Viera Connect / Smart Viera.
• NRC_APPS-ONOFF / NRC_MYAPP-ONOFF: Apps menu / My App shortcut.
• NRC_NETFLIX-ONOFF: Netflix direct launch (model-dependent).
• NRC_VIERA_LINK-ONOFF: Viera Link (HDMI-CEC menu).

Media Playback & Color Keys

• NRC_PLAY-ONOFF, NRC_PAUSE-ONOFF, NRC_STOP-ONOFF, NRC_REC-ONOFF
• NRC_REW-ONOFF, NRC_FF-ONOFF, NRC_SKIP_PREV-ONOFF, NRC_SKIP_NEXT-ONOFF
• NRC_RED-ONOFF, NRC_GREEN-ONOFF, NRC_YELLOW-ONOFF, NRC_BLUE-ONOFF
• NRC_TEXT-ONOFF, NRC_STTL-ONOFF, NRC_INDEX-ONOFF, NRC_HOLD-ONOFF: Teletext and subtitles.
