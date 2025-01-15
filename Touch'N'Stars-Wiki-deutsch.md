# Touch'N'Stars Wiki

### 🏁 **Ziel der WebApp**  
Die Anwendung soll die Steuerung und Anpassung bereits konfigurierter Profile erleichtern – direkt über ein Tablet oder Smartphone. Damit wird die Handhabung mobiler und komfortabler, besonders beim Aufbau der Ausrüstung und dem Start der Aufnahme.  

### 🧩 **Wichtige Hinweise**  
- Diese WebApp **setzt eine vollständig konfigurierte und laufende Installation von NINA** voraus.  
- Es wird das Plugin **Advanced API** in der aktuellsten Beta-Version benötigt.
  Der Port der API muss auf 1888 eingestellt sein und die V2 muss aktiv sein.
  Zusätzlich muss "Use Access-Control-Allow-Origin Header" aktiv sein.
- Für das Three Point Polar Alignment wird die Version 2.2.2.0 oder neuer benötigt.
- Sie ist als Ergänzung zur Desktop-Software gedacht und bietet mobile Unterstützung für die grundlegenden Funktionen.
  
### 🔧 **Installieren**
- Es muss das [Plugin](https://github.com/Touch-N-Stars/N.I.N.A-Plugin-for-Touch-N-Stars) in NINA installiert werden
- Wahrscheinlich muss die Windowsfirewall für die Anwendung freigegeben werden.
- Anschließend ist Touch'N'Stars über http://"IP-von-NINA-PC":5000 erreichbar.
  
### 📱 **Android App**
- Für Android-Nutzer haben wir eine App erstellt.
- Die [APK-Datei](https://github.com/Touch-N-Stars/Touch-N-Stars/releases) muss einfach auf dem Smartphone oder Tablet installiert werden.

### ➔ **Übersicht der Funktionen**
- Die wichtigsten Funktionen lassen sich über die Navigationsleiste erreichen

![grafik](https://github.com/user-attachments/assets/587fd180-a88d-4ff3-be0a-80bbdd7ed5e1)

#### Equipment
![grafik](https://github.com/user-attachments/assets/4691f1dd-5261-4f76-82f4-cf25f71e24fc)
- Solange noch keine Ausrüstung verbunden ist, kann ein Profil von NINA ausgewählt werden. Dabei werden auch die Einstellungen für die Kamera von NINA übernommen.
- Über die einzelnen Buttons kann die Ausrüstung verbunden oder getrennt werden.
#### Kamera
![grafik](https://github.com/user-attachments/assets/73e61221-c619-4d33-8452-6c053a5b251a) 

Diese Seite dient zur Bedienung der Kamera und dem Erstellen eines Fotos.

Je nachdem, welche Funktionen die Kamera unterstützt, werden die Einstellmöglichkeiten dazu angezeigt.
Hierzu muss das "Info & Einstellungen" aufgeklappt werden

![grafik](https://github.com/user-attachments/assets/80877881-aa94-4073-861f-0429da5a1db6)

##### - Einstellungen:
  - Die Belichtungszeit kann in Sekunden eingestellt werden
  - ISO bzw. Gain kann eingestellt werden
  - Das Kühlen kann mit der Zieltemperatur (in °C) und der Dauer (in Minuten) zum Herunterkühlen gestartet werden.
Beim Stoppen wird die Kamera mit der eingestellten Zeit aufgewärmt.
  - Die Tauheizung kann Ein / Aus geschaltet werden
  - Wenn ein Filterrad verbunden ist, kann der Filter eingestellt werden.
  - Wenn ein Rotator verbunden ist, kann der Winkel in Grad vorgegeben und der Rotator bewegt werden

![grafik](https://github.com/user-attachments/assets/68d96176-e3bc-4884-89b3-33e0d62ef320)

##### - Infos
  - Hier werden alle relevanten Daten der Kamera, angezeigt
##### - Hauptansicht
  - Mit "Aufnahme starten" wird ein Bild mit den eingestellten Werten (Gain / ISO und Belichtungszeit) erstellt. Im Button wird der aktuelle Status der Aufnahme angezeigt.
  - Wenn "Dauerschleife" aktiviert ist, wird so lange ein Bild erstellt, bis der Haken entfernt wird.
  - Eine laufende Belichtung kann mit "Abbrechen" abgebrochen werden.
  - Ist ein Bild fertig, wird dieses angezeigt. Es kann mithilfe der Gestensteuerung vergrößert und verschoben werden.

#### Okularauszug / Fokussierer
![grafik](https://github.com/user-attachments/assets/b59ca21a-04b2-4b6c-91fc-dd478646a0bd)

Auf dieser Seite kann der OAZ gesteuert und der Autofokus gestartet werden

##### - Manuelle Position
- Mithilfe von "Neue Position" kann der OAZ manuell verfahren werden.

![grafik](https://github.com/user-attachments/assets/9047bef6-c0c5-4186-ac5c-b5aed589000f)

- Die verfügbaren aktuellen Informationen werden darüber angezeigt.

##### Autofokus
- Der Autofokus kann mithilfe von "Starte Autofokus" gestartet und wenn dieser läuft, auch wieder abgebrochen werden.
- Unter der "Autofokus Grafik" wird die letzte Kurve des Autofokus angezeigt. Diese kann auch zugeklappt werden.
- Falls ein Fehler auftritt, wird dieser anstatt der Kurve ausgegeben

![grafik](https://github.com/user-attachments/assets/0f48eb83-4891-42d2-bffa-a890c3fb2ccf)

#### Montierung
![grafik](https://github.com/user-attachments/assets/a1ecc8b2-0009-4c1d-bc75-27d379802e0e)

- Hier wird die Montierung gesteuert.
- Es kann zu einem Ziel geschwenkt und über Platesolve zentriert werden.
- Wenn das Plugin "Three Point Polar Alignment" installiert ist. Kann die Polausrichtung mit dessen hilfe durchgeführt werden
##### - Steuern der Montierung
- Die Montierung kann "Geparkt", "Ausgeparkt" und in "Homeposition" gefahren werden.
- Das Tracking lässt sich starten und stoppen
##### - Schwenken zum Ziel
- Mithilfe der Suche kann ein NGC objekt gesucht werden. Als Grundlage dient hierfür [OpenNGC](https://github.com/mattiaverga/OpenNGC) (vielen Dank an die Entwickler) 
- Darunter wird ein Bild des Zielobjektes angezeigt. Diese werden von https://unistra.fr geladen (vielen Dank für das Bereitstellen).
Das Bild wird gespeichert und bei einer erneuten Suche aus dem Speicher geladen. _(Der Speicherort befindet sich unter: "%LOCALAPPDATA%\NINA\FramingAssistantCache\TargetPicsCache")_
- Die Koordinaten für RA und DEC können auch manuell eingeben oder angepasst werden.
- Mit "Schwenken" wird das Ziel angefahren
- Mit "Schwenken und Zentrieren" wird es angefahren und mithilfe von Platesolve zentriert.

![grafik](https://github.com/user-attachments/assets/c4884c7b-1c9c-4751-8183-d0855728274a)

##### - TPPA "Three Point Polar Alignment"
- TPPA kann gestartet und gestoppt werden
- Es wird der aktuelle Status angezeigt.
- Die Ausrichtungsfehler für Altitude und Azimuth werden angezeigt und mit Pfeilen bzw. Text die Korrekturrichtung ausgegeben
- Der Gesamtfehler wird zusätzlich angezeigt.

![grafik](https://github.com/user-attachments/assets/ad4e6cf1-e9de-4246-9397-93f0e3702cc4)

#### Kuppel
![grafik](https://github.com/user-attachments/assets/2029b344-90da-4984-b008-9d137d6fc06f)

- Es werden die aktuellen Informationen angezeigt.
- Das Dach kann geöffnet oder geschlossen werden. Bei Bedarf ist es möglich, dies mit Stopp zu unterbrechen

![grafik](https://github.com/user-attachments/assets/66bac162-105e-48de-89e5-2dbe0445ea17)


#### Guider
![grafik](https://github.com/user-attachments/assets/9d040b36-1c4f-4641-a1be-099196cb2859)

- Hier kann der Guider gestartet und gestoppt werden. 
- Darunter wird der aktuelle Abweichungsfehler für RA, DEC und Gesamt angezeigt.
- Die Grafik zeigt einen Verlauf der letzten 50 Messpunkte.

![grafik](https://github.com/user-attachments/assets/f5f91acc-1c9c-4b28-bf3b-520dd004a0c0)

#### Sequenzer
##### Sequenz
![grafik](https://github.com/user-attachments/assets/1f057cc3-2396-4c6a-8c82-1fa3393a1d87)

- Wenn eine Sequenz geladen ist (**Achtung: Es wird nur der Advanced Sequenzer unterstützt**) wird hier der aktuelle Status angezeigt.
- Die Sequenz kann gestartet und gestoppt und bei Bedarf, die gesamte Sequenz zurückgesetzt werden.

![grafik](https://github.com/user-attachments/assets/8d40e4e0-6202-4b79-bc1f-27db96d02ceb)
​
##### Sequenz Statistik
- Wenn eine Sequenz läuft wird hier das letzte Bild und dessen Daten dazu angezeigt.
   - Wenn man auf das Bild drückt, wird dieses größer geöffnet.
- Darunter wird eine Grafik von "HFR" und "Anzahl Sterne" der ganzen Sequenz eingeblendet

![grafik](https://github.com/user-attachments/assets/af85f67c-c99d-4b99-84c5-587b720f27d0)

#### Safety Monitor
- Wenn dieser Verbunden ist wird unten Links ein kleines Schild eingeblendet. Dieses ist Grün wenn alles in Ordnung ist und wechselt auf Rot wenn etwas unsicher ist

![grafik](https://github.com/user-attachments/assets/5ca1110e-c7d4-4bab-865d-1f22b71dd3cd)


#### Aktueller Status / Letzte Logeinträge
- ganz unten wird die letzte Log Meldung von NINA angezeigt. Deshalb ist die Abhängig von der Logeinstellung von NINA. Ich empfehle hier "Info"

![grafik](https://github.com/user-attachments/assets/432c37fa-7e36-4901-8000-be562ae9cd1d)

- Wenn man auf die "Aktuelle Meldung" drückt, wird das Log mit den letzten 100 Eintragungen geladen.
- In beiden Fällen werden Fehler Rot dargestellt, Warnungen Orange und alles andere Grün

![grafik](https://github.com/user-attachments/assets/3c9dfd22-c090-48e0-b367-d703348adef7)

### Hinweise und Hintergrundwissen 
Als Backend wird ein Python Server gestartet. 

Dieser übernimmt die Kommunikation mit der NINA API und wertet das Logfile von NINA aus.

Er speichert die Guidekurve, damit sie bei einem neuen Laden der Seite immer aktuell zur Verfügung steht.

Er übernimmt das Laden des Zielbildes und kümmert sich um das Speichern der Zielbilder.

Er stellt den Webserver zur Verfügung, der die WebApp hostet.

Erreichbar ist er über den Port 5000.

 