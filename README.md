# SkyWars für Paper 1.21.5

## Jar bauen (ohne eigene Programme)
1. Kostenloses GitHub-Konto, neues Repository.
2. Alle Dateien hochladen. Falls der Ordner `.github` fehlt: "Add file > Create new file",
   Name `.github/workflows/build.yml`, Inhalt hineinkopieren.
3. Tab "Actions" > build > letzter Lauf > unter "Artifacts" `SkyWars-jar` laden und entpacken.

Alternativ lokal mit JDK 21 und Gradle 9: `gradle build` (Jar in build/libs).

## exaroton
1. Server-Software: Paper 1.21.5.
2. Unter "Dateien" die Jar in den Ordner `plugins` hochladen, Server starten.
3. In der Konsole: `op DEINNAME`

## Schnelltest (2 Spieler)
1. An einen freien Ort stellen: `/sw setlobby`
2. `/sw generate` (Testkarte 200 Blöcke östlich)
3. Zweiten Spieler joinen lassen, Countdown läuft automatisch.

## Eigene Karte
Alles in die Welt bauen (Kisten setzen), dann `/sw pos1`, `/sw pos2` (gegenüberliegende Ecken),
`/sw clearspawns`, auf jeder Insel `/sw addspawn`, dann `/sw save`.
Die Lobby muss außerhalb dieses Bereichs liegen. Kisten in der Mitte bekommen besseren Loot.

## Spieler
`/sw kit`, `/sw stats`, `/sw leave` (zuschauen). Kompass: Rechtsklick = nächstes Ziel, Linksklick = Partikelspur.
