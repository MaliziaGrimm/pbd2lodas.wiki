**Was macht pbd2lodas?**
Vorerfassung von Bewegungsdaten für das DATEV Lohnprogramm Lodas. Getestet mit Lodas 10.8.

#Anwendung#
 
die Vollversion V0.3a ist für Steuerberater und Mandanten nutzbar. 
Nach dem Programmstart ist einmalig die Konfiguration anzulegen. Es werden die Beraternummer und Mandantennummern abgefragt. Danach können 5 feste Lohnarten für Stunden und 5 feste Lohnarten für Beträge hinterlegt werden. 
Die Anlage aller 10 Lohnarten wird empfohlen.
Die Grundeinrichtung ist erledigt.
Ab jetzt kann jeden Monat das Tool gestartet werden, der Abrechnungsmonat wird gewählt und dann können Stunden und Beträge gebucht werden pro Mitarbeiter.
*NEU Für neue Arbeitnehmer ist ein Personalfragebogen vorhanden, in diesem werden viele Felder für die Lohnabrechnung erfasst. 
Nach Abschluss der Erfassung - aber spätestens vor der Lohnabrechnung - kann ein Protokoll erstellt werden - danach wird ein  Konvertierungslauf gestartet. 
Die erzeugte Datei kann in Lodas importiert werden. 

FAQ:
 
## F: Wie wird geprüft ob die Personalnummer vorhanden ist? ##
es erfolgt keine Prüfung auf vorhandene Personalnummern
es kann jede Zahl zwischen 1 und 99999 als Personalnummer erfasst werden, die Personalnummer wird in jedem Fall in die Bewegungsdaten in Lodas eingespielt, mit Fehlerhinweis, falls diese nicht vorhanden ist

## F: Kann ich mehrfach pro Monat Daten erfassen ##
ja, es kann mehrfach die Erfassung verwendet werden. Es ist auch nicht notwendig immer am (Tages-)ende einen Konvertierungslauf zu starten. Es kann auch mehrfach konvertiert und in Lodas importiert werden, die Daten können auch gesammelt und am Ende übertragen werden.

## F: sehe ich meine erfassten Daten? ##
es kann die Datei abrechnungsdaten.txt im Ordner /daten mit jedem Textprogramm geöffnet werden.
es gibt eine Protokoll Ausgabe, eine pdf Datei zeigt den Inhalt der Datei abrechnungsdaten.txt

## Anpassungen / Erweiterungen auf Kundenwunsch sind ausdrücklich möglich! ##