# Jaga DBH all-in-one controller — PCB-ontwerp (design-document)

Status: **concept v0.1**, nog geen KiCad. Alles wat met "verifiëren" gemarkeerd is,
moet vóór het schema/bestellen gecontroleerd worden (datasheet of JLC-partslibrary).

## 0. Doel en uitgangspunten

Eén print per radiator die vervangt:

| Nu | Nieuw op deze print |
| --- | --- |
| esp32_8ch_motor_shield (1 van 8 kanalen in gebruik, 2× SN74HC595) | 1× TC118S H-brug direct op 2 GPIO's + BEMF/stall-meting (v61-circuit) |
| losse 24→5 V stepdown | XL1509-5.0 buck op de print |
| GP8403 0-10 V DAC + originele Jaga-print (JDPC) | eigen verstelbare fanrail (LM2596-ADJ, 9-23 V) die de 24 V-fans direct voedt |
| Nologo ESP32-C3 SuperMini | Seeed XIAO ESP32-C3 op female headers, externe antenne via U.FL |

Gevolg: de Jaga-print (en zijn eigen watertemperatuurbewaking, rotary-switch, enz.)
vervalt volledig; alle bewaking zit in de ESPHome-firmware (dauwpunt, aanvoer/retour).

Kernkeuzes in één oogopslag:

1. **Fans: variabele DC-spanning (buck met PWM-gestuurde feedback), géén supply-chopping.**
   Stil, betrouwbaar met 2-draads fans, tacho blijft bruikbaar, failsafe uit.
2. **Klep: TC118S + 1N4007-diode in de GND-retour als stroomsensor**, identiek aan het
   v61-shield, zodat de bestaande BEMF-trigger (~0,75 V, 0db, 5×50 ms) blijft werken.
3. **Voeding: 24 V barrel jack → PTC → P-MOSFET ompoolbeveiliging → TVS → twee bucks.**

## 1. Architectuur / blokdiagram

```
                 +24V_RAW          +24V (beschermd)
 J1 barrel ──► F1 PTC ──► Q1 P-FET ──┬──► D2 TVS SMBJ24A ─► GND
 24 V DC        3 A hold   (ompool)  │   C1 100µ/50V, 1µ, 100n
                                     │
            ┌────────────────────────┼─────────────────────────────┐
            ▼                        ▼                             │
   U1 LM2596S-ADJ (3 A)      U2 XL1509-5.0 (2 A)                   │
   L1 33µH, D3 SS54          L2 33µH, D5 SS34                      │
   FB ◄── R4/R5/C8 ◄── FAN_PWM (GPIO20)   │                        │
   ON/OFF ◄── Q2 ◄── FAN_EN (GPIO5)       ▼ +5V                    │
            │                      ┌──────┴───────┬──────────┐     │
            ▼ +VFAN 9…23 V          │              │          │     │
   J2 fans (+, −, TACH)        D6 SS34         U3 TC118S   LED     │
   ├─ TACH ─► GPIO8              ▼             IA◄GPIO6           │
   └─ deler ─► GPIO4 (ADC1)   XIAO 5V pin      IB◄GPIO7           │
                              U4 XIAO ESP32-C3  OA/OB ─► J3 klep   │
                              3V3 uit ─┐        GND ─► D7 (1N4007) ─► GND
                                       │              └─ R11 180Ω ─┬─► GPIO3 (ADC1, BEMF)
                                       │                          C14 10µF
                               R15 4k7 pull-up
                                       └─► 1-wire GPIO2 ─► J4 aanvoer, J5 retour (DS18B20)
                               status-LED GPIO9 (actief laag)
```

## 2. Blokken: schema, componentkeuze en onderbouwing

### 2.1 24 V-ingang en beveiliging

Volgorde: **J1 → F1 → Q1 → (D2, C1) → bucks.**

| Ref | Functie | Keuze | Waarom |
| --- | --- | --- | --- |
| J1 | DC-ingang | barrel jack 5,5×2,1 mm, THT, **≥ 5 A-variant** (DC-005-5A-klasse) | 24 V × ~1,7 A continu; de goedkope 2-3 A-jacks zitten te krap. Pen-diameter (2,1 of 2,5) afstemmen op de bestaande adapter: **verifiëren**. |
| F1 | overstroom | PTC 2920, I_hold 3 A, **V_max ≥ 30 V** | Continu ~1,7 A (§4); PTC's derateren ±25 % bij 50-60 °C in de radiatorkast → 3 A hold ≈ 2,2 A effectief. Veel 1812-PTC's zijn maar 6-16 V: let op V_max. Alternatief als geen 30 V-PTC voorradig: SMD-zekering 5 A slow-blow 2410 (≥ 32 V); de bucks begrenzen downstream zelf al. |
| Q1 | ompoolbeveiliging | AO3401A P-MOSFET (SOT-23, −30 V, −4 A, ~50 mΩ) in de plus-lijn, source naar de load, gate via R1 10 k naar GND, **D1 10 V-zener** gate-source | Basic part. Verlies 1,7² × 0,05 ≈ 0,15 W. V_DS ziet alleen bij ompolen 24 V (< 30 V); bij een surge staat de FET aan en klemt D2 erachter. Zener nodig: V_GS max ±12 V bij 24 V ingang. (Schottky in serie zou ~0,8 W dissiperen.) |
| D2 | surge/ESD | SMBJ24A (600 W, V_WM 24 V, V_BR 26,7 V, V_C 38,9 V) | Ná Q1, zodat ompolen de TVS niet in geleiding trekt. 38,9 V klemspanning < 40 V abs-max van beide bucks (krap: zie §9). |
| C1 | bulk | 100 µF/50 V SMD-elco (10×10,5) + 1 µF/50 V + 100 nF bij elke buck-ingang | Ingangsrimpel LM2596 en kabelinductie adapter. Dezelfde elco wordt overal gebruikt (1 unieke Extended part). |

### 2.2 Buck 24 → 5 V (logica + klepmotor)

- **U2 XL1509-5.0E1** (SOP-8, 4,5-40 V in, 2 A, 150 kHz, vaste 5 V), L2 33 µH (zelfde part als L1),
  D5 SS34, C10 100 µF/50 V elco + C11 22 µF/0805 aan de uitgang, C12 1 µF + C13 100 nF aan de ingang.
- Belasting: XIAO ~100 mA gemiddeld, 350 mA piek (WiFi TX), klepmotor ≤ 200 mA (stall) → < 0,6 A piek;
  2 A-IC geeft ruime thermische marge in een warme kast.
- EN-pin: volgens datasheet laag = aan — **verifiëren** (bij twijfel EN naar GND via 0 Ω, DNP-pull-up ernaast).
- **D6 SS34** tussen +5V en de 5V-pin van de XIAO: voorkomt dat USB-5V (bij flashen) de print/het
  motortje voedt en dat de print terugvoedt in de PC. XIAO krijgt ~4,6 V, ruim genoeg voor zijn 3,3 V-LDO.
- De TC118S hangt direct aan +5V (vóór D6), net als in het oude shield.

Waarom XL1509 en niet TPS54331/MP2338: TPS54331 is 28 V abs-max (te krap met TVS-klemspanning),
XL1509 is 40 V, goedkoop, SOP-8 en ruim leverbaar bij LCSC. Alternatieven met meer marge
(60 V-klasse, bv. LMR16006/TPS54360) zijn duurder/Extended en hier niet nodig.

### 2.3 Fan-aansturing: verstelbare fanrail (gekozen) vs. PWM-chopping

**Gekozen: U1 LM2596S-ADJ (TO-263-5, 3 A, 40 V, 150 kHz) als variabele spanningsbron 9…23 V,
gestuurd door een gefilterd PWM-signaal dat in de feedback-knoop stroom injecteert.**

Onderbouwing:

| Criterium | Low-side chopping (N-FET, 25 kHz) | Verstelbare DC-rail (gekozen) |
| --- | --- | --- |
| Geluid | 2-draads fans hebben een interne driver + condensator; op 25 kHz middelt die het signaal weg (fan reageert pas bij lage duty, niet-lineair) of gaat de commutatie haperen/tikken. Lage PWM (30-100 Hz) regelt wél, maar tikt hoorbaar — slecht in een woonkamer. | Gladde DC, schakelfrequentie 150 kHz zit ín de print. Stil. |
| Betrouwbaarheid fans | Werkt "meestal", niet gegarandeerd per fantype; 18 fans × elk hun eigen gedrag. | Fans krijgen gewoon een lagere spanning, zoals de Jaga-print (0-10 V → fanspanning) waarschijnlijk ook doet. |
| Tacho | Fan-min is geschakeld → tachosignaal onbruikbaar zonder trucs. | Fan-min = echte GND → tacho direct leesbaar. |
| Failsafe | GPIO zweeft bij reset → FET-gate pull-down nodig. | ON/OFF-pin default uit (pull-up); ESP weg = fans uit. |
| Kosten/ruimte | 1 FET + diode + elco, ~5×10 mm. | LM2596 + 33 µH/3 A spoel + SS54 + elco, ~30×25 mm, +~€1,50. |

Mitigatie als chopping toch gewenst is (bv. compacter): N-FET low-side + freewheel-Schottky over
de fanrail + 470 µF elco over de fans, PWM ≤ 100 Hz, of een LC-filter (dat feitelijk weer een buck is).
Dat is in dit ontwerp **niet** opgenomen.

**Schema fanrail**

- U1 VIN aan +24V (C1 + eigen 1 µF/100 nF dicht bij pin 1), SW → L1 33 µH (≥ 3 A I_sat, afgeschermd,
  ~12×12 mm) → +VFAN; D3 **SS54** (40 V/5 A) van SW naar GND; C6 100 µF/50 V elco + 100 nF aan de uitgang.
- Terugkoppeling: R2 = 47 k (+VFAN → FB), R3 = 3,3 k (FB → GND), injectie: GPIO20 → R5 4,7 k →
  knoop met C8 1 µF naar GND (RC-filter, τ = 4,7 ms) → R4 5,1 k → FB. Effectief R_inj = 9,8 k.

  Met V_ref = 1,23 V en V_c = D × 3,3 V (D = duty op de pin):

  ```
  V_FAN = V_ref + R2·(V_ref/R3 + (V_ref − V_c)/R_inj)
        ≈ 24,65 V − 4,80 · V_c   =  24,65 V − 15,83 V · D
  ```

  | D (pin) | V_c | V_FAN | gebruik |
  | --- | --- | --- | --- |
  | 0 | 0 V | 24,6 V → begrensd door dropout ≈ 22,5-23 V | HIGH (vol) |
  | 0,48 | 1,6 V | ≈ 17 V | MEDIUM |
  | 0,80 | 2,64 V | ≈ 12 V | LOW |
  | 1,0 | 3,3 V | ≈ 8,8 V | minimum (fans starten hier mogelijk niet) |

  Rimpel op V_c bij 20 kHz PWM: ~9 mV → ~40 mV op V_FAN, verwaarloosbaar. PWM-frequentie is hier
  dus niet voor de hoorbaarheid maar voor de filtergrootte gekozen (20 kHz, LEDC 11-12 bit).
  Toleranties (V_ref ±2 %, 1 %-weerstanden) → **firmware-kalibratie** via de fanrail-meting (§2.6).
- ON/OFF (pin 5, laag = aan): R6 47 k pull-up naar **+5V** (de pin mag max ~25 V, dus niet naar +24V)
  → buck standaard uit. Q2 AO3400A trekt hem laag; gate via GPIO5, R7 100 k gate-pull-down.
  ESP in reset/boot/crash → GPIO zweeft → Q2 uit → fans uit.
- Uitgang: D4 SMBJ24A over J2 (+/−) tegen spikes uit de fanbedrading bij in-/uitpluggen.
  Per-fan flyback is niet nodig: de fans hangen aan een gladde DC-rail, de inductieve stroom van L1
  loopt via D3.
- Inschakelpiek: 18 fans × 2-3× nominaal ≈ 3-4 A bij aanloop; de LM2596 begrenst zelf (~3,5-4,5 A
  switch-limit) en de elco's vangen de rest. Aan de 24 V-kant blijft de piek daardoor < ~2 A.
- **Tacho (optioneel)**: J2 is 3-polig (+VFAN, GND, TACH). TACH → R10 1 k → GPIO8, R9 10 k pull-up
  naar 3V3, C9 1 nF naar GND. Eén fan-tachodraad volstaat (de rest los laten).

### 2.4 Klep: H-brug + BEMF/stall-detectie

**Keuze TC118S (C88308) i.p.v. DRV8837/AT8236.** Het oude shield werkt met TC118S + diode-in-GND en de
firmware is daarop getuned (`bemf_trigger_initial_value: 0.750` = "boards ≥ v61"). Door het circuit
1-op-1 over te nemen blijft de trigger geldig. DRV8837 (WSON 2×2) heeft één GND-pad en zou op
dezelfde manier gemeten moeten worden, is lastiger te herwerken en voegt niets toe voor een motortje
van tientallen mA (stall < 200 mA). DRV8833 heeft wel aparte sense-pinnen, maar een interne
stroomregeling op 200 mV die met de 0,75 V-trigger botst.

Schema (per datasheet-pinout TC118S **verifiëren**):

- VCC → +5V, C15 100 nF + C16 10 µF/0805 direct bij de VCC-pinnen.
- IA ← GPIO6 via R20 2,2 k, IB ← GPIO7 via R21 2,2 k; R13/R14 100 k pull-down aan de TC118S-zijde
  → bij boot/reset staan beide ingangen laag = standby (motor stroomloos).
  De serieweerstanden beperken de stroom door de ingangs-clampdiodes zodra de chip-GND ~0,7 V
  oplicht (anders lekt motorstroom via de GPIO buiten de sensediode om).
- OA/OB → J3 (klep). C17 10 nF over J3: footprint, **DNP** (alleen plaatsen als borstelruis stoort).
- **Stroomsense**: beide GND-pinnen van de TC118S vormen de knoop `MOT_GND`, die via **D7 (1N4007-type,
  anode aan MOT_GND, kathode aan GND)** naar massa gaat. V_F stijgt met de motorstroom: lopend ≈ 0,6 V,
  stall ≥ 0,75 V. `MOT_GND` → R11 **180 Ω** → GPIO3, C14 **10 µF** van GPIO3 naar GND (τ ≈ 1,8 ms,
  zelfde als v61). Spanning blijft van nature < ~1 V, dus geen extra ADC-clamp nodig.
- R12: 1206-footprint parallel aan D7, **DNP**. Optie: D7 weglaten en R12 = 1 Ω plaatsen voor
  resistieve meting (oude < v60-gedrag, trigger ~0,1 V).
- Motorspanning: 5 V − V_F (~0,7) − brugverlies → ~3,5-4 V, consistent met het oude shield
  (Homematic-actuators zijn ontworpen voor 2×AA = 3 V).

### 2.5 1-wire (DS18B20 aanvoer + retour)

- Bus op GPIO2, R15 4,7 k pull-up naar 3V3 (XIAO 3V3-pin).
- J4 (aanvoer) en J5 (retour): 3-polig pluggable 3,81 mm, pinvolgorde **3V3 – DQ – GND** (op silk).
- C18 100 nF 3V3-GND bij de connectoren. Optioneel (niet opgenomen): ESD-diode op DQ.
- De pull-up maakt GPIO2 (strapping-pin) bij boot hoog: precies wat de strap verlangt (§3).

### 2.6 XIAO ESP32-C3, headers en overig

- U4 XIAO op 2× female header 1×7, 2,54 mm (THT). Rechterzijde: 5V (via D6), GND, 3V3 (uitgang,
  voedt 1-wire/pull-ups).
- USB-C en U.FL aan de printrand, met de USB-C naar buiten (flashen zonder demontage).
- **Fanrail-meting**: +VFAN → R16 100 k → GPIO4 → R17 8,2 k → GND, C19 100 nF. Bij 23 V → 1,75 V;
  bij TVS-klemming 39 V → 2,96 V (veilig). ADC met 12 dB-attenuatie. Dient voor kalibratie van de
  PWM→spanning-curve en storingsdetectie (EN aan maar geen spanning → alarm).
- Status-LED D8 (groen) + R18 1 k van 3V3 naar GPIO9 (actief laag).
- Power-LED D9 (rood) + R19 2,2 k op +5V.
- 4× M3-montagegat (NPTH, 3,2 mm), hoeken.

## 3. GPIO-toewijzing XIAO ESP32-C3

| XIAO | GPIO | Functie | Richting | Onderbouwing |
| --- | --- | --- | --- | --- |
| D0 | GPIO2 | 1-wire DQ | I/O open-drain | Strapping-pin, moet bij boot hoog zijn → de 4,7 k pull-up doet dat. Een ADC-net zou hem via de 10 µF laag trekken; daarom hier géén BEMF. |
| D1 | GPIO3 | BEMF/stall ADC | ADC1_CH3 | ADC1 werkt met WiFi aan; geen strap. |
| D2 | GPIO4 | Fanrail-meting | ADC1_CH4 | ADC1, geen strap. |
| D3 | GPIO5 | FAN_EN (Q2) | out | ADC2 is onbruikbaar met WiFi, maar digitaal prima. 100 k pull-down → uit bij boot. |
| D4 | GPIO6 | Klep IA | out | Geen strap, geen bootactiviteit; 100 k pull-down. |
| D5 | GPIO7 | Klep IB | out | Idem. |
| D6 | GPIO21 | vrij (testpad/expansieheader) | – | UART0 TX: ROM-bootlog toggelt deze pin → niet voor de H-brug of fans. |
| D7 | GPIO20 | FAN_PWM (LEDC, 20 kHz) | out | UART0 RX is bij boot input → geen glitches; ESPHome-logger op C3 gebruikt USB-Serial-JTAG. |
| D8 | GPIO8 | FAN_TACH | in (pull-up 10 k) | Strap: moet hoog zijn voor download-mode → de pull-up borgt dat. Input, dus geen risico. |
| D9 | GPIO9 | Status-LED (actief laag) | out | BOOT-strap + BOOT-knop van de XIAO; de LED naar 3V3 trekt niet laag, dus boot blijft SPI-boot. |
| D10 | GPIO10 | vrij (testpad/expansieheader) | – | Reserve (bv. tweede klep of I2C later). |

Expansieheader J6 (DNP, 1×4 2,54 mm): 3V3, GND, GPIO21, GPIO10.

## 4. Vermogensbudget 24 V-rail en daaruit volgende keuzes

| Verbruiker | Aanname | Op de rail | Aan 24 V-ingang |
| --- | --- | --- | --- |
| 18× AD0924LB-A71GL | 0,08 A per fan bij 24 V (**verifiëren op typeplaatje**) | HIGH ≈ 22,5 V × 1,35 A ≈ 30 W | 30 W / 0,88 ≈ 34 W → **1,43 A** |
| Fans, aanloop | 2-3× nominaal, < 1 s | begrensd door LM2596 (~4 A bij lage V) | piek < ~2 A |
| XIAO (WiFi+BLE) | 100 mA gem., 350 mA piek @ 5 V | 0,5-1,75 W | ≤ 0,09 A |
| Klepmotor | ≤ 200 mA stall, enkele seconden | ≤ 1 W | ≤ 0,05 A |
| Bucks quiescent, LEDs, delers | – | ~0,2 W | ~0,01 A |
| **Totaal continu worst case** | | | **≈ 1,6 A (≈ 38 W)** |
| **Piek (fans starten + klep loopt)** | | | **≈ 2,0 A** |

Gevolgen:

- **Adapter**: ≥ 24 V / 2,5 A (60 W). Gebruikt de bestaande Jaga-adapter al de fans? Dan is die
  gedimensioneerd; type/vermogen **verifiëren**.
- **F1**: PTC I_hold 3 A / I_trip ~5-6 A, V_max ≥ 30 V (derating 50-60 °C → ~2,2 A hold, > 1,6 A).
- **J1**: barrel jack ≥ 5 A rated (marge op contactweerstand/opwarming).
- **Sporen** (1 oz, buitenlaag, ΔT 10 °C): 2 A vraagt ~0,8 mm; ontwerpregel **≥ 2 mm of polygon** voor
  +24V_RAW, +24V, SW-knoop, +VFAN en de GND-retour naar J2. Logica/klep: 0,4-0,6 mm.
- **J2 fans**: 5,08 mm pluggable, 3-polig, ≥ 8 A per pool (ruim > 1,5 A; kabels tot 1,5 mm²).
- **J3 klep/J4/J5**: 3,81 mm pluggable, 2-4 A per pool is ruim voldoende.

## 5. BOM

Legenda: **B** = JLC Basic, **E** = Extended (eenmalig ~$3 laadkosten per uniek part per order),
**THT-JLC** = JLC kan het plaatsen via THT-assembly, **zelf** = Tom soldeert/plaatst zelf.

**Belangrijk:** C-nummers zijn uit het hoofd samengesteld en niet live gecontroleerd. Voor parts met
"zoeken: …" is bewust geen nummer verzonnen. **Controleer elke regel in de JLC-partslibrary
(voorraad, Basic/Extended-status, package) vóór bestellen.**

| Ref | Waarde / part | Package | LCSC | B/E | Plaatsing |
| --- | --- | --- | --- | --- | --- |
| J1 | DC-jack 5,5×2,1 mm, ≥ 5 A (DC-005-5A-klasse) | THT | zoeken: "DC-005 5A" | E | THT-JLC of zelf |
| F1 | PTC 3 A hold, ≥ 30 V | 2920 | zoeken: "2920 PTC 3A 30V" | E | SMD-JLC |
| Q1 | AO3401A P-FET −30 V | SOT-23 | C15127 | B | SMD-JLC |
| D1 | Zener 10 V (BZT52C10) | SOD-123 | zoeken: "BZT52C10" | B/E verifiëren | SMD-JLC |
| D2, D4 | TVS SMBJ24A | SMB | zoeken: "SMBJ24A" | E | SMD-JLC |
| C1, C6, C10 | 100 µF/50 V alu-elco | SMD 10×10,5 | zoeken: "100uF 50V 10x10.5" | E | SMD-JLC |
| C2, C3, C8, C12 | 1 µF/50 V X5R | 0603 | C15849 | B | SMD-JLC |
| C4, C5, C7, C13, C15, C18, C19 | 100 nF/50 V | 0603 | C14663 | B | SMD-JLC |
| U1 | LM2596S-ADJ (3 A, 40 V) | TO-263-5 | zoeken: "LM2596S-ADJ" | E | SMD-JLC |
| L1, L2 | 33 µH, I_sat ≥ 3 A, afgeschermd | SMD ~12×12 | zoeken: "33uH 3A shielded 1265" | E | SMD-JLC |
| D3 | SS54 Schottky 40 V/5 A | SMA/SMC | zoeken: "SS54" | E (of B) | SMD-JLC |
| R2, R6 | 47 kΩ 1 % | 0603 | C25819 | B | SMD-JLC |
| R3 | 3,3 kΩ 1 % | 0603 | C22978 | B | SMD-JLC |
| R4 | 5,1 kΩ 1 % | 0603 | C23186 | B | SMD-JLC |
| R5, R15 | 4,7 kΩ 1 % | 0603 | C23162 | B | SMD-JLC |
| Q2 | AO3400A N-FET | SOT-23 | C20917 | B | SMD-JLC |
| R1, R9 | 10 kΩ | 0603 | C25804 | B | SMD-JLC |
| R7, R13, R14, R16 | 100 kΩ 1 % | 0603 | C25803 | B | SMD-JLC |
| R17 | 8,2 kΩ 1 % | 0603 | zoeken: "8.2k 0603 1%" | B (verwacht) | SMD-JLC |
| R10, R18 | 1 kΩ | 0603 | C21190 | B | SMD-JLC |
| R19 | 2,2 kΩ | 0603 | zoeken: "2.2k 0603" (C4190?) | B | SMD-JLC |
| R20, R21 | 2,2 kΩ | 0603 | idem R19 | B | SMD-JLC |
| C9 | 1 nF | 0603 | zoeken: "1nF 0603 50V" | B | SMD-JLC |
| U2 | XL1509-5.0E1 | SOP-8 | C61063 (verifiëren) | E | SMD-JLC |
| D5, D6 | SS34 | SMA | C8678 | B | SMD-JLC |
| C11 | 22 µF/25 V | 0805 | C45783 | B | SMD-JLC |
| U3 | TC118S | SOP-8 | C88308 | E | SMD-JLC |
| D7 | 1N4007 (M7) sensediode | SMA | C95872 (of v61-part SOD-123FL) | B | SMD-JLC |
| R11 | 180 Ω | 0603 | zoeken: "180R 0603" | B (verwacht) | SMD-JLC |
| C14 | 10 µF/10 V | 0603 | C19702 | B | SMD-JLC |
| C16 | 10 µF/25 V | 0805 | C15850 | B | SMD-JLC |
| C17 | 10 nF | 0603 | zoeken: "10nF 0603" | B | **DNP** |
| R12 | 1 Ω | 1206 | – | – | **DNP** |
| D8 | LED groen | 0603 | C72043 | B | SMD-JLC |
| D9 | LED rood | 0603 | C2286 | B | SMD-JLC |
| J2 | pluggable header 5,08 mm 3P haaks (KF2EDGR-5.08-3P-klasse) | THT | zoeken: "KF2EDGR 5.08 3P" | E | THT-JLC of zelf |
| J3 | pluggable header 3,81 mm 2P haaks (KF2EDGR-3.81-2P-klasse) | THT | zoeken: "KF2EDGR 3.81 2P" | E | THT-JLC of zelf |
| J4, J5 | pluggable header 3,81 mm 3P haaks | THT | zoeken: "KF2EDGR 3.81 3P" | E | THT-JLC of zelf |
| – | bijbehorende stekkers (KF2EDGK) 5,08-3P ×1, 3,81-2P ×1, 3,81-3P ×2 | los | zoeken: "KF2EDGK" | – | los meebestellen (LCSC) |
| H1, H2 | female header 1×7, 2,54 mm | THT | zoeken: "female header 1x7 2.54" | E | zelf (of THT-JLC) |
| U4 | Seeed XIAO ESP32-C3 + U.FL-antenne | module | – | – | zelf |
| J6 | 1×4 pinheader 2,54 mm (expansie) | THT | – | – | **DNP** |

Unieke Extended parts (SMD): F1, D2, C1, U1, L1, D3, U2, U3 (+ D1/R11/R17 als die toch Extended blijken)
≈ 8-11. THT (J1, J2, J3, J4, H1) telt apart onder THT-assembly.

## 6. Bestellen bij JLCPCB

**PCB**: 2 lagen, 1,6 mm FR-4, 1 oz (2 oz alleen als de layout de vermogenssporen niet breed
genoeg krijgt), HASL lead-free of ENIG, 5 stuks, groene soldeermasker.

**PCBA**:

- **Economic PCBA, één zijde (top) SMD** volstaat: alle SMD-parts op de top, niets onder de 0402,
  geen BGA/QFN met fijne pitch (TO-263 en SOP-8 zijn prima).
- **THT**: kies "Add Through-hole assembly" (JLC soldeert J1-J5 en eventueel H1/H2; extra
  setup + kosten per soldeerpunt) **of** soldeer ze zelf — dat zijn ~45 punten per print. Advies:
  connectoren door JLC laten doen (dan is de print "compleet assembled"), **female headers zelf**
  (of ook JLC; ze staan wel in het assortiment).
- XIAO zelf op de headers steken; de stekkers (plugs) in dezelfde order als losse LCSC-parts.
- Basic-part-voorkeur aanhouden; bij een Extended part met slechte voorraad: alternatief zoeken
  vóór het BOM/CPL uploaden (JLC vervangt niets zelf).
- BOM/CPL uit KiCad met de JLC-plugin ("Fabrication Toolkit"); rotaties van SOP-8/TO-263/elco's in de
  JLC-preview controleren.

**Kostenindicatie bij 5 stuks** (indicatief, prijspeil 2025-2026, **verifiëren** in de offerte):

| Post | Indicatie |
| --- | --- |
| PCB 5× ~80×50 mm, 2 laags | $5-10 |
| PCBA setup + stencil (economic) | ~$10 |
| Extended-laadkosten (~9-11 × $3) | ~$30 |
| Componenten (5 sets; LM2596, spoelen, elco's, connectoren domineren) | ~$25-35 |
| THT-assembly (setup + ~45 punten/print) | ~$15-25 |
| Verzending NL + btw/afhandeling | ~$20-35 |
| **Totaal** | **≈ $105-145 (≈ €95-135), dus ~€20-27 per print** |
| Daarbuiten | XIAO ESP32-C3 ~€5-6 p/st (incl. antenne), 24 V-adapter indien nieuw |

Zonder THT-assembly (alles zelf solderen) scheelt dat ~$15-25.

## 7. ESPHome-wijzigingen t.o.v. de huidige packages

### 7.1 Substitutions (`jaga-dbh.yaml`)

Weg: `sn74hc595_*`, `valve_open_sr_pin`, `valve_close_sr_pin`, `i2c_sda_pin`, `i2c_scl_pin`,
`gp8403_address`. Nieuw/gewijzigd:

```yaml
  board: seeed_xiao_esp32c3          # esp32-c3-devkitm-1 werkt ook
  onewire_pin: GPIO2
  adc_bemf_pin: GPIO3                 # was GPIO0
  fan_vsense_pin: GPIO4
  fan_enable_pin: GPIO5
  valve_open_pin: GPIO6               # TC118S IA
  valve_close_pin: GPIO7              # TC118S IB
  fan_pwm_pin: GPIO20
  fan_tach_pin: GPIO8
  status_led_pin: GPIO9
  bemf_trigger_initial_value: "0.750" # ongewijzigd (zelfde v61-sensecircuit)
  # fanrail: V_FAN = fan_v0 - fan_k * duty  (zie hardware-doc §2.3, kalibreren)
  fan_v0: "24.65"
  fan_k: "15.83"
  fan_low_voltage: "12.0"
  fan_medium_voltage: "17.0"
  fan_high_voltage: "24.0"            # >= dropout -> duty 0 = vol
```

### 7.2 `packages/fan.yaml` (vervangt i2c + gp8403)

```yaml
power_supply:
  - id: fan_psu                       # stuurt Q2 -> LM2596 ON/OFF
    pin: ${fan_enable_pin}
    enable_time: 50ms
    keep_on_time: 0s

output:
  - platform: ledc
    id: fan_pwm
    pin: ${fan_pwm_pin}
    frequency: 20000 Hz

  # Speed fan levert 1/3, 2/3, 1; omzetten naar een doelspanning en die
  # naar een duty (hogere duty = lagere fanspanning).
  - platform: template
    id: fan_level
    type: float
    power_supply: fan_psu
    write_action:
      - lambda: |-
          if (state <= 0.0f) { id(fan_pwm).set_level(1.0f); return; }  // laagste V; EN gaat uit
          float v = state < 0.5f ? ${fan_low_voltage}
                  : (state < 0.9f ? ${fan_medium_voltage} : ${fan_high_voltage});
          float duty = (${fan_v0} - v) / ${fan_k};
          id(fan_pwm).set_level(clamp(duty, 0.0f, 1.0f));

fan:
  - platform: speed
    id: radiator_fan
    name: "Ventilator"
    output: fan_level
    speed_count: 3                    # climate.yaml (update_fan) blijft ongewijzigd
    restore_mode: RESTORE_DEFAULT_OFF

sensor:
  - platform: adc
    pin: ${fan_vsense_pin}
    name: "Ventilator spanning"
    attenuation: 12db
    update_interval: 10s
    filters:
      - multiply: 13.195              # (100k + 8,2k) / 8,2k
    entity_category: diagnostic

  - platform: pulse_counter          # alleen als een tachodraad is aangesloten
    pin: { number: ${fan_tach_pin}, mode: INPUT_PULLUP }
    name: "Ventilator toerental"
    unit_of_measurement: rpm
    filters:
      - multiply: 0.5                 # 2 pulsen per omwenteling (verifiëren)
    entity_category: diagnostic
```

Mapping 3 standen → PWM: LOW = 12 V (duty ≈ 0,80), MEDIUM = 17 V (≈ 0,48), HIGH = vol (duty 0).
Optioneel: **kick-start** (eerste 2 s op HIGH bij aanzetten vanuit uit) als fans bij 12 V niet
zelf aanlopen — toe te voegen in de `write_action` met een `globals` "was uit"-vlag.

### 7.3 `packages/valve.yaml`

Het `sn74hc595:`-blok vervalt; de switches worden gewone GPIO's (interlock en `restore_mode` blijven):

```yaml
switch:
  - platform: gpio
    id: valve_open_pin                # TC118S IA
    internal: true
    pin: ${valve_open_pin}
    restore_mode: ALWAYS_OFF
    on_turn_on:
      - switch.turn_off: valve_close_pin
      - delay: 200ms
  - platform: gpio
    id: valve_close_pin               # TC118S IB
    internal: true
    pin: ${valve_close_pin}
    restore_mode: ALWAYS_OFF
    on_turn_on:
      - switch.turn_off: valve_open_pin
      - delay: 200ms
```

BEMF-sensor ongewijzigd behalve de pin (`${adc_bemf_pin}` = GPIO3); `attenuation: 0db`, window 5×50 ms
en trigger 0,75 V blijven. Opnieuw tunen kan nodig zijn (andere diode/temperatuur, §9).

### 7.4 Overig

- `packages/dallas.yaml`: alleen de pin (GPIO2). ESPHome waarschuwt over strapping-pin; dat is hier bedoeld.
- `status_led:` op `${status_led_pin}` met `inverted: true` (vrijgekomen nu I2C weg is).
- README: hardwaretabel, "Aansluiting op de originele Jaga controller" (vervalt) en "Eerste keer
  flashen" (XIAO via USB-C, BOOT-knop op de XIAO) bijwerken.

## 8. Afmetingen en layout-aanwijzingen

**Geschat formaat: ~80 × 50 mm**, 2 lagen; hoogste component elco 10,5 mm / XIAO op headers ~12 mm.

Plaatsing (bovenaanzicht):

```
 ┌───────────────────────────────────────────────────────────── 80 mm ─┐
 │ [J1 jack] F1 Q1 D2 C1 │ U1 LM2596  L1 33µH  D3  C6 │ [J2 FAN 3P]     │
 │                       │  (vermogenszone, polygons)  │                │
 │ U2 XL1509 L2 D5 C10   ├─────────────────────────────┤ [J3 KLEP 2P]   │ 50 mm
 │                       │  U3 TC118S  D7  R11 C14      │ [J4 DS 3P]     │
 │ (USB-C) [U4 XIAO ESP32-C3 op headers] (U.FL)         │ [J5 DS 3P]     │
 └──────────────────────────────────────────────────────────────────────┘
```

- **Alle connectoren op één lange rand** (rechts/onder): kabels netjes de kast in, kap af te nemen
  na lostrekken van de plugs. Barrel jack op de korte rand bij de ingangsbeveiliging.
- **XIAO aan de rand** met USB-C naar buiten en de U.FL bereikbaar; antenne buiten het metalen
  radiatorhuis/rooster plaatsen (WiFi + BLE naar de BTHome-sensor).
- **Buck-lussen klein**: per buck C_in (1 µF/100 nF) – IC – catch-diode – GND in één compacte lus op
  de toplaag; SW-knoop zo klein mogelijk, niet onder de XIAO of langs ADC-sporen.
- **Vermogenspaden** als polygons ≥ 2 mm: J1 → F1 → Q1 → U1 → L1 → J2 en de GND-retour van J2
  rechtstreeks terug naar U1/D3/C6 en C1 — níet door het analoge gebied.
- **Kelvin-routering BEMF**: de knoop `MOT_GND` (TC118S GND-pinnen) gaat met een eigen spoor naar
  D7-anode én apart naar R11; D7-kathode via eigen vias naar het GND-vlak op een rustig punt, ver van de
  bucks. R11/C14 vlak bij de XIAO-pin (GPIO3), C14 met kort GND-via. Geen buck-retourstroom onder dit
  stuk.
- **TC118S** niet op het GND-vlak (zijn GND is `MOT_GND`!): klein eigen eiland, ontkoppeling C15/C16
  naar `MOT_GND`, niet naar het hoofd-GND.
- **Thermiek**: TO-263-tab van U1 op ≥ 4 cm² koper met thermische vias naar het bottom-GND-vlak;
  D3 en L1 ook royaal koper. Elco's niet direct naast U1/L1 (levensduur).
- Doorlopend GND-vlak op de bottomlaag; signalen op de toplaag.
- Silkscreen: pinfuncties bij elke connector (+24V/GND, KLEP, 3V3/DQ/GND, +/−/TACH), polariteit jack,
  versienummer, "AANVOER"/"RETOUR".
- Testpads: +24V, +5V, 3V3, +VFAN, MOT_GND, GPIO21, GPIO10.
- Overweeg conformal coating (light cooling = kans op condens in de kast).

## 9. Open vragen en risico's

1. **Fan-specs AD0924LB-A71GL**: stroom per fan (0,08 A aangenomen), 2- of 3-draads (tacho?) en
   **minimale startspanning** — verifiëren op typeplaatje/meten. Bepaalt LOW-spanning en kick-start.
2. **Fanbedrading van de Jaga**: hoe hangen de 18 fans aan de Jaga-print (kabelboom, connectortype)?
   Mogelijk is de originele connector handiger dan een schroefterminal; J2 eventueel aanpassen.
3. **Adapter**: levert de bestaande 24 V-adapter ≥ 2,5 A, en past de plug (2,1 vs 2,5 mm)?
4. **TC118S-ingangsdrempels bij opgelichte GND** (~0,75 V bij stall): V_IH vs 3,3 V − 0,75 V = 2,55 V,
   en de exacte pinout — datasheet verifiëren. Werkte in het v61-shield, maar daar kwam het signaal
   van een 74HC595 (op welke voeding?). Fallback: R12-shunt i.p.v. D7.
5. **ESP32-C3 ADC 0 dB-bereik**: Espressif noemt ~0-750 mV, de briefing ~0,95 V; trigger 0,75 V ligt
   aan de rand. Werkt nu in de praktijk; zo niet: `attenuation: 2.5db` en trigger hertunen.
6. **Temperatuurcoëfficiënt sensediode** (~−2 mV/°C): in een warme kast (verwarmen ~40-50 °C) zakt V_F
   ~50 mV → trigger mogelijk seizoensafhankelijk bijstellen. Andere diode (M7 vs v61-SOD-123FL) → hertunen.
7. **TVS-klemspanning 38,9 V vs 40 V abs-max** van XL1509/LM2596: krap bij een zware surge. Alternatief:
   60 V-buck-IC's (duurder/Extended) of SMBJ22A (V_C 35,5 V; let op V_WM 22 V < adapterspanning ~24,5 V →
   lekstroom: verifiëren).
8. **LM2596 ON/OFF-pin floating bij uitgevallen 5 V-rail** (pull-up hangt aan +5V): gedrag bij open pin
   checken in de datasheet; eventueel pull-up naar +24V via 100 k + 15 V-zener.
9. **PTC met ≥ 30 V bij 3 A** kan lastig leverbaar zijn bij LCSC → dan SMD-zekering 5 A slow-blow.
10. **Wegvallen Jaga-beveiligingen**: de Jaga-print bewaakte zelf de watertemperatuur (geen koude
    tocht bij verwarmen, geen condens bij koelen). Dat moet nu volledig in firmware (aanvoer-check vóór
    fan aan) — firmware-taak, niet op de print.
11. **Antenne in/bij metalen radiatorkast**: bereik naar WiFi-AP en BTHome-sensor testen.
12. **EMC/veiligheid**: 150 kHz-bucks en 1-2 m fankabels; geen CE-traject voorzien — eigen gebruik.
13. **Kalibratie fanrail**: tolerantie V_ref (±2-4 % bij LM2596-klonen) → `fan_v0`/`fan_k` per print
    uit twee meetpunten (duty 0,2 en 0,8 via de "Ventilator spanning"-sensor) bepalen; eventueel later
    softwarematige regellus.
14. Alle LCSC C-nummers en Basic/Extended-statussen live controleren (zie §5).
