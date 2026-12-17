---
title: Authentifizierung und Konto
description: Anmeldung, Registrierung, Einstellungen, Nutzer und Rollen sowie Kontolöschung.
---

## 4. Authentifizierung, Konto & Einstellungen

### 4.1 Anmeldung

- Seite `/login` („Willkommen zurück“), Felder **E-Mail** und **Passwort**, Button **Anmelden**, Link **Passwort vergessen?**.
- Zusätzlich **Mit Microsoft anmelden** und **Mit Google anmelden** (Single Sign-On).
- Welche Anmeldemethoden erlaubt sind, legen Admins für das ganze Unternehmen fest (4.6).
- Kein Einmalcode bei normalem Login oder neuem Gerät.

### 4.2 Registrierung

- Über `/registrieren` („Konto erstellen“, siehe Kapitel 3.2). Alternativ direkt mit Microsoft oder Google.
- Felder: Vorname, Nachname, Unternehmen, E-Mail, Passwort (mindestens **6 Zeichen**), Zustimmung zu AGB und AVV.
- Danach folgt das Onboarding (Kapitel 3.4). Ein Gratis-Kontingent zur Probe gibt es **nicht**.
- Eingeladene Personen registrieren sich über ihren Einladungslink (Kapitel 3.6).

### 4.3 E-Mail-Bestätigung (Code)

- Nach der Registrierung wird ein **6-stelliger Code** per E-Mail verschickt.
- **Code erneut senden** ist nach einer kurzen Wartezeit möglich.
- Wird die E-Mail in einem anderen Tab/Gerät bestätigt, erkennt die Seite das automatisch.

### 4.4 Passwort vergessen / zurücksetzen

1. `/passwort-vergessen` → E-Mail eingeben.
2. 6-stelligen Code aus der E-Mail eingeben.
3. `/passwort-zuruecksetzen` → neues Passwort → danach Anmeldung unter `/login`.

### 4.5 Sitzungen & Abmeldung

- Sitzungen bleiben nach dem Schließen des Browsers aktiv und werden automatisch verlängert.
- **Abmelden** über das Avatar-Menü (Desktop unten in der Seitenleiste, mobil über das Konto-Menü). Das Menü enthält außerdem **Wissen**, **Abrechnung** und **Einstellungen**.
- Admins können unter **Einstellungen → Unternehmen → Aktive Sitzungen** alle Nutzer abmelden (**Alle abmelden**).

### 4.6 Einstellungen (`/einstellungen`)

Die Einstellungen haben drei Tabs. Der Tab **Unternehmen** ist nur für Admins sichtbar.

**Profil**
- **Dein Profil:** Profilbild, Vorname, Nachname; Link zu deinen Einträgen unter **Über mich** im Wissen (Kapitel 7.3).
- E-Mail-Adresse ändern.
- **Passwort ändern** (mindestens **8 Zeichen**, Bestätigung per Code oder aktuellem Passwort).
- **Verknüpfte Konten für Anmeldung (SSO):** Microsoft- und Google-Konto verknüpfen oder trennen.
- **Absender:** „Mails an dein KI-Team, zum Beispiel Rechnungen, nehmen wir nur von diesen Adressen an. Die Liste gilt für alle KI-Mitarbeitenden.“ Die eigene Account-E-Mail ist immer freigegeben. Mit **Absender hinzufügen** bzw. **Entfernen** pflegst du die Liste.

**Unternehmen** (nur Admins)
- **Firmenname**.
- **Nutzer:** Liste aller Nutzer mit Rolle (**Admin** / **Mitglied**) und Status (z. B. „Eingeladen“). Rollen ändern, Einladung **Erneut senden** oder **Zurückziehen**, E-Mail-Adresse ändern, Nutzer entfernen.
- **Nutzer einladen:** eine oder mehrere E-Mail-Adressen, getrennt durch Komma oder Zeilenumbruch; Rolle wählen. Hinweis: „Sobald der Nutzer seine Einladung annimmt, wird 1 zusätzlicher Nutzer berechnet, sofern kein bezahlter Platz frei ist.“ Kann keine Mail verschickt werden, zeigt kimatik einen Einladungslink zum Kopieren.
- **Apps:** „Wer im Team welche App nutzt. Das gilt auch für deine KI-Mitarbeitenden: Sie arbeiten nur für Personen mit Zugriff in der App.“ Pro App **Alle im Team** oder **Nur bestimmte Personen**.
- **Bilder:** „Dein KI-Team erstellt Bilder standardmäßig nur mit Diensten, deren Server in der EU stehen.“ Optional **Stärkere Bildmodelle außerhalb der EU** (Details Kapitel 7.5 und 10.5).
- **Anmeldemethoden** (gilt für alle Nutzer des Unternehmens): alle Methoden (E-Mail & Passwort, Microsoft, Google), nur Single Sign-On, nur Microsoft (M365) oder nur Google Workspace.
- **Aktive Sitzungen:** **Alle abmelden**.

**Verbindungen**
- **Postfächer** (Outlook), **Signaturen** und **Termin-Regeln** (Kapitel 7.4 und 8.2).

**Rollen**

| Rolle | Rechte |
| --- | --- |
| **Admin** | Verwaltet Abo, Zahlung und Rechnungen. Lädt Nutzer ein, entfernt sie, ändert Rollen und passt den Firmennamen an. |
| **Mitglied** | Arbeitet im Unternehmensabo mit. Abrechnung und Teamverwaltung bleiben bei den Admins. |

Benachrichtigungs-Einstellungen gibt es nicht.

### 4.7 Konto löschen

Ein Konto kann über den **Support** gelöscht werden. Ein laufendes Abo sollte vorher unter **Abrechnung → Abo kündigen** beendet werden.

---
