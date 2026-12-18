## **Applikationsbeschreibung RaumController**

Die vorliegende Applikation kombiniert alle notwendigen Module, um die Steuerung und Automatisierung von einem Raum im Haus zu ermöglichen. Die einzelnen Module haben jeweils eigene Applikationsbeschreibungen. Das Vorliegende Dokument gibt nur einen Gesamtüberblick, stellt eine Änderungshistorie zur Verfügung und stellt die Links auf die Applikationsbeschreibungen der einzelnen Module bereit.

Diese Applikation ist eine Weiterentwicklung vom [Sensormodul](https://github.com/OpenKNX/OAM-Sensormodul). Sie ist Update-Kompatibel und kann direkt als [Update von der Version 4.x](#update-vom-sensormodul-4x) vom Sensormodul verwendet werden.

### **Motivation**

KNX als System, mit intelligenten Geräten, die direkt miteinander über den KNX-Bus kommunizieren, erlaubt es sehr gut, eine dezentrale Steuerung zu realisieren. Will man allerdings regeln oder automatisieren, so landet man schnell bei zentralen Servern, die ein Single-Point-Of-Failure darstellen. Der RaumController bietet die Möglichkeit, viele der Raumbezogenen lokalen Regeln und Automatismen direkt in jedem Raum abzubilden, ohne auf einen Zentralen Server ausweichen zu müssen.

Durch das modulare Kon​zept von OpenKNX und durch starke Hardware-Abstraktionskonzepte kann der RaumController auf einer großen Anzahl unterschiedlicher OpenKNX-Hardware laufen und deren spezifische Hardwaremöglichkeiten nutzen, sofern diese vorhanden sind. So kann zum Beispiel der Präsenzmelder auf einer REG1-Hardware für den Schaltschrank als Virtueller Präsenzmelder laufen und alten PIR-Meldern in einzelnen Räumen zum neuen Leben verhelfen. Auf einer Präsenzmelder-Hardware kann der Präsenzmelder auch die Bewegungs- und Lichtsensoren der Hardware auswerten und als echter Präsenzmelder fungieren. Ähnlich mit dem Taster: Auf einer Taster-Hardware werden die physikalisch vorhandenen Tasten ausgewertet, auf anderer Hardware werden die Tasten über den Bus verbunden und er fungiert als Virtueller Taster.

Es geht auch nicht darum, einen RaumController als Gerät pro Raum zu haben, man wird sowieso nicht alle enthaltenen Funktionen auf eine Hardware bekommen. Es geht darum, an möglichst allen Stellen die Möglichkeit zu haben, das zu realisieren, was gerade an dieser Stelle sinnvoll ist. Wenn man z.B. in einem Raum OpenKNX-Ready-Sensormodul (Hardware), ein OpenKNX-Ready-Präsenzmelder (Hardware) und ein OpenKNX-Taster (Hardware) hat, hat man 3 mal den RaumController zur Verfügung, um natürlich primär die zur Hardware passenden Aufgaben übernehmen, aber auch zusätzlich den Rollladen steuern (Jalousie- und Rollladensteuerung), die Dunstabzugshaube steuern (Zustandsautomat), Tagesphasen für den Raum berechnen (Logikmodul mit Zeitschaltuhren) usw. 

Alles ohne zentralen Server.

## **Änderungshistorie**

Im folgenden werden Änderungen an der Applikation erfasst, damit man nicht immer das Gesamtdokument lesen muss, um Neuerungen zu erfahren. Dabei wird primär auf Änderungen in den beteiligten Modulen hingewiesen. Detailänderungen können dann in den jeweiligen Applikationsbeschreibungen nachgelesen werden.
09.12.2026: Firmware 5.8, Application 5.8:

- NEU: Durch eine eigene Ladeprozedur in der knxprod kann die ETS besser die Fähigkeiten unseres kxn-Stacks ausnutzen. Führt zu schnellerer Programmierung, sowohl beim vollständigen wie auch beim partiellen programmieren.

03.12.2026: Firmware 5.7, Application 5.7:

- NEU: Die TP-Kommunikation wurde ausgetauscht. Dadurch werden auch bei hoher Telegrammlast zuverlässiger die Telegramme auf dem Bus bestätigt. 
- FIX: Bei direkten Aufrufen des Gerätes aus der Applikation heraus (z.B. Formel prüfen im Logikmodul oder Stichprobe holen im Präsenzmelder) konnte es mit alten Linienkopplern oder Routern zu Datenfehlern kommen.


25.10.2026: Firmware 5.6, Application 5.6:

- NEU: Beim Logikmodul kann die Kanalsperre jetzt auch invertiert aktiv geschaltet werden.
- NEU: Beim Logikmodul wurde der Parser für die Benutzerformeln aktualisiert. Dieser ist jetzt schneller. **Unbedingt Update-Hinweise beachten!**
- NEU: Beim Sensormodul können jetzt auch die Sensoren SHT2x und SHT4x genutzt werden
- NEU: Beim Sensormodul kann jetzt auch der BME688 genutzt werden.
- NEU: Bei allen Sensoren mit Temp/Hum gibt es jetzt bei angabe eines Temperaturoffsets eine Temperaturkompensation der Luftfeuchte.
- NEU: Fast alle Module wurden jetzt auf die neue [Kanalauswahl](https://github.com/OpenKNX/OGM-Common/blob/v1/src/Baggages/Help_de/BASE-ChannelSelect.md) umgestellt. **Unbedingt Update-Hinweise beachten!**

Update-Hiweise:

> Bedingt durch die neue Kanalauswahl werden **Suspendierte** Kanäle (bisherige Begriffe "deaktiviert zum testen" o.ä.) möglicherweise auf **deaktiviert** gesetzt, wodurch alle GA-Zuordnungen verloren gehen würden, was ein Update verhindert und die ETS bricht mitten im Update ab. Suspendierte Kanäle werden durch das Zeichen '&#x26D4;' markiert, unbedingt alle diese Kanäle **vor** dem Update auf 'aktiviert' stellen und nach dem Update wieder zurück stellen. Das gilt für alle Versionen <= 5.5.1.
> Der neue Benutzerformeln-Parser im Logikmodul könnte bei Formeln mit ungeklammerten && bzw. || Operatoren zu anderen Ergebnissen führen, da jetzt && stärker bindet als ||. Formeln, die && bzw. || enthalten, sollten nochmal überprüft werden.

20.06.2026: Firmware 5.5.1, Application 5.5:

Hier werden nur wesentliche Neuerungen aufgelistet:

- NEU: Beim Logikmodul können jetzt einzelne Kanäle gesperrt werden.
- NEU: Beim Präsenzmelder kann der PIR-Sensor alleine verwendet werden, ohne HF-Sensor.
- NEU: Bei der Jalousiesteuerung kann man jetzt Fassaden auswählen.
- NEU: Als Hardware wird jetzt auch der Taster für Gira-Wippen von AB-SmartHouse unterstützt.
- NEU: Senderatenbegrenzung beim Sensormodul verhindert ungewollte Telegrammflut

Folgende Module wurden aktualisiert:

- Netzwerk auf Version 0.6
- Präsenzmelder auf Version 3.10
- Jalousiesteuerung auf Version 0.8
- Buzzer/Vibration auf Version 0.3
- Zähler auf Version 0.6
- Logiken auf Version 4.3
- Sensoren auf Version 4.11 

Die jeweiligen Detail-Änderungen der Module kann man jeweils in deren Applikationen bzw. den zugehörigen Changelogs nachlesen.

26.03.2026: Firmware 5.4.0, Application 5.4:

- NEU: Status LEDs in der Version 0.2 zugefügt
- NEU: Buzzer/Vibration in der Version 0.1 zugefügt
- Binäreingänge auf die Version 0.3 und Anzahl auf 10 erhöht
- Konfigurationstransfer auf die Version 0.5 erhöht
- Funktionsblöcke auf die Version 0.10 erhöht
- Logikmodul auf die Version 4.1 erhöht
- 1-Wire auf die Version 2.2 erhöht
- Sensoren auf die Version 4.11 erhöht
- Virtuelle Taster auf die Version 0.6 erhöht
- Common auf die Version 1.7 erhöht

- BREAKING: Die Liste der ausgeblendeten Module wird bei einem Update zurückgesetzt
- BREAKING: Falls man bisher einen Geräte-Buzzer über das Logikmodul gesteuert hat, ist eine manuelle Nachkonfiguration notwendig, da der Buzzer jetzt über das Modul Buzzer/Vibration gesteuert wird 
- BREAKING: Falls man bisher eine Gräte-LED über das Logikmodul gesteuert hat, ist eine manuelle Nachkonfiguration notwendig, da LEDs jetzt über das Modul Status LEDs 
- BREAKING: KO 18 entfällt. Wenn dieses KO mit einer GA verbunden ist, muss die GA vor dem ETS-Update getrennt werden.
- BREAKING: KO 19 entfällt. Wenn dieses KO mit einer GA verbunden ist, muss die GA vor dem ETS-Update getrennt werden.

Auch wenn es viele BREAKING-Changes sind, sie betreffen selten verwendete Objekte oder haben keine gravierenden Auswirkungen.

Die jeweiligen Änderungen der Module kann man jeweils in deren Applikationen nachlesen.

19.01.2026: Firmware 5.1.13, Appliation 5.1:

- HOTFIX: Der Sensor SCD4x konnte bei einem Neustart in einen Zustand geraten, bei dem er keine Werte sendet (sporadisch häufig). In ganz seltenen Fällen konnte das dazu führen, dass kein Sensor mehr seine Werte senden konnte.

- Das Präsenzmodul wurde auf die Version 3.9.1 aktualisiert (Änderungshistorie siehe dort).
- Das Sensormodul wurde auf die Version 4.10.1 aktualisiert (Änderungshistorie siehe dort).

31.10.2025: Firmware 5.1.5, Applikation 5.1:

- Update der Hardwareliste, auf der der RaumController installiert werden kann. Keine Änderungen an der Firmware.

27.10.2025: Firmware 5.1.3, Applikation 5.1:

- FIX: FileTransferModule 0.1.4 für Wiederaufnahme nach einen Abbruch beim Firmware-Update 

26.10.2025: Firmware 5.1, Applikation 5.1:

- NEU: Erste Version 5.1 vom RaumController
- NEU: Common in der Version 1.5 zugefügt
- NEU: Netzwerk in der Version 0.5 zugefügt
- NEU: Konfigurationstransfer in der Version 0.4 zugefügt
- NEU: Sensoren in der Version 4.10 zugefügt
- NEU: 1-Wire in der Version 2.1 mit 30 Kanälen zugefügt
- NEU: Präsenzmelder in der Version 3.9 mit 16 Kanälen zugefügt
- NEU: Jalousiesteuerung in der Version 0.4 mit 3 Kanälen zugefügt
- NEU: Virtuelle Taster in der Version 0.5 mit 10 Kanälen zugefügt
- NEU: Binäreingänge in der Version 0.2 mit 6 Kanälen zugefügt
- NEU: Analogeingänge in der Version 0.1 mit 4 Kanälen zugefügt
- NEU: Zähler in der Version 0.5 nut 10 Kanälen zugefügt
- NEU: Zustandsautomaten in der Version 0.6 mit 5 Kanälen zugefügt
- NEU: Logiken in der Version 3.7 mit 99 Kanälen zugefügt
- NEU: Funktionsblöcke in der Version 0.6 mit 10 Kanälen zugefügt

## **Im RaumController verwendete Module**

Die folgenden Module werden von der RaumController Applikation verwendet. Diese Zusammenstellung bietet alle notwendigen Teile, um einen Raum in einem Haus zu steuern und zu automatisieren. 

Die RaumController Firmware kann auf vielerlei verschiedener Hardware laufen, die unterschiedliche Hardwareeigenschaften hat. Somit muss nicht jede Hardware alle hier aufgeführten Module unterstützen. Hat die Hardware beispielsweise keine Binäreingänge, kann und wird das Binäreingangsmodul nicht funktionieren. Die hier aufgeführte Modulliste ist auch in der Applikation zu finden und dort kann man auch Module, die nicht unterstützt werden, passend ausblenden.

### **OpenKNX**

Dies ist eine Seite mit allgemeinen Parametern, die unter [Applikationsbeschreibung-Common](https://github.com/OpenKNX/OGM-Common/blob/v1/doc/Applikationsbeschreibung-Common.md) beschrieben sind. 

### **Netzwerk**

Der RaumController kann auch auf einem KNX-IP-Gerät laufen. Dazu sind auch IP-Einstellungen notwendig, die von diesem Modul bereitgestellt werden. Beschrieben ist das in der [Applikationsbeschreibung-Netzwerk](https://github.com/OpenKNX/OFM-Network/blob/v1/doc/Applikationsbeschreibung-Netzwerk.md)

### **Konfigurationstransfer**

Der Konfigurationstransfer erlaubt einen

* Export von Konfigurationen von OpenKNX-Modulen und deren Kanälen
* Import von Konfigurationen von OpenKNX-Modulen und deren Kanälen
* Kopieren der Konfiguration von einem OpenKNX-Modulkanal auf einen anderen
* Kanaltausch der Konfiguration zwischen 2 Modulkanälen
* Zurücksetzen der Konfiguration eines OpenKNX-Modulkanals auf Standardwerte

Die Funktionen vom Konfigurationstransfer-Modul sind unter [Applikationsbeschreibung-ConfigTransfer](https://github.com/OpenKNX/OFM-ConfigTransfer/blob/v1/doc/Applikationsbeschreibung-ConfigTransfer.md) beschrieben.

### **Sensoren**

Das Modul Sensoren unterstützt die Messung verschiedenster Werte zum Raumklima (und auch mehr). Die Funktion ist beschrieben in der [Applikationsbeschreibung-Sensor](https://github.com/OpenKNX/OFM-SensorModule/blob/v1/doc/Applikationsbeschreibung-Sensor.md).

### **1-Wire**

Als weitere Sensorart werden auch 1-Wire-Sensoren unterstützt. Deren Funktion ist in der [Applikationsbeschreibung-Wire](https://github.com/OpenKNX/OFM-OneWireModule/blob/v1/doc/Applikationsbeschreibung-Wire.md) beschrieben.

### **Präsenzmelder**

Zu einem RaumController gehört auch die Auswertung von Präsenzmeldern. Bei der Verwendung mit passender Hardware - wie dem Presence-Multisensor von ab-tools - auch als echter Präsenzmelder, sonst als virtueller Präsenzmelder (VPM).

Die Funktionen des Präsenzmelder-Moduls sind unter [Applikationsbeschreibung-Präsenz](https://github.com/OpenKNX/OFM-PresenceModule/blob/v1/doc/Applikationbeschreibung-Praesenz.md) beschrieben.

### **Jalousiesteuerung**

Auch eine Jalousiesteuerung darf in einem RaumController nicht fehlen. Dieses Modul ist in der [Applikationsbeschreibung-ShutterController](https://github.com/OpenKNX/OFM-ShutterControllerModule/blob/v1/doc/Applikationsbeschreibung-ShutterController.md) beschrieben.

### **Virtuelle Taster**

Ebenso wie virtuelle Präsenzmelder werden auch virtuelle Taster von der RaumController-Applikation angeboten. Wenn auch Binäreingänge in Hardware vorhanden sind - wie dem Sensormodul v4.2 von SmartMF - können es auch echte Taster werden.

Die Funktionen des Tastermoduls sind unter [Applikationsbeschreibung-Taster](https://github.com/OpenKNX/OFM-VirtualButton/blob/v1/doc/Applikationsbeschreibung-Taster.md) beschrieben.

### **Binäreingänge**

Die RaumController-Applikation unterstützt auch Binäreingänge, z.B. vom Sensormodul v4.2 von SmartMF oder beim Präsenz-Multisensor von AB-Tools.

Die Funktionen der Binäreingänge sind unter [Applikationsbeschreibung-Binäreingang](https://github.com/OpenKNX/OFM-BinaryInput/blob/v1/doc/Applikationsbeschreibung-Binaereingang.md) beschrieben.

### **Analogeingänge**

Auch Analogeingänge werden unterstützt, z.B. vom Sensormodul v4.2 von SmartMF.

Die Funktionen der Analogeingänge sind unter [Applikationsbeschreibung-ADC-Eingang](https://github.com/OpenKNX/OFM-ADCInput/blob/main/doc/Applikationsbeschreibung-ADC-Eingang.md) beschrieben.

### **Buzzer / Vibration**

Der Buzzer vom Sensormodul wird jetzt durch ein eigenes Modul unterstützt.

Die Funktionen vom Modul Buzzer / Vibration sind unter [Applikationsbeschreibung-Feedback](https://github.com/OpenKNX/OFM-Feedback/blob/v1/doc/Applikationsbeschreibung-Feedback.md) beschrieben.

### **Status LEDs**

Wenn das Sensormodul mit einer Hardware verwendet wird, die LEDs hat, die durch den Benutzer steuerbar sind, kann dies mit dem Status-LED-Modul erfolgen.
Dessen Funktion ist in der [Applikationsbeschreibung-StatusLED](https://github.com/OpenKNX/OFM-StatusLED/blob/v1/doc/Applikationsbeschreibung-StatusLED.md) beschrieben.

### **Zähler**

In einem Raum will man auch Verbrauchsdaten erfassen und Zählen, um daraus Regeln für Automatismen abzuleiten. Das Zählermodul ist in der [Applikationsbeschreibung-Zaehler](https://github.com/OpenKNX/OFM-Meter/blob/v1/doc/Applikationsbeschreibung-Zaehler.md) beschrieben.

### **Zustandsautomaten**

Regelbasierte Automatismen können sehr gut mit einem Zustandsautomaten abgebildet werden. Dessen Funktion ist beschrieben in der [Applikationsbeschreibung-DFA](https://github.com/OpenKNX/OFM-DFA/blob/v1/doc/DFA_Applikationsbeschreibung.md) beschrieben.

### **Logiken**

Wie die meisten OpenKNX-Applikationen enthält auch die RaumController-Applikation ein Logikmodul.

Die Funktionen des Logikmoduls sind unter [Applikationsbeschreibung-Logik](https://github.com/OpenKNX/OFM-LogicModule/blob/v1/doc/Applikationsbeschreibung-Logik.md) beschrieben.

### **Funktionsblöcke**

Kompliziertere logische Funktionen, die nur sehr aufwändig mit dem Logikmodul zu realisieren wären, sind als Funktionsblöcke verfügbar. Das Modul ist in der [Applikationsbeschreibung-Function](https://github.com/OpenKNX/OFM-FunctionBlocks/blob/v1/doc/Applikationsbeschreibung-FunctionBlocks.md) beschrieben.


## **Hinweise zu Hardware-Varianten**

Der RaumController ist eine generische Applikation, die auf unterschiedlicher Hardware läuft. Viele der enthaltenen Module sind unabhängig von jeglicher Hardware nutzbar, dazu gehören 

* Konfigurationstransfer
* Präsenzmelder (wenn er als VPM verwendet wird)
* Jalousiesteuerung
* Virtuelle Taster
* Zähler
* Zustandsautomaten
* Logiken
* Funktionsblöcke

Die hardwareabhängigen Module erfordern Einstellungen, die passend zu der gegebenen Hardware sind. Da es für Benutzer häufig nicht einfach zu erkennen ist, welche Einstellungen korrekt sind, werden in den folgenden Kapiteln die Einstellungen für die unterstützte Hardware vorgestellt.

Falls eine bestimmte Hardware nicht aufgeführt ist, bedeutet das, dass es keine speziellen Einstellungen für diese Hardware gibt. Die Module, die durch eine bestimmte Hardware nicht unterstützt werden, kann man durch den [Abgleich mit dem Gerät](https://github.com/OpenKNX/OGM-Common/blob/v1/doc/Applikationsbeschreibung-Common.md#abgleich-mit-dem-ger%C3%A4t) deaktivieren.

Der verwendete Name ist derjenige, der auf der Gerätekonsole für das Gerät ausgegeben wird, der Name in Klammern ist die eindeutige DEVICE_ID.

### OpenKNX REG1 Basismodul (REG1-Base)

#### Sensoren

Hier können Einstellungen vorgenommen werden, wenn ein I²C-Sensor am Erweiterungsstecker (der grüne oben) angeschlossen wurde.

### OpenKNX REG1 Basismodul V0 (REG1-Base-V0) 

#### Sensoren

Hier können Einstellungen vorgenommen werden, wenn ein I²C-Sensor am Erweiterungsstecker (der grüne oben) angeschlossen wurde.

### OpenKNX UP1 8xSensor (UP1-SEN-8x)

#### Sensoren 

Hier können Einstellungen vorgenommen werden, wenn ein I²C-Sensor am Anschluss E angeschlossen wurde.

#### Binäreingänge

Es sind 4 Binäreingänge verfügbar (Sichtbare Kanäle: 4):
Binäreingang 1 ist der Anschluss C1.
Binäreingang 2 ist der Anschluss C2.
Binäreingang 3 ist der Anschluss D1.
Binäreingang 2 ist der Anschluss D2.

#### Virtuelle Taster

Über die 4 Binäreingänge können bis zu 4 Taster abgefragt werden, wobei jeder Tasterkanal einem beliebigen Binäreingang zugeordnet werden kann.

### OpenKNX UP1 Präsenzmelder+ (UP1-PM-HF)

#### Sensoren 

Hier können Einstellungen vorgenommen werden, wenn ein I²C-Sensor am Anschluss J30 angeschlossen wurde oder ein Lichtsensor (VEML7700) oder ein Entfernungssensor (TOF400) verbaut wurde.

#### Präsenzmelder

Hier können Einstellungen vorgenommen werden, wenn ein Präsenzsensor (HLK2420) oder ein Lichtsensor (VEML7700) verbaut wurde.

#### Binäreingänge

#### Status LED

Hier ist nur eine LED einzustellen als Präsenz+Bewegungs-LED. Es ist eine RGB-LED verbaut, die auch extern über KO angesteuert werden kann.

### OpenKNX UP1 Taster (UP1-TAS-4x)

Dieser Taster kann über eine Erweiterung auch als 8-Fach-Taster (4 Wippen) betrieben werden. 

#### Binäreingänge

Die Binäreingägne sind folgendermaßen Vorbelegt:

* BI A: Taste links oben
* BI B: Taste links unten
* BI C: Taste rechts oben
* BI D: Taste rechts unten
* BI E: Taste links oben (Erweiterung)
* BI F: Taste links unten (Erweiterung)
* BI G: Taste rechts oben (Erweiterung)
* BI H: Taste rechts unten (Erweiterung)
* BI I: Anschluss I0
* BI J: Anschluss I1

#### Virtuelle Taster

Die Tasten können natürlich frei belegt werden. Üblicherweise verwendet man aber 2 oder - mit Erweiterung 4 Wippen. Dabei nutzt

* Wippe links: Binäreingang A und B
* Wippe rechts: Binäreingang C und D
* Wippe links (Erweiterung): Binäreingang E und F
* Wippe rechts (Erweiterung): Binäreingang G und H

#### Status LED

Hier ist nur eine LED einzustellen als Präsenz+Bewegungs-LED. Es ist eine RGB-LED verbaut, die auch extern über KO angesteuert werden kann.

#### Sensoren 

Hier können Einstellungen vorgenommen werden, wenn ein I²C-Sensor angeschlossen wurde, üblicherweise ist das ein SHT3x, der Temperatur und Luftfeuchte messen kann.


### Smart-MF 1TE REG (SMARTMF-1Wire-1CH)

wird nachgereicht

### Smart-MF Sensormodul V4 (SMARTMF-SEN-V4)

wird nachgereicht

### Smart-MF RealPresence 2.0 (SMARTMF-RP-V2)

wird nachgereicht

### Alle Presenzmelder von ABSmartHouse

#### Binäreingänge

Die Binäreingägne sind folgendermaßen Vorbelegt:

 * BI A: Anschluss A
 * BI B: Anschluss B

#### Status LED

Man kann 2 LED einstellen, die grüne LED ist LED 1 und wird für die Anzeige von Präsenz genutzt, die gelbe LED ist LED 2 und zeigt Bewegung an.

#### Sensoren 

Hier können Einstellungen vorgenommen werden, wenn I²C-Sensoren angeschlossen wurden. 

Der Multisensor ist für einen BME680 oder BME280, einen SCD40 oder SCD41 und einen VEML7700 vorbereitet.
Die Wandsensoren können mit einem BME680 und einen VEML7700 bestückt werden.
Der MR16-Sensor unterstützt nur einen VEML7700.

#### Präsenzmelder

Hier können Einstellungen vorgenommen werden, wenn ein Präsenzsensor (HLK2420) oder ein Lichtsensor (VEML7700) verbaut wurde.

## **Update vom Sensormodul 4.x**

Der RaumController ist eine updatefähige Applikation zum Sensormodul 4.x, das ist auch der Grund, warum die erste Version vom RaumController > 5.0 ist, das ist eines der Update-Kriterien der ETS.

Da die neue Applikation aber viele Änderungen beinhaltet, sind auch Vorarbeiten im Sensormodul **vor** den Update notwendig.

Als erstes (wie be jedem Update einer Applikation): Projekt exportieren, damit man einen Weg zurück hat.

Anschließend kann man das Gerät mit der Version 4.x kopieren und die Kopie parken - dann kann man nach dem Update die Geräte vergleichen, falls sich irgendwas anders verhält.

Wenn man im Sensormodul 4.x mehr als 16 Kanäle für Präsenzmelder verwendet hat: Kanalanzahl auf 16 reduzieren. Die Definitionen für Kanäle >16 kann man mit dem Konfigurationstransfer->Kanalkopie auf Kanäle <= 16 übertragen, falls man Lücken gelassen hat. Ansonsten sollte man diese Kanäle auf ein anderes Gerät übertragen. Hat man eine Gerätekopie gemacht, sind die Kanäle dort noch vorhanden. Auf dem aktualisierten Gerät sind die Kanäle nicht mehr verfügbar.

Wenn man im Sensormodul 4.x mehr als 10 Kanäle für Virtuelle Taster verwendet hat: Kanalanzahl auf 10 reduzieren. Die Definitionen für Kanäle >10 kann man mit dem Konfigurationstransfer->Kanalkopie auf Kanäle <= 10 übertragen, falls man Lücken gelassen hat. Ansonsten sollte man diese Kanäle auf ein anderes Gerät übertragen. Hat man eine Gerätekopie gemacht, sind die Kanäle dort noch vorhanden. Auf dem aktualisierten Gerät sind die Kanäle nicht mehr verfügbar.

Ferner haben sich einige KO-Nummern verschoben. Das ist unkritisch, die entsprechenden GA-Verknüpfungen bleiben erhalten. Falls allerdings in Logiken Eingänge mit internen KO-Verknüpfungen genutzt wurden, muss man schauen, ob die jetzt noch auf die KO-Nummern zeigen, die man erwartet. Dazu ist ein Vergleich mit dem zu Anfang Kopierten Sensormodul angeraten.

> ***Tipp:*** Referenzen auf KO-Nummern im Logikmodul können leicht auf der Seite "*Übersicht interne Verknüpfungen*" angepasst werden.


Folgende KO-Nummern haben sich verschoben:

### **Änderung von zentralen KO-Nummern (in Common):**


| KO                               | alt | NEU (in 5.1)   | Kommentar                                |
|----------------------------------|-----|----------------|------------------------------------------|
| In Betrieb                       | 1   | 1              | (unverändert)                            |
| **Uhrzeit**                      | 2 * | 2              | KO war bislang geteilt mit Uhrzeit/Datum |
| Datum                            | 3   | 3              | (unverändert)                            |
| **Uhrzeit/Datum**                | 2 * | 4              | Separiert von KO 2 Uhrzeit.              |
| **Sommerzeit aktiv**             | 10  | 5              |                                          |
| **Speichern**                    | 11  | 6              |                                          |
| Diagnose                         | 7   | 7              | (unverändert)                            |
| **Urlaub**                       | 4   | 15             |                                          |
| **Welcher Feiertag ist heute?**  | 5   | 16             |                                          |
| **Welcher Feiertag ist morgen?** | 6   | 17             |                                          |
| **LED sperren**                  | 8   | 18             | (nicht in allen Applikationen vorhanden) |
| **Buzzer sperren**               | 9   | 19             | (nicht in allen Applikationen vorhanden)        |


\*: Doppelbelegung der KO-Nummer. Einblendung war abhängig von Konfiguration.

### **Änderung von KO-Nummern im Sensormodul:**


| KO                               | alt | NEU (in 5.1)   
|----------------------------------|-----|----------------
| Sensorwerte anfordern            | 43  | 43             
| Temperatur                       | 60  | 45             
| Extern: Temperatur 1             | 70  | 46             
| Extern: Temperatur 2             | 71  | 47             
| Luftfeuchte                      | 61  | 48             
| Extern: Luftfeuchte 1            | 72  | 49             
| Extern: Luftfeuchte 2            | 73  | 50             
| Luftdruck                        | 62  | 51             
| Extern: Luftdruck 1              | 74  | 52             
| Extern: Luftdruck 2              | 75  | 53             
| VOC                              | 63  | 54             
| Extern: VOC 1                    | 76  | 55             
| Extern: VOC 2                    | 77  | 56             
| CO2                              | 64  | 57             
| CO2-VOC                          | 65  | 58             
| Extern: CO2 1                    | 78  | 59             
| Extern: Co2 2                    | 79  | 60             
| Helligkeit                       | 87  | 61             
| Extern: Helligkeit 1             | 80  | 62             
| Extern: Helligkeit 2             | 81  | 63             
| Entfernung                       | 88  | 64             
| Extern: Entfernung 1             | 82  | 65             
| Extern: Entfernung 2             | 83  | 66             
| Taupunkt                         | 66  | 85             
| Behaglichkeit                    | 67  | 86             
| Luftqualitätsampel (1-6)         | 68  | 87             

### **Alle KO vom Virtuellen Taster haben sich verschoben:**
- Beginn der KO-Nummern vom Virtuellen Taster beim Sensormodul 4.x: 1220
- Beginn der KO-Nummern vom Virtuellen Taster beim RaumController 5.1: 610

Somit hat sich jede KO-Nummer vom Virtuellen Taster um den Wert -610 verschoben.

### **Alle KO vom Binäreingang haben sich verschoben**
- Beginn der KO-Nummern vom Binäreingang beim Sensormodul 4.x: 45
- Beginn der KO-Nummern vom Binäreingang beim RaumController 5.1: 1320

Somit hat sich jede KO-Nummer vom Binäreingang um den Wert +1275 verschoben.

### **Alle KO vom Analogeingang haben sich verschoben**
- Beginn der KO-Nummern vom Analogeingang beim Sensormodul 4.x: 56
- Beginn der KO-Nummern vom Analogeingang beim RaumController 5.1: 1330

Somit hat sich jede KO-Nummer vom Analogeingang um den Wert +1274 verschoben.

### **Update der Applikation**

Das Update führt man durch wie in der OpenKNX-Dokumentation beschrieben: [Update der Produktdatenbank in der ETS](https://openknx.atlassian.net/wiki/spaces/OpenKNX/pages/9469953/Update+der+Produktdatenbank+in+der+ETS#Wie-aktualisiere-ich-ein-Ger%C3%A4t%3F).

#### **Nach dem Update**

Da sich seit dem letzten Release vom Sensormodul unser KNX-Stack stark verändert hat, erfordert auch das Firmware-Update einen manuellen Schritt. Nach einem Firmware-Update ist die PA wieder 15.15.255 und muss erneut auf den alten Wert gesetzt werden. Bitte dazu auch die Hinweise zum Aktualisieren der[Geräte-Firmware](https://openknx.atlassian.net/wiki/spaces/OpenKNX/pages/655484/Ger+te-Firmware#Nach-der-%C3%9Cbertragung) beachten.




