[![English](https://img.shields.io/badge/Language-English-blue)](CHANGELOG.md)
[![Deutsch](https://img.shields.io/badge/Sprache-Deutsch-blue)](CHANGELOG.de.md)

# Neu in Caveland Revive

## 1.5.2 (9. Dezember 2026)

### Lager
- **Sehen, ob ein neues Lager angebunden ist:** beim Platzieren wird der Umriss eines Lagers grau, wenn kein anderes Lager nahe genug ist, um ihm Material weiterzugeben. Lager 1 bis 3 und das Starthaus bilden ein Netz, der Supermarkt und der Drugstore ein eigenes für Lebensmittel.
- **Lager geben Anfragen weiter:** braucht eine Baustelle Material, das zu weit weg ist, fragen die Lager in ihrer Nähe manchmal die Lager in deren Nähe, und so weiter. Ein Zwerg bringt das Material dann direkt zur Baustelle. Je leichter der Level, desto öfter hilft das.
- **Baustellen von Häusern reichen weiter:** sie holen Material jetzt aus Lagern, die so weit weg sind, wie es Lager untereinander können.
- **Ein paar Bretter im Starthaus:** kann ein Lager nicht gebaut werden, weil die ganze Kolonie keine Bretter hat, findet das Starthaus ein paar, wenn die Zwerge hart genug suchen.

Im Level „Extrem“ gilt davon nur die größere Reichweite.

### Tastatur
- **Strg+S speichert das Spiel** direkt in seine Datei. Nur ein Spiel, das noch keinen Namen hat, fragt nach einem. F2 öffnet weiterhin den Speichern-Dialog.

## 1.5.1 (9. Dezember 2026)

- **Der Zauberer lässt sich wieder schließen:** bei vergrößerter Oberfläche (F6 oder eine Windows-Anzeigeskalierung über 100 %) öffnete sich sein Fenster zu klein und ohne Knöpfe, und das Spiel blieb angehalten. Sein Video wächst jetzt auch mit der Oberfläche. Die Übersichtskarte und die Baupläne öffnen sich ebenfalls wieder in voller Größe.
- **Absturz behoben:** das Spiel konnte abstürzen, wenn das letzte noch nicht gebaute Stück einer Leiter, eines Tunnels oder einer Brücke knapp außerhalb der Ansicht lag.

## 1.5 (9. Dezember 2026)

### Tastatur
- **Scrollen mit den Pfeiltasten oder W, A, S, D:** die Ansicht gleitet jetzt gleichmäßig, solange die Taste gedrückt ist, statt um einen halben Bildschirm zu springen. Mit gedrückter Umschalttaste geht es doppelt so schnell. W, A, S und D können keinem Merkzettel mehr zugewiesen werden.
- **In den Tempeln** steuern W, A, S, D den Zwerg wie die Pfeiltasten, und Tab / Umschalt+Tab wechseln zum nächsten / vorigen Zwerg.

### Fenster
- **Auf größeren Bildschirmen gespeicherte Spiele passen wieder:** das Fenster bleibt auf dem Bildschirm, und die Spielansicht wird kleiner, bis die Kamerafenster daneben Platz haben, mit demselben Abstand wie vorher.

## 1.4 (5. Dezember 2026)

### Vorausplanen
- **Die nächste Baustelle planen, bevor die letzte fertig ist:** ein Tunnel, eine Leiter oder Brücke kann jetzt auf einem Feld einer Baustelle beginnen oder enden, die noch gebaut wird. Sie wartet („Wartet auf die Baustelle davor“) und beginnt von selbst, sobald dieses Feld fertig ist. Kann sie nicht mehr gebaut werden, entfernt sie sich selbst.
- **Geplantes und noch nicht Gebautes bleibt sichtbar:** geplante Tunnel, Leitern und Brücken zeigen ihre ganze Länge in Grau, auch hinter Fels, der noch nicht gegraben ist. 

### Spielen
- **Leertaste** wählt wieder das Werkzeug, das du zuletzt benutzt hast.

### Lager
- **Sammelplätze geben ab:** Baustellen können jetzt Material von einem Lagerplatz holen, der es von überall einsammelt, aber nur, wenn kein anderer Platz es hat. Bisher blieb das Material dort gesperrt, bis der Platz voll war.

## 1.3 (3. Dezember 2026)

### Warum geht hier nichts weiter?
- **Ein blinkendes „i“ über festhängenden Baustellen:** wartet eine Leiter, Brücke, ein Tunnel oder ein Haus schon eine Weile, erscheint darüber ein „i“. In leichten Leveln nach 30 Sekunden, in schweren nach ein paar Minuten. Ein Klick auf das „i“ wählt die Baustelle aus.
- **Der Grund im Infoblatt:** neben dem „i“ steht, worauf die Baustelle wartet, z. B. „Material fehlt: Holz“, „Nicht in Reichweite: Bambus“, „Alle Zwerge sind beschäftigt“ oder „Kein Weg hierher“, wenn kein Zwerg die Baustelle überhaupt erreichen kann.
- **Baustellen geben nicht mehr auf:** eine Leiter oder Brücke, die lange gewartet hat, verschwand früher von selbst. Jetzt wartet sie weiter, bis du sie entfernst.

### Schärfer auf großen Bildschirmen
- **Folgt der Anzeigeskalierung von Windows:** das Spiel startet mit der Oberflächengröße, die zu deinem Bildschirm passt, und wird von Windows nicht mehr unscharf gezeichnet.
- **F6 (Oberfläche vergrößern)** hat mehr Stufen: 1x, 1,25x, 1,5x, 1,75x, 2x, 2,5x und 3x.
- **Scharfe Schrift** im Infoblatt und in den Listen, bei jeder Oberflächengröße.

### Zwerge
- **Tempel:** die Zwerge darin warten, bis die Gruppe vollständig ist, statt nach einer Weile zu gehen. Kommen nicht genug Zwerge, gehen sie; ein freier Zwerg, der näher ist, übernimmt den Platz von einem, der noch weit weg ist.

### Spielen
- **F7** schaltet jetzt zwischen normal, schnell und sehr schnell um.

### Spielstände
- Neue Spielstände merken sich auch die Oberflächengröße, ob die Musik an oder aus ist, und worauf die Baustellen warten.

### Behoben
- Der Musik-Knopf zeigte in einem neuen Spiel „an“, auch wenn die Musik aus war.

## 1.2 (30. November 2026)

### Immer auf dem neuesten Stand
- **Update-Knopf im Hauptmenü:** unten rechts. „Nach Updates suchen“ fragt einmal bei GitHub nach, ob es eine neue Version gibt; „Neue Version!“ blinkt, wenn es eine gibt.
- **Update-Seite:** zeigt, welche Version du spielst, was seitdem neu ist, und führt mit einem Klick zum Download.
- **Du entscheidest:** Caveland geht nur online, wenn du es willst. Auf Wunsch setzt du auf der Update-Seite das Häkchen „Beim Start automatisch nach neuen Versionen suchen“. Über dich und deine Spielstände wird nichts gesendet. Nur GitHub sieht dabei deine IP-Adresse.

### Außerdem neu
- **F6 (Oberfläche vergrößern)** schaltet jetzt immer zwischen 1x, 2x und 3x um; das Fenster behält seine Größe.

## 1.1.1 (29. November 2026)

- **Absturz behoben:** das Spiel konnte abstürzen, wenn ein Puzzlestück ins Bild kam.

## 1.1 (27. November 2026)

### Größere Bildschirme, größere Höhlen
- **Spielfenster anpassbar:** an der unteren rechten Ecke des Rahmens um die Höhle ziehen und die Ansicht so groß machen, wie man möchte. Knöpfe, Zauberer und Infoleiste rücken mit, die Infoleiste bleibt mittig unter der Ansicht.
- **Fenster und Vollbild:** das Spielfenster vergrößern oder maximieren, und die Höhlenansicht wächst mit.
- **Zoom mit dem Mausrad:** von 50 % (viel mehr von der Höhle sehen) bis 400 %, immer um den Mauszeiger herum.
- **Bedienoberfläche vergrößern mit F6:** 1x, 2x oder 3x für hochauflösende Bildschirme. Angeboten werden nur die Größen, die auf den Bildschirm passen.

### Schöneres Bild
- **Weicheres Licht:** Licht und Dunkelheit in den Höhlen haben jetzt weiche, gleichmäßige Übergänge statt sichtbarer Stufen.
- **Flüssigeres Scrollen:** beim Scrollen oder Ziehen der Ansicht wird das Bild auch zwischen den Spielschritten neu gezeichnet; das Spiel selbst läuft dadurch nicht schneller.

### Kamerafenster
- Kamerafenster außerhalb der Infoleiste lassen sich jetzt an ihren Rändern **vergrößern und verkleinern**. Zurück in der Infoleiste rasten sie wieder in ihrer normalen Größe ein.
- Kamerafenster aus einem Spielstand landen immer auf einem freien Platz in der Infoleiste, auch wenn sich die Anordnung inzwischen geändert hat.

### Spielen
- **Schneller Modus mit F7:** das Spiel läuft doppelt so schnell; nochmal F7 schaltet zurück
  auf normales Tempo. Die Titelleiste zeigt, wenn der schnelle Modus an ist.
- **Laden aus dem Hauptmenü:** die Musik beginnt jetzt erst, wenn der geladene Spielstand da
  ist, nicht schon, während der Laden-Dialog noch offen ist.

### Spielstände
- Spielstände aus Version 1.0 und aus dem Spiel von 1996 laden wie bisher.
- Neue Spielstände merken sich zusätzlich die Größe der Ansicht und den Zoom.

## 1.0 (24. November 2026)

Die erste Version von Caveland Revive, 30 Jahre nach dem Original.

- **Läuft auf heutigem Windows:** das Spiel von 1996, neu gebaut für Windows 10 und 11, 64 Bit.
- **Eine einzige Datei:** alle Spieldaten stecken in `Caveland-Revive.exe`. Herunterladen,
  starten, spielen: keine Installation, keine CD.
- **Deutsch und Englisch** in derselben Datei. Das Spiel nimmt die Sprache von Windows;
  `/deutsch` oder `/english` legt sie fest.
- **Musik:** die Original-Lieder von Caveland, jetzt mit weichen Überblendungen von einem Lied zum nächsten.
- **Scrollen** auch mit der linken Maustaste (ziehen), nicht nur mit der rechten.
- **Credits** im Hauptmenü: das Team von 1996 und ein paar Worte an die Fans.
- Einige kleine Fehler von 1996 behoben.
