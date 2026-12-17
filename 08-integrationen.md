---
title: Integrationen
description: Mail-Eingang, Outlook, KI-Modelle, Stripe und was nicht angebunden ist.
---

## 8. Integrationen

### 8.1 Mail-Eingang

- Belege, zum Beispiel Rechnungen, lassen sich per Mail an dein KI-Team schicken; sie erscheinen danach in der passenden App.
- Angenommen werden nur Mails von freigegebenen Absendern: „Mails an dein KI-Team, zum Beispiel Rechnungen, nehmen wir nur von diesen Adressen an. Die Liste gilt für alle KI-Mitarbeitenden.“
- Die Liste pflegst du unter **Einstellungen → Profil → Absender**. Die E-Mail-Adresse des eigenen Kontos ist immer freigegeben.
- Die Dokumente kommen als **Anhang**.

### 8.2 Verbindungen: Outlook (Mail und Kalender)

Unter **Einstellungen → Verbindungen** verbindest du **Outlook** (Microsoft 365). Damit liest das KI-Team Mails und Kalender, durchsucht deine Postfächer und bereitet Entwürfe vor; gesendet wird nur nach deinem Klick auf **Senden**. Details zu Postfächern, geteilten Postfächern, Signaturen und Termin-Regeln: Kapitel 7.4.

Der Status wird als **Verbunden** bzw. **Abgelaufen** (dann **Erneut verbinden**) angezeigt; mit **Trennen** hebst du eine Verbindung auf. Angemeldet wird im Anmeldefenster von Microsoft; kimatik sieht dein Passwort nicht.

### 8.5 KI-Modelle & automatische Auswahl

- kimatik wählt die KI-Modelle passend zur Aufgabe. Eine Modellauswahl gibt es für Kund:innen nicht.
- Eingesetzt werden laut Website Modelle der großen Anbieter, derzeit Google Gemini und Anthropic Claude, jeweils auf EU-Servern:
  - Gemini über Google Vertex AI in der EU.
  - Claude über OpenRouter mit Routing innerhalb der EU (AWS Bedrock bzw. Google Vertex AI).
- **Bilder:** Standardmäßig nur mit Diensten, deren Server in der EU stehen. Admins können freiwillig **Stärkere Bildmodelle außerhalb der EU** aktivieren (Kapitel 4.6 und 10.5).
- Wird ein Modell abgekündigt, stellt kimatik automatisch um.

### 8.6 Zahlungen (Stripe)

Abos, Rechnungen und Zahlungsmethoden laufen über Stripe (Checkout und Kundenportal).

### 8.7 E-Mail-Kommunikation (Loops)

Systemmails und Produkt-/Marketing-Mails (z. B. Produkt-Updates) werden über Loops verschickt. Eine Abmeldung ist über den Link in jeder E-Mail möglich. In der App gibt es dafür keine Einstellungen.

### 8.8 Nicht vorhanden

- **Microsoft Teams:** keine Anbindung. Kopierte Antworten sind aber so formatiert, dass sie sich in Teams und Outlook sauber einfügen lassen.
- **Export-Profile für Buchhaltungsprogramme** (z. B. BMD, DATEV): keine. Verfügbar sind CSV, Excel, JSON und die Originaldateien.

Die Anmeldung mit Microsoft oder Google (Single Sign-On) ist dagegen verfügbar (Kapitel 4.1).

---
