## Konfiguration (in Datei `hangomat-configuration.php`)
### Parameter `moeglicheBuchstaben` (erlaubte Zeichen)
Seit Version 2017.12.31 kann man nahezu JEDES Zeichen ("Buchstabe"), also auch Umlaute wie `Ö`, `Ä` oder Satzzeichen wie `-` verwenden.
Verbotene Zeichen sind
* Leerzeichen (Space): ` `
* Unterstrich: `_`

Passen Sie in der Konfigurationsdatei den Parameter `moeglicheBuchstaben` zum Beispiel so an, um deutsche Umlaute, das `ß` und einen Bindestrich hinzuzufügen:
```
#### ???ERLAUBTE BUCHSTABEN???
$hmconfig['moeglicheBuchstaben'] = 'AÄBCDEFGHIJKLMNOÖPQRSßTUÜVWXYZ-';
```
Die Reihenfolge der Zeichen ist beliebig wählbar und wirkt sich auf die Reihenfolge der angezeigten, klickbaren Buchstabenfelder aus. Nur bei einem bereits laufenden Wort bleibt die alte Reihenfolge erhalten.

Änderungen an `moeglicheBuchstaben` sind jederzeit möglich, auch, wenn Worte schon vor der Umkonfiguration angelegt wurden; sogar Zeichen aus `moeglicheBuchstaben` nachträglich entfernen. Hangomat hat jetzt entsprechende Prüf-Routinen drinnen, damit auch bereits in der DB angelegte Suchworte durchlaufen können.

## Parameter `createHangomatTables` hinfällig
Ist veraltet und wird nicht mehr vom Code verwendet. Fehlende Tabellen werden jetzt immer angelegt, da der Hangomat-Code sonst noch verquaster würde.
Ist also egal, welcher Wert eingestellt ist.
Wenn Sie wollen, können Sie den Block aus der Konfigurationsdatei entfernen:
```
#### ???HANGOMAT-TABELLEN ANLEGEN, WENN SIE NOCH NICHT EXISTIEREN???
#### !Voreinstellung: true für JA!
#### Kann dauerhaft auf true bleiben.
#### Setzen Sie auf false für NEIN.
$hmconfig['createHangomatTables'] = true;
```
## Hangomat-Administration
Es wurden zwei Buttons hinzugefügt, weil's mir beim Testen zu blöd wurde, immer wieder in die DB zu wechseln. "Kein Superluxus, aber beim Testen ggf. hilfreich."
### `Lösche deine IP in Datenbank`
Es wird der eigene Eintrag (also der des angemeldeten Admins) aus der DB-Tabelle `hangomat_liste` gelöscht. Damit wird eine bestehende Blockade für erneute Buchstaben-Auswahl und Lösungsworteingabe entfernt.
### `Lösche ALLE IPs in Datenbank` (TRUNCATE)
Alle gespeicherten Blockaden (also aller Benutzer) für erneute Buchstaben-Auswahl und Lösungsworteingabe werden aus der DB-Tabelle `hangomat_liste` entfernt.
Normalerweise geschieht das ja nur bei einem Tagwechsel oder, wenn ein neues Wort an den Start geht.