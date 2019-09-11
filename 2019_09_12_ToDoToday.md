
### On store
Arduino: [Free](https://assetstore.unity.com/packages/tools/input-management/simpleserialport-53594?price=0-0&q=arduino&orderBy=0) [All](https://assetstore.unity.com/packages/tools/input-management/simpleserialport-53594?q=arduino&orderBy=0)  
Android [Micro Controller for Android](https://assetstore.unity.com/packages/tools/input-management/android-microcontrollers-bluetooth-16467)  

## Android Application
![Img](https://lh3.googleusercontent.com/Mhq_C_8zPLGMQShGLKHNSYIvhqDKRqoJIhhmt1rYqQB3as06f7juVqgF9C68aTwZGRg=w720-h310-rw)
- [Bluetooth Electronics](https://play.google.com/store/apps/details?id=com.keuwl.arduinobluetooth&gl=BE)
- [Arduino to HC06](https://play.google.com/store/apps/details?id=com.giumig.apps.bluetoothserialmonitor&gl=BE) 
- [Bluetooth Terminal](https://play.google.com/store/apps/collection/cluster?clp=ggEUChJibHVldG9vdGggdGVybWluYWw%3D:S:ANO1ljKWTu8&gsr=CheCARQKEmJsdWV0b290aCB0ZXJtaW5hbA%3D%3D:S:ANO1ljIOsmE&gl=BE)

# HC 06
[![Default Alt](https://img.youtube.com/vi/Iyd4gX0AR54/mqdefault.jpg)](https://youtu.be/Iyd4gX0AR54?list=PLFAQMlaJo92K0k4YKAiYOLfknGS2fe_w-)  
https://youtu.be/Iyd4gX0AR54?list=PLFAQMlaJo92K0k4YKAiYOLfknGS2fe_w-

[![Ressitance](https://lh3.googleusercontent.com/roHfSWfJNjhR9YXn40-ifPlvW2fNKKBv4fE1yzN81NKLrgyfLdCzlC_-w3OTPZpWUXzxE8dRW4v1JIZsJukFt4YVewoYmECo3IlIO3HvYRbmpYXlMrFtJU58CTHziNr5h6YK1Pktat5pvO65tDq9uETXZUKw2o7P6ndUXHDZ9bv2gtW6roeco3d4gmvW7o9HPaNeffPZQ7SoMlczEuaAMAe21FSPdCp6CUJuuJd4a7rQaZjNZf_QukF4pc8OpfogHB0EFSySAViJNlGuNKO14jmOpGSw_Fx7L2TdeHqrerrqQPEcj4c3nfSOdfF_0J73KLGMBTMHSKtxiHWFduuAArXj7hJen7T_o1OkAe52lBIWctcVCI5BGLkYan4ghNoXN276y0pwK1NvFoBtu0CYMF0gzhwdF1mjwEwexG6FcIO8JsttK9CZj_pjI-Pxv1S2JqJfeedhtCXb9KaJwbWSHCrJ_L5CKwQ3MjscxuGj6DagxJ24A8_iHZ1ja6Xnfib0vOLxj3_50VWy6sIBYUAM-t5aj6_y3cJqCzdPZi75x957XnOvT0gTBU5_RcDpay0iychr1t9m1ONepHrVSQjaKwSW7ECZ68p7V8HbUjD8plp697or_bgsgAqHHKP-RV2Tr4npusFssGxS0CyT1HwstudgWC_m8df8AQx3RGlgz5wtaGaUI_V5YkjpTZxwOQMYS4ihNpyWjFGODP9_-SMUn8SiwQEXVnrxUbO2hQ9JW-Mwo37J=w1081-h608-no)](https://photos.google.com/share/AF1QipNB0LWtPjp6X9IJ3oJTQ52dRa-JrSvJwhaFPM02sZgnj16u373Rvuo44LJko5N8uQ?key=WVhGWkhJd3BxMWNwSG1kdjA3Uy1GaHJSaFZBakN3)
- [XMas Firework](https://photos.google.com/share/AF1QipNB0LWtPjp6X9IJ3oJTQ52dRa-JrSvJwhaFPM02sZgnj16u373Rvuo44LJko5N8uQ?key=WVhGWkhJd3BxMWNwSG1kdjA3Uy1GaHJSaFZBakN3)
- [HC 06 January](https://photos.google.com/share/AF1QipND-TI6QWSyT1ms4u_m57-HECp4uUWKc3AKZaZZe7I4YQmz7jcSALD0W40rt8SMog?key=MXRCZ2dUa0VEdWU5bnRnd0UtZmdnOUNxeDF2dW1R)


``` c
/*
 * Bluetooth HC-06 (SLAVE) control from your Android phone RSB May 2016
 */
#include "Arduino.h"
#include <SoftwareSerial.h>

// Instantiate our BT object. First value is RX pin, second value TX pin
// NOTE: do NOT connect the RX directly to the Arduino unless you are using a
// 3.3v board. In all other cases connect pin 4 to a 1K2 / 2K2 resistor divider
/*
 * ---- pin 6-----> |----1K2----| to HC06 RX |----2K2----| -----> GND
 *
 * See my video at www.youtube.com/c/RalphBacon for more details.
 */
 SoftwareSerial BTserial(4, 6); // RX , TX

// Our output indicator (could drive an opto-isolated relay)
byte LEDpin = 8;

// -----------------------------------------------------------------------------------
// SET UP   SET UP   SET UP   SET UP   SET UP   SET UP   SET UP   SET UP   SET UP
// -----------------------------------------------------------------------------------
void setup() {

  // LED output pin
  pinMode(LEDpin, OUTPUT);

  // Serial Windows stuff
  Serial.begin(9600);
  Serial.println("Set up complete");

  // Set baud rate of HC-06 that you set up using the FTDI USB-to-Serial module
  BTserial.begin(9600);
}

// -----------------------------------------------------------------------------------
// MAIN LOOP     MAIN LOOP     MAIN LOOP     MAIN LOOP     MAIN LOOP     MAIN LOOP
// -----------------------------------------------------------------------------------
void loop() {

  // If the HC-06 has some data (single char) for us, get it
  if (BTserial.available() > 0) {

    // Get the char
    char data = (char) BTserial.read();

    // Depending on value turn LED ON or OFF (or error message)
    switch (data) {

    case '1':
      Serial.println("ON");
      digitalWrite(LEDpin, HIGH);
      BTserial.write("ON");
      break;

    case '0':
      Serial.println("OFF");
      digitalWrite(LEDpin, LOW);
      BTserial.write("OFF");
      break;

    default:
      Serial.print("NOT RECOGNISED: ");
      Serial.println(data);
      BTserial.print("Error!");
    }
  }
}
```
// [How to set the resistance ? Y>](https://youtu.be/Iyd4gX0AR54?list=PLFAQMlaJo92K0k4YKAiYOLfknGS2fe_w-&t=120)  


## Easy plug-in for Unity
[![Plugin](https://assetstorev1-prd-cdn.unity3d.com/key-image/bd47cae5-1492-4c93-a23c-11e3132ac9f0.jpg)](https://assetstore.unity.com/packages/tools/input-management/android-microcontrollers-bluetooth-16467)
https://assetstore.unity.com/packages/tools/input-management/android-microcontrollers-bluetooth-16467    
[Hey Mon Ami !](https://we.tl/t-OIkPXJQrPL)   

_Example:_
``` cs
using UnityEngine;
using System.Collections;
using UnityEngine.UI;

using TechTweaking.Bluetooth;

public class BasicDemo : MonoBehaviour {

	private  BluetoothDevice device;
	public Text statusText;
	// Use this for initialization
	void Awake () {
		BluetoothAdapter.enableBluetooth();//Force Enabling Bluetooth
		device = new BluetoothDevice();
		device.Name = "HC-06";
		//device.MacAddress = "XX:XX:XX:XX:XX:XX";
		}
	public void Connect() {
		statusText.text = "Status : ...";
		device.connect();

	}
	public void Disconnect() {
		device.close();
	}

    public void SendOn()
    {
        if (device != null)
        {
            device.send(System.Text.Encoding.ASCII.GetBytes("1\n"));
        }
    }
    public void SendOff()
    {
        if (device != null)
        {
            device.send(System.Text.Encoding.ASCII.GetBytes("0\n"));
        }
    }
    /* Please note that this way of reading is only used in this demo. All other demos use Coroutines(Unity offers many tutorials on Coroutines).
	 * Just to make things simple
	 */
    void Update() {
		if (device.IsReading) {

			byte [] msg = device.read ();


			if (msg != null ) {
				string content = System.Text.ASCIIEncoding.ASCII.GetString (msg);

				statusText.text = "MSG : " + content;

			} 
		}
	}
}

```

--------------------
## Forgot
[Info](https://www.devonbuy.com/checking-battery-voltage-levels/) | Good | Middle | Bad
:- | :-: | :-: | -:
 AA/AAA |  1.35+ |  1.2-1.3 |  1-1.2
 9V | 9  |  7.2 |  5.4
 12V |  10 |  9.6 |  7.2
 _Use 150 Ohm resitor to check the battery_
_Death =60% Weak 80%_

-----------------------------------
(Reminder: Don't use versioning control, Git or alternative, is a professional fault.  
And you need to be crazy or stupid to not use it... With all my respect ;) )