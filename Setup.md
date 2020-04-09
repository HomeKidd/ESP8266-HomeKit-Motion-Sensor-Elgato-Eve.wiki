# Wi-Fi Setup
[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>
You must configure wifi network before adding the accessory to HomeKit. To configure Wi-Fi settings, device generates its own Wi-Fi in AP mode. You must connect to it in order to setup your Wi-Fi network.  <br/>  <br/>  Simply take your iOS device, go to Setting -> Wi-Fi, and search for an SSID called **`HomeKid-`** followed by the module's MAC address and connect to it. For security reasons the AP is **password protected**!  <br/>  <br/> 
### Default AP password: _`12345678`_ 
 <br/>   Wait a few seconds until a web appears showing you all Wi-Fi networks that the device has found. Select yours, and enter password then click the **_Join button_**! The module will try to connect the selected Wi-Fi network, this will take a couple of seconds.  <br/>

_**Note:** If the given password is wrong, you can Reset the Wi-fi settings by holding the Reset button for 10sec_
 <br/> 
<br/>
<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Dehumidifier/raw/master/images/XS-SpaceGray-P-2.PNG" width="350"> <br/> 

# HomeKit Setup

<br/>
In your iOS device, open Home App and follow normal steps to add a new accessory.<br/> Pairing setup takes about 30 seconds.<br/>

<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Motion-Sensor-Elgato-Eve/raw/master/images/homekid_motion.png" width="350"/> </br></br>

<br/><br/>
Default  HomeKit code is `118-03-193`.
<br/>
<br/>
Also You can scan this HomeKit QR code:

<br/>
<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Motion-Sensor-Elgato-Eve/raw/master/images/motion_qrcode.png" width="250"> <br/>

<br/>

_**Note:** If pairing fails, you can unpower your device, repower it, and start HomeKit setup again (Wifi settings keep configured)_
 <br/> 

# Duration
The sensor works the same as an original [Elgato EVE Motion](https://www.evehome.com/en/eve-motion).</br>
Duration can be set from 5 seconds to 15 hours (!!!) within the Eve app. When motion detected, the sensor will indicate "Motion Detected" until the set Duration value!

# Sensitivity 
The original Eve Motion's sensitivity can be set from the Eve app in three levels: Low, Medium, High. This is not just a software function, also hardware! **It doesn't work at the moment because hardware issues!**

# LED on Motion, Only in Dark
The sensor works the same as an original [Elgato EVE Motion](https://www.evehome.com/en/eve-motion).</br>
LED on Motion can be turned on/off within the Eve app. When motion detected, the built-in LED will turn on until HomeKit displays "Motion Detected", when theres no motion, it will turn off!

Turn on Only in Dark setting will only trigger the motion sensor when it is in dark environment! This feature is perfect for night automations, eg.: turning on lights only at night! Also keep in mind that Only in Dark setting require hardware modifications _(LDR sensor)_ and its currently **not** implemented yet!

**Currently these features are not 100% ready, because i'm struggling with HomeKit Data type and Eve protocol!**


For more settings please download [Elgato EVE app](https://itunes.apple.com/app/elgato-eve/id917695792)!</br>

<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Motion-Sensor-Elgato-Eve/raw/master/images/homekid_motion_settings.PNG" width="650"/> </br></br>

# Reset

### Resetting device to factory defaults <br/> 
The code has a Reset function in case of something goes wrong. Wait about 5 seconds to allow device to boot completely, and then **long press the button for at least 10sec!** <br/>

 <br/><br/>
All configured settings has been removed and device is restarting. This removes HomeKit and Wi-Fi settings, and your device will go to Access Point mode next time in order to reconfigure Wi-Fi.



### Reconnecting to Wifi network <br/>

If wifi network becomes unreachable, device will keep searching Wi-Fi automatically until it can connect again when Wi-Fi becomes available.


 <br/> <br/>
`If your ESP8266 module doesn't have physical button attached, you can use jumper wires to connect GPIO0 and GND for 10 seconds.`
<br/>
<br/>

_**Note:** Resetting the accessory **may not** remove it from the Home app, you need to do it manually after resetting!_
 <br/> 
<br/>

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)