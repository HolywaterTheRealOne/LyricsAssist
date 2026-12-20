# LyricsAssist

**Texte schreiben, während der Beat läuft.** LyricsAssist ist ein lokales Songbuch für Android-Tablets. Alben, Songliste und Editor stehen auf breiten Bildschirmen nebeneinander. Du kannst mit Touch, Tastatur und Maus arbeiten.

[**Android-App herunterladen**](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/latest) · [Neu in 1.17](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/tag/v1.17) · [Android-Projekt als ZIP](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/download/v1.17/LyricsAssist-1.17-source.zip)

Android 9+ · Deutsch und Englisch · Hell und dunkel · Kein Konto nötig

Ab Version 1.11 startest du bei einer Neuinstallation auf Englisch. Wähle **… → Settings → Language → Deutsch**. Die App merkt sich deine Wahl. Nach jedem Update siehst du die Änderungen einmal beim Öffnen und jederzeit unter **Einstellungen → Was ist neu?**.

## LyricsAssist 1.17 für Android

- **Wortnotizen.** Wort gedrückt halten, markieren und **Notiz +** wählen. Tippe auf die Unterstreichung zum Lesen. Über das Songmenü erreichst du alle Notizen.
- **Beat-Wellenform.** Der Player zeigt die Lautstärke des Beats und beschriftete Zeitmarken. Bei engen Abständen bleiben einzelne Beschriftungen ausgeblendet.
- **Sprachaufnahmen.** Wähle im geöffneten Song **… → Sprachaufnahmen → Neue Aufnahme**. Das Mikrofon braucht deine Erlaubnis. Beim Verlassen der App endet die Aufnahme. Für Aufnahmen zum Beat empfehlen sich Kopfhörer.
- **Autoscroll 2.0.** Wähle im Songmenü das feste Tempo oder folge dem laufenden Beat zwischen Zeitmarken. Zum Einlernen startet der Beat von vorn. Tippe für jede Textzeile auf den Knopf oder drücke die Leertaste. Die letzte Zeile speichert die Einsätze. Nach Textänderungen bitte neu einlernen.
- **Songstatus und manuelle Reihenfolge** werden mit Windows ab 1.3.0 abgeglichen. Die jeweils jüngste Änderung gewinnt. Aktualisiere beide Apps.

Wortnotizen, Aufnahmen und gelernte Einsätze bleiben lokal. Sie sind nicht in der JSON-Sicherung enthalten. Die Mikrofonfreigabe ist nur für Aufnahmen erforderlich.

### English

Select a word and use **Note +**. Tap the underline to read it. Open the song menu to record local voice takes, set a song status or follow timed sections with **Autoscroll 2.0**. Tap once per line to teach the app your timing. The beat waveform shows timed markers. Status and manual order sync with Windows 1.3.0. Notes, recordings and learned timing stay on this device and are excluded from JSON exports.

## Songs verschieben

Halte einen Song gedrückt und ziehe ihn auf ein Album, eine EP oder eine Single. Ziehe ihn zwischen zwei Songs, um die Reihenfolge zu ändern. Eine Linie zeigt die neue Position. Ist die Albumspalte eingeklappt, ziehe den Song auf **In Album verschieben** über der Liste und wähle das Ziel. Der Albumwechsel wird synchronisiert. Die Reihenfolge wird mit Windows 1.3.0 synchronisiert.

## Platz zum Schreiben

Wähle auf einem breiten Tablet einen Song links im Album, um die mittlere Liste auszublenden. Die Lupe holt sie zurück. Zoome mit zwei Fingern oder mit Strg und Mausrad. Über **+ Tag** kannst du deine Leiste mit eigenen Abschnittsnamen erweitern. Eingefügte Tags gehören zum Song. Die Leiste wird lokal verwaltet.

## WLAN-Abgleich mit Windows

**Mehrere PCs koppeln**  
Wähle in Android **Einstellungen → WLAN-Abgleich mit Windows → Weiteren PC verbinden**. Scanne den Code des neuen PCs, vergleiche den Prüfcode und bestätige auf beiden Seiten. Gib jeder Verbindung einen Namen wie „Studio“ oder „Laptop“. Tippe später auf einen PC, um ihn umzubenennen, sofort abzugleichen oder einzeln zu trennen. Die bisherige Kopplung bleibt erhalten.

Android gleicht die gemeinsame Bibliothek nacheinander mit erreichbaren PCs ab. Dadurch können Änderungen von einem PC über Android auch andere PCs und deren gekoppelte Geräte erreichen. Schließe das Menü, damit der automatische Abgleich weiterläuft. Die Namen der Verbindungen und lokale Beatdateien bleiben auf dem jeweiligen Gerät.

Optional mit [LyricsAssist für Windows](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/latest). Kopple jedes Android-Gerät per eigenem QR-Code. Alle verbundenen Geräte erhalten über den PC die gemeinsame Bibliothek. Vor der ersten Verbindung eine JSON-Sicherung anlegen. Öffne am PC **… → Wi-Fi sync**. Auf dem Android-Gerät findest du **… → WLAN-Abgleich mit Windows → QR-Code scannen**. Vergleiche Adresse und Prüfcode. Bestätige nur auf deinen eigenen Geräten. Der QR-Code gilt drei Minuten für eine Kopplung. Der Kamerazugriff ist freiwillig. Die App wertet die Bilder nur im Scanner auf dem Gerät aus.

Der Abgleich läuft über TLS mit dem im QR-Code festgelegten Zertifikat. Beide Geräte müssen im selben privaten IPv4-Teilnetz erreichbar sein. Für das neue Verhalten auf beiden Geräten Android 1.17 und Windows 1.3.0 verwenden.

Beide Apps können beim Schreiben im selben Song geöffnet bleiben. Der PC darf minimiert sein. Android muss im Vordergrund und entsperrt sein. Änderungen werden zunächst lokal gespeichert. Der WLAN-Abgleich wartet mindestens acht Sekunden nach dem Speichern der letzten Texteingabe. Beim Entfernen von mindestens der Hälfte des Textes auf einmal oder beim Verschieben in den Papierkorb beträgt die Frist 30 Sekunden. Während Autoscroll läuft, in Menüs und bei einer Mehrfachauswahl auf Android kann es länger dauern. Ein laufender Beat darf weiterlaufen.

Unter **Einstellungen → Sicherungen → Automatische Textsicherungen** findest du bis zu fünf frühere nicht leere Texte pro Song und zusätzlich eine Kopie vor der letzten größeren Löschung. Die Vorschau lässt sich als neuer Song wiederherstellen. Die Sicherungen liegen lokal im jeweiligen App-Datenordner. Sie bleiben beim Löschen eines Songs erhalten, bis sie ersetzt oder im Sicherungsmenü einzeln gelöscht werden. Sie enthalten Titel und Text, keine Audiodateien oder Bilder. Die Kopien sind vom WLAN-Abgleich und vom JSON-Export ausgenommen. Ein als neuer Song wiederhergestellter Text wird wie jeder andere Song synchronisiert. Die Kopien ersetzen keine separate Sicherung für Geräteverlust oder Deinstallation.

Alben, Songs, Textfassungen, Bilder, Favoriten und Papierkorb werden in beide Richtungen übertragen. Audiodateien und lokale Dateipfade bleiben auf dem jeweiligen Gerät. Bei gleichzeitigen Textänderungen bleibt die PC-Fassung im Original und die Android-Fassung wird als Kopie mit „(Android)“ angelegt. Bei widersprüchlichen Albumänderungen hat die PC-Fassung Vorrang. Pro Übertragung dürfen höchstens 64 MiB je Richtung anfallen, einschließlich der eingebetteten Bilder. Beim ersten Verbinden wird die ganze Bibliothek übertragen. „Verbindung trennen“ auf beiden Geräten beendet die Kopplung. Bereits übertragene Daten bleiben erhalten.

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

Schreiben und Beat-Wiedergabe funktionieren offline. Für Updates kontaktiert LyricsAssist GitHub über HTTPS. Dabei sind IP-Adresse und App-Version für GitHub sichtbar. Deine Bibliothek wird nicht an GitHub gesendet. Die optionale App-Sperre nutzt die von Android zugelassenen Anmeldemethoden. Sie verschlüsselt die Dateien nicht.

Sichere deine Bibliothek regelmäßig und vor einer Deinstallation. Bewahre die unverschlüsselte JSON-Datei geschützt auf. Sie enthält auch Cover, Zeitmarken, Verlauf und Papierkorb. Beats separat aufbewahren und nach dem Import erneut verknüpfen.

## English

In **Settings → Wi-Fi sync with Windows → Connect another PC**, scan a fresh QR code and choose a local name for each connection. Tap a PC to rename it, sync now or disconnect it. Android syncs with reachable PCs in turn. All paired PCs and their linked devices share the same library. Only pair your own trusted devices.

Hold and drag a song onto an album, EP or single. Drop at the line to reorder songs. Album changes and order sync with Windows 1.3.0.

**Write lyrics while listening to a local beat.** Organize songs by album, EP or single. Loop a passage, insert a verse, hook, bridge or unnamed cue and tap its timestamp to jump back. Use the list next to ◇ or Alt + ↑ / ↓ to navigate sections without seeking the beat. Hold the lyrics to start auto-scroll, or press F10. While typing, hold the empty space next to a line. Each song remembers its pace. Use **−** and **+** for fine adjustments. Double-tap scrolling lyrics for a permanent 0.1 lines/s increase, or hold for temporary double speed. Swipe and release to resume at a new line. Active scrolling pauses and resumes with the beat. Keep previous drafts, export plain text and back up your library. The editor works offline, with English and German interfaces.

[Download the latest signed APK](https://github.com/HolywaterTheRealOne/LyricsAssist/releases/latest). New installs start in English. You can switch to German in **Settings → Language**. After an update, you’ll see a short summary once. You can read it again under **Settings → What’s new?**. Open **Settings → Updates** to install future releases or turn off automatic checks. From 1.9, updates open the Android confirmation directly when needed. Update requests to GitHub disclose the IP address and app version. GitHub does not receive your library. Android 1.17 supports several devices via [LyricsAssist for Windows](https://github.com/HolywaterTheRealOne/LyricsAssist-Windows/releases/latest). Each linked device receives the shared library. Use a separate QR code for each device. Scan the code in Settings and confirm on both devices. The camera reads the QR code locally. Lyrics, history, artwork, favorites and trash sync in both directions while the apps are open and idle on the same local network. Leave the song open. Sync waits eight seconds after saving your last edit and 30 seconds for large cuts or trash moves. Audio stays local and playback can continue. Settings → Backups → Automatic lyric backups keeps five previous lyrics per song and a separate copy before a major deletion. The copies are private to each device, survive song deletion and can be individually deleted or restored as new songs. If you edit a song on both devices, check the separate (Android) copy. Disconnect on both devices to stop sharing. Backups are unencrypted. Store them privately and keep linked audio files separately.

## Source and verification

Choose the versioned **LyricsAssist-…-source.zip** asset for the complete Android project and build instructions. The release includes a public signing certificate and SHA-256 checksums. GitHub’s automatic archives contain this distribution page.

The Android package remains `de.lyricalai.app` for update compatibility. The original signing certificate still carries the former name.
