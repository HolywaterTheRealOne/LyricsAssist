# LyricsAssist

**Texte schreiben, während der Beat läuft.** LyricsAssist ist ein lokales Songbuch für Android-Tablets. Alben, Songliste und Editor stehen auf breiten Bildschirmen nebeneinander. Du kannst mit Touch, Tastatur und Maus arbeiten.

[**Android-App herunterladen**](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/latest) · [Neu in 1.11](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/tag/v1.11) · [Android-Projekt als ZIP](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/download/v1.11/LyricsAssist-1.11-source.zip)

Android 9+ · Deutsch und Englisch · Hell und dunkel · Kein Konto nötig

Ab Version 1.11 startest du bei einer Neuinstallation auf Englisch. Wähle **… → Settings → Language → Deutsch**. Die App merkt sich deine Wahl. Nach jedem Update siehst du die Änderungen einmal beim Öffnen und jederzeit unter **Einstellungen → Was ist neu?**.

## Die erste Strophe

1. Lege einen Song an. Wähle **Beat laden** und öffne deine Audiodatei.
2. Drücke **Strg + Leertaste**, um die Wiedergabe zu starten oder anzuhalten. Setze **A** und **B**, um eine Passage zu wiederholen.
3. Tippe auf **Strophe**, **Hook**, **Bridge** oder **◇**. Die aktuelle Zeit wird zur Sprungmarke. Tippe auf sie, um den Einsatz noch einmal zu hören.
4. Öffne die **Liste neben ◇** und springe anhand der ersten Textzeile zum richtigen Abschnitt. **Alt + ↑** und **Alt + ↓** springen direkt zwischen Abschnitten. Der Beat läuft dabei weiter.
5. Halte den Text gedrückt, um **Autoscroll** zu starten. Beim Schreiben halte die freie Fläche neben einer Zeile gedrückt. Alternativ drücke **F10**. Mit **−** und **+** passt du das Tempo in Schritten von 0,1 Zeilen pro Sekunde an. Doppeltippen auf den laufenden Text erhöht das gespeicherte Tempo um eine Stufe. Halte den Text für doppeltes Tempo gedrückt. Wische zu einer anderen Zeile und lass los, um dort weiterzulesen. Pausierst du den Beat, wartet der Text auf den nächsten Start. Mit **×** kehrst du zur vollständigen Ansicht zurück. Ein Tipp auf eine Zeitangabe startet auch einen pausierten Beat.
6. Über die Uhr findest du frühere Textfassungen. Der Export speichert deinen Text als TXT ohne Zeitangaben.

Organisiere Songs in Alben, EPs und Singles. Gib jedem Song ein Cover und ein eigenes Titelbild. Verschiebe mehrere Einträge gemeinsam in den Papierkorb oder stelle ein Album samt Inhalt wieder her.

## Installieren und aktualisieren

Lade die APK aus der neuesten Veröffentlichung. Die öffentliche Vorgängerversion **LyricalAi 1.4** lässt sich direkt aktualisieren. Ab 1.6 findest du **Einstellungen → Updates** in der App. Android verlangt gegebenenfalls die Freigabe zur Installation aus dieser Quelle. Die automatische Suche prüft ab 1.8 bei jedem Öffnen und ungefähr stündlich, abhängig von Android. Die Suche lässt sich dort auch abschalten. Ab Version 1.9 öffnet LyricsAssist bei einem Update die Android-Bestätigung direkt. Nach einem Hintergrunddownload erscheint sie bei deiner Rückkehr, sobald du die App entsperrt hast und der Editor frei ist.

## Deine Bibliothek

Schreiben und Beat-Wiedergabe funktionieren offline. Für Updates kontaktiert LyricsAssist GitHub über HTTPS. Dabei sind IP-Adresse und App-Version für GitHub sichtbar. Die App überträgt keine Bibliotheksinhalte. Die optionale App-Sperre nutzt die von Android zugelassenen Anmeldemethoden. Sie verschlüsselt die Dateien nicht.

Sichere deine Bibliothek regelmäßig und vor einer Deinstallation. Bewahre die unverschlüsselte JSON-Datei geschützt auf. Sie enthält auch Cover, Zeitmarken, Verlauf und Papierkorb. Beats separat aufbewahren und nach dem Import erneut verknüpfen.

## English

**Write lyrics while listening to a local beat.** Organize songs by album, EP or single. Loop a passage, insert a verse, hook, bridge or unnamed cue and tap its timestamp to jump back. Use the list next to ◇ or Alt + ↑ / ↓ to navigate sections without seeking the beat. Hold the lyrics to start auto-scroll, or press F10. While typing, hold the empty space next to a line. Each song remembers its pace. Use **−** and **+** for fine adjustments. Double-tap scrolling lyrics for a permanent 0.1 lines/s increase, or hold for temporary double speed. Swipe and release to resume at a new line. Active scrolling pauses and resumes with the beat. Keep previous drafts, export plain text and back up your library. The editor works offline, with English and German interfaces.

[Download the latest signed APK](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/latest). New installs start in English. You can switch to German in **Settings → Language**. After an update, you’ll see a short summary once. You can read it again under **Settings → What’s new?**. Open **Settings → Updates** to install future releases or turn off automatic checks. From 1.9, updates open the Android confirmation directly when needed. Update requests to GitHub disclose the IP address and app version. Songs and artwork stay on the device. Backups are unencrypted. Store them privately and keep linked audio files separately.

## Source and verification

Choose the versioned **LyricsAssist-…-source.zip** asset for the complete Android project and build instructions. The release includes a public signing certificate and SHA-256 checksums. GitHub’s automatic archives contain this distribution page.

The Android package remains `de.lyricalai.app` for update compatibility. The original signing certificate still carries the former name.
