# Rechtstexte: was aus Schwitzwerk übernommen und was geändert wurde

Quelle: `/Users/szabo/Documents/Claude Projekte/schwitzwerk/`
Stand: 29.08.2026 · Diese Datei ist eine Arbeitsgrundlage für die anwaltliche Prüfung,
keine Rechtsberatung.

## 1:1 übernommen (inhaltlich unverändert)

| Seite | Bemerkung |
|---|---|
| `impressum.html` | Vollständig übernommen. Glarehair GmbH, Kreherstr. 11, 09126 Chemnitz, HRB 33063 AG Chemnitz, Katarzyna Szablowski, USt-IdNr. DE330866693, Standorte Gornau und Ludwigsfelde. |
| `datenschutz.html` | Vollständig übernommen. **Zu prüfen:** deckt die Erklärung die auf dieser Seite eingesetzten Dienste ab (Tailwind CDN, Zahlungsanbieter, Statistik nach Einwilligung)? |
| `kontakt.html` | Neu aufgebaut aus den echten Kontakt- und Standortdaten. Ohne Formular, da kein Backend angebunden ist. |

## Geändert, weil die Originalfassung für Fasssaunen geschrieben ist

Jede Änderung steht im HTML als Kommentar `<!-- ANGEPASST (…) -->` direkt über der Klausel.

### AGB (6 Änderungen)

| Klausel | Original (Fasssauna) | Neu (Zeltsauna) |
|---|---|---|
| § 1 Geltungsbereich | „Kauf von Fasssaunen" | „Kauf von mobilen Zeltsaunen" |
| § 3 Preise/Zahlung | 50 % Anzahlung per Überweisung, 50 % **bar bei Anlieferung** | Kaufpreis mit Bestellung fällig; PayPal, Kreditkarte, Klarna, Sofortüberweisung, Vorkasse. Versandkostenhinweis ergänzt. |
| § 4 Lieferung | nur Deutschland, **6–12 Wochen**, Spedition, Aufstellservice gegen Aufpreis | DE/AT/CH, 2–3 bzw. 3–5 Werktage, Paket- oder Speditionssendung, werkzeugfreier Selbstaufbau |
| § 7 Gewährleistung | Holzmerkmale, Außensauna-Oberflächen | Holzmerkmale der Bänke, Zeltgewebe, Reißverschlüsse, Anlauffarben am Ofen. **Neu:** ausdrückliche Abgrenzung gesetzliche Gewährleistung ≠ Herstellergarantie (§ 479 BGB). |
| § 8 Widerruf | Ausschluss bei Sonderanfertigung möglich | Pakete sind Standardware → kein Ausschluss; Verweis auf Widerrufsbelehrung |
| § 10 Sicherheit | Fasssauna, Elektroanschluss durch Fachbetrieb | Zeltsauna: nur im Freien, **CO-Warnung + Empfehlung CO-Melder**, Brandschutzabstände, nie unbeaufsichtigt befeuern, nur trockenes Scheitholz |

### Widerrufsbelehrung (2 Änderungen)

| Klausel | Original | Neu |
|---|---|---|
| Rücksendekosten | „Bei Sperrgütern (z. B. Fasssaunen) … erheblich" | Rückpacken in die Tragetaschen, **ca. 30–90 €** je nach Paket und Versandweg |
| Ausschluss des Widerrufsrechts | galt pauschal für Sonderanfertigungen | Für die Pakete Basic/Comfort/Premium ausdrücklich **kein** Ausschluss; Ausschluss bleibt nur für gesondert beauftragte Sonderanfertigungen |

**Vor dem Livegang zu prüfen:** die Kostenspanne 30–90 € ist eine Schätzung. § 357 Abs. 6 BGB
verlangt, dass der Verbraucher vor Vertragsschluss über die Kosten der Rücksendung informiert
wird — bei Speditionsware am besten mit einem konkreten Betrag.

## Neu erstellt

| Seite | Warum |
|---|---|
| `versand.html` | Versandkosten und Lieferfristen sind nach PAngV bzw. Art. 246a EGBGB anzugeben. Enthält außerdem den Hinweis auf Zoll/Einfuhrumsatzsteuer bei Lieferung in die Schweiz. |
| `ki-transparenz.html` | Offenlegung, welche Inhalte KI-gestützt entstanden sind und welche nicht. Enthält den auszufüllenden Bewertungshinweis nach § 5b Abs. 3 UWG. |

## Änderungen auf der Landingpage selbst

1. **„2 Jahre Garantie" → „2 Jahre Gewährleistung"** an allen vier Stellen. Mit „Garantie" zu
   werben, ohne eine Garantieerklärung nach § 479 BGB bereitzustellen, ist ein klassischer
   Abmahngrund. Wenn SaunaSoul eine echte Herstellergarantie gibt, gehören deren Bedingungen
   auf eine eigene Seite — dann kann der Begriff zurück.
2. **Erfundene Kontaktperson entfernt.** „Markus Feldner, +49 30 1234 5678,
   hallo@saunasoul-dach.de" war ein Platzhalter von mir und steht jetzt auf den echten Daten
   der Glarehair GmbH.
3. **Rückgabe-Aussage korrigiert.** „Wir organisieren die Abholung" widersprach der
   Widerrufsbelehrung (Kunde trägt die Rücksendekosten). Falls ihr freiwillig kostenlos
   zurücknehmt, muss stattdessen die Widerrufsbelehrung angepasst werden.
4. **Echte Bewertungen statt erfundener.** Die sechs Kundenstimmen, die ich zuvor selbst
   geschrieben hatte, sind vollständig ersetzt durch echte, kaufverifizierte Bewertungen von
   saunasoul.pl (Judge.me). Abgerufen am 29.08.2026. Jede Karte zeigt die deutsche Übersetzung,
   den polnischen Originaltext zum Aufklappen, den abgekürzten Namen und das gekaufte Paket.
5. **Quellenangabe direkt über den Bewertungen** — Hersteller SaunaSoul, Shop saunasoul.pl,
   System Judge.me, verifizierte Käufe, übersetzt, sechs von 51 ausgewählt.
   Ausdrücklich klargestellt: **keine Google-Rezensionen**, keine Bewertungen von Bestellungen
   über Schwitzwerk.
6. **aggregateRating dauerhaft aus den strukturierten Daten entfernt.** Die 4,98 ★ sind die
   Note des Herstellers, nicht die eigener Bestellungen. Fremde Bewertungen im eigenen
   Product-Schema verstoßen gegen Googles Snippet-Richtlinien. Erst eintragen, wenn eigene
   Bewertungen erhoben werden.

7. **Versandkosten verlinkt** direkt an beiden Preisangaben.
8. **Footer** um Versand, KI-Transparenz und Kontakt ergänzt; Streichpreis-Erläuterung
   nach § 11 PAngV präzisiert; KI-Hinweis ergänzt.

## Offene Punkte vor dem Livegang

- [x] Bewertungshinweis § 5b Abs. 3 UWG — ausgefüllt, steht in `ki-transparenz.html#bewertungen`
      und gekürzt direkt an den Bewertungen
- [x] Echte Kundenstimmen eingesetzt (`DEMO_REVIEWS = false`)
- [x] 4,98 ★ als Herstellerbewertung gekennzeichnet
- [ ] Einverständnis von SaunaSoul einholen, die Bewertungen ihrer Kunden übersetzt auf
      dieser Domain zu zeigen — als Vertriebspartner naheliegend, aber schriftlich besser
- [ ] Übersetzungen von einer polnischsprachigen Person gegenlesen lassen
- [ ] Bewertungen aktuell halten: fest eingebaut, ändert sich die Note bei SaunaSoul,
      stimmt die Angabe hier nicht mehr. Stand-Datum ergänzen oder regelmäßig prüfen
- [ ] Rücksendekosten konkret beziffern
- [ ] Datenschutzerklärung auf die real eingesetzten Dienste prüfen
- [ ] Herstellergarantie klären — wenn ja, Garantiebedingungen ergänzen
- [ ] Zahlungsanbieter tatsächlich anbinden (PayPal, Klarna etc. werden aktuell nur genannt)
- [ ] Alles anwaltlich prüfen lassen
