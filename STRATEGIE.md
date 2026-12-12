# Strategie: ORB-Filter (Opening-Range-Breakout mit Filtern)

Eine regelbasierte Day-Trading-Strategie, die vollständig mit den elf Skills
dieses Repos umgesetzt wird. Sie ist ein **Rahmen zum Testen**, kein
Gewinnversprechen. Keine Anlageberatung.

---

## 1. Ehrlicher Ausgangspunkt: Was die Daten sagen

Bevor wir Regeln festlegen, haben wir die Grundregel (Kauf beim ersten
5-Minuten-Schlusskurs über der Opening Range) mit der Time Machine auf den
echten TSLA-Daten im Repo nachgerechnet: 59 Handelstage bis 19.10.2026,
`tests/fixtures/trader-timemachine/TSLA-60d5m.json.gz`.

Durchschnittliches Ergebnis pro Trade in R (1 R = ein Stop-Abstand):

| Opening Range | Stop          | Ziel | alle Signale     | nur Einstieg bis 10:45 |
| ------------- | ------------- | ---- | ---------------- | ---------------------- |
| 15 min        | Range-Mitte   | 1 R  | −0,06 R (33)     | −0,10 R (28)           |
| 15 min        | Range-Mitte   | 2 R  | −0,15 R (33)     | −0,16 R (28)           |
| 15 min        | Range-Tief    | 1 R  | −0,01 R (33)     | **+0,02 R (28)**       |
| 15 min        | Range-Tief    | 2 R  | −0,06 R (33)     | −0,04 R (28)           |
| 30 min        | Range-Tief    | 1 R  | −0,07 R (28)     | −0,01 R (21)           |
| 30 min        | Range-Mitte   | 2 R  | −0,13 R (28)     | −0,09 R (21)           |

**Fazit:** Die nackte Regel hat bei TSLA in diesem Zeitraum **keinen Vorteil**.
Die beste Variante (Stop am Range-Tief, Ziel 1 R, früher Einstieg) liegt bei
ungefähr null, und das vor Gebühren und Slippage. 28 Trades sind außerdem viel
zu wenig, um irgendetwas zu beweisen.

Darum besteht diese Strategie aus zwei Teilen: **Filter**, die nur die besten
Signale durchlassen, und einer **Prüfphase**, in der sich zeigen muss, ob die
Filter wirklich etwas bringen, bevor echtes Geld fließt.

---

## 2. Die Regeln

### 2.1 Vor dem Markt (8:30 bis 9:30 Uhr New York, 14:30 bis 15:30 Uhr MEZ)

1. `python3 trader-scanner/scan.py daily --min-price 10 --min-volume 1000000`
   Nur Aktien ab 10 $ und mit mindestens 1 Mio. Stück Tagesvolumen.
2. `python3 trader-news/news.py --hours 16`
   Auf die Watchlist kommen nur Werte mit einem **frischen Anlass**
   (Nachricht, 8-K, Upgrade, Gap). Ohne Anlass kein Trade.
3. **Ausschluss:** Earnings heute vor oder nach dem Markt, laufende Halts,
   Aktien unter 10 $, Spread über 0,1 %.
4. Höchstens **5 Kandidaten**. Mehr kann man nicht sauber beobachten.

### 2.2 Einstieg (9:45 bis 10:45 Uhr New York)

- Opening Range = die ersten **15 Minuten** (9:30 bis 9:45).
- Signal: der **erste 5-Minuten-Schlusskurs über dem Range-Hoch**.
  `python3 trader-scanner/scan.py orb --at 10:00` und
  `python3 trader-entry/entry.py watch SYMBOL --setup orb --every 30`
- **Nach 10:45 kein neuer Einstieg.** Mit Stop am Range-Tief schnitten die
  5 späten Ausbrüche in den Daten deutlich schlechter ab (Ø −0,16 R).
- **Range-Filter:** Die Range soll zwischen 0,5 % und 2,5 % des Kurses breit
  sein. Zu eng = Rauschen, zu breit = Stop zu weit, Positionsgröße zu klein.
- Nur Long. Keine Optionen, kein Margin, kein Leerverkauf.

### 2.3 Ausstieg (vor dem Einstieg festlegen)

`python3 trader-exit/exit.py plan --stop or-low --target 1R --write`

- **Stop:** Range-Tief.
- **Ziel:** 1 R.
- **Zeit-Stopp:** um 15:55 Uhr glattstellen, egal wo der Kurs steht.
- Stop wird nie nach unten verschoben.

### 2.4 Reality-Check vor jedem Trade

`python3 trader-timemachine/timemachine.py run --write`

Trade nur, wenn **beide** Bedingungen erfüllt sind:

- In der Historie des Werts: durchschnittliches R über 0 bei mindestens
  15 Signalen.
- In den 10.000 Replays: Ziel zuerst mindestens so oft wie Stop zuerst.

Sagt die Time Machine „Münzwurf“ oder „Verlust“: auslassen.

### 2.5 Positionsgröße und Risiko

`python3 trader-budget/size.py --write` und dann `python3 trader-risk/check.py`

Für ein Beispielkonto mit 5.000 $ (`trader/config.json`):

| Regel                  | Wert                         |
| ---------------------- | ---------------------------- |
| Risiko pro Trade       | **0,5 % = 25 $**             |
| Tagesverlust-Limit     | 1,5 % = 75 $ (dann Schluss)  |
| Trades pro Tag         | max. 2                       |
| Positionen gleichzeitig| max. 1                       |
| Max. Positionsgröße    | 50 % des Kontos              |
| Reward/Risk            | mind. 1,0                    |
| Einstiegsfenster       | 09:45 bis 10:45              |
| Glattstellen           | 15:55                        |
| Paper Trading          | `true`                       |

Stückzahl = 25 $ ÷ Stop-Abstand, abgerundet.

### 2.6 Ausführung

`python3 trader-broker/ticket.py show`, dann nur nach `PASS` von
`trader-risk` und deinem ausdrücklichen „ja“. Bracket-Order mit Stop und Ziel.
Danach `python3 trader-alerts/alerts.py add --from-plan`.

---

## 3. Die Prüfphase (bevor echtes Geld fließt)

| Phase | Dauer           | Geld        | Weiter, wenn …                                               |
| ----- | --------------- | ----------- | ------------------------------------------------------------ |
| 1     | 4 Wochen        | Paper       | mind. 30 Trades, Ø R > +0,10, alle Regeln eingehalten        |
| 2     | 4 Wochen        | echt, 0,25 % Risiko | Ø R > +0,05 nach Gebühren, max. Drawdown < 6 R      |
| 3     | laufend         | echt, 0,5 % Risiko  | monatliche Überprüfung                              |

**Abbruchkriterien** (zurück auf Paper oder Strategie verwerfen):

- 8 Verlusttrades in Folge
- Drawdown über 10 R
- Ø R nach 50 Trades unter 0
- Eine Regel wurde gebrochen (Stop verschoben, nach 10:45 eingestiegen,
  Tageslimit ignoriert). Dann eine Woche Pause.

---

## 4. Trade-Journal

Nach jedem Trade eine Zeile, z. B. in `trader/journal.csv`:

```
datum,symbol,anlass,range_pct,einstieg_zeit,einstieg,stop,ziel,ausgang,R,regel_ok,notiz
2026-08-03,TSLA,(Beispiel),2.7,10:00,318.90,310.42,327.38,close,+0.38,ja,aus der TSLA-Historie
```

Freitags auswerten: Ø R, Trefferquote, Ø R mit und ohne Filter
„frische News“, Ø R nach Einstiegszeit. Nur wenn ein Filter über mindestens
30 Trades klar hilft, bleibt er.

---

## 5. Tagesablauf auf einen Blick (MEZ)

| Uhrzeit     | Schritt                                   | Skill                      |
| ----------- | ----------------------------------------- | -------------------------- |
| 14:30       | Scan + News, Watchlist (max. 5)           | scanner, news              |
| 15:30       | Markt öffnet, Opening Range läuft         | –                          |
| 15:45–16:45 | Einstiegsfenster                          | entry                      |
| bei Signal  | Plan, Time Machine, Größe, Risiko, Order  | exit, timemachine, budget, risk, broker |
| danach      | Alarme auf Stop, Ziel, 21:55              | alerts                     |
| 21:55       | alles glattstellen                        | alerts / broker            |
| abends      | Journal                                   | –                          |

Hinweis: Ende Oktober bis Anfang November und Mitte März bis Ende März
verschiebt sich der Abstand zu New York wegen der Zeitumstellung um eine
Stunde.

---

## 6. Warum diese Regeln

- **Stop am Range-Tief statt Mitte:** In den TSLA-Daten wurde der Stop an der
  Range-Mitte deutlich häufiger vom normalen Rauschen ausgelöst (15 von 33
  gegenüber 6 von 33).
- **Ziel 1 R statt 2 R:** 2 R wurde nur 3 von 33 Mal erreicht.
- **Früher Einstieg:** Mit Stop am Range-Tief schnitten Ausbrüche bis 10:45
  besser ab als spätere (bei nur 5 späten Trades ein schwaches Signal).
- **0,5 % Risiko:** Auch bei 10 Verlusten in Folge verliert das Konto nur
  etwa 5 %.
- **Frischer Anlass als Pflicht:** Ausbrüche ohne Grund laufen oft wieder
  zurück. Das ist eine Hypothese, die das Journal bestätigen oder widerlegen
  muss.

---

**Nicht vergessen:** Die meisten Day-Trader verlieren Geld. Diese Strategie
hat in den verfügbaren Daten noch keinen nachgewiesenen Vorteil. Sie gibt dir
einen disziplinierten Weg, das herauszufinden, ohne dabei viel zu riskieren.
