### [node.js](http://nodejs.org/) installieren
Wie das geht steht auf der Seite von [node.js](http://nodejs.org/).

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
$ npm run build
```
wird das fertige Skript,`breadfishplusplus.js`, im Verzeichnis `/.public/` erstellt.

### DEV-Build erstellen
Per
```bash
$ npm run dev
```
wird ein DEV-Build erstellt und ein DEV-Server gestartet. Dadurch ist das fertige Skript automatisch unter [`https://127.0.0.1:8080/breadfishplusplus.js`](https://127.0.0.1:8080/breadfishplusplus.js) verfügbar, und kann somit einfach durch das [Dev-userscript](Dev-userscript) genutzt werden.

Der unterschied zum normalen Build-Task ist, dass das Skript nicht minifiziert wird, sourcemaps enthält (und dadurch einfacher zu debuggen ist), und bei Dateiänderungen automatisch aktualisiert.

**Hinweis:** Der DEV-Server nutzt ein self-signed SSL Zertifikat. Sollte Chrome meckern und das Userscript nicht funktionieren, einmal [`https://127.0.0.1:8080/breadfishplusplus.js`](https://127.0.0.1:8080/breadfishplusplus.js) manuell aufrufen und zustimmen.