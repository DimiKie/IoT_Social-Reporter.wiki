# IoT Design Prinzipien

## Unsichtbarkeit:
Das erste Designprinzip beschreibt eine Aktivität, die im Hintergrund ohne eine fremde Einwirkung stattfindet. In unserem Anwendungsfall ist die Unsichtbarkeit teilweise gegeben. Durch die Einstellung des Zeitintervalls (9 Uhr - 17 Uhr, 1 Bild/h, Montag - Freitag), in der die Bilder erstellt werden, muss der Anwender keine Interaktion mit dem System vornehmen. Die Bilder werden durch die Verknüpfung mit dem Twitter Account, nach dem erstellen der Fotos vollautomatisiert mit einem vordefinierten Text gepostet. 

## Manueller Vorgang:
Die manuelle Auswahl der Bilder, sowie die Texte für die Hashtags können auf eine Webseite ausgewählt werden. Die Auswahl der Bilder erfolgt durch den Zugriff auf die zwei Respberry Pis, auf denen die Bilder gespeichert werden. Die manuelle Einstellung der Zeitintervalle der Bilder können auf einem Interface eingestellt werden.

## Rückkopplung
Durch die Anbindung mit dem Twitter-Account bekommt der Anwender Feedback über seine Tweeds. Die Nachverfolgung wird zusätzlich durch die Webseite gewährleistet, in der die Bilder (mit Datum + Uhrzeit) abgelegt werden. 

## Security 
Das Einloggen per Fernzugriff (mit SSH) auf die Raspberry Pis, wird durch eine Passworteingabe verhindert. Der Twitter Account wurde so eingestellt, damit nur ausgewählte Personen diesen folgen dürfen. Es wird dadurch der Missbrauch (z.B. Einbruch in den Raum 125) durch Außenstehende verhindert.


##  Nicht funktionale Anforderungen

![funktionale](https://user-images.githubusercontent.com/17965481/41462301-b6e0d410-7092-11e8-9947-522279bfc394.JPG)

--> Die Tabelle zeigt die nicht funktionalen Anforderungen auf, die das System erfüllen muss.

# Use Case Diagramm 

![usecase_neuneu](https://user-images.githubusercontent.com/17965481/41463896-70a39086-7098-11e8-887f-6a129d6d68a1.JPG)



--> Das Use Case Diagramm beschreibt die funktionalen Anforderungen beim manuellen Vorgang, aus Sicht des Professors und des Studenten.

- Sicht des Professors:
Beim manuellen Auswählen der Fotos wird das Foto ausgewählt und ein Tweet erstellt. A
Anschließend wird das Foto + der Tweet auf Twitter gepostet

- Sicht des Studenten:
Der interessierte Student besucht das Profil des HHZs auf Twitter und drückt auf folgen. Dabei sieht er in Echtzeit die Bilder der aktuellen Vorlesung. Auf Twitter kann er den Tweet vom HHZ liken und kommentieren.   