---
title: Apps
description: App-Katalog, Apps anpinnen, Zugriff pro App und die Funktionen der einzelnen Apps.
---

## 7.6 Apps

Apps sind spezialisierte Oberflächen für strukturierte Daten, in denen du und dein KI-Team gemeinsam arbeiten. Die Übersicht liegt unter `/apps` („Übersicht aller verfügbaren Apps deiner KI-Mitarbeitenden.“). Alle Apps setzen ein aktives Abo voraus.

### 7.6.1 App-Katalog

| App | Kurzbeschreibung |
| --- | --- |
| **Redaktionsplan** | Plane & erstelle Social-Media-Posts |
| **Buchhaltung** | Rechnungen & Belege verwalten und prüfen |
| **Bescheide** | Bescheide erfassen und verwalten |
| **Sicherheitsdatenblätter** | Sicherheitsdatenblätter archivieren und abrufen |
| **News** | Relevante Branchennews im Blick behalten |
| **Galerie** | Bilder, Videos und Dokumente an einem Ort |
| **Videopräsentationen** | Präsentationen in Videos umwandeln |

Die Apps gehören zum ganzen KI-Team; einzelne Teammitglieder musst du dafür nicht mehr freischalten. Frühere App-Links führen automatisch zur App-Übersicht.

### 7.6.2 Apps anpinnen

- In der App-Übersicht über das **Pin-Symbol** an der App-Karte: **Anpinnen** / **Angepinnt**.
- Angepinnte Apps erscheinen in der **Seitenleiste** und auf der **Startseite** und sind so mit einem Klick erreichbar.
- Lösen: Rechtsklick (am Handy langes Drücken) auf die angepinnte App → **Nicht mehr anpinnen**, oder erneut auf das Pin-Symbol klicken.

### 7.6.3 Zugriff pro App

Admins legen unter **Einstellungen → Unternehmen → Apps** fest, wer welche App nutzt: **Alle im Team** oder **Nur bestimmte Personen**. „Das gilt auch für deine KI-Mitarbeitenden: Sie arbeiten nur für Personen mit Zugriff in der App.“ (Kapitel 4.6)

### 7.6.4 Gemeinsame Tabellenfunktionen (Buchhaltung → Rechnungen, Bescheide, Sicherheitsdatenblätter)

- **Upload:** über **Hochladen** oder per Drag & Drop. Formate: PDF, JPEG, PNG, WebP.
- **Per Mail:** Belege lassen sich per Mail an dein KI-Team schicken. Angenommen werden nur Mails von freigegebenen Absendern (**Einstellungen → Profil → Absender**, Kapitel 4.6).
- **Suche, Filter, Sortierung:** Freitextsuche, Filter pro Spalte, Datums- und Betragsbereiche, Sortierung; **Alle Filter entfernen** setzt alles auf einmal zurück.
- **Spalten ein-/ausblenden** über **Spalten**.
- **Hinweise-Spalte:** z. B. **Mögliches Duplikat**, unsichere Werte (z. B. „Betrag unklar“, „Handschrift erkannt“), **USt-Prüfung**, **Konto prüfen**, bei Sicherheitsdatenblättern **LGK-Prüfung**, bei Bescheiden z. B. unklares Aktenzeichen oder unvollständige Auflagen; Dokumente, die nicht passen (keine Rechnung / kein SDB / kein Bescheid).
- **Mehrfachauswahl:** mehrere Einträge auswählen und gemeinsam **Löschen**.
- **Export:** als CSV (Semikolon, Excel-kompatibel), Excel oder JSON, mit Auswahl der Spalten; Original-Dateien einzeln oder als ZIP — mit dem ursprünglichen Dateinamen. Export-Profile für bestimmte Buchhaltungsprogramme gibt es nicht.

### 7.6.5 Buchhaltung

Tabs: **Rechnungen** | **Buchungen** | **E/A-Rechnung** | **UVA**

In der Buchhaltung siehst du **nur deine eigenen Rechnungen**.

**Rechnungen**
- **Spalten:** Status, Fälligkeit, Rechnungsnummer, Lieferant, Datum, Netto, Brutto, Art (Eingangs-/Ausgangsrechnung), Konto, Hinweise.
- **Status:** **Entwurf** → nach Freigabe **Offen** → durch Bankzuordnung **Teilbezahlt** / **Bezahlt**. Überfällige Ausgangsrechnungen werden als **Fällig** angezeigt.
- **Prüfung:** Belege, die auf deine Prüfung warten, öffnest du im Prüfdialog. Er zeigt das Original neben dem Formular:
  - Lieferant bzw. Empfänger mit Adresse und USt-IdNr.
  - Rechnungsdetails: Art, Rechnungs-Nr., Datum, Fälligkeit, Leistungszeitraum.
  - Beträge: Währung (Standard EUR, bei Fremdwährung mit Wechselkurs), Steuerzeilen mit Netto, USt. %, USt. und Brutto, Kategorie pro Zeile, USt.-Befreiung.
  - Kategorie (Konto) und Notizen; speichern und freigeben oder als Entwurf speichern.
  - Mögliche Duplikate lassen sich bewusst behalten.

**Buchungen (Bank)**
- **Bankkonten** mit Name, IBAN (optional) und Eröffnungskontostand (optional).
- **CSV importieren:** Spalten zuordnen (u. a. Buchungsdatum, Brutto-Betrag, Empfänger/Sender, Verwendungszweck), Dezimaltrennzeichen und Datumsformat wählen. Bei überschneidenden Zeiträumen warnt kimatik vor möglichen Duplikaten.
- **Importhistorie** mit Download früherer Importe als CSV.
- **Status:** **Offen**, **Aut. gebucht**, **Gebucht**, **Teilgebucht**, **Privat**.
- **Automatisch zuordnen** gleicht Buchungen und Belege ab; manuell über **Beleg zuordnen**, bei Differenzen mit Differenzgrund (z. B. **Skonto**, **Teilzahlung**, **Mahngebühren**).

**E/A-Rechnung**
- Zeitraum frei wählbar (Standard: 1. Jänner bis heute).
- **Betriebseinnahmen** und **Betriebsausgaben** mit Summen, **Gewinn** oben rechts. Per Klick auf eine Zeile siehst du die zugehörigen Belege.

**UVA**
- Zeitraum monatlich, quartalsweise oder jährlich; Besteuerung **Soll** oder **Ist**.
- Ergebnis: **Zahllast** mit Umsatzsteuer und Vorsteuer, gruppiert nach Steuersatz.

### 7.6.6 Sicherheitsdatenblätter

- **Spalten:** Name, Firmenname, Verwendungszweck, H-Sätze, GHS-Symbole, Flammpunkt [°C], UN-Nummer, VBF 2023, LGK, Inhaltsstoffe, pH-Wert, Wassergefährdungsklasse, Datum.
- GHS-Symbole und Lagerklasse (TRGS 510) werden regelbasiert berechnet, nicht von der KI geschätzt.

### 7.6.7 Bescheide

- **Spalten:** Status, Geschäftszeichen, Behörde, Datum, Auflagen (Anzahl).
- **Formular:** Behörde, Geschäftszeichen, Datum sowie Auflagen mit Nr., Kategorie und Text.

### 7.6.8 Galerie

- Alle Bilder, Videos und Dokumente an einem Ort, als **Raster** oder **Tabelle**.
- **Dateien hochladen**, Suche, **Filter** und **Sortieren** (z. B. Neueste zuerst, Name A–Z, Größte zuerst).
- **Umbenennen**, **Löschen** (auch mehrere auf einmal), Download mit originalem Dateinamen.
- Bilder öffnen sich im Editor mit **Mit KI bearbeiten** und **KI-Hinweis** (Kapitel 7.5).

### 7.6.9 Redaktionsplan

- **Spalten:** Status, Titel, Plattform, Geplant für, Bilder.
- **Status:** **Entwurf**, **Geplant**, **Veröffentlicht**. Die Freigabe erfolgt über den Statuswechsel.
- **Plattformen:** z. B. LinkedIn, Instagram, Facebook, X, Blog, Newsletter, E-Mail, Website-Text, Pressetext.
- **Editor** mit Text, Hashtags, Termin und bis zu 10 Bildern pro Post.

### 7.6.10 News

- Ansichten **Nach Thema** oder **Nach Aktualität**, Filter nach Themen, Suche.
- Karten mit Quelle, Datum, Titel mit Link und Kurzfassung; Details mit **Das Wichtigste**, **Zusammenfassung** und Bewertungen.

### 7.6.11 Videopräsentationen

Workflow in drei Schritten:
1. **Import:** Präsentation als **PDF oder PPTX** hochladen (max. 50 MB, max. 50 Folien) oder einzelne Bilder.
2. **Editor:** Folien sortieren, Sprechernotizen bearbeiten oder vom KI-Team optimieren lassen, Vertonung pro Folie mit Audio-Vorschau.
3. **Ergebnis:** MP4-Video zum Download, optional in der Galerie ablegen.

---
