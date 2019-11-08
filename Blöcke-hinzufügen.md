# Neue Blöcke erstellen
Neue Blöcke zu erstellen ist in drei Schritte unterteilt:

* **Blöcke definieren:** Definiert die Form, Verbindungen, Felder, etc. des neuen Blocks
* **Codegenerator anlegen:** Generiert den Arduino-Code für den neuen Block
* **Blöcke einbinden:** Einbinden des Blocks in die Ardublockly-Toolbox


##  Blöcke definieren

Das Aussehen der Blöcke wird in in **JavaScript** definiert. Entsprechende Dateien befinden sich im Verzeichnis `/blockly/blocks/arduino/`. Für die SMILE-Blöcke wurde eine Datei [smile.js](https://github.com/NickArndt/ardublockly_smile/blob/master/blockly/blocks/arduino/smile.js) angelegt.

Ein Großteil des Codes kann mit Hilfe der [BlocklyDuino: Block Factory](http://blocklyduino.github.io/BlocklyDuinoFactory/) generiert werden. <br/>Ein Blick in die [offizielle Blockly Documentation](https://developers.google.com/blockly/guides/create-custom-blocks/define-blocks) ist dennoch empfehlenswert.

Über die Blockly-Farben hinaus kann mit Hilfe von `this.setColour("#e75b21");` ein beliebiger RGB-Hexwert jedem Block einzeln oder als globale Variable am Anfang der Datei zugewiesen werden.

Alternative Block Factory: [Link](https://technologiescollege.github.io/Blockly-at-rduino/tools/factory/block_factory.html)

## Codegenerator erstellen

Auch der Arduino-Codegenerator ist in **JavaScript** definiert. Die entsprechenden Dateien finden sich im Verzeichnis `/blockly/generators/arduino`. Für die SMILE-Blöcke wurde ebenfalls eine Datei [smile.js](https://github.com/NickArndt/ardublockly_smile/blob/master/blockly/generators/arduino/smile.js) angelegt.

Auch hier kann ein Teil des Codes, wie die Definition von benötigten Variablen, mit Hilfe der [BlocklyDuino: Block Factory](http://blocklyduino.github.io/BlocklyDuinoFactory/) generiert werden. Der generierte Code kann, wie bei einem Arduino Sketch, unterschiedlichen Bereichen hinzugefügt werden:

- `Blockly.Arduino.includes_[] = 'your_code_here';` bindet Bibliotheken ein
- `Blockly.Arduino.definitions_[] = 'your_code_here';` definiert globale Variablen
- `Blockly.Arduino.userFunctions_[] = 'your_code_here';` definiert eigene Funkionen
- `Blockly.Arduino.setups_[] = 'your_code_here';`fügt Code der Setup()-Funktion hinzu
- `var code = 'your_code_here';` fügt Code der Loop()-Funktion hinzu

Weite Möglichkeiten sind unter `/blockly/generators/` in der Datei [arduino.js](https://github.com/NickArndt/ardublockly_smile/blob/f3c1aaf6ccdce292880cd37c4432bcc5511e4ee7/blockly/generators/arduino.js#L91) ab Zeile 91 definiert.

## Blöcke einbinden

Zum Einbinden der Blöcke müssen diese in der Toolbox `ardublockly/ardublockly_toolbox.js` hinzugefügt werden.

Mit `'<category id="UNIQUE_NAME" name="DISPLAYED_NAME">'` und `'</category>' +` kann bei Bedarf eine neue Kategorie der Toolbox hinzugefügt werden. Mit `'<block type="NAME_BLOCK">' +`und`'</block>`können nun die Blöcke eingebunden werden. 

Sollen diese bereits Zahlenblöcke beinhalten müssen diese auch hier angelegt werden:
```
'<value name="NUM">' +
'  <block type="math_number">' +
'    <field name="NUM">0</field>' +
'  </block>' +
'</value>' +`
```
