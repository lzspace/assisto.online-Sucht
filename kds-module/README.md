# KDS Module – TYPO3-Snippets

Saubere, TYPO3-kompatible HTML-Snippets aus dem Figma-Sites-Export „KDS_Sucht_Webseite".
Kein Figma-Runtime, keine Script-Tags, keine Tracking-Meta-Tags.

## Dateien

| Datei | Quelle | Inhalt |
|---|---|---|
| `modul-pricing-werkstattgespraeche.html` | `Pricing_Werkstattgespräche.html` | Hero-Folie mit Einstieg, Preisübersicht und Agenda |
| `modul-module-uebersicht.html` | `Sucht Module.html` | Fünf Module im Überblick (Care, KDS, Connect, Intelligence, 301/ARS) |
| `modul-preisstruktur.html` | `Sucht Preisstruktur.html` | Grundlogik: Sockelpreis + Seats × Modulpreis – Mengenrabatt |
| `modul-rabattstaffelung.html` | `Rabattstaffelung.html` | Staffelrabatte nach Seat-Anzahl mit Balkengrafik und Preistabelle |
| `modul-angebot-care.html` | `Angebot.html` | Preisbeispiele nur Care (Klein / Mittel / Groß) |
| `modul-angebote-kds.html` | `Angebote KDS.html` | Preisbeispiele Care + KDS (Klein / Mittel / Groß) |
| `modul-erweiterungen.html` | `Erweiterungen.html` | Optionale Erweiterungen: Connect, Intelligence, 301/ARS |
| `kds-module.css` | — | Zentrale CSS-Datei mit allen Design-Tokens und Komponenten |

## TYPO3-Einbindung

### Option 1 – HTML-Content-Element (schnellster Weg)

1. Im TYPO3-Backend ein neues Content-Element anlegen, Typ **„Reiner HTML-Code"** (Plugin `html`).
2. Den Inhalt der gewünschten Snippet-Datei (ohne den `<link>`-Tag) in das Textfeld einfügen.
3. Die CSS-Datei separat einbinden (siehe unten).

### Option 2 – Fluid-Partial in einem Sitepackage

```html
<!-- EXT:my_sitepackage/Resources/Private/Partials/Pricing/ModuleUebersicht.html -->
<html xmlns:f="http://typo3.org/ns/TYPO3/CMS/Fluid/ViewHelpers" data-namespace-typo3-fluid="true">
<f:section name="main">
  <!-- Inhalt von modul-module-uebersicht.html hier einfügen (ohne <link>-Tag) -->
</f:section>
</html>
```

Im Fluid-Template dann:
```html
<f:render partial="Pricing/ModuleUebersicht" section="main" />
```

### Option 3 – Fluid-Template direkt

Das Snippet direkt als Block in ein bestehendes Fluid-Layout-Template einfügen.

## CSS einbinden

### Via TypoScript (empfohlen)

```typo3_typoscript
page.includeCSS {
    kdsModule = EXT:my_sitepackage/Resources/Public/Css/kds-module.css
    kdsModule.media = all
}
```

### Via Page-Template (Fluid)

```html
<!-- In Layouts/Default.html oder im <head> -->
<f:asset.css identifier="kds-module" href="{f:uri.resource(path: 'Css/kds-module.css', extensionName: 'my_sitepackage')}" />
```

Die CSS-Datei muss **einmalig** pro Seite/Layout geladen werden – nicht einmal pro Snippet.

## Schriften

Die Module verwenden:
- **Plus Jakarta Sans** (Überschriften, Labels, Preise) – wird via Google Fonts geladen
- **Inter** (Fließtext, kleine Labels) – wird via Google Fonts geladen

Der `@import`-Aufruf für Google Fonts ist bereits in `kds-module.css` enthalten.
Wenn Schriften lokal gehostet werden sollen (DSGVO), die Google-Fonts-URL durch lokale `@font-face`-Deklarationen ersetzen.

## Hinweise / Annahmen

1. **Slide-Format**: Die Originale sind als 16:9-Präsentationsfolien gestaltet (padding-bottom: 56.25%). Auf Mobilgeräten (≤ 600px) wird das Seitenverhältnis aufgehoben und der Inhalt scrollbar dargestellt.

2. **Navigationsbuttons entfernt**: Die Figma-Folien enthielten Vor/Zurück-Buttons und Dots-Navigation (JavaScript-gesteuert). Diese wurden **nicht** übernommen, da sie ohne JS-Logik funktionslos wären. Für eine interaktive Präsentation empfiehlt sich ein Slider (z. B. Swiper.js oder TYPO3 Bootstrap-Carousel).

3. **assisto 301 / ARS**: Preis „ab Mitte August 2026" – noch keine konkrete Zahl vorhanden. Das entsprechende Modul wird mit `opacity: 0.85` und dem Tag „Preis ab Mitte August 2026" dargestellt, wie im Original.

4. **Farbwerte**: Alle Farben wurden direkt aus den Inline-Styles der Originaldateien übernommen (z. B. `rgb(13, 148, 136)` für Teal, `rgb(79, 70, 229)` für Indigo). Es wurden keine Werte geschätzt oder erfunden.

5. **Hintergrundbild Hero**: Das Hero-Modul nutzt CSS-Gradienten statt Bilddateien – keine externen Bild-Ressourcen nötig.

6. **Pricing_Werkstattgespräche – rechte Spalte**: Im Original enthielt die rechte Spalte vier Stat-Karten mit Kennzahlen (49 €, 4,50 €, 3,50 €, 149 €). Diese wurden als semantische Übersicht übernommen. Im Original-Export fehlte eine explizite Beschriftung für die rechte Spalte; der Inhalt wurde aus dem Kontext der anderen Folien abgeleitet.

7. **Keine Bilder/Icons als Bilddateien**: Alle Icons stammen aus der Lucide-Icon-Bibliothek und sind als inline-SVG eingebettet – keine externen Bild-Requests.
