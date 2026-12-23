# Anwesenheit (Android und iOS)

## Android ohne eigenen Rechner-Aufbau (GitHub)
1. Privates GitHub-Repository anlegen und den Inhalt dieses Ordners hochladen
   (inklusive des versteckten Ordners `.github`).
2. Reiter **Actions** → "Android APK" abwarten.
3. Unter "Artifacts" `anwesenheit-apk` laden, die APK aufs Handy kopieren und installieren
   ("Unbekannte Apps" erlauben).

Das ist eine Debug-APK. Jeder GitHub-Build hat eine neue Signatur: Für ein Update muss die App
deinstalliert werden, **dabei gehen die gespeicherten Daten verloren**. Für den Dauerbetrieb eine
signierte Release-Version mit eigenem Schlüssel bauen (Android Studio: Build → Generate Signed APK).

## Android lokal (Node 22+, Android Studio)
    npm install
    npx cap add android
    npx cap sync android
    npx cap open android

## iPhone (nur auf einem Mac mit Xcode 26+)
    npm install
    npx cap add ios
    npx cap sync ios
    npx cap open ios
In Xcode unter "Signing & Capabilities" das Apple-Team wählen. Mit kostenloser Apple-ID läuft die
App nur 7 Tage; dauerhaft bzw. für mehrere Geräte ist das Apple Developer Program nötig (99 USD/Jahr).

## Bedienung
1. Einstellungen: E-Mail-Adresse speichern, Personalliste (ODS) einlesen.
2. Neuer Einsatz / Dienstabend → Anwesende antippen → "Speichern und senden".
3. Die Mail-App öffnet sich mit Empfänger und beiden Anhängen → dort auf Senden tippen.

Auf dem iPhone muss dafür die Apple-Mail-App mit einem Konto eingerichtet sein.

## Regeln
- ODS: erstes Blatt, Spalten Personalnummer, Name, Vorname, Atemschutztauglichkeit.
  Nur "Ja" (Groß-/Kleinschreibung egal) bedeutet tauglich. Kopfzeile ist erlaubt, wenn sie mit
  "Personal..." beginnt. Führende Nullen: Spalte als Text formatieren.
- Atemschutz ist nur bei tauglichen Personen wählbar.
- Änderbar bis 72 Stunden nach dem ersten Speichern (Geräteuhr).
- Daten liegen nur auf diesem Gerät; Deinstallieren löscht sie.
