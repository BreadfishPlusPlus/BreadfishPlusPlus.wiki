Breadfish++ bietet einige Einstellungen die nicht direkt dokumentiert bzw. sich nicht über das Breadfish++ Menü einstellen lassen

Einstellungen werden im Web Storage gespeichert. Um darauf zuzugreifen braucht man die Javascript Konsole des Browsers ([How to open the JavaScript console in different browsers?](http://webmasters.stackexchange.com/q/8525)).

Alle Schlüssel werden mit dem Präfix `bpp_` versehen, um Breadfish++ Einstellungen von anderen Einträgen unterscheiden zu können.

Um eine Option zu ändern kann man folgenden Code benutzen:
```js
localStorage.setItem('bpp_<Schlüssel>', <Wert>);
```
Diesen einfach in die Konsole eingeben und absenden.
Um einen Wert wieder auf seinen Standardwert zurückzusetzen kann man einfach den besagten Wert Löschen:
```js
localStorage.removeItem('bpp_<Schlüssel>');
```
Breadfish++ setzt den wert beim aktualisieren der Seite dann automatisch wieder auf den Standardwert zurück.

Folgende Schlüssel sind verfügbar:

***


#### `option.boardList.extension.top5box.refreshInterval`
**Standardwert**: `60000`
> Der Intervall in Millisekunden, in dem die "Die letzten X Beiträge"-Box auf der Startseite aktualisiert wird.

***

#### `option.boardList.extension.ts3viewer.refreshInterval`
**Standardwert**: `60000`
> Der Intervall in Millisekunden, in dem die Teamspeak³-Anzeige aktualisiert wird.

***

#### `option.global.extension.conversationNotification.refreshInterval`
**Standardwert**: `300000`
> Der Intervall in Millisekunden, in dem auf neue ungelesene Konversationen geprüft wird.

***

#### `option.global.extension.conversationNotification.cache`
**Standardwert**: `{}`
> Cache in dem Konversationen gespeichert werden, die zwar ungelesen sind, aber über die bereits benachrichtigt wurde.

***

#### `option.global.extension.updateNotification.oldVersion`
**Standardwert**: ``
> Speichert die aktuelle Version, um anhand dieser auf Updates zu prüfen. **Bitte nicht verändern.**

***

#### `option.global.extension.emoji.excluded`
**Standardwert**: `["a9", "ae", "2122"]`
> Unicode Zeichen, die nicht in Emoji umgewandelt werden sollen. `a9` = © copyright, `ae` = ® registered trademark, `2122` = ™ trademark.

***

#### `option.global.extension.reportReasons.thread`
**Standardwert**: `[]`
> Vordefinierte Meldungsgründe für Beiträge im Format `{key: "", value: ""}`.

***

#### `option.global.extension.reportReasons.user`
**Standardwert**: `[]`
> Vordefinierte Meldungsgründe für Benutzer im Format `{key: "", value: ""}`.

***

#### `option.global.extension.userTag.db`
**Standardwert**: `{}`
> Variable, in der die Benutzer-Tags gespeichert werden.