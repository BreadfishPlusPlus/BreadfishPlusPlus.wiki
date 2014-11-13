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

Schlüssel  | Standardwert | Beschreibung
------------- | ------------- | -------------
`option.common.extension.PMNotification.interval`  | `300000` | Der Intervall in Millisekunden, in dem geprüft wird ob neue, ungelesene Private Nachrichten verfügbar sind.
`option.common.extension.WQMNotification.interval`  | `300000` | Der Intervall in Millisekunden, in dem geprüft wird ob neue, ungelesene Zitate verfügbar sind.
`option.boards.extension.ircChat.open` | `true` | Ob das Chatfenster gerade offen (`true`) oder geschlossen bzw. minimiert (`false`) ist.
`option.boards.extension.ircChat.small` | `true` | Ob das Chatfenster gerade groß, also über den Letzten 10 Beiträgen ist (`false`), oder klein, also am unteren Rechten Bildschirmrand (`true`) ist.
`option.common.extension.nicknames.list` | `[]` | Die Liste aller gespeicherten Spitznamen. Das löschen dieses Wertes entfernt auch alle vergebenen Spitznamen.
`option.common.extension.reportReasons.list` | `{}` | Die Liste mit den vordefinierten Meldungsgründen.
`option.common.extension.tooltip.showDelay` | `1000` | Die Zeitverzögerung in Millisekunden, bevor ein Tooltip eingeblendet wird.
`option.common.extension.tooltip.hideDelay` | `100` | Die Zeitverzögerung in Millisekunden, bevor ein Tooltip ausgeblendet wird.
`option.common.filter.announcement.suppressed` | `[]` | Die Liste mit ausgeblendeten, globalen Ankündigungen. Das löschen dieses Wertes Zeigt auch alle ausgeblendeten Ankündigungen wieder an.
`option.posts.extension.thanks.cache` | `{}` | Der Cache indem die Anzahl an Danksagungen für jeden User gespeichert wird.
