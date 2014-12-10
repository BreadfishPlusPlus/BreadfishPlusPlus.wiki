Mit Version 3.0.3 wird das neue Screenshot-Modul hinzugefügt, mit dessen hilfe man Screenshots von Themen (immer nur eine Seite) oder nur von Beiträgen machen kann.

Wenn das Screenshot-Modul aktiviert ist werden in Themen automatisch Buttons oben und unten neben dem Antwort Buttons hinzugefügt, um einen Screenshot der kompletten Seite zu erstellen:  
![](https://i.imgur.com/Wl5HGev.png)  
Desweiteren erscheinen Buttons unter jeden Beitrag, um einen Screenshot nur von dem Spezifischen Beitrag zu erstellen:  
![](https://i.imgur.com/wbYHIty.png)  
Klickt man auf einen Der Buttons erscheint ein Popup mit der Meldung das der Screenshot gerade erstellt wird, und einem Direktlink zum besagten Screenshot:  
![](https://i.imgur.com/apiNkjV.png)  
Nachdem der Screenshot erfolgreich erstellt wurde, oder wenn der Screenshot bereits existiert, wird die Meldung durch eine Vorschau dessen ersetzt:  
![](https://i.imgur.com/yedqvnh.png)

# F.A.Q
## Wie?
Die Screenshots werden von einer separaten Anwendung ([BreadfishPlusPlus/Screenshot](https://github.com/BreadfishPlusPlus/Screenshot)) erstellt, welche [PhantomJS](http://phantomjs.org/) nutzt um die Screenshots zu erstellen.

## Warum kann ich keinen Screenshot von meinen Privaten Nachrichten machen?
Da die Screenshots von einer externen Anwendung gemacht werden, hat diese natürlich keinen Zugriff auf Private Nachrichten von irgendwem. Selbiges gilt auch für Themen/Beiträge die sich in Foren befinden die nicht öffentlich sind (Donators Club, Internes Forum, etc.)

## Warum dauert der erste Screenshot so lange, die anderen aber nicht?
Das erstellen des Screenshots dauert ein paar Sekunden (eben genau so wie ein Seitenaufruf). Danach werden die Screenshots für eine bestimmte Zeit gespeichert, und können somit wesentlich schneller abgerufen werden. Die genaue dauer, wie lange die Screenshots gespeichert werden, findet man auf [screenshot.brpp.ga](https://screenshot.brpp.ga/).

## Welches Format haben die Screenshots?
Die Screenshots werden im PNG Format erstellt, mit einer Qualität von 50%. Das ist genug um alles sauber sehen zu können, und trotzdem nicht zu viel Speicher zu verbrauchen (eine komplette Seite bei 100% sind ~40MB, bei 50% nur ~2MB)

## Welche Größe haben die Screenshots?
Die Screenshots haben eine feste Breite von 1280 Pixeln bei Themen, und 1024 Pixeln bei Beiträgen. Die Höhe ist immer so hoch wie es sein muss (=Dynamisch, mit ocmd und einer kombination von Dini und MySQL :neckbeard:)

## Wie rufe ich die Screenshots ab?
Die genauen Endpunkte stehen auf [screenshot.brpp.ga](https://screenshot.brpp.ga/).