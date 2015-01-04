Breadfish++ bietet einige Einstellungen die nicht direkt dokumentiert bzw. sich nicht über das Breadfish++ Menü einstellen lassen

Einstellungen werden im Web Storage gespeichert. Um darauf zuzugreifen braucht man die Javascript Konsole des Browsers ([How to open the JavaScript console in different browsers?](http://webmasters.stackexchange.com/q/8525)).

Um eine Option zu ändern kann man folgenden Code benutzen:
```js
localStorage.setItem('<Schlüssel>', <Wert>);
```
Diesen einfach in die Konsole eingeben und absenden.
Um einen Wert wieder auf seinen Standardwert zurückzusetzen kann man einfach den besagten Wert Löschen:
```js
localStorage.removeItem('<Schlüssel>');
```
Breadfish++ setzt den wert beim aktualisieren der Seite dann automatisch wieder auf den Standardwert zurück.


Folgende Schlüssel sind verfügbar:

***


#### `option.common.extension.PMNotification.interval`
**Standardwert**: `300000`
> Der Intervall in Millisekunden, in dem geprüft wird ob neue, ungelesene Private Nachrichten verfügbar sind.

***

#### `option.common.extension.WQMNotification.interval`
**Standardwert**: `300000`
> Der Intervall in Millisekunden, in dem geprüft wird ob neue, ungelesene Zitate verfügbar sind.

***

#### `option.boards.extension.ircChat.open`
**Standardwert**: `true`
>  Ob das Chat-Fenster gerade offen (`true`) oder geschlossen bzw. minimiert (`false`) ist.

***

#### `option.boards.extension.ircChat.small`
**Standardwert**: `true`
> Ob das Chat-Fenster gerade groß, also über den Letzten 10 Beiträgen ist (`false`), oder klein, also am unteren Rechten Bildschirmrand (`true`).

***

#### `option.common.extension.nicknames.list`
**Standardwert**: `[]`
> Die Liste aller gespeicherten Spitznamen. Das löschen dieses Wertes entfernt auch alle vergebenen Spitznamen.

***

#### `option.common.extension.reportReasons.list`
**Standardwert**: `{}`
> Die Liste mit den vordefinierten Meldungsgründen.

***

#### `option.common.extension.tooltip.showDelay`
**Standardwert**: `1000`
> Die Zeitverzögerung in Millisekunden, bevor ein Tooltip eingeblendet wird.

***

#### `option.common.extension.tooltip.hideDelay`
**Standardwert**: `100`
> Die Zeitverzögerung in Millisekunden, bevor ein Tooltip ausgeblendet wird.

***

#### `option.common.filter.announcement.suppressed`
**Standardwert**: `[]`
> Die Liste mit ausgeblendeten, globalen Ankündigungen. Das löschen dieses Wertes Zeigt auch alle ausgeblendeten Ankündigungen wieder an.

***

#### `option.posts.extension.thanks.cache`
**Standardwert**: `300000`
> Der Cache indem die Anzahl an Danksagungen für jeden User gespeichert wird.

***

#### `option.boards.extension.top5box.refreshInterval`
**Standardwert**: `60000`
> Der Intervall in dem die letzten 10 Beiträge aktualisiert werden.