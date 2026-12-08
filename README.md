# Marktplatz-Listing-Prüfer

Ein Web-Tool, das Produktdaten vor dem Upload auf Marktplätze wie Amazon, Kaufland, eBay oder WooCommerce prüft. Es läuft direkt im Browser, ohne Installation.

**Live ausprobieren:** [thebrina91.github.io/marktplatz-listing-pruefer](https://thebrina91.github.io/marktplatz-listing-pruefer/)

## Warum ich das gebaut habe
Ich bin Kauffrau im E-Commerce mit Schwerpunkt Produktdatenpflege und Marktplatzanbindung. Abgelehnte Listings kosten Zeit. Die häufigsten Fehler (falsche EAN, zu lange Titel, Werbewörter) lassen sich aber vorher prüfen.

## Ziel und Ergebnis
Fehler finden, bevor der Marktplatz sie findet. Ergebnis: ein Tool, das ein Listing in Sekunden bewertet und genau sagt, was zu ändern ist.

## Was das Tool prüft

| Feld | Prüfung |
|---|---|
| **Produkttitel** | Länge (ideal 40 bis 80 Zeichen), Werbewörter wie „versandkostenfrei“ oder „Bestseller“, Sonderzeichen `! ? €`, Wörter in GROSSBUCHSTABEN (Abkürzungen wie IP54, LED, USB sind erlaubt) |
| **EAN / GTIN-13** | Erkennt interne Artikelnummern (SKU), prüft die Länge und rechnet die GS1-Prüfziffer nach. Bei einem Tippfehler zeigt es die richtige Prüfziffer an. |
| **Bulletpoints** | Mindestens 3 Punkte, jeder höchstens 200 Zeichen |
| **Preis** | Gültige Zahl größer als 0 |

## Ergebnis

- **Listing Health Score** von 0 bis 100 % mit Ampel: Upload-bereit, Optimierung nötig oder Upload wird abgelehnt
- **Smartphone-Vorschau**, so wie das Angebot in einer Marktplatz-App aussehen würde, inklusive EAN-13-Strichcode
- **HTML-Export** der Bulletpoints als `<ul><li>` zum Kopieren in das Beschreibungsfeld

## Schnelltest

Oben im Tool gibt es zwei Knöpfe:
- **✅ Perfektes Beispiel laden**: ein sauberes Listing mit 100 %
- **❌ Fehler-Beispiel laden**: ein Listing voller typischer Fehler

## So rechnet die EAN-Prüfung

Die ersten 12 Ziffern werden abwechselnd mit 1 und 3 multipliziert und addiert. Die Prüfziffer ist der Wert, der die Summe auf den nächsten Zehner auffüllt.

Beispiel `401234567890?`: Summe = 89 → (10 − 9) mod 10 = **1** → gültige EAN `4012345678901`

Hinweis: Die Prüfziffer findet Tippfehler. Ob eine EAN bei GS1 registriert ist, prüft erst der Marktplatz.

## Technik

- Eine einzige Datei: `index.html` mit HTML, CSS und JavaScript
- Keine Bibliotheken, keine Daten werden gesendet, alles läuft lokal im Browser
- Hell- und Dunkelmodus, funktioniert auf Handy und Desktop

## Mit KI erstellt
Dieses Projekt ist mit Unterstützung von KI-Werkzeugen entstanden. Idee, Anforderungen, Tests und die Entscheidung, was übernommen wird, liegen bei mir.

## Datenschutz
- Keine Cookies, kein Tracking, keine Werbung, keine Anmeldung.
- Keine Verbindung zu fremden Servern: Schriften und Code liegen direkt im Projekt.
- Deine Eingaben bleiben in deinem Browser und werden nirgendwohin gesendet.
- Die Seite wird über GitHub Pages bereitgestellt. Beim Aufruf verarbeitet GitHub technisch nötige Daten wie die IP-Adresse. Details: [GitHub-Datenschutzerklärung](https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement).

## Urheberrecht
Alle Grafiken werden im Code erzeugt. Es werden keine fremden Bilder, Musikstücke, Logos oder Schriften ohne passende Lizenz verwendet. Die Schriften stehen unter der SIL Open Font License.
Amazon, Kaufland, eBay und WooCommerce werden nur genannt, um zu beschreiben, wofür das Tool gedacht ist. Es besteht keine Verbindung zu diesen Unternehmen.

## Mitwirkende
- Sabrina Preuß (@TheBrina91): Idee, fachliche Anforderungen, Umsetzung

## Lizenz
© 2026 Sabrina Preuß. Alle Rechte vorbehalten. Ansehen und Testen sind erlaubt, alles andere nur mit meiner Zustimmung. Details in der Datei [LICENSE](LICENSE).
