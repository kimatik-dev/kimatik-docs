---
title: Abo, Nutzungskontingent und Preise
description: Nutzungskontingent, Abo-Pakete, Checkout, Extra-Nutzung und Kündigung.
---

## 5. Abo, Nutzungskontingent & Preise

### 5.1 Das Modell in einem Satz

**Ein Abo. Dein ganzes Team.** Mit einem Abo erhältst du Zugriff auf das ganze KI-Team, beliebig viele Nutzer und ein gemeinsames **Nutzungskontingent** fürs ganze Unternehmen. Die Pakete **Starter**, **Growth** und **Scale** unterscheiden sich nur im Umfang dieses Kontingents.

**Im Abo enthalten:**
- Das ganze KI-Team und alle Funktionen
- Beliebig viele Nutzer
- Zentrales Wissen mit beliebig vielen Bereichen – z. B. für Marken, Unternehmen, Kund:innen oder Personen
- Anmeldung zusätzlich mit Google und Microsoft (SSO)
- Persönlicher Support aus Österreich
- Monatlich oder jährlich abgerechnet, monatlich kündbar

### 5.2 Was ist das Nutzungskontingent?

Das **Nutzungskontingent** ist das monatliche Nutzungspaket deines Abos. Jede Aufgabe verbraucht einen Teil davon – je nach Umfang und Komplexität. Chat-Antworten, Dokumentverarbeitung, Bildgenerierung, Recherche und Vertonung laufen über dasselbe Kontingent.

Das Kontingent gilt für den Workspace: alle Nutzer und alle Teammitglieder teilen sich einen Pool. Am Periodenende beginnt das monatliche Kontingent neu. Nicht verbrauchte Anteile aus dem Abo werden nicht ins nächste Monat übernommen.

**Extra-Nutzung:** Ist das monatliche Kontingent aufgebraucht, könnt ihr ohne Unterbrechung weiterarbeiten. Zusätzlicher Verbrauch wird am Monatsende nutzungsbasiert abgerechnet, und zwar **mit 50 % Aufschlag auf den Satz deines Abos** („Auch wenn das monatliche Nutzungskontingent aufgebraucht ist, können alle Nutzer ohne Einschränkung weiterarbeiten. Extra-Nutzung wird mit 50 % Aufschlag auf den Satz deines Abos abgerechnet – du zahlst nur, was du wirklich brauchst.“). In der App erscheint dazu der Hinweis **Extra-Nutzung aktiv**.

**Zusatzkontingent:** Ein individuell mit kimatik vereinbartes **Zusatzkontingent** vergrößert das inkludierte Kontingent. Extra-Nutzung entsteht dann erst, wenn beides aufgebraucht ist, und wird **ohne Aufschlag** zum Satz des Abos abgerechnet. In der Abrechnung erscheint es als eigene Zeile (z. B. „Zusatzkontingent … monatlich“); bei monatlicher Abrechnung zeigt der Abo-Preis den Hinweis **„inkl. Zusatzkontingent“**.

**Restguthaben aus früheren Aufladungen:** Neue Aufladungen werden nicht mehr angeboten. Vorhandenes Restguthaben bleibt erhalten, verfällt nicht und wird genutzt, sobald das Abo-Kontingent aufgebraucht ist – noch vor der Extra-Nutzung.

**Anzeige in der App:** Unter **Abrechnung** siehst du den Verbrauch als Anteil am inkludierten Kontingent. Im Chat-Kopf erscheint bei knapper Nutzung eine Pill wie **„{n}% übrig“** bzw. **„Nutzung fast aufgebraucht“**. Pro Nachricht wird kein Verbrauch angezeigt.
### 5.3 Abo-Pakete

Die Pakete werden **live aus Stripe** geladen (App-Checkout und Abrechnung). Öffentlicher Katalog:

| Paket | Nutzungskontingent | Jährlich (€ / Nutzer / Monat) | Monatlich (€ / Nutzer / Monat) |
| --- | --- | --- | --- |
| **Starter** | Basis-Nutzungskontingent | 9 € | 10,80 € |
| **Growth** *(empfohlen)* | 3-faches Nutzungskontingent | 25 € | 30 € |
| **Scale** | 10-faches Nutzungskontingent | 79 € | 94,80 € |
| **Enterprise** | Individuelles Kontingent | Auf Anfrage | Auf Anfrage |

- Preise **pro Nutzer und Monat**, **netto zzgl. 20 % USt.**
- Einstieg: **ab 9 €/Nutzer/Monat** bei Jahresabrechnung.
- **Jährlich:** Badge **„2 Monate geschenkt“** (12 Monate zum Preis von 10).
- **Beliebig viele Nutzer**, kein Mindestkontingent an Personen. Der Workspace teilt sich ein gemeinsames Kontingent.
- Enterprise: individuelles Kontingent, individuelle Funktionen, individueller Support – über `kimatik.com/kontakt`.

### 5.4 Checkout (`/checkout`)

- Auswahl **Starter / Growth / Scale** sowie **Monatlich / Jährlich**.
- Anzeige **pro Nutzer / Monat**.
- Buttons zum Abschluss; Hinweis auf sichere Bezahlung über Stripe.
- Bezahlung auf der Stripe-Checkout-Seite (dort auch Eingabefeld für Aktionscodes).

### 5.5 Verbrauchsreihenfolge

1. **Abo-Nutzungskontingent** der laufenden Periode (inkl. Zusatzkontingent, falls vereinbart)
2. **Restguthaben** aus früheren Aufladungen (falls vorhanden, verfällt nicht)
3. **Extra-Nutzung** (Arbeit läuft weiter, Abrechnung am Periodenende)

Ohne aktives Abo sind Chat und Apps gesperrt (Weiterleitung zu `/checkout`).

Der frühere Pfad `/credits-aufladen` leitet auf `/abrechnung` weiter. Neue Aufladungen gibt es nicht mehr.

### 5.6 Abrechnung (`/abrechnung`)

- **Dein Abo:** Paketname, Abrechnungszeitraum, Nutzer; **Abo anpassen** und Menü **Abo kündigen**.
- **Tarifwechsel** und Wechsel zwischen monatlich/jährlich direkt in der App (Vorschau und Bestätigung). Downgrades und Verkürzungen der Laufzeit greifen zum Periodenende.
- **Verbrauch:** inkludiertes Kontingent, ggf. Extra-Nutzung und Restguthaben.
- **Zahlung, Abo & Rechnungen:** **Zahlung & Rechnungen verwalten** öffnet das Stripe-Kundenportal.
- Ohne Abo: Hinweis und Abschluss über Checkout.

### 5.7 Kündigung

- Monatlich kündbar, keine Mindestlaufzeit; Kündigung über **Abo kündigen** zum Ende der laufenden Periode.
- Nach der Kündigung zeigt die App: „Abo gekündigt. Dein KI-Team ist noch bis {Datum} einsatzbereit.“.
- Nach Periodenende sind Chat und Apps gesperrt.
- **Geld-zurück-Garantie:** 30 Tage („Wenn dich dein digitales Team nicht überzeugt, bekommst du dein Geld zurück.“). Abwicklung über den Support.

---
