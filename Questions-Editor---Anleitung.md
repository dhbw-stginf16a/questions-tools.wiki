# Installieren der Anwendung

Die Aktuelle Version kann [hier](https://github.com/dhbw-stginf16a/questions-tools/releases) bezogen werden. Die Anwendung muss nicht installiert werden. Es ist allerdings empfehlenswert die **Exe** oder **Jar** Datei an einen geeigenten ort abzuspeichern und (unter Windows) als standard Programm für ***.qepr** Dateien einzustellen.

## Update

Um auf eine neue Version zu wechseln muss die **Exe** oder **Jar** einfach durch die neue Datei ersetzt werden.

# Den Editor nutzen

## Öffnen eines Projekts

Ein Projekt kann entweder aus der Anwendung  über **Datei > Öffnen** oder direkt aus dem Explorer geöffnet werden. 

## Kategorien

+ __*Erstellen:*__    Eine neue Kategorie kann über **Bearbeiten > Neue Kategorie** erstellt werden. Anschließend muss ein Name für die Kategorie vergeben werden.    
(**!Die Anwendung ist noch nicht in der Lage Doppelte Kategorien zu erkennen. Neue Kategorien sind also mit Vorsicht zu erstellen, um die Daten nicht zu beschädigen**)
+ __*Umbenennen:*__   Durch **_Rechtsklick_ > Umbenennen** auf die Kategorie kann der name der Kategorie geändert werden.
+ __*Löschen:*__    Durch **_Rechtsklick_ > Löschen** kann die Kategorie gelöscht werden, wenn sich in ihr keine Fragen befinden.

## Fragen

+ __*Erstellen:*__    Eine neue Frage kann über **_Rechtsklick_ > Neue Frage** auf die jewilige Kategorie erstellt werden.
+ __*Löschen:*__    Durch **_Rechtsklick_ > Löschen** kann die Frage gelöscht werden. 

Um eine Frage zu bearbeiten, muss diese in der Liste ausgewählt werden. Anschließend kann die Frage im unteren Bereich der Anwendung bearbeitet werden. Die Änderungen sollten sich in Echtzeit auf die Tabelle auswirken.

#### Sonderfälle

+ Das Verschieben einer Frage in eine andere Kategorie ist aus dem Editor nicht möglich, kann allerdings im Explorer unter anpassung der zugrundeliegenden **JSON** Datei durchgeführt werden.
+ Sollte einmal eine Kategorie doppelt gespeichert worden sein, müssen die **JSON** Datein im Explorer Manuel aussortiert werden und die ***.qepr** Datei angepasst werden.


## Speichern

Um das Project zu speichern, kann **Datei > Speichern/Speichern unter** oder alternativ die Tastenkombination **Strg + S** genuzt werden.    

**!Derzeit warnt die Anwendung den Nutzer nicht vor dem Beenden, wenn die Daten noch nicht gespeichert sind. Um Probleme zu vermeiden sollte regelmäßig gespeichert werden!**

## Exportieren des Fertigen Models

**!Diese Funktion ist zwar verfügbar, aber nicht in den Questions Editor integriert!**

# Probleme

Bei Problemen(Bugs) mit der Software können diese [hier](https://github.com/dhbw-stginf16a/questions-tools/issues/new?assignee=DorianCzichotzki;labels=bug) eingetragen werden.

# Geplante Funktionen
- Auto Speichern
- Filter nach Status
- Suche nach Fragen
- Export Tool einbinden