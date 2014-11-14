Breadfish++ besteht aus vielen kleinen Modulen, jedes einzelne sollte nach möglichkeit nur eine Aufgabe haben.

Module werden im Verzeichniss `/src/modules/` abgelegt. Der Name ist theoretisch egal, sollte aber wenn möglich so gehalten werden wie die anderen. Das machts einfach übersichtlicher.


### Beispiel
```js
//andere Module, auf die dieses Modul zurückgreift. Pfadangaben sind relativ zur Datei.
var $           = require('lib/jquery');
var storage     = require('../storage');
var utils       = require('../utils');
var register    = require("../settings").register;

//Plugin registrieren, damits in den Optionen angezeigt wird und Standard werte für die Option angelegt werden.
register({
    //Unter diesem Namen wird die Option gespeichert. Am besten so nennen wie die Datei.
    'key': 'option.boards.filter.statistics.enabled',

    //Der Name, der in den Optionen angezeigt wird.
    'name': 'Statistik',

    //Unter welchem Tab die Option zu finden ist. Wenn kein tab mit dem Namen existiert wird automatisch ein neuer erstellt.
    'tab': 'Einstellungen',

    //Selbste spiel wie beim Tab, nur eben der Subtab.
    'subtab': 'Forenübersicht',

    //In welche Kategorie (`<fieldset>`) die Option soll.
    'category': 'Filter',

    //Typ der Option. Mögliche werte sind toggle, range oder keyboard.
    'type': 'toggle',

    //Standardwert der Option. Wird gesetzt wenn das Modul das erste mal geladen wird.
    'default': false,

    //Beschreibung der Option.
    'description': 'Entfernt die Infobox auf der Startseite, die die Forenstatistik anzeigt.'
});

//Es wird überprüft ob die option aktiviert ist. storage.get nimmt als ersten paramter den key, und als zweiten einen Standardwert.
//Per utils.isTemplate('tplIndex') wird überprüft, ob wir uns gerade auf der Startseite befinden. Das jeweilige Template findet man als id des body-tags auf der jeweiligen Seite.
if (storage.get('option.boards.filter.statistics.enabled', false) && utils.isTemplate('tplIndex')) {
    //Benutzer hat die option aktiviert und wir befinden uns auf der Startseite, also weg mit der Statistik.
    $('.infoBoxStatistics').remove();
}
```

### HTML Templates
Einfach eine Datei, z.b. `test.html` im Verzeichnis `/src/templates/` erstellen. Grunt wird diese automatisch als Underscore-Templates hinzufügen. 

Darauf zugreifen kann man wie folgt. Ein Beispiel:

**meinTemplate.html**
```html
<div id="example">Mein Name ist <%= name %></div>
```
**meinScript.js**
```javascript
var compiled = require('templates').meinTemplate({
    "name": "Hase"
});
console.log(compiled);
```
**Ausgabe:**
```html
<div id="example">Mein Name ist Beispiel</div>
```

### LESS/CSS Nutzen
Einfach eine LESS-Datei im Verzeichniss `/src/styles/` erstellen. Durch den Aufruf von
```javascript
require('./../styles/meineDatei.less');
```
Wird diese dann automatisch dem Header hinzugefügt. Bitte beachten das der Pfad immer relativ zum Script sein muss, in dem sie angegeben wird.