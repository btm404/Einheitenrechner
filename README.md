# Einheitenrechner

Länge, Gewicht, Volumen, Temperatur, Daten und mehr – 16 Kategorien mit
Rechenweg, dazu Zeitspanne, Downloaddauer und Küchenmaße. Als einzelnes
HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://btm404.github.io/Einheitenrechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **16 Kategorien** | Länge, Masse, Volumen, Temperatur, Fläche, Geschwindigkeit, Zeit, Verbrauch, Daten, Datenrate, Energie, Leistung, Druck, Dichte, Frequenz, Winkel – 195 Einheiten |
| **Umrechnen** | Wert, Ausgangs- und Zieleinheit frei wählbar, Tauschen mit einem Klick, feste Schnellwahl der häufigsten Alltagspaare je Kategorie |
| **Alle Einheiten** | Der Wert in sämtlichen Einheiten der Kategorie, nach Gruppen geordnet, jede Zeile mit Kopierknopf |
| **Rechenweg** | Formel mit den eingesetzten Zahlen und eine einfache Erklärung, warum so gerechnet wird; als Text kopierbar |
| **Zeitspanne** | Abstand zwischen zwei Zeitpunkten, kalendergenau; nur die benötigten Felder (z. B. nur Uhrzeit oder nur Jahr und Monat) |
| **Downloaddauer** | Dauer aus Datenmenge und Leitung, z. B. 50 GB bei 100 Mbit/s |
| **Küche** | Gramm, Milliliter, Teelöffel, Esslöffel, Tasse und US-Cup für 17 Zutaten wie Mehl, Zucker, Salz und Milch (Richtwerte) |
| **Anzeige** | Nachkommastellen Auto, 2, 4 oder 8; sehr große und kleine Werte wissenschaftlich (z. B. 1,5 · 10⁹) |
| **Drucken & Teilen** | Ergebnisbericht als Druck oder PDF; Link mit den eigenen Eingaben |

---

## Bedienung

Kategorie antippen, Wert eintragen, Ausgangs- und Zieleinheit wählen – alle
Ergebnisse aktualisieren sich bei jeder Eingabe. Dezimalzahlen mit Komma;
große Zahlen erhalten beim Verlassen des Feldes Tausenderpunkte. Eingaben
mit Exponent sind möglich (z. B. 1,5e-3), Pace auch als 5:30.
In Zeit, Datenrate und Volumen schaltet „Funktion“ auf Zeitspanne,
Downloaddauer bzw. Küche um.

„Drucken / als PDF“ öffnet den Druckdialog mit einem Ergebnisbericht auf A4.
„Teilen“ erzeugt einen Link mit den Eingaben hinter „#“ – dieser Teil wird
nicht an einen Server übertragen.

Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder
gespeichert noch übertragen.

---

## Annahmen & Grenzen

Unverbindliche Modellrechnung. Die Faktoren folgen den unten genannten Normen
und Definitionen; Küchenwerte und Mach sind Richtwerte.

Rechnung:

- Jede Einheit hat einen Faktor zur Basiseinheit ihrer Kategorie:
  Wert (nach) = Wert (von) × Faktor (von) ÷ Faktor (nach)
- Temperatur mit Versatz: °F = °C × 9/5 + 32; K = °C + 273,15;
  untere Grenze ist der absolute Nullpunkt
- Kehrwert: l/100 km = 100 ÷ km/l; Pace (min/km) = 1000 ÷ (m/s × 60)
- Downloaddauer = Datenmenge in bit ÷ Datenrate in bit/s
- Küche: Gramm = Milliliter × Dichte
- Gerundet wird erst bei der Anzeige.

Festlegungen:

- Jahr = 365,2425 Tage (gregorianisches Mittel), Monat = Jahr ÷ 12;
  das Lichtjahr nutzt wie international üblich das julianische Jahr
  (365,25 Tage)
- Mach = 340,294 m/s (Normatmosphäre, Meereshöhe, 15 °C); die echte
  Schallgeschwindigkeit hängt von der Lufttemperatur ab
- Kalorie = 4,184 J (thermochemisch), BTU nach International Table
- Pfund (deutsch) = 500 g, Zentner = 50 kg, Doppelzentner = 100 kg;
  Unze (28,35 g) und Feinunze (31,10 g) sind verschieden
- Daten: dezimal (1 kB = 1.000 Byte) und binär (1 KiB = 1.024 Byte) strikt
  getrennt, 1 Byte = 8 bit
- US- und UK-Maße sind getrennt und gekennzeichnet; Küchenlöffel gestrichen
  (TL 5 ml, EL 15 ml, Tasse 250 ml)
- Strich (NATO) = 1/6400 Vollkreis
- Zeitspanne kalendergenau mit Schaltjahren und Monatslängen, ohne Zeitzone
  und Sommerzeit
- Küchenwerte: Richtwerte aus der Schüttdichte; gehäufte Löffel wiegen etwa
  das 1,5- bis 2-Fache, Sorte und Einfüllen ändern das Gewicht um bis zu 20 %

Stand: Dezember 2026. Quellen: BIPM, Das Internationale Einheitensystem (SI),
9. Auflage 2019, und 27. CGPM 2022 (ronna, quetta); Einheiten- und
Zeitgesetz mit Einheitenverordnung; NIST SP 811 (2008) und NIST Handbook 44;
IEC 80000-13:2025 (binäre Vorsätze); IAU 2012 Resolution B2
(Astronomische Einheit) und IAU 2015 Resolution B2 (Parsec); ICAO Doc 7488
(Normatmosphäre); UK Weights and Measures Act 1985; King Arthur Baking,
Ingredient Weight Chart (Küchenwerte).

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Vollständig offline lauffähig; keine Online-Abrufe.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten. Siehe [LICENSE](LICENSE).
[Übersicht & Datenschutz](https://btm404.github.io/)
