# Jaga DBH fan-elektronica (bevindingen 7 dec 2026)

Reverse-engineering van de originele Jaga fan-aansturing, relevant voor het
AIO-bord (directe fan-aansturing) en voor de diagnose van het incident
hieronder.

## Systeem

- Jaga DBH-set: 1 controller, 24 VDC voeding, **9 fans** (activators).
- Elke fan heeft een **eigen printje**: 3-pins ingang, 2-pins uitgang
  FAN1 (rood/zwart, 2-draads fan — geen tacho- of PWM-draad).
- De controller kent 3 standen (laag/midden/hoog); de BMS-ingang (0-10 V)
  wordt vertaald naar **vaste stappen, niet traploos**.

## Gemeten

| Wat | Waarde |
| --- | --- |
| Voeding | 24 VDC |
| Stand laag | 10 V |
| Stand midden | 12,6 V |
| Stand hoog | 15 V |
| Fans uit | controller schakelt de 24 V volledig af |

Meetpunt van de standen is nog niet bevestigd: stuurpin t.o.v. GND, of
over de fan.

## Fanprint (van foto + markeringen)

- **T3: BCP54** (NPN, 45 V / 1 A, SOT-223) — enige actieve component.
- **D1: STPS2L25U** (ST Schottky, 25 V / 2 A, SMB, Vf max 0,375 V;
  markering "G23", "GP 334" = vermoedelijk productiecode). Geen TVS of
  zener op de print.
- R10-R13, C18-C24: basisweerstanden en filtering/ontkoppeling.
- **Geen IC** — de print kan zelf geen standen kiezen; de intelligentie
  zit in de controller.

## Aannames (niet geverifieerd)

- Pinout ingang: 24 V, GND, analoge stuurspanning.
- BCP54 als **emittervolger**: V_fan ≈ V_stuur − ~0,7 V (alternatief:
  transistor aan de massakant van de fan).
- D1 zit **niet** direct over de 24 V-rail (25 V sperspanning is daarvoor
  te krap); waarschijnlijk antiparallel over de fan als vrijloopdiode,
  alternatief in serie als ompoolbeveiliging.
- Fan is 24 V nominaal en draait bewust op lagere spanning (sticker nog
  niet gecontroleerd).
- Sporen onder het zwarte soldeermasker zijn niet zichtbaar; het schema is
  afgeleid van de componenten, niet nagemeten.

## Relevantie voor het AIO-bord

- De instelbare fan-rail (LM2596-ADJ, ontworpen bereik 9-23 V) dekt de
  gemeten Jaga-standen precies: **presets 10 / 12,6 / 15 V** bootsen
  laag/midden/hoog na.
- "Fans uit" hoort de rail volledig af te schakelen, zoals de Jaga
  controller doet (fan-enable op het AIO-bord).
- De Jaga-fans zijn lineair aangestuurd (emittervolger), dus gevoelig
  voor de werkelijke spanning, niet voor PWM — een gladde DC-rail is de
  juiste keuze, hard 24 V-PWM zou van het originele gedrag afwijken.

## Besluit (7 dec 2026): interne print vervangen, niet repareren

D1 bleek niet stuk. In plaats van verder repareren vervangt het AIO-bord
de hele keten (controller + interne fanprint):

- De interne print bij de fans is een strip van ca. **370×20 mm** met
  SMD JST 2P-connectors voor de fans.
- Nieuwe opzet: **alle fans parallel aan één DC-rail** van het AIO-bord;
  geen aansturing per fan meer. De standen blijven bestaan als
  railspanning-presets (10 / 12,6 / 15 V), gekozen door ESPHome.
- De strip wordt vervangen door een **passieve verdeelprint**: zelfde
  vorm/montage, zelfde JST-footprints, alles parallel, één voedingspaar
  naar de FANS-klem van het AIO-bord.
- **Connector geïdentificeerd** (foto 7 dec, strip "18090063_AUx"):
  JST **PH 2,0 mm, 2-pins, SMT side-entry** (S2B-PH-SM4-stijl).
  JLCPCB: **C54582899** (XY S2B-PH-SM4-TB, Extended, ruime voorraad).
  Op de strip zit per fanpositie ook de BCP54 (T4) + schottky (D3) —
  de "eigen printjes" per fan zijn dus secties van deze ene strip.
- Nog vast te stellen: connectorposities langs de strip + montagegaten
  (maatschets of foto met duimstok over de hele strip), polariteit van
  de fanstekkers (rode draad = welke pin), en hoeveel strips er in de
  unit zitten (9 fans, 4 connectors per strip?).
- Let op bij bestellen: 370 mm is waarschijnlijk langer dan de maximale
  Economic PCBA-maat (±250 mm) — dan wordt het Standard assembly, twee
  gekoppelde deelprints, of zelf de connectors solderen (8 pads).
- Vooraf verifiëren: draaien de fans zelf nog (één fan direct op 15 V),
  en wat is de stroom per fan op 15 V (dimensionering fanrail, §9).

## Incident (7 dec 2026) — alle 9 fans dood

- Tijdens het meten van de fanspanning is vermoedelijk kortsluiting
  gemaakt; sindsdien draait geen van de 9 fans meer.
- Geen zichtbare schade of defecte zekering gevonden.
- 1 minuut spanningsloos: geen effect.

### Diagnosevolgorde

1. Fankabel loskoppelen bij de controller, spanning erop, fans "aan".
2. Op de fanuitgang van de controller meten: 24 V-pin én stuurpin.
3. 24 V meten op de voeding zelf.
4. Spanningsloos D1 in diodestand meten op de print waar het misging, met
   een van de andere 8 prints als referentie (gezond: ca. 0,15-0,3 V in
   één richting, open in de andere; defect: bijna 0 V in beide
   richtingen).

### Interpretatie

| Meting | Conclusie |
| --- | --- |
| Beide spanningen aanwezig op de uitgang **zonder** fans aangesloten | De controller leeft; één fanprint (of de bekabeling) trekt de 24 V- of stuurlijn omlaag. De prints hangen parallel, dus één sluiting legt alle 9 fans plat → prints één voor één (of per helft) terughangen tot de boosdoener gevonden is; begin bij de print waar gemeten werd en check daar D1 (stap 4). |
| Wel 24 V op de voeding, maar niets (of alleen 24 V, geen stuurspanning) op de controlleruitgang | De controller zelf is beschadigd — vermoedelijk de uitgangstrap die de stuurspanning maakt. |
| Geen 24 V op de voeding | Voeding defect (interne zekering/beveiliging); eerst voeding vervangen of testen met een labvoeding. |

Let op bij het meten: dit is precies hoe het misging — gebruik puntige
meetpennen met isolatie en meet bij voorkeur op de schroefklemmen, niet op
SMD-pootjes naast elkaar.
