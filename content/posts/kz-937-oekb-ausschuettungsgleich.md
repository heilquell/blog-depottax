---
title: 'KZ 937 / ausschüttungsgleiche Erträge richtig melden — OeKB, Anschaffungswerts-Korrektur und der Schwarzfonds-Strafzuschlag (Österreich 2026)'
seotitle: 'KZ 937: ausschüttungsgleiche Erträge melden'
date: 2026-06-02
lastmod: 2026-12-11
description: 'Praktischer Leitfaden für KZ 937 in der E1kv: ausschüttungsgleiche Erträge aus thesaurierenden Fonds und ETFs. Mit Beispiel, OeKB-Abfrage pro ISIN, der oft übersehenen Anschaffungswerts-Korrektur und der 90%-Pauschale für nicht-gemeldete Fonds.'
keywords: ['KZ 937', 'ausschüttungsgleiche Erträge', 'OeKB Steuerdaten', 'thesaurierender ETF Steuer', 'Schwarzfondsbesteuerung', 'Investmentfondsgesetz', 'Anschaffungswerts-Korrektur', 'E1kv KZ 937', 'IBKR Österreich Steuer', 'meldepflichtiger Fonds']
tags: ['E1kv', 'Kennzahlen', 'OeKB', 'Thesaurierer', 'Investmentfonds', 'Österreich']
---

# KZ 937 / ausschüttungsgleiche Erträge — die häufigste Stolperfalle bei thesaurierenden ETFs

> **Stand:** 2026-06-02, aktualisiert 2026-12-11 · **Lesezeit:** ~9 Minuten · **Gilt für:** AT-Privatpersonen, Beilage E1kv „ohne KESt-Abzug", Steuerjahr 2025

Wenn Du **thesaurierende Fonds oder ETFs** hältst, hast Du in der E1kv eine eigene Kennzahl: **KZ 937** für ausschüttungsgleiche Erträge. Das ist nicht das Gleiche wie KZ 898 (echte Ausschüttungen von Fonds) — und es ist die Stelle, an der **die meisten Selbst-Erklärer Fehler machen**, weil drei Dinge gleichzeitig passieren müssen:

1. Den richtigen Betrag bei der **OeKB** abrufen — pro ISIN, pro Geschäftsjahr.
2. In **KZ 937** eintragen (und nicht mit echten Ausschüttungen in KZ 898 oder Aktiendividenden in KZ 863 vermengen).
3. Den **Anschaffungswert anheben** (AW-Korrektur), damit der spätere Verkaufsgewinn nicht doppelt besteuert wird.

Punkt 3 wird fast immer vergessen. Wer einen Avg-Cost-Tracker selbst pflegt und das nicht macht, **zahlt beim späteren Verkauf KESt auf Beträge, die bereits jährlich versteuert wurden**.

> 💡 Am Ende dieses Beitrags zeigen wir, wie unser [DepotTax-Tool](#tool) das automatisch macht — inklusive OeKB-Abfrage und AW-Korrektur im gleitenden Durchschnittspreis.

## Was sind „ausschüttungsgleiche Erträge"?

Bei einem **thesaurierenden Fonds** werden Dividenden, Zinsen und sonstige Erträge nicht ausgeschüttet, sondern im Fonds reinvestiert. Aus Anlegersicht erhältst Du **kein Geld** — der Fondswert wird nur etwas höher. Steuerlich tut das Finanzamt aber so, als hätte der Fonds die Erträge an Dich verteilt:

- **Was Du tatsächlich bekommst:** nichts (außer im Wert gestiegene Fondsanteile).
- **Was Du versteuern musst:** den jährlichen „ausschüttungsgleichen" Anteil — also den gemeldeten Ertrag pro Anteil × Deine Stückzahl am Zuflusstag.

Das ist die berühmte „**Vorab-Besteuerung**" thesaurierender Fonds in Österreich — quasi der Preis für den Steuerstundungs-Vorteil, den ein ausschüttender Fonds nicht hätte. Geregelt in **§ 186 Investmentfondsgesetz (InvFG) 2011**. Im Privatvermögen zählen laufende Erträge des Fonds (Dividenden, Zinsen) voll, im Fonds realisierte Kursgewinne zu 60 % (§ 186 Abs 2 Z 1 lit. a).

## KZ 937 vs. KZ 898 — Wo ist die Trennlinie?

| Was Du hast | Wo eintragen |
|---|---|
| **Ausschüttung** eines ausschüttenden Fonds (Cash kommt auf's Konto) | **KZ 898** |
| **Dividende** einer Aktie | **KZ 863** (siehe auch [KZ 863 vs KZ 994](/posts/kz-863-vs-kz-994/)) |
| **Ausschüttungsgleicher Ertrag** eines thesaurierenden Fonds (kein Cash) | **KZ 937** |
| **Realisierter Verkaufsgewinn** eines Fonds | **KZ 994** (oder Verlust in 892) |

Wichtig: **KZ 937 wird mit 27,5 % besteuert**, wie KZ 898 und KZ 863 — er hat nur eine eigene Kennzahl. Die Ausfüllhilfe zur E1kv sagt dazu: tatsächliche Ausschüttungen in Kennzahl 898, ausschüttungsgleiche Erträge in Kennzahl 937.

## OeKB-Steuerdaten: die einzige verlässliche Datenquelle

Den Betrag pro Fondsanteil **berechnest Du nicht selbst** — er wird von der **OeKB (Oesterreichische Kontrollbank) als steuerlicher Vertreter** veröffentlicht. Dort steht für jeden in Österreich meldepflichtigen Fonds ein „Steuerlicher Bericht" mit allen Kennzahlen:

- **Ausschüttungsgleicher Ertrag pro Anteil** (in der Fondswährung)
- **Korrekturbetrag für die Anschaffungskosten pro Anteil** (in den OeKB-Daten „Korrekturbetrag saldiert")
- **Anrechenbare ausländische Quellensteuer pro Anteil** (gehört in KZ 998)
- **Geschäftsjahr und Zuflusstag** der Meldung

Anlaufstelle: **my.oekb.at**, Bereich Fondsinformationen/Steuerdaten. Du gibst die **ISIN** ein, wählst die Meldung und bekommst die Werte pro Anteil. Multiplikation mit Deiner Stückzahl am Zuflusstag → KZ-937-Betrag.

> ⚠️ **Fonds-Geschäftsjahr ≠ Kalenderjahr.** Viele Fonds haben ein Geschäftsjahr, das nicht am 31.12. endet. Maßgeblich ist der **Zuflusstag**, den die OeKB-Meldung nennt (§ 186 Abs 2 Z 1 lit. b InvFG): In diesem Kalenderjahr ist der Ertrag zu versteuern, und mit der Stückzahl an diesem Tag wird gerechnet. Eine Meldung für ein Geschäftsjahr, das im Herbst 2025 endet, kann deshalb erst ins Steuerjahr 2026 fallen.

## Die unterschätzte Falle: Anschaffungswerts-Korrektur

Hier verlieren die meisten Selbst-Erklärer mehrere hundert bis tausend Euro:

Wenn Du auf einen thesaurierenden Fonds jährlich ausschüttungsgleiche Erträge versteuerst, **steigt Dein steuerlicher Anschaffungswert** (§ 186 Abs 3 InvFG). Die OeKB-Meldung nennt dafür einen eigenen **Korrekturbetrag je Anteil**, der oft, aber nicht immer dem ausschüttungsgleichen Ertrag entspricht. Beim späteren **Verkauf** ziehst Du diesen erhöhten Anschaffungswert vom Verkaufserlös ab — sonst zahlst Du **doppelt KESt** auf die thesaurierten Erträge.

### Beispiel: 100 Anteile iShares Core MSCI World UCITS ETF (thesaurierend)

| Jahr | Aktion | Beschreibung |
|---|---|---|
| 2022 | Kauf 100 Anteile à 80 € | AW gesamt: **8.000 €** |
| 2023 | Vorabbesteuerung | OeKB-Wert: 2,10 €/Anteil → KZ 937 = **210 €** versteuert. **AW steigt auf 8.210 €.** |
| 2024 | Vorabbesteuerung | OeKB-Wert: 2,35 €/Anteil → KZ 937 = **235 €** versteuert. **AW steigt auf 8.445 €.** |
| 2025 | Verkauf zu 110 €/Anteil | Erlös: **11.000 €** |

**Ohne AW-Korrektur** (Standard-Avg-Cost-Tracker):
Verkaufsgewinn = 11.000 − 8.000 = **3.000 €** → KZ 994 → 825 € KESt fällig.
Aber auf 445 € der 3.000 € hast Du in 2023 und 2024 schon je 27,5 % gezahlt → **122,38 € Doppel-KESt**.

**Mit korrekter AW-Korrektur**:
Verkaufsgewinn = 11.000 − 8.445 = **2.555 €** → KZ 994 → 702,63 € KESt.

Der korrekte Weg spart Dir hier **122 € exakt für diese eine Position**. Bei einem realen Depot mit mehreren Thesaurierern über zehn Jahre summiert sich das in den vierstelligen Bereich.

## Schwarzfonds: Die 90%-Pauschalbesteuerung

Wenn Dein Fonds **nicht meldepflichtig** ist (keine OeKB-Daten verfügbar), gilt die Schwarzfondsbesteuerung nach **InvFG § 186 Abs. 2 Z 3**:

- **Mindestens 90 % der Wertsteigerung pro Kalenderjahr** gelten als ausschüttungsgleich
- **mindestens aber 10 % des Rücknahmepreises** zum Jahresende

Das ist **deutlich härter** als bei meldepflichtigen Fonds. Gerechnet wird mit dem ersten und dem letzten Rücknahmepreis des Kalenderjahres. Beispiel: Der Fonds steigt von 95 € auf 100 €. 90 % der Steigerung wären 4,50 €, mindestens anzusetzen sind aber 10 % von 100 € — also **10 € pro Anteil**, auch wenn der Fonds selbst kaum Erträge hatte. Steigt der Fonds nicht oder fällt er, bleibt es bei den 10 %.

> ⚠️ **Vor dem Kauf prüfen:** Ob ein Fonds an die OeKB meldet, steht nur in den OeKB-Daten. ISIN auf my.oekb.at suchen — gibt es dort keine Meldungen, droht die Pauschale. Ob ein Papier steuerlich überhaupt ein Fonds ist, ist eine eigene Frage (§ 188 InvFG), etwa bei REITs und Beteiligungsgesellschaften.

## Anrechenbare ausländische Quellensteuer (KZ 998)

Bei meldepflichtigen Fonds liefert die OeKB **auch die anrechenbare ausländische Quellensteuer pro Anteil** — die Steuer, die auf Ebene des Fonds in den Quellenstaaten der gehaltenen Papiere einbehalten wurde. Sie gehört in **KZ 998**, wie die Quellensteuer aus direkt gehaltenen Dividenden, und reduziert Deine KESt-Schuld direkt. Das gilt auch beim Thesaurierer, obwohl im Depot kein Geld und keine Steuerzeile sichtbar ist.

Beispiel: Dein US-Aktien-thesaurierender Fonds meldet 8 € pro Anteil ausschüttungsgleiche Erträge und dazu 1,20 € anrechenbare Quellensteuer pro Anteil. Du trägst ein:

- **KZ 937**: 8,00 € × Stückzahl
- **KZ 998**: 1,20 € × Stückzahl

## Häufige Fehler — Quick-Check

- ❌ **Ausschüttungsgleiche Erträge in KZ 863 statt 937** — wird vom Finanzamt nicht zwingend bemerkt, aber bei einer späteren Prüfung problematisch.
- ❌ **AW-Korrektur vergessen** — Du zahlst beim Verkauf doppelt.
- ❌ **Falsches Steuerjahr** — entscheidend ist der Zuflusstag der Meldung, nicht das Ende des Fonds-Geschäftsjahres. Lag der Zuflusstag vor Deinem Kauf, fällt für Dich gar nichts an.
- ❌ **Stückzahl zum falschen Stichtag** — entscheidend ist die Stückzahl **am Zuflusstag** der Meldung, nicht am Kalenderjahres-Ende.
- ❌ **Quellensteuer aus der Meldung vergessen** — wer KZ 937 ansetzt, aber KZ 998 nicht, zahlt zu viel.
- ❌ **Schwarzfonds-Pauschale übersehen** — bei einem Fonds ohne OeKB-Meldung sind jedes Jahr mindestens 10 % des Rücknahmepreises zu versteuern.

## <a name="tool"></a>Das automatisch lösen

Manuell ist KZ 937 für ein Depot mit fünf Thesaurierern und Käufen über mehrere Jahre **mehrere Stunden Arbeit pro Steuererklärung** — OeKB-Lookup, Stückzahlen pro Stichtag, AW-Korrektur in einem Excel-Sheet, Quellensteuer separat erfassen.

Unser Tool **[DepotTax](https://depottax.at)** macht das automatisch:

- **OeKB-Abfrage bei jedem Datenabruf** für alle Fonds in Deinem Depot — neue Meldungen werden übernommen, sobald sie veröffentlicht sind, mit Deiner Stückzahl am Zuflusstag.
- **AW-Korrektur im gleitenden Durchschnittspreis** — der in Österreich vorgeschriebenen Methode; beim späteren Verkauf ist sie schon eingerechnet.
- **KZ 937, KZ 998 und KZ 994 fertig vorberechnet** im PDF und in der Steuerberater-Excel.
- **Fonds ohne OeKB-Meldung:** Für Titel, die Du als solche einstufst, rechnet DepotTax die Pauschale nach § 186 Abs 2 Z 3 InvFG.
- **Auch ohne IBKR-FlexQuery nutzbar** — manuelle ETF-Erfassung für **FFB-Sparpläne** und ähnliche thesaurierende Positionen ohne automatisierten Broker-Feed.

DepotTax gibt es ab 99 € je Steuerjahr, zurückliegende Jahre ab 29 € — alle Tarife auf der [Preisseite](https://depottax.at/preise). Funktioniert mit IBKR, CapTrader, LYNX, BANX, Brokerport — sowie FFB-Konten und sonstigen manuell zu erfassenden Depots.

### Weiterlesen

- [Interactive Brokers Steuererklärung Österreich](/posts/interactive-brokers-steuererklaerung-oesterreich/) — der Überblick: welcher Ertrag in welche Kennzahl gehört, Fristen und die häufigsten Fehler

---

**Du hast Korrekturen, Fragen oder einen Edge-Case, der nicht abgedeckt ist?** Schreib uns: [office@depottax.at](mailto:office@depottax.at)

**Quellen:** Investmentfondsgesetz 2011 im RIS, § 186 Abs 2 Z 1 lit. a und b, Abs 2 Z 3, Abs 3 und § 188; OeKB, Feldliste Steuerdaten Fonds (gesamt), Version 28.11.2025; BMF, Formular E1kv und Ausfüllhilfe (Kennzahlen 898, 937, 998).

*Keine steuerliche Beratung — dieser Beitrag dient zur Selbst-Information. Bei komplexen Konstellationen Steuerberater hinzuziehen.*
