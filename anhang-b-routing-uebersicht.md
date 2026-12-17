---
title: Routing-Übersicht
description: Pfade der Website und der App sowie Weiterleitungen früherer Links.
---

## B. Routing-Übersicht

### B.1 Website (`kimatik.com`)

| Pfad | Inhalt |
| --- | --- |
| `/` | Landingpage |
| `/digitale-mitarbeitende` | Übersicht der digitalen Mitarbeitenden (Filter nach Bereich) |
| `/digitale-mitarbeitende/<slug>` | Eigene Landingpages |
| `/einschulen` | Team-Builder („Stelle dein Team in wenigen Minuten zusammen“) |
| `/loesungen/<art>/<slug>` | Lösungen: Admin & Buchhaltung, Marketing & Sales, Produktmanagement, Ingenieurbüros |
| `/preise` | Abo, Pakete, Nutzungskontingent |
| `/funktionen`, `/zusammenarbeit`, `/vergleich` | Produkt |
| `/glossar`, `/faq` | Wissen |
| `/sicherheit-datenschutz` | Sicherheit & Datenschutz |
| `/ueber-uns`, `/vortraege`, `/kontakt` | Unternehmen |
| `/agb`, `/avv`, `/datenschutz`, `/impressum` | Rechtliches |

Einstieg in die App: `app.kimatik.com/registrieren` (optional mit `?price=<Paket>`, dann ist das Paket am Ende des Onboardings vorausgewählt).

### B.2 App (`app.kimatik.com`) — öffentlich

| Pfad | Inhalt |
| --- | --- |
| `/login` | Anmeldung |
| `/registrieren` | Konto erstellen |
| `/einladung` | Einladung annehmen („Beitreten“) |
| `/email-sent` | Bestätigungscode eingeben |
| `/passwort-vergessen`, `/passwort-zuruecksetzen` | Passwort zurücksetzen |
| `/email-bestaetigen` | Geänderte E-Mail-Adresse bestätigen |
| `/feedback` | Dankeseite für Bewertungen |
| `/agb`, `/impressum` | → Website |
| `/datenschutz` | → `kimatik.com/avv` |
| `/preise`, `/ueber-uns`, `/vortraege`, `/kontakt` | → Website |
| `/digitale-mitarbeitende`, `/rekrutieren` | → Registrierung |

### B.3 App — nach Login

| Pfad | Inhalt | Abo nötig |
| --- | --- | --- |
| `/willkommen` | Onboarding mit Alina | nein |
| `/` | Startseite: „Schreib deinem KI-Team“ | ja |
| `/chats` | Chats | ja |
| `/digitales-team` | Team: Mitarbeitende und KI-Mitarbeitende | nein |
| `/wissen` | Wissen | nein |
| `/apps` | Apps-Übersicht | ja |
| `/abrechnung` | Abo & Nutzungskontingent | nein |
| `/einstellungen` | Einstellungen: Profil, Unternehmen (nur Admins), Verbindungen | nein |
| `/checkout`, `/checkout-erfolg` | Abo-Abschluss | nein |

### B.4 Weiterleitungen früherer Links

| Früherer Pfad | Ziel |
| --- | --- |
| frühere App-Links (`/apps/…`, `/werkzeuge/…`, App-Vorschau) | `/apps` |
| `/teammitglied-anpassen/…` | `/digitales-team` |
| `/digitales-team/…` (Teammitglied) | `/digitales-team` mit geöffnetem Profil |
| `/credits-aufladen` | `/abrechnung` |
| `/uebersicht`, `/berichte` | `/` |

---
