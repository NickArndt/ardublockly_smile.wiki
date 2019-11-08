# Blöcke in unterschiedliche Sprachen übersetzen
Die durch die Block Factory erstellten eigenen Blöcke haben zunächst nur statische Texte. Zur Darstellung in mehre Sprachen müssen folgende Änderungen vorgenommen werden.

## Blockdefinitionen anpassen
In dem im Verzeichnis `/blockly/blocks/arduino/` befindlichen JavaScript-Dateien werden die statischen Texte durch Variablen ersetzt:
```
Blockly.Blocks['smile_led_init'] = {
  init: function() {
    this.appendDummyInput()
        .appendField("Verbinde");
```
```
Blockly.Blocks['smile_led_init'] = {
  init: function() {
    this.appendDummyInput()
        .appendField(Blockly.Msg.SMILE_LED_INIT_INIT);
```

## Sprachdateien erweitern
Anschließend können die Sprachdateien im Ordner `/blockly/msg/json/`um entsprechende Einträge erweitert werden:

[de_ardublockly.json](https://github.com/NickArndt/ardublockly_smile/blob/master/blockly/msg/json/de_ardublockly.json) (Deutsch):

`"SMILE_LED_INIT_INIT": "Verbinde",`

[en_ardublockly.json](https://github.com/NickArndt/ardublockly_smile/blob/master/blockly/msg/json/en_ardublockly.json) (Englisch):

`"SMILE_LED_INIT_INIT": "Connect",`

## Änderungen übernehmen
Mit dem abschließenden Aufruf des Scripts `/blockly/build.py` werden die Änderungen aus den .json-Dateien übernommen.