# Neon Breaker – Projektnotizen

- Ein Handy-Spiel (Mauer zerschiessen) in einer einzigen Datei `index.html`; veröffentlicht über GitHub Pages: https://jeangi71-dev.github.io/Neon-Breaker/ (jeder Push auf `main` geht live).
- Design «B · Retro-Spielhalle» (13.12.2026, vom Nutzer gewählt aus drei Entwürfen in `entwuerfe/`): schwarzer Grund, Pixelschrift (Consolas/monospace), Röhrenbildschirm-Linien (`.crt`), Regenbogen-Mauer nach Reihen, Steine mit Pixelkanten, eckiger Ball, hellgrauer Schläger mit roten Enden.
- Bedeutung der Steine: normale Steine = Reihenfarbe; weisser Innenrahmen = 2 Treffer, zusätzlicher Punkt = 3 Treffer; grau mit Nieten = unzerstörbar; schwarz mit farbigem Rahmen + Symbol = Extra; weiss mit «?» = Zufall.
- Aufbau: Anzeige oben (1UP, LEVEL, HI-SCORE), Spielfeld füllt den Rest, unten Leben (kleine Schläger) und «❚❚ MENÜ». Keine Knöpfe unter dem Spielfeld. Start durch Tippen aufs Feld.
- Menü (`#menu`) = Pause: Weiter, Neustart, Mischen, Ton, Highscores, Geschwindigkeit, Erklärung der Extras. Bei GAME OVER öffnet ein Tippen das Menü mit NEUSTART. Wechselt man die App, pausiert das Spiel.
- Mauer-Lage: `levelBuild` setzt `levelGrid.top` so, dass die Mauer bei ca. 52 % der Feldhöhe endet (kurzer Weg vom Schläger zu den Steinen). Alle Stein-Positionen nutzen `levelGrid.top`, nie eine feste Zahl. Why: vorher stand die Mauer oben fest, beim Spielen wurde das Feld höher und der Ball brauchte zu lange.
