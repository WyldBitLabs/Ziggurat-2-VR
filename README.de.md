# Ziggurat 2 VR

**Inoffizielle OpenXR-Mod für [Ziggurat 2 auf Steam](https://store.steampowered.com/app/1159560/Ziggurat_2/)** · Testversion **0.1.12** · [English](README.md)

Richte deinen Zauberstab auf die Tür und wirf gleichzeitig einen Blick in den Seitengang. Im Dungeon siehst du die Spielwelt in stereoskopischem 3D, zielst mit der rechten Hand und bewegst die linke unabhängig davon. Zeig auf ein Amulett in Reichweite, um es vor dem Aufheben mit deinem eigenen zu vergleichen.

**[Mod herunterladen · Windows x64](https://github.com/lordjuergen/Ziggurat-2-VR/releases/tag/v0.1.12)** &nbsp; · &nbsp; [Installation](#installation) &nbsp; · &nbsp; [Steuerung](#steuerung)

| VR-Einstellungen | Minimap verschieben | Fadenkreuz auswählen |
|:---:|:---:|:---:|
| [![Optionen für Drehung und HUD](vr-menu.png)](vr-menu.png) | [![Minimap auf 150 % vergrößert](hud-layout.png)](hud-layout.png) | [![Vorschau eines Kreises mit X](crosshair.png)](crosshair.png) |

*Die Menüvorschauen stammen aus dem Unity-Testprojekt. Klick auf ein Bild, um es zu vergrößern.*

## Getestete Kombination

- **Spiel** — Steam-Build `21683138` unter Windows 64 Bit mit Direct3D 11.
- **Headset** — Meta Quest 3 mit Touch-Controllern, Virtual Desktop und Virtual Desktop XR (VDXR) als aktiver OpenXR-Laufzeit.

Andere Headsets, Controller und Laufzeiten sind bisher ungetestet. Die Belegung ist für Rechtshänder ausgelegt. Die Mod schätzt die Position von Schultern und Ellbogen aus den Bewegungen von Headset und Controllern. Je nach Waffe können die Ärmel deshalb etwas anders sitzen.

## Installation

1. Schließe das Spiel. Klicke in Steam mit der rechten Maustaste auf **Ziggurat 2** und wähle **Verwalten → Lokale Dateien durchsuchen**.
2. Lade unter [Releases](https://github.com/lordjuergen/Ziggurat-2-VR/releases/tag/v0.1.12) die Datei `Ziggurat2VR-0.1.12-Windows-x64.zip` herunter. Die automatisch erzeugten *Source code*-Archive kannst du überspringen.
3. Öffne in der ZIP den Ordner `Spielordner` und kopiere **seinen Inhalt** in den Spielordner von Steam. Danach sollte `winhttp.dll` direkt neben `Ziggurat2.exe` liegen.
4. Verbinde das Headset, schalte beide Controller ein und starte das Spiel wie gewohnt über Steam. Schau kurz geradeaus, während die Mod die Sicht zentriert.

**Du nutzt schon BepInEx 5 x64?** Sichere zuerst deine Plugins. Ist die vorhandene Version kompatibel, kopiere nur den Ordner `Ziggurat2VR` aus `Spielordner/BepInEx/plugins/` nach `BepInEx/plugins/`.

> **Du siehst anfangs eine Leinwand?** Das ist im Menü und während der Einleitung zum Dungeon normal. Zeige mit dem rechten Controller auf einen Menüpunkt und drücke den rechten Trigger. Sobald beim Laden **Fortsetzen** erscheint, lass den Trigger los und drücke ihn erneut oder drücke **A**. Die Ansicht wechselt automatisch in räumliches 3D, sobald du die Spielfigur steuern kannst.

## Steuerung

**L3** und **R3** bedeuten, dass du den linken bzw. rechten Stick hineindrückst.

| Eingabe | Im Dungeon |
|---|---|
| Linker Stick / L3 | Relativ zur Blickrichtung bewegen / sprinten |
| Rechter Stick links oder rechts | Drehen |
| Rechter Stick hoch oder runter | Waffe wechseln |
| Rechter Trigger / linker Trigger | Hauptangriff / Zweitangriff |
| Rechter Griff | Tür öffnen, Gegenstand aufheben oder mit dem markierten Objekt interagieren |
| A / B | Springen / ausweichen |
| X / Y | Fähigkeit nutzen / Amulett einsetzen |
| Linken Griff kurz drücken | Pausenmenü öffnen, um Einstellungen zu ändern oder das Spiel zu verlassen |
| R3 kurz drücken | Etagenkarte öffnen oder schließen. **B** schließt sie ebenfalls |
| R3 halten | Bis zum Loslassen die vollständige Monitoransicht mit allen Spielanzeigen einblenden |
| L3 + R3 zusammen kurz drücken | Sicht zentrieren |
| L3 + R3 zusammen 1,2 Sekunden halten | VR-Einstellungen öffnen oder schließen |

Alternativ kannst du den **linken Griff** halten und **X** für die Karte oder **Y** für die Pause drücken. Im Menü wählst du mit dem linken Stick eine Zeile und änderst den Wert nach links oder rechts. **A** bestätigt, **B** geht zurück.

Das VR-HUD zeigt für Amulett, Ausweichen, Fähigkeit und Interaktionen die passenden Controller-Tasten an. In Tutorials und in der Monitoransicht können weiterhin Tastaturkürzel stehen.

## Dein HUD und deine VR-Einstellungen

Halte **L3 + R3** zusammen **1,2 Sekunden** gedrückt und lass beide Sticks los. Im Dungeon pausiert dabei das Spiel. Die Mod speichert deine Änderungen automatisch.

- **Minimap verschieben.** Drücke **X** für **HUD anordnen**. Die Minimap ist zuerst ausgewählt. Vergrößere sie mit **+**, zeige in der Vorschau auf die gewünschte neue Mitte und drücke den rechten Trigger. Du kannst 19 HUD-Elemente einzeln verschieben und skalieren (50–200 %) sowie sechs Gruppen ein- und ausblenden. Im Kampf kann das Spiel die Minimap ausblenden.
- **Fadenkreuz anpassen.** Wähle unter **Fadenkreuz** einen Punkt, ein Kreuz, einen Kreis mit X, einen Ring oder einen Kreis mit Punkt. Du kannst Farbe und Größe ändern oder die Anzeige ausschalten. Den **Zielwinkel** stellst du getrennt ein.
- **Drehung einstellen.** Wähle unter **Drehung** zwischen **Snap Turn** mit festen Schritten (5–90°, voreingestellt 30°) und **Stufenlos** (30–360°/s, voreingestellt 120°/s).
- **Menüstil wechseln.** Mit **Y** wechselst du zwischen Graphit, Nachtblau, Waldgrün und Schwarzweiß.

## Häufige Probleme

| Beobachtung | Das kannst du tun |
|---|---|
| Das Spiel erscheint nur auf dem Monitor | Prüfe die aktive OpenXR-Laufzeit, verbinde das Headset und drücke einmal **F9**. |
| Du kannst schon laufen, siehst aber noch die Leinwand | Schließe das Pausenmenü und lass **R3** und **F4** los. |
| Die Sicht ist zu tief oder seitlich versetzt | Schau geradeaus und drücke kurz **L3 + R3** zusammen oder **F8**. |
| Das Bild steht auf dem Kopf | **F2** dreht nur den Inhalt der Menüleinwand um. **F3** dreht das gesamte Bild in der Brille um. |

Gib bei einer Fehlermeldung Spielversion, Mod-Version, Headset und Laufzeit an. Beschreibe kurz, wann der Fehler auftritt, und füge die passenden Zeilen aus `BepInEx/LogOutput.log` bei. Entferne persönliche Dateipfade vor dem Veröffentlichen.

## Am Monitor spielen

**F9** schaltet die VR-Ausgabe ein und aus. Für einen normalen Monitorstart schließe das Spiel nach dem ersten Start und setze in `BepInEx/config/at.local.ziggurat2vr.cfg` unter `[Start]` den Wert `Enabled = false`. Soll die Mod gar nicht mehr geladen werden, verschiebe bei geschlossenem Spiel den Ordner `BepInEx/plugins/Ziggurat2VR` aus dem Plugin-Verzeichnis.

## Mitwirkende und verwendete Werkzeuge

[Ziggurat 2](https://store.steampowered.com/app/1159560/Ziggurat_2/) stammt von Milkstone Studios. Diese Mod ist ein unabhängiges Fanprojekt. Du benötigst eine eigene Kopie des Spiels.

Danke an [King-EJ](https://github.com/King-EJ) für das [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT), an Astien für die OpenXR-Brücke und an die Teams von [BepInEx](https://github.com/BepInEx/BepInEx) und [HarmonyX](https://github.com/BepInEx/HarmonyX). Für die kostenlose, nicht kommerzielle Weitergabe der OpenXR-Brücke gelten Astiens eigene Bedingungen in `OpenXR_bridge_LICENSE.txt` im Plugin-Ordner.
