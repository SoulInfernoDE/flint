# Änderungsprotokoll

> Deutsche Fassung. Englisches Original: [CHANGELOG.md](CHANGELOG.md)

Alle nennenswerten Änderungen werden hier festgehalten. Das Format folgt [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), die Versionen folgen [Semantic Versioning](https://semver.org/lang/de/).

## [0.1.0] - 2026-11-29

### Hinzugefügt

- Schlachtfeld-Panel: Lobby nach Platzierung mit Tavernenstufe, Leben und Rüstung, ausgeschiedenen Spielern, dir, deinem nächsten Gegner und dem aktuellen Kampf; zuletzt gesehenes Brett eines Gegners beim Überfahren mit der Maus; dein Brett; Tavernenstufe und Gold
- Völker der Lobby, bestätigt anhand der im Spiel gesehenen Diener, mit den gesperrten Völkern, sobald alle bekannt sind
- Dienerliste nach Stufe in einem eigenen Overlay-Fenster, gefiltert nach den Völkern der Lobby (Diener nur für Duos nur in Duos)
- Sitzungsrückblick: Das Panel zeigt Partien, durchschnittliche Platzierung und Top-4-Ergebnisse der aktuellen Sitzung; Flints Seite im Launcher listet alle aufgezeichneten Partien und beginnt auf Wunsch eine neue Sitzung
- Filter nach Schlüsselwörtern in der Dienerliste (Kampfschrei, Todesröcheln, Mobilisieren, Gottesschild und weitere, benannt wie im Spiel)
- Deck-Tracker für Partien mit Deck: die Liste des gewählten Decks (von overLay, aus Hearthstones `Decks.log`) mit verbleibenden Exemplaren, Ziehchancen und Deckgröße; bei Leihdecks die bisher gesehenen Karten
- Gegner-Tracker: die Hand des Gegners mit dem Zug, in dem jede Karte hinzukam (Starthand, Münze, erschaffene und zurückgekehrte Karten) und den auf der Hand veränderten Karten, die gespielten Karten nach Zug und seine Deckgröße; startet er mitten in einer Partie, holt er sie nach
- Zähler unter Deck- und Gegner-Tracker: Angriff auf dem Brett, nächster Erschöpfungsschaden, Leichen (Todesritter), gespielte Zauber und ihre Zauberschulen sowie ein Zugtimer
- Geheimnis-Helfer: mögliche Geheimnisse des Gegners nach Klasse und Format, bei den Standard-Geheimnissen automatisch ausgeschlossen, wenn ihr Auslöser ohne Reaktion verstrich, und von Hand
- Vorbereitete Karten auf der Hand des Gegners: der Rabatt und sein Zug sowie die Vorbereiten-Karten, die die verdeckte Karte sein kann (die Vorbereiten-Karten stehen in einer Liste, weil die Kartendaten noch keine Mechanik dafür haben)
- Kartennamen in der Sprache des Spiels und Heldenbilder von HearthstoneJSON, 24 Stunden im Mod-Speicher von overLay zwischengespeichert
- Übersetzungen auf Englisch und Deutsch
- Logos (CC BY-SA 4.0)
