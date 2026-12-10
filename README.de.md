🌍 Sprachen: [🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md)

<div align="center">

# 💠 GLX Passwords

### Deine Nextcloud-Passwörter in Firefox.

*Erkennt Anmeldeformulare, füllt sie aus und speichert neue Zugangsdaten in der Passwords-App deiner eigenen Nextcloud.* ⚡

![Platform](https://img.shields.io/badge/Platform-OS_Independent-0078D6) ![License](https://img.shields.io/badge/License-kostenlos-success) ![Languages](https://img.shields.io/badge/Languages-DE_|_EN-blue) ![made by](https://img.shields.io/badge/made_by-Dreamdancer100-ff69b4)

</div>

---

## ⬇️ Download

👉 Neueste Version: [Releases](../../releases/latest)  
👉 Shop und Lizenzen: [glx-tools.de](https://glx-tools.de/product/glx-passwords/)

---

## 📖 Über GLX Passwords

### Deine Nextcloud-Passwörter in Firefox

GLX Passwords verbindet Firefox mit der Passwords-App deiner eigenen Nextcloud. Es erkennt Anmeldeformulare, auch mehrstufige Logins mit Benutzername und Passwort auf getrennten Seiten, füllt sie aus und bietet an, neue oder geänderte Zugänge zu speichern. Deine Passwörter bleiben verschlüsselt in deiner eigenen Nextcloud und gehen nirgendwo anders hin.

### Mehrere Konten, Ordner und Tags

Mehrere Konten pro Webseite sind kein Problem: Du wählst im kleinen Auswahlfenster das richtige, speicherst einen Zugang als neuen Eintrag oder aktualisierst einen vorhandenen. Zugänge sortierst du in Ordner und versiehst sie mit Tags, das Auswahlfenster zeigt Tags und die erste Notizzeile.

### Adressdaten mit einem Klick

Persönliche Daten wie Name, Straße, PLZ oder Telefon für Adressformulare speichert GLX Passwords ebenfalls in deiner Nextcloud und füllt sie nur in eindeutig passende Felder. Gibt es mehrere Werte, wählst du beim Klick ins Feld.

### Geschützt mit Master-Passwort

Ein Master-Passwort sperrt den Zugriff, bis Firefox geschlossen wird. GLX Passwords läuft neben dem Firefox-eigenen Passwortmanager, ohne dass du etwas umstellen musst.

### Einfach eingerichtet

Übersichtliche Einstellungen in Karten, mehrere Farb-Designs und eine eingebaute Hilfe. Verbindung, Master-Passwort und Import stehen oben, alles andere wird Schritt für Schritt erklärt.

---

## 📸 Überblick & Screenshots

### 1️⃣ Einstellungen: Nextcloud-Verbindung, Hauptpasswort, Firefox-Import

<p align="center"><img src="screenshots/01-settings.jpg" alt="Einstellungen: Nextcloud-Verbindung, Hauptpasswort, Firefox-Import" width="850"></p>

### 2️⃣ Neues Passwort direkt aus der Symbolleiste speichern

<p align="center"><img src="screenshots/02-new-password.jpg" alt="Neues Passwort direkt aus der Symbolleiste speichern" width="850"></p>

### 3️⃣ Symbolleisten-Fenster mit Verbindungsstatus

<p align="center"><img src="screenshots/03-popup.jpg" alt="Symbolleisten-Fenster mit Verbindungsstatus" width="850"></p>

### 4️⃣ Schritt-für-Schritt-Anleitung für die Nextcloud-Verbindung

<p align="center"><img src="screenshots/04-help.jpg" alt="Schritt-für-Schritt-Anleitung für die Nextcloud-Verbindung" width="850"></p>

### 5️⃣ Helles Farbschema, Protokoll und Seiten ohne Nachfrage

<p align="center"><img src="screenshots/05-light-theme.jpg" alt="Helles Farbschema, Protokoll und Seiten ohne Nachfrage" width="850"></p>

---

## ✨ Funktionen

- 🚀 **Arbeitet mit deiner Nextcloud:** Nutzt die Passwords-App deiner Nextcloud als sicheren Speicher. Nichts geht an Dritte.
- 🧩 **Erkennt Anmeldeformulare:** Erkennt echte Anmeldeformulare, auch mehrstufige Anmeldungen mit Benutzername und Passwort auf getrennten Seiten.
- ⚙️ **Einfach ausfüllen:** Wähle den passenden Zugang, und die Felder werden ausgefüllt.
- 🔒 **Mehrere Konten pro Seite:** Wähle das richtige Konto in einer Auswahl. Speichere als neuen Eintrag oder aktualisiere einen vorhandenen.
- 📂 **Ordner und Tags:** Zugänge in Ordner sortieren, beim Speichern Tags vergeben und nach Tags filtern.
- ⚡ **Adressdaten:** Name, Straße und andere Formulardaten werden nur in eindeutig passende Felder gespeichert und ausgefüllt.
- 🎨 **Auswahl bei mehreren Werten:** Hat ein Feld mehrere Werte, wählst du beim Anklicken aus.
- 🌍 **Sperre mit Hauptpasswort:** Der Zugriff bleibt gesperrt, bis du einmal pro Firefox-Sitzung dein Hauptpasswort eingibst.
- 🛠️ **Aufgeräumte Einstellungen:** Verbindung, Hauptpasswort und Import oben, alles andere in übersichtlichen Karten mit Erklärungen.
- 📊 **Designs und Hilfe:** Mehrere Farbdesigns und eingebaute Hilfe.

---

<!-- glx-inhalt:start -->
## 🔍 Was steckt drin

Stand: Version **3.9.8** vom 03.12.2026.

### ☁️ Zwei Server-Arten

| Server-Art | So verbindest du dich | Wo die Passwörter liegen |
|---|---|---|
| **Nextcloud Passwords** | Server-Adresse, Benutzername und ein **App-Passwort** aus Nextcloud (Einstellungen → Sicherheit → Geräte & Sitzungen) | In der Passwords-App deiner eigenen Nextcloud |
| **GLX Cloud** | Knopf „Über die GLX Cloud anmelden“: Du bestätigst auf der Anmeldeseite deiner GLX Cloud, das Add-on trägt den Zugang selbst ein | Im Modul Passwort deiner GLX Cloud, verschlüsselt im **Tresor** |

- 🔐 GLX-Cloud-Tresor: entsperrt mit einem eigenen **Tresor-Passwort** (nicht das Cloud-Passwort). Verschlüsselt wird im Add-on mit **PBKDF2-SHA256** und **AES-256-GCM**.
- 💾 Tresor-Passwort auf Wunsch dauerhaft speichern (nur der Tresorschlüssel liegt im Firefox-Profil) oder mit „Tresor auf diesem PC vergessen“ wieder entfernen.
- 🔓 Ist der Tresor beim Speichern gesperrt, entsperrst du ihn direkt in der Speicherleiste („Entsperren und speichern“).

### 🔑 Anmelden, ausfüllen, speichern

- 🧩 Erkennt Anmeldeformulare, auch **mehrstufige Anmeldungen** mit Benutzername und Passwort auf getrennten Seiten.
- 🚫 Felder für Einmalcodes (OTP, 2FA, TAN), Captchas, Gutscheine, IBAN/BIC und Suchfelder werden bewusst **nicht** als Anmeldefeld behandelt.
- 📋 **Vorschlagsliste** beim Klick ins Benutzername-Feld: zuletzt benutzte Einträge oben, **höchstens 8** auf einmal. Tippen grenzt die Liste ein, so findet jeder in der Familie sein eigenes Konto.
- 🗑️ Papierkorb-Symbol in jeder Zeile: Der Eintrag wandert nach Rückfrage in den Papierkorb der Passwords-App, nicht endgültig weg.
- 💬 Gibt es für eine Seite noch nichts, sagt die Liste das ausdrücklich.
- 💾 **Speicherleiste** oben rechts nach einer Anmeldung mit neuen oder geänderten Daten: Name und Zielordner wählen, als neuen Eintrag speichern oder einen vorhandenen aktualisieren. Danach kurz „Gespeichert ✓“.
- ⚠️ Klappt das Speichern nicht, nennt die Leiste den Grund (Tresor gesperrt, Server-Fehler, keine Verbindung). Antwortet der Server nicht, kommt nach **15 Sekunden** eine Meldung.
- ➕ **Neues Passwort** direkt im Symbolleisten-Fenster anlegen: Webseite, Benutzername, Passwort, Ordner.
- 📂 **Ordner und Tags** für deine Zugänge.
- 🔕 **„Nie hier fragen“** je Seite. Die Liste „Seiten ohne Nachfrage“ in den Einstellungen hebt das wieder auf.
- 🧹 Wahlweise den **Formularverlauf von Firefox** (Menü mit dem Uhrsymbol) auf den bedienten Feldern abschalten.
- 🤝 Läuft neben dem Firefox-eigenen Passwortmanager, ohne dass du etwas umstellen musst.

### 🧾 Benutzer-Daten: Adressformulare mit einem Klick

GLX Passwords füllt auch persönliche Formulardaten aus. Gespeichert werden sie in deiner Nextcloud im Ordner **„Benutzer-Daten“**, als einzelne Zusatzfelder des Eintrags und zusätzlich in den Notizen.

| Bereich | Felder |
|---|---|
| Person | Anrede, Vorname, Zweiter Name, Nachname, Name, Geburtstag |
| Firma und Adresse | Firma, Straße, Hausnummer, Adresszusatz, PLZ, Ort, Bundesland, Land |
| Kontakt | E-Mail, Telefon, Telefon 2, Webseite |

- 🖱️ Klick in ein Datenfeld zeigt dein Profil, **ein Klick füllt das ganze Formular**. Auch Zahlenfelder und Auswahllisten (z. B. Land) werden erkannt.
- 👨‍👩‍👧 **Mehrere Personen**: Jeder Name bekommt sein eigenes Profil, du wählst im Auswahlfeld die richtige Person.
- ✏️ Änderst du später einen Wert, bietet die Leiste „Aktualisieren“ an und ändert nur die betroffenen Felder.
- 🌐 Benutzer-Daten gelten auf **jeder Seite** mit passenden Feldern. Ein einzelnes Link-Feld löst bewusst nichts aus.

### 🔐 Hauptpasswort (freiwillig)

- Ab Werk aus. Eingeschaltet (mindestens **6 Zeichen**) wird dein Zugang verschlüsselt abgelegt, das Hauptpasswort selbst wird nirgends gespeichert.
- Einmal pro Firefox-Sitzung entsperren, direkt im Anmeldefeld der Webseite oder im Symbolleisten-Fenster. Knopf **„Jetzt sperren“**.
- 🗝️ **Wiederherstellungsschlüssel** (Form `GLXPW-XXXX-…`): wird einmalig angezeigt, als Datei speichern oder kopieren. Nach dem Benutzen wird er durch einen neuen ersetzt.
- „Zugang zurücksetzen“, falls gar nichts mehr geht. Deine Passwörter in der Cloud bleiben davon unberührt.

### 📥 Übernehmen, sichern, prüfen

- 📥 **Firefox-Passwörter übernehmen**: CSV-Datei aus `about:logins` wählen, Zielordner wählen, „Datei prüfen“ zeigt, wie viele Einträge neu sind und wie viele schon in der Cloud stehen, dann „Import starten“ mit Fortschrittsbalken. Die Datei wird nur im Arbeitsspeicher gelesen.
- 💾 **Einstellungen sichern**: Server, Benutzername, App-Passwort, Farbschema und Debug-Einstellung als JSON-Datei exportieren und wieder importieren.
- 📋 **Protokoll**: ansehen, als `.txt` herunterladen, leeren; auf Wunsch auch im Symbolleisten-Fenster.

### 🎨 Farbschemata

**6 Designs**: Dark (Standard), Light, Blue, Red, Green und Orange. Sie färben Vorschlagslisten, Speicherleisten, Symbolleisten-Fenster, Einstellungen und Hilfe.

### 📋 Eckdaten

| | |
|---|---|
| Browser | Firefox ab 140, Firefox für Android ab 142 |
| Oberfläche | Deutsch |
| Einstellungen | Karten in bis zu 3 Spalten, Erklärungen als Tooltip an jeder Überschrift |
| Hilfe | Eingebaute Anleitung mit 14 Abschnitten, jeder springt zur passenden Einstellungskarte |

### 🤝 Zusammenspiel mit anderen GLX Programmen

- ☁️ **GLX Senden An** verbindet sich mit derselben Nextcloud, ebenfalls über ein eigenes App-Passwort. Beide Add-ons richtest du auf dieselbe Weise ein.

<!-- glx-inhalt:end -->

---

## 🧩 Systemanforderungen

- Firefox
- Eigene Nextcloud mit der Passwords-App

---

## 🆓 Kostenlos

GLX Passwords ist kostenlos. Siehe [glx-tools.de](https://glx-tools.de/product/glx-passwords/).

---

## 🔐 Datenschutz

Passwörter werden nur in deiner eigenen Nextcloud gespeichert und nie an Dritte übertragen.

---

## 🔗 Mehr zu diesem Produkt

👉 [glx-tools.de](https://glx-tools.de/product/glx-passwords/)  
Support: **info@glx-tools.de**

---

<!-- glx-family:start -->
## 🧭 Die GLX Programmfamilie

GLX Passwords gehört zu diesen GLX Programmgruppen:

**Firefox-Add-ons** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-firefox&type=repositories)
- [GLX Tab Zoom Manager](https://github.com/Dreamdancer100/GLX-Tab-Zoom-Manager) – Firefox-Add-on, das den Zoom je Webadresse merkt
- [GLX Retrieve](https://github.com/Dreamdancer100/GLX-Retrieve) – Firefox-Add-on, das geschlossene Tabs zurückholt
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox-Add-on, das Bilder per Rechtsklick in deine Nextcloud schickt

**Nextcloud-Apps & Helfer** · [Gruppe anzeigen](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-nextcloud&type=repositories)
- [GLX Mail Guard](https://github.com/Dreamdancer100/GLX-Mail-Guard) – Nextcloud-App: eine Sperrliste für alle Mailkonten
- [GLX Photo Manager](https://github.com/Dreamdancer100/GLX-Photo-Manager-Nextcloud-App-) – Nextcloud-App, die Fotosammlungen ordnet und aufräumt
- [GLX Fullscreen Apps](https://github.com/Dreamdancer100/Nextcloud-GLX-Fullscreen-Apps) – Nextcloud-App: Apps im Vollbild nutzen
- [GLX Mail Reload](https://github.com/Dreamdancer100/Nextcloud-GLX-Mail-Reload) – Nextcloud-App, die Nextcloud Mail aktuell hält
- [GLX Radio Nextcloud](https://github.com/Dreamdancer100/Nextcloud-GLX-Radio) – Internetradio in deiner Nextcloud
- [GLX Senden An](https://github.com/Dreamdancer100/GLX-Senden-An) – Firefox-Add-on, das Bilder per Rechtsklick in deine Nextcloud schickt

🔎 [Alle GLX Programme auf GitHub](https://github.com/search?q=user%3ADreamdancer100+topic%3Aglx-tools&type=repositories)
<!-- glx-family:end -->

---

## 📄 Lizenz

Copyright © 2026 GLX Tools – Gordon Lehmann. Alle Rechte vorbehalten.  
Dies ist proprietäre kommerzielle Software. Es wird keine Open-Source-Lizenz gewährt. Dieses Repository enthält nur Release-Downloads und Dokumentation; der Quelltext wird nicht veröffentlicht.

---

<div align="center">Mit ❤️ gemacht von **Dreamdancer100**</div>
