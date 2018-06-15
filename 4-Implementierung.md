## Anleitung für automatisiertes Posten

**1. Schritt: Installation der Kamera mit Command-line**

![1](https://user-images.githubusercontent.com/17965481/41442065-bff98d92-7035-11e8-8dea-cefa9c9b5e9e.JPG)

**2. Schritt: Code zum Auslösen eines Bildes**

![2](https://user-images.githubusercontent.com/17965481/41442105-ef3296b2-7035-11e8-95d8-73ddad15fe5b.JPG)

Schlechte Qualität (Standardeinstellung)

![3](https://user-images.githubusercontent.com/17965481/41442170-240409ac-7036-11e8-999b-f7da4a31b2a3.JPG)

**3. Schritt Verbesserung der Bildqualität auf 1280x720**

 Image2 ist die Bezeichnung der Bilddatei

![4](https://user-images.githubusercontent.com/17965481/41442264-9eb4e1b2-7036-11e8-88eb-e131e366e4e1.JPG)

Bessere Qualität  Bild mit Banner

![5](https://user-images.githubusercontent.com/17965481/41442321-ee2a3cd8-7036-11e8-90da-9ce7f2c6bc51.JPG)

Bild ohne Banner

![6](https://user-images.githubusercontent.com/17965481/41442352-196954c4-7037-11e8-88b3-9168e0b74073.JPG)

![7](https://user-images.githubusercontent.com/17965481/41442400-417ba87c-7037-11e8-8770-9ff361f29ca0.JPG)


**4. Schritt: Erstes Python Programm für die Serienaufnahme**

Program to take a series of pictures
import os
import datetime
import time
from threading import Thread
def picFunc():

    os.system("fswebcam -d /dev/video0 -r 1280x720 Documents/Pictures/%s.jpg" %datetime.datetime.utcnow().strftime("%Y-%m-%d-%H:%M:%S"))t=2
   
 initialise the pause between pictures in seconds           
count=5 # initialise the number of pictures to be taken
i=1       # initialise (reset) the counting sequence
totalTime=(t*count) # Calculate the time in seconds
# Take a series of pictures one every t seconds
while (i<=count):
    # initialise variables
    leftTimeH=0
    leftTimeM=0
    leftTimeS=0

    taking a picture by calling a command line prompt
    x=Thread(target=picFunc)
    x.start()
    totalTime=(t*(count-i))     # Calculate the time in seconds
    print (i)       # print the current count value to show progress
    while (totalTime>=3600):
        leftTimeH=leftTimeH+1
        totalTime=totalTime-3600
    while (totalTime>=60):
        leftTimeM=leftTimeM+1
        totalTime=totalTime-60
    leftTimeS=totalTime
    percentDone=((i/count)*100)
    percentDone=round(percentDone,2)
    message1=("Time left to finish " +repr(leftTimeH) +" Hours " + repr(leftTimeM) +" Minutes and " + repr(leftTimeS) +" Seconds")
    message2=(""+repr(percentDone) + "% Completed!")
    print (message1)
    print (message2)
    i=i+1
    if (i>count):  # leave the loop when count fulfilled (not really necessary)
        break
    time.sleep(t)   # wait the defined time t(s) between pictures
print ("Finished!") # print to show when finished

Das Programm führt eine Serie von Bildern aus. Es werden fünf Bilder im 2 Sekunden-Takt ausgelöst. Die Bezeichnung der Bilder wird nach Jahr-Monat-Tag und Uhrzeit in jpeg gespeichert. 

**5. Schritt: Bilder in Twitter posten**

5.1 Registrierung in Twitter

5.2 Erstellung der Twitter Applikation 

-	Verknüpft Twitter mit dem Programm und erstellt die dazugehörigen Tokens, um die Verbindung herzustellen


![8](https://user-images.githubusercontent.com/17965481/41442647-960f81c8-7038-11e8-9a99-07a32f3e1964.JPG)


5.3 Zugang zum Application Interface wurde hergestellt

5.4 Die Tokens werden in eine Json-Datei geschrieben 

![9](https://user-images.githubusercontent.com/17965481/41442688-c904d42a-7038-11e8-9bc5-20ab4ec44b7a.JPG)

5.5 Installation von Tweepy (Python Modul)

![10](https://user-images.githubusercontent.com/17965481/41442778-31e111fc-7039-11e8-8df2-1f7dd3bd7ac0.JPG)

5.6 Es wurde ein Programm geschrieben, damit das ausgewählte Foto mit dem Status gepostet wird

![11](https://user-images.githubusercontent.com/17965481/41442815-6041f0de-7039-11e8-8e7d-b72c964c5df7.JPG)


	Ergebnis des Tweeds

![12](https://user-images.githubusercontent.com/17965481/41442846-9c1f3b98-7039-11e8-9b37-a4b9ed212ac0.JPG)


**6. Schritt: Code variabel gestalten**
Der Code für Twitter und das Auslösen von Fotos wurden zusammengefügt. Der Code wurde durch die Codierung von Variablen flexibler gemacht.

![13](https://user-images.githubusercontent.com/17965481/41442869-c1525fd0-7039-11e8-8762-75c60d1d1eb2.JPG)

**7. Schritt: Automatisierung des Postings auf Twitter mit Crontab**  
7.1 Wenn „Crontab –e“ in die Commandzeile geschrieben wird, können die Einstellungen des Zeitintervalls festgelegt werden. Durch die Einstellungen kann das Programm ausgeführt werden.

![14](https://user-images.githubusercontent.com/17965481/41442892-e6c5e570-7039-11e8-99c9-6638233ef7a6.JPG)

Eine andere Möglichkeit, um die Zeitintervalle festzulegen, ist die Installation von Scheduled Tasks. Es handelt sich dabei, um eine GUI Oberfläche. Hier können  die Zeiteinstellungen einfach angegeben werden.

![15](https://user-images.githubusercontent.com/17965481/41442909-0d1f7556-703a-11e8-9236-d6fc2752d710.JPG)


Um den richtigen command-Pfad rauszufinden, muss diese Anleitung befolgt werden:

![16](https://user-images.githubusercontent.com/17965481/41442952-426be208-703a-11e8-8f44-80295547b44e.JPG)

**8. Schritt: Löschen des Fotos nach dem Posten**

import os
os.remove('/home/pi/'+photo_name)

--> Dieser Code wurde ergänzt, um die Kapazität des Raspberry Pi nicht zu überlasten.
