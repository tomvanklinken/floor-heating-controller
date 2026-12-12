# Jaga DBH controller (ESPHome package)

ESPHome-configuratie voor een [Jaga DBH](https://www.jaga.nl/) radiator
(ventilator-ondersteund, verwarmen + light cooling), als herbruikbaar
**package**: in Home Assistant definieer je per radiator alleen de
substitutions.

Dit is een fork van
[nliaudat/floor-heating-controller](https://github.com/nliaudat/floor-heating-controller),
omgebouwd naar één klepkanaal op de hardware van
[esp32_8ch_motor_shield](https://github.com/nliaudat/esp32_8ch_motor_shield).

## Hardware

| Onderdeel | Functie |
| --- | --- |
| Nologo ESP32-C3 SuperMini | controller (op het motor shield) |
| esp32_8ch_motor_shield, kanaal 1 | proportionele klep (BEMF-eindstopdetectie) |
| GP8403 DAC (I2C, `0x5F`) | 0-10V aansturing Jaga ventilator, kanaal 0 |
| 2x DS18B20 (1-wire, GPIO6) | aanvoer- en retourtemperatuur |
| BTHome thermometer (pvvx firmware) | kamertemperatuur + luchtvochtigheid via BLE |

Standaard I2C-pinnen voor de GP8403: SDA = GPIO8, SCL = GPIO9
(aanpasbaar via de substitutions `i2c_sda_pin` / `i2c_scl_pin`). GPIO8 is
daardoor bezet; er is dus geen status-LED.

## Aansluiting op de originele Jaga controller

De DBH-SET draait in **BMS-modus 0-10 V**; de GP8403 neemt de rol van het
domotica-systeem over. De handleidingen staan in Paperless (correspondent
"Jaga"); het aansluitschema staat in de BMS 0-10V handleiding D03-B op
p. 6 (NL) / p. 27 (EN).

### Pinout connector (6-polig, groene klem op de Jaga print)

Pinnummering op de connector:

```
bovenrij:  1  2  3
onderrij:  4  5  6
```

| Functie             | + pin | − pin | Opmerking                                              |
| ------------------- | ----- | ----- | ------------------------------------------------------ |
| Voeding 24 V DC     | 1     | 4     | alleen bij de 24V-voedingsvariant (230V-adapter: n.v.t.) |
| Stuursignaal 0-10 V | 5     | 2     | GP8403 kanaal 0 → pin 5, GND → pin 2                   |

Pin 3 en 6 worden niet gebruikt. **Let op:** het 0-10V-paar ligt diagonaal
t.o.v. de voeding: + zit ónder (pin 5), − zit bóven (pin 2).

### Instellingen op de Jaga printplaat (JDPC)

De **rotary-switch (roterende dipswitch)** op de print bepaalt de
bedrijfsmodus: de stand komt overeen met het cijfer/de letter in de
DPC-configuratiecode (`DPC.HC5xxx` = stand 5, enz.). De volledige tabel
staat in "Jaga DBH-SET volledige handleiding" in Paperless, hoofdstuk
"3. Overzicht modus":

| Stand | Modus |
| --- | --- |
| `0` | instelstand (o.a. raamcontact aan/uit, zie tabel hieronder) |
| `3` | manueel (bedieningspaneel) |
| `4` | manueel + watertemperatuurbewaking |
| `5` | **0-10V BMS, puur signaalvolgend — deze stand gebruiken wij** |
| `6` | 0-10V BMS + watertemperatuurbewaking (start pas bij Tw < 24 °C resp. > 28 °C; dit is wat de D03-B handleiding beschrijft) |
| `A` | temperatuurmodus (ingebouwde thermostaat) |
| `B` | auto-change-over modus (**fabrieksinstelling**) |
| `E` | 0-5 / 5-10V BMS + watertemperatuurbewaking |

Wij gebruiken stand `5`: onze ESPHome-controller regelt fan én klep zelf
(incl. dauwpuntbewaking), dus de unit moet het 0-10V-signaal blind volgen.
Wil je dat de Jaga-print zelf óók op zijn watersensor bewaakt, kies dan
stand `6`. Knoppen op een eventueel aangesloten bedieningspaneel werken in
BMS-modus als begrenzer van de maximale fansnelheid.

| Instelling | Hoe | Bereik / default |
| --- | --- | --- |
| Max. watertemperatuur **koelen** | `-` vasthouden tot blauwe LED 5× knippert, instellen met `-`/`+`, afsluiten: `-` vasthouden tot blauwe LED 5× knippert | 12-26 °C, default 24 °C |
| Min. watertemperatuur **verwarmen** | `+` vasthouden tot rode LED 5× knippert, instellen met `-`/`+`, afsluiten: `+` vasthouden tot rode LED 5× knippert | 24-38 °C, default 28 °C |
| Raamcontact aan/uit | rotary naar `0` (3 LEDs knipperen), `-` vasthouden tot blauwe (uit) of rode (aan) LED oplicht, rotary terug naar originele stand | — |
| Fabrieksinstellingen | `-` en `+` ingedrukt houden terwijl de spanning erop gaat, loslaten zodra alle LEDs knipperen | — |

Foutcode: snel knipperende blauwe LED = watertemperatuursensor controleren.

### Gedrag van de Jaga unit (van belang voor de regeling)

- De fans draaien proportioneel met het 0-10V-signaal en starten vanaf ±1 V.
- **Alleen in stand `6`** (0-10V mét watertemperatuurbewaking) beslist de
  unit daarnaast zélf of hij draait, op basis van zijn eigen
  watertemperatuursensor (Tw): **koelen alleen als Tw < 24 °C**, **verwarmen
  alleen als Tw > 28 °C** (de instelbare grenzen hierboven). Hij kiest
  koelmodus zodra Tw 2 °C onder de kamertemperatuur ligt, verwarmingsmodus
  zodra Tw er 4 °C boven ligt, en gaat in standby bij < 1 °C verschil.
  In onze stand `5` volgt de unit het signaal blind — draait de fan niet
  terwijl wij wel 0-10 V sturen, controleer dan eerst de rotary-stand.
- Het (optionele) thermo-elektrische ventiel op de Jaga-print opent bij een
  stuursignaal > 1,5 V en sluit bij < 0,5 V — wij sturen onze eigen klep via
  het motor shield, maar dit verklaart het gedrag als er ooit wél een
  ventiel op de Jaga-print hangt.

## Werking

- **Thermostaat** (climate entity) met verwarmen én koelen. De ventilator
  (3 standen, zoals de Jaga DBH) zit als fan mode in de climate card en
  draait alleen bij warmte- of koelvraag: LOW/MEDIUM/HIGH zijn vaste
  standen, **AUTO** (standaard) kiest de stand op basis van het verschil
  t.o.v. het setpoint (MEDIUM vanaf `fan_auto_medium_error` = 1 °C, HIGH
  vanaf `fan_auto_high_error` = 2 °C).
- **Verwarmen**: klep volledig open, ventilator op de gekozen stand.
- **Koelen**: een PID-regelaar moduleert de proportionele klep zodat de
  **retourtemperatuur op dauwpunt + marge** blijft (standaard +0,75 °C,
  instelbaar via de number-entity "Dauwpunt marge"). Het dauwpunt wordt
  berekend uit de BTHome kamertemperatuur en -luchtvochtigheid. Valt het
  dauwpunt weg (BLE-sensor onbereikbaar), dan stopt het koelen automatisch.
- De PID-parameters (Kp/Ki/Kd) zijn live instelbaar via number-entities.

## Gebruik in Home Assistant

Maak in het ESPHome dashboard een nieuw apparaat aan met (zie
[example.yaml](example.yaml)):

```yaml
substitutions:
  kamer: "master-bedroom"                     # -> device heet dbh-master-bedroom
  bthome_mac: "00:00:00:00:00:00"
  api_key: "geheim"                  # openssl rand -base64 32
  dallas_aanvoer: "0x0000000000000000"
  dallas_retour: "0x0000000000000000"

packages:
  jaga_dbh:
    url: https://github.com/tomvanklinken/floor-heating-controller
    ref: main
    files: [jaga-dbh.yaml]
    refresh: 1d
```

Zendt je BTHome-thermometer **versleuteld**, voeg dan de bindkey toe (het
core-component weigert onversleutelde frames zodra er een bindkey staat, dus
laat hem weg bij een onversleutelde thermometer):

```yaml
substitutions:
  bthome_bindkey: "geheim"           # of !secret ..._bindkey

sensor:
  - id: !extend bthome_device
    bindkey: ${bthome_bindkey}
```

WiFi komt uit de `secrets.yaml` van je ESPHome config-map
(`wifi_ssid` / `wifi_password`). Als wifi niet lukt start een fallback
hotspot `dbh-<kamer>` (wachtwoord: `jaga-fallback`, aanpasbaar via de
substitution `fallback_ap_password`).

Alle overige defaults (doeltemperaturen, PID-parameters, pinnen, BEMF-trigger,
enz.) staan in [jaga-dbh.yaml](jaga-dbh.yaml) en kun je per apparaat overriden
in de `substitutions`.

### Kalibratie

De klepkalibratie draait alleen handmatig: druk eenmalig bij installatie
(gemonteerd op de radiator) op de button **"Klep kalibreren"**. De positie
blijft bewaard over reboots en hersynchroniseert bovendien vanzelf via de
BEMF-eindstop bij elke volledige open/dicht-beweging. Tip: druk na het
kalibreren op **"Herstart"**, dan wordt de positie direct naar flash
geschreven (anders gebeurt dat op zijn laatst na een uur).

### Dallas-adressen vinden

Druk op de button **"Zoek 1-wire adressen"** en kijk in de logs, of laat
`dallas_aanvoer`/`dallas_retour` op de placeholder staan bij de eerste flash.

## Structuur

```
jaga-dbh.yaml            # hoofd-package: defaults + includes
packages/
  core.yaml              # board (ESP32-C3), api, ota, logger
  wifi.yaml              # wifi + fallback AP + captive portal
  time.yaml              # sntp + wekelijkse onderhouds-reboot
  diagnostics.yaml       # wifi-signaal, uptime, herstart-button
  bthome.yaml            # BLE tracker, bthome_mithermometer, dauwpunt
  dallas.yaml            # 1-wire aanvoer/retour sensoren
  fan.yaml               # GP8403 DAC + fan (3 standen)
  valve.yaml             # sn74hc595, BEMF, cover, PID-output, kalibratie
  climate.yaml           # thermostaat + koel-PID + regel-scripts
example.yaml             # HA-config met remote package (dit gebruik je)
example-local.yaml       # zelfde, maar met lokale includes (ontwikkeling)
```

## Lokaal ontwikkelen / testen

```bash
pip install --upgrade esphome
esphome config example-local.yaml    # valideren
esphome compile example-local.yaml   # compileren
esphome run example-local.yaml       # flashen
```

Eerste keer flashen: ESP32 los van het shield via USB, boot-knop 2-3 s
ingedrukt houden voordat de seriële verbinding start. Daarna gaat alles via
OTA.
