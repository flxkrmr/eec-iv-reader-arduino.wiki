_English_
## How to use it?

The EEC IV Reader is powered by the supply voltage from the OBD Connector. If you plug it in and start the ignition, it should power up. You have to start the ignition, otherwise the ECU won't answer the EEC IV Reader.

It has two modes:
* Fault Code
* KOEO/KOER Test

### Fault Code

To read the Fault Code, just select the Fault Code Mode. It takes a few seconds the establish a connection to the ECU. After this, it will display one Fault Code. Unfortunately it can currently only read one Fault Code. The Fault Code can be translated with table [Fault Codes](https://github.com/flxkrmr/eec-iv-reader-arduino/wiki/Fault-Codes) Keep in mind that all codes are deleted if the ECU is disconnected from the battery, so there is no need to delete Fault Codes like in newer cars.

### KOEO/KOER Test

Before you start the test, please make sure following conditions are met:
* The car is not moving
* Transmission must be in PARK or NEUTRAL
* Parking Break is on

KOEO (Key on engine off) means your ignition is on, but the engine is not running and KOER (Key on engine running) means your engine is running. You can use the same mode for both types of test, because the EEC IV Reader sends the same request to the ECU. The ECU decides which test to run, depending on the engine running or not.

The KOEO Test takes a bit longer to execute than reading the Fault Codes. You will recognize some sounds from the car, because it will test some devices and sensors. After execution it will display up to 12 Fault Codes. These can also be translated with the table [Fault Codes](https://github.com/flxkrmr/eec-iv-reader-arduino/wiki/Fault-Codes).

The KOER Test takes longer than the KOEO test. It is advised, that the engine is at normal operating temperature, when running the test. When the engine is running, start the test. The engine will rev up to about 1000 rpm. When it revs down again, do the following things:
* Press and release the break pedal
* Turn the steering wheel 
* Press and release the gas pedal. The engine should be running for about 5000 rpm for a short moment

Then wait until the test is done. If you made something wrong, the ECU will tell it. Error code 538 means, there was something wrong in the operating steps. Errors that can happen are:
* Code 521: Steering wheel was not turned
* Code 411: rpm was too low
* Code 412: rpm was too high


***

_Deutsch_
## Wie man es verwendet?

Der EEC IV Reader nutzt die Versorgungsspannung des Autos aus dem OBD-Stecker. Wenn der Stecker verbunden  und die Zündung eingeschaltet ist, sollte sich der EEC IV Reader einschalten. Die Zündung muss eingeschaltet sein, da sonst die ECU nicht mit dem EEC IV Reader kommuniziert. 

Es gibt zwei Modi:
* Fault Code
* KOEO Test

### Fault Code (Fehler Codes)

Um Fehler Codes auszulesen muss der Fault Code Mode gewählt werden. Es dauert ein paar Sekunden um eine Verbindung zur ECU aufzubauen. Danach wird auf dem Display ein Fehlercode angezeigt. Zur Zeit kann leider nur ein Fehler Code ausgelesen werden. Dieser Fehler Code kann mit der Tabelle [Fault Codes](https://github.com/flxkrmr/eec-iv-reader-arduino/wiki/Fault-Codes) übersetzt werden. Es ist zu beachten, dass alle Fehler Codes gelöscht werden, wenn die ECU von der Batterie getrennt wird. Darum ist es nicht nötig, Fehler Codes zu löschen, wie bei neueren Autos

### KOEO Test

Der KOEO Test dauert ein bisschen länger. Das Auto wird währenddessen ein paar Geräusche machen, da es verschiedene Komponenten und Sensoren testet. Nach der Ausführung werden bis zu 12 Fehler Codes angezeigt. Diese können auch mit der Tabelle [Fault Codes](https://github.com/flxkrmr/eec-iv-reader-arduino/wiki/Fault-Codes) übersetzt werden.