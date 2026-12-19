# Awesome-O 3000

Umgebauter Creality Ender-3 auf Basis von Marlin `bugfix-2.1.x`.
Die Konfiguration basiert auf dem offiziellen Beispiel
`config/examples/Creality/Ender-3/BigTreeTech SKR 1.4` aus
[MarlinFirmware/Configurations](https://github.com/MarlinFirmware/Configurations).

## Hardware

| Teil | Typ |
|---|---|
| Mainboard | BigTreeTech SKR V1.4 Turbo (LPC1769) |
| Treiber | 4× TMC2209 (UART), E1-Steckplatz bestückt, aber unbenutzt |
| Display | BTT TFT35-E3 V3.0 (Touch über RS232, Marlin-Modus über EXP1/EXP2) |
| Sensoren | keine (kein Probe, kein Filamentsensor) |

## Wichtigste Einstellungen

- **Seriell:** `SERIAL_PORT 0` = TFT-Anschluss (UART0), `SERIAL_PORT_2 -1` = USB, beide 115200 Baud
- **Bauraum:** 235 × 235 × 250 mm
- **Steps/mm:** 80 / 80 / 400 / 93 (Original-Extruder)
- **Richtungen:** X, Y, E invertiert, Z normal
- **Motorströme:** X/Y/Z 580 mA, E 650 mA, StealthChop
- **PID:** Hotend und Bett (Bett-PID aktiv, Startwerte per `M303` autotunen)
- **Leveling:** manuelles Mesh Bed Leveling (3×3) und Bed Tramming über das LCD-Menü
- **EEPROM** aktiv (`M500` zum Speichern)
- **TFT-Features:** Auto-Report von Temperatur, Position und SD-Status, Host-Prompts, Emergency-Parser, `M600`, `M701/M702`, `M73`

## Build und Flashen

```
pio run -e LPC1769
```

`.pio/build/LPC1769/firmware.bin` auf die microSD-Karte des Mainboards kopieren
und den Drucker einschalten. Nach dem Flashen heißt die Datei `FIRMWARE.CUR`.
Danach `M502` und `M500` senden, damit das EEPROM die neuen Standardwerte übernimmt.

`FIRMWARE.CUR` im Repo ist eine Sicherung der alten Firmware vom Januar 2026.

## 1,0-mm-Düse: Dubbegläser im Spiralmodus (PETG)

Seit Dezember 2026 ist der Awesome-O auf eine 1,0-mm-Düse und Pfälzer Dubbegläser
(0,25 l und 0,5 l) im Spiralmodus spezialisiert. Hotend bleibt das Original
Ender-3 (MK8, 40 W) – das begrenzt den Durchsatz auf grob 10–12 mm³/s.

### Was in der Firmware anders ist

| Änderung | Warum |
|---|---|
| `MPCTEMP` statt `PIDTEMP` (Hotend) | MPC rechnet den Wärmeentzug durchs Filament mit ein. Bei 1 mm und ~11 mm³/s sackt die Temperatur mit PID sonst ab. Bett bleibt PID. |
| `MPC_EDIT_MENU`, `MPC_AUTOTUNE_MENU` | MPC-Werte und Autotune direkt am Display |
| `FILAMENT_HEAT_CAPACITY_PERMM 3.6e-3` | Wert für 1,75-mm-PETG (zur Laufzeit mit `M306 H` änderbar) |
| Preheat 3 „PETG“ 235 °C / 75 °C, Lüfter 80 | Standard für die Gläser |
| Hauptmenü „Dubbeglas“ | Düsenwechsel (heiß), PETG vorheizen, Durchsatztest, Home & Mesh |

### Einrichten nach dem Flashen

1. Firmware flashen, dann `M502` und `M500` (EEPROM auf neue Standards).
2. **Düse wechseln:** Menü „Dubbeglas → Duesenwechsel (heiss)“. Der Kopf fährt hoch
   und heizt auf 250 °C. Alte Düse raus, 1,0-mm-Düse rein, **heiß** handfest
   nachziehen (Gabelschlüssel 7 mm, Heizblock mit 20-mm-Schlüssel gegenhalten).
   Für Trinkgläser: Edelstahl-Düse statt Messing.
3. **MPC einmessen:** `M306 T` (oder Display: Konfiguration → Erweitert → Temperatur →
   MPC-Autotune). Dauert einige Minuten, danach `M500`.
4. **Z neu einstellen:** Die neue Düse sitzt anders hoch → Tramming/Mesh neu und
   Erste-Lage-Höhe prüfen (bei 0,5 mm erster Lage verzeiht das viel).
5. **Durchsatztest:** Filament 120 mm über dem Extrudereinlauf markieren, dann
   „Durchsatztest 12mm3/s“. Es werden 100 mm mit 5 mm/s bei 235 °C extrudiert.
   Bleiben ~20 mm bis zur Marke: passt. Deutlich mehr: Extruder rutscht, dann die
   Druckgeschwindigkeit in Cura senken (15 statt 18 mm/s); höher als 240 °C nicht gehen.

### Cura-Profil „Dubbeglas 1.0 PETG“

Basis: Awesome-O-Maschine in Cura, Düsendurchmesser auf **1.0** stellen
(Einstellungen → Drucker → Geräteeinstellungen → Extruder 1), dann diese Werte:

| Einstellung | Wert |
|---|---|
| Schichthöhe / Erste Schicht | 0,5 mm / 0,5 mm |
| Linienbreite (Wand + erste Schicht) | 1,2 mm |
| Wandlinienanzahl | 1 |
| Untere Schichten | 6 (= 3 mm Boden) |
| Obere Schichten / Füllung | 0 / 0 % |
| Muster obere/untere Schichten | Konzentrisch |
| Außenkontur spiralisieren | **an** |
| Spiralisierte Konturen glätten | an |
| Drucktemperatur / erste Schicht | 235 °C / 235 °C (245 °C war zu heiß) |
| Fluss obere/untere Schichten | 90 % (bei 100 % zu viel Material im Boden) |
| Fluss erste Schicht | 95 % |
| Druckbetttemperatur | 75 °C |
| Druckgeschwindigkeit (Wand) | 18 mm/s (≈ 10,8 mm³/s) |
| Geschwindigkeit erste Schicht | 12 mm/s |
| Bewegungsgeschwindigkeit | 120 mm/s |
| Lüfter / erste Schicht | 30 % / 0 % |
| Minimale Schichtdauer | 8 s |
| Einzug | 1,0 mm bei 35 mm/s (nur im Boden relevant) |
| Horizontale Erweiterung erste Schicht | −0,2 mm |
| Haftung | Skirt, 1 Linie |

Faustformel Durchsatz: Geschwindigkeit × 1,2 mm × 0,5 mm = mm³/s. Über ~11 mm³/s
wird das MK8-Hotend unzuverlässig.

### Modelle

Die Glasmodelle (STL) kommen aus `dubbeglas.py` (Fabians Ablage, nicht im Repo).
Wand 1,2 mm und Boden 3 mm sind im Modell eingerechnet: Die Eichrille sitzt dort,
wo genau 0,25 l bzw. 0,5 l drin sind (0,5 l: 131 mm, 0,25 l: 101 mm über dem Tisch).

### Für Trinkgläser beachten

- PETG mit Lebensmittelfreigabe verwenden, Edelstahl-Düse, nichts anderes durch
  die Düse jagen.
- Schichtrillen lassen sich nie ganz sauber halten: von Hand spülen, nur kalte
  Getränke, nicht in die Spülmaschine (PETG wird ab ~70 °C weich).
- Vor dem ersten Gebrauch mit Wasser auf Dichtheit testen.

### Erfahrungen

- 235 °C laufen sauber, 245 °C knistert und verbrennt leicht.
- Bei 100 % Fluss kommt im Boden zu viel Material: Fluss für obere/untere Schichten auf 90 %.
- Knistern kann auch feuchtes PETG sein: Filament 4–6 h bei 65 °C trocknen.
