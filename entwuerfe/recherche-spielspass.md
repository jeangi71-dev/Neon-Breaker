# Recherche: Was macht ein Breakout-Spiel lustig? (13.12.2026)

Zusammenfassung der Agenten-Recherche (Quellen u. a. Game Developer «Breaking Down Breakout», «Shatter solved the Breakout problem», Vortrag «Juice it or lose it», «The Art of Screenshake», Xbox-Barrierefreiheit XAG 117/118, Peggle, Wizorb, Arkanoid, DX-Ball 2). Zahlen teils Faustwerte.

## Levels
- 10 Welten × 10 Levels; Level 5 = Sonderlevel, Level 10 = Boss.
- Erste Levels kurz (45–90 s), später 2–3 min, max. ~4 min.
- Neue Steinarten schrittweise: 2 Treffer ab ~6, 3 Treffer ab ~21, unzerstörbar ab ~15 (max. 15 %), nie als Labyrinth um den letzten Stein.
- Hilfe beim letzten Stein: ≤ 3 Steine übrig und 10 s kein Treffer → Ball leicht hinziehen oder Hilfsball.
- Level endet sofort beim letzten Stein, mit kurzer Zeitlupe.

## Extras
- ca. 15 % pro Stein, Pech-Schutz (nach 8 Steinen ohne Extra sicher eins), max. 2 gleichzeitig fallend.
- ~75 % gute, ~25 % schlechte (rot, erst ab Welt 3: schmaler Schläger, schneller Ball).
- Wirkdauer 10–15 s mit Restzeit-Balken.

## Motivation
- 1–3 Sterne pro Level (geschafft / ohne Lebensverlust / unter Zielzeit), Level-Karte, Sterne öffnen Welten.
- Münzen aus Steinen für kleinen Laden (Startextra, Leben).
- Kombo: Steine ohne Schlägerkontakt; ab 3–5 Anzeige «COMBO x5», Punkte ×2/×3; Sprüche «NICE!», «GREAT!», «WAHNSINN!».
- Keine täglichen Belohnungen (Druck), kein Server nötig.

## Spielgefühl
- Stein: kurz weiss aufblitzen, 8–12 Pixel-Partikel; Wackeln nur bei Bomben/Leben verloren (Trauma-Modell, max. 8 px).
- Treffer-Pause: normaler Stein 0–30 ms, letzter Stein 120–200 ms.
- Tonhöhe steigt bei Serie (Dur-Tonleiter).
- Ball streckt/quetscht sich, Leuchtspur; Schläger federt.
- Steine fallen beim Levelstart mit kleiner Verzögerung ein.
- Pixel-Feuerwerk und Sterne am Levelende.
- Handy: Schläger 40–60 px über dem Finger oder relative Steuerung; gestrichelte Ziel-Linie vor dem Abschuss.
- Barrierefreiheit: Wackeln abschaltbar (ist eingebaut), Blitze ≤ 3/s, «Bewegung reduzieren» beachten.
