# Touch'N'Stars Wiki

### 🏁 **Ziel der WebApp**  
Die Anwendung soll die Steuerung und Anpassung bereits konfigurierter Profile erleichtern – direkt über ein Tablet oder Smartphone. Damit wird die Handhabung mobiler und komfortabler, besonders beim Aufbau der Ausrüstung und dem Start der Aufnahme.  

### 🧩 **Wichtige Hinweise**  
- Diese WebApp **setzt eine vollständig konfigurierte und laufende Installation von NINA** voraus.  
- Es wird das Plugin **Advanced API** in der aktuellsten Beta-Version benötigt.
  Der Port der API muss auf 1888 eingestellt sein und die V2 muss aktiv sein.
- Für das Three Point Polar Alignment wird die Version 2.2.2.0 oder neuer benötigt.
- Sie ist als Ergänzung zur Desktop-Software gedacht und bietet mobile Unterstützung für die grundlegenden Funktionen.
  
### 🔧 **Installieren**
- Die Zip-Datei muss auf dem Rechner, auf dem NINA installiert ist, entpackt werden und TouchNStars.exe gestartet werden.
- Wahrscheinlich muss die Windowsfirewall für die Anwendung freigegeben werden.
- Anschließend ist Touch'N'Stars über http://"IP-von-NINA-PC":5000 erreichbar.

### ➔ **Übersicht der Funktionen**
- Die wichtigsten Funktionen lassen sich über die Navigationsleiste erreichen

![grafik](https://github.com/user-attachments/assets/34f2dcbd-dd77-44fd-a9e1-14cb6082a136)

#### Equipment
![grafik](https://github.com/user-attachments/assets/4691f1dd-5261-4f76-82f4-cf25f71e24fc)
- Solange noch keine Ausrüstung verbunden ist, kann ein Profil von NINA ausgewählt werden. Dabei werden auch die Einstellungen für die Kamera von NINA übernommen.
- Über die einzelnen Buttons kann die Ausrüstung verbunden oder getrennt werden.
#### Kamera
![grafik](https://github.com/user-attachments/assets/73e61221-c619-4d33-8452-6c053a5b251a) 

Diese Seite dient zur Bedienung der Kamera und dem Erstellen eines Fotos.

Je nachdem, welche Funktionen die Kamera unterstützt, werden die Einstellmöglichkeiten dazu angezeigt.
Hierzu muss das "Info & Einstellungen" aufgeklappt werden
- Einstellungen:
  - Die Belichtungszeit kann in Sekunden eingestellt werden
  - ISO bzw. Gain kann eingestellt werden
  - Das Kühlen kann mit der Zieltemperatur und der Dauer zum Herunterkühlen gestartet werden.
Beim Stoppen wird die Kamera mit der eingestellten Zeit aufgewärmt.
  - Die Tauheizung kann Ein / Aus geschaltet werden
  - Wenn ein Filterrad verbunden, ist kann der Filter eingestellt werden
  - Wenn ein Rotator verbunden ist, kann der Winkel in Grad vorgegeben und der Rotator bewegt werden
- Infos
  - Hier werden alle relevanten Daten der Kamera, angezeigt
- Hauptansicht
  - Mit "Aufnahme starten" wird ein Bild mit den eingestellten Werten (Gain / ISO und Belichtungszeit) erstellt. Im Button wird der aktuelle Status der Aufnahme angezeigt.
  - Wenn "Dauerschleife" aktiviert ist, wird so lange ein Bild erstellt, bis der Haken entfernt wird.
  - Eine laufende Belichtung kann mit "Abbrechen" abgebrochen werden.
  - Ist ein Bild fertig, wird dieses angezeigt. Es kann mithilfe der Gestensteuerung vergrößert und verschoben werden.

#### Okularauszug / Fokussierer
![grafik](https://github.com/user-attachments/assets/b59ca21a-04b2-4b6c-91fc-dd478646a0bd)

Auf dieser Seite kann der OAZ gesteuert und der Autofokus gestartet werden
- Mithilfe von "Neue Position" kann der OAZ manuell verfahren werden.
- Die verfügbaren aktuellen Informationen werden darüber angezeigt.
- Der Autofokus kann mithilfe von "Starte Autofokus" gestartet und wenn dieser läuft, auch wieder abgebrochen werden.
- Unter der "Autofokus Grafik" wird die letzte Kurve des Autofokus angezeigt. Diese kann auch zugeklappt werden.
- Falls ein Fehler auftritt, wird dieser anstatt der Kurve ausgegeben




​