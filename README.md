# Finance Dashboard

Statisches Finanz-Dashboard mit drei Seiten — rein clientseitig, ohne Tracking, ohne Cookies:

- **index.html** — Markt-Klima, Watchlists (umschaltbar oben rechts), News, Sonntags-Radar über 160 Werte
- **chancenradar.html** — Chancen-Score, Risikoradar und Branchenanalyse für 160 Werte
- **markt-kompass.html** — Markttrends, Branchenwirkungen und Frühwarnsignale aus aktuellen Nachrichtendaten

## Watchlists

Oben rechts auf der Startseite kann zwischen vordefinierten Watchlists gewechselt werden (Standard: „Allgemein", 15 Werte aus verschiedenen Branchen und Regionen). Die Listen werden in einer JSON-Konfiguration gepflegt und per Automatisierung aktualisiert — Besucher können sie nur lesen.

## Datenquellen

- Kursdaten: Yahoo Finance (yfinance, Batch-Downloads)
- Analystenkonsens: Yahoo Finance (Kauf/Halten/Verkaufen, Kursziele)
- Nachrichten: Finnhub General News (free tier), Tagesschau (Startseite + Konjunktur), Börse Frankfurt News-RSS
- Keine API-Schlüssel im Frontend, keine kostenpflichtigen Dienste

## Kennzahlen

- **1-Jahres-Kursentwicklung**: Kursperformance (adjustierte Closes), ohne Dividenden-Rendite
- **Watchlist-Performance**: gleichgewichtet — jeder Ticker wird auf seinen Startwert (= 100) normalisiert, dann wird der Mittelwert je Handelstag gebildet. Keine Dividenden, keine Marktkapitalisierungsgewichtung.
- **Chancen-Score**: Potenzial (Kaufquote + Upside) 50 P, Trend (SMA200, SMA-Kreuz, 52W-Nähe) 35 P, Momentum (Änderung Kaufquote/Kursziel) 15 P
- Fehlende Daten werden als „—" angezeigt, nie geschätzt

## Aktualisierung

Die Seiten werden von einer lokalen Automatisierung (OpenClaw) nach jedem Datenlauf neu generiert — werktags 2× täglich, sonntags der vollständige 160-Werte-Sammler.

## Hinweis

Keine Anlageberatung. Alle Daten sind mit Quellenfehlern behaftet; Analystenschätzungen können abweichen. Es werden keine persönlichen Depotdaten veröffentlicht.
