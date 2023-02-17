_English_
## How to use it?

The EEC IV Reader is powered by the supply voltage from the OBD Connector. If you plug it in and start the ignition, it should power up. You have to start the ignition, otherwise the ECU won't answer the EEC IV Reader.

It has two modes:
* Fault Code
* KOEO Test

### Fault Code

To read the Fault Code, just select the Fault Code Mode. It takes a few seconds the establish a connection to the ECU. After this, it will display one Fault Code. Unfortunately it can currently only read one Fault Code. The Fault Code can be translated with table [Fault Codes](https://github.com/flxkrmr/eec-iv-reader-arduino/wiki/Fault-Codes) Keep in mind that all codes are deleted if the ECU is disconnected from the battery, so there is no need to delete Fault Codes like in newer cars.

### KOEO Test

See Video for warning: https://youtu.be/m5kF-eRLG9o?t=203

The KOEO test takes a bit longer to execute. You will recognize some sounds from the car, because it will test some devices and sensors. After execution it will display up to 12 Fault Codes. These can also be translated with table [Fault Codes](https://github.com/flxkrmr/eec-iv-reader-arduino/wiki/Fault-Codes).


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