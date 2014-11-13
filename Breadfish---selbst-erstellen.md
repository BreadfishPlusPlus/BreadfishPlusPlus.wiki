### [node.js](http://nodejs.org/) und [Grunt](http://gruntjs.com/) installieren
Wie das geht steht auf den jeweiligen Seiten.

### Lokale Kopie erstellen
Führe
```bash
$ git clone https://github.com/BreadfishPlusPlus/BreadfishPlusPlus.git
```
aus, um eine Lokale Kopie zu erhalten, und
```bash
$ npm install
```
um alle Abhängigkeiten zu installieren.

### Build erstellen
Per
```bash
$ grunt build
```
wird das fertige Skript,`breadfishplusplus.js`, im Verzeichnis `/out/static/` erstellt.

Der Build-Task wird automatisch den Verzeichnis `/.tmp/` Erstellen, indem die generierten Dateien sind.

Der Verzeichnis `/out/static/` wird auch automatisch erstellt, dort befindet sich das fertige Skript, `breadfishplusplus.js`.

### DEV-Build erstellen
Per
```bash
$ grunt build-dev
```
wird ein DEV-Build erstellt. Der unterschied zum normalen Build-Task ist, dass das Skript nicht minifiziert wird, und dadurch einfacher zu debuggen ist.
Auch wird, im gegensatz zum normalen Build-Task, der Verzeichnis `/.tmp/` nicht nach dem erstellen geleert.

### Kontinuierliche Builds
Per
```bash
$ grunt
```
wird der Watch-Task gestartet. Dadurch wird, sobald eine Datei in `/src/` verändert wird, automatisch der Dev-Build-Task ausgeführt. Dadurch muss man nicht nach jeder Änderung einen Befehl eingeben um das Skript zu erstellen.

Zudem startet der Watch-Task einen Webserver im Verzeichnis `/out/static/`, wodurch das Skript per `http://127.0.0.1:8080/breadfishplusplus.js` erreichbar ist. Diese URL kann man dann in einem Extra Userscript (siehe [Dev-userscript](Dev-userscript)) nutzen um die Änderungen direkt zu testen.