Für die Umsetzung der Smile-Workshops in Ardublockly wurden eigene Blöcke erstellt: 
- Steuerung von RGB-LEDs mit der [FastLED Library](https://github.com/FastLED/FastLED)
- Darstellung von Informationen auf dem Wemos OLED 0.66 Shield
- Verbindung zum WLAN mittels [WiFiManager](https://github.com/tzapu/WiFiManager)

WTF Block?!? Drei Dateien: 
1. /blockly/blocks/arduino/YOURFILENAME.js
2. /blockly/generators/arduino/YOURFILENAME.js
3. /ardublockly/ardublockly_toolbox

Für dynamische Texte innerhalb der Bausteine
1. /blockly/msg/json/en_ardublockly.json
2. run /blockly/build.py

