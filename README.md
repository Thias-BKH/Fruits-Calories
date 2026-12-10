# Fruits & Calories

Prototype til genkendelse af **æble og banan** og registrering af kalorier efter
brugerens bekræftelse. Den rigtige Edge Impulse-model kan nu testes med eget
kamera eller fotos på **localhost uden tilsluttet ESP32 eller skærm**.

Prototypens hardware er ét **ESP32-WROOM-32-kort**, en **128 × 160-skærm uden touch**
og **én sidebetjening med swipe op/ned og kort tryk**. Det nye design og
betjeningsflow er implementeret i den fælles kode til localhost og ESP32.

## Aktuel status

Opdateret 10. december 2026.

| Del | Status |
| --- | --- |
| Foto og kamera på localhost | Implementeret. Kameraet kan åbnes, og egne fotos kan vælges. |
| Billedgenkendelse på computeren | Den medfølgende RGB-model 1.0.8 kører lokalt. Både æble og banan er afprøvet med egne kamerabilleder. |
| Afvis / Accepter | Implementeret. En scanning er et forslag, indtil den accepteres. |
| Skærmdesign | Afprøvet på den fysiske skærm; layoutet virker og ser korrekt ud. Procenterne over og under den valgte lysstyrke er gjort lysere. |
| Navigation | Swipe op vælger Accepter/Nulstil; swipe ned vælger Afvis/Fortryd. Pilene følger retningen. Ét tryk på Gem gemmer mål eller lysstyrke. |
| Evaluering af modellen | Offline og live evaluering gennemført, se [Evaluering](#evaluering). Int8-modellen rammer 86,6 % på testsættet og 70 % (21 ud af 30) i live test. |
| Samlet ESP32-firmware | Kompileret med designet og modellen til ESP32-WROOM-32. Den live test af fotooverførsel og modelkørsel blev kørt på et ESP32-S3-kort (M5Stack AtomS3 Lite). Den færdige vedhæng-enhed med kameramodul er ikke samlet eller evalueret endnu. |

## Test med dit eget kamera eller foto på localhost

### Start previewet

Fra repositoryets rodmappe:

```sh
cd KalorieApp
python3 preview/server.py
```

Åbn **http://127.0.0.1:8000** i Safari eller Chrome. Lad terminalen køre, mens du
tester; stop serveren med **Ctrl+C**. Previewet kræver **Python 3** og en
**C++17-compiler** (`clang++`, `g++` eller `c++`), men ingen ekstra Python-pakker
eller installation af Arduino-biblioteker.

Første opstart bygger den medfølgende **Edge Impulse RGB-model 1.0.8** fra
`models/`-zippen. Vent på **Modellen er klar**; første bygning kan tage et par minutter.
Senere opstarter genbruger den lokale cache i `.preview-cache/`, som Git ignorerer.

Hvis port 8000 er optaget:

```sh
python3 preview/server.py --port 8001
```

Åbn derefter **http://127.0.0.1:8001**. Brug Python-serveren til previewet;
Live Server alene kan ikke køre C++-modellen.

### Scan og bekræft

1. Under **Scan en rigtig frugt** vælger du enten:
   - **Åbn kamera → tillad kameraadgang → Tag billede og scan**, eller
   - et eksisterende foto og derefter **Scan foto**.
2. Hold ét æble eller én banan midt i billedet. Det kvadratiske udsnit beskæres
   og skaleres til **96 × 96 RGB-pixels** og behandles af modellen på computeren.
3. Kontrollér **frugttype, beregnede kcal og standardportion i gram** på den
   virtuelle skærm. **Vis modellens vurdering** viser scores for alle tre klasser.
4. **Afvis er valgt fra start.** Brug **↑** eller knappen **Swipe op** for at markere
   **Accepter**, og bekræft med **Enter** eller **Tryk**.
5. Først ved accept opdateres dagens kalorier, ugens total og ringen.

**Enter/Tryk direkte efter scanningen afviser** standardvalget. Et ventende forslag skal afsluttes, før et nyt billede kan scannes.
Baggrund, ukendte klasser og resultater under 60 % giver intet registrerbart forslag.

Kameraet lukkes med **Luk kamera**. Fotos behandles i hukommelsen og gemmes ikke
af serveren eller sendes til en skytjeneste. Kalorier og indstillinger i localhost-testen
er testdata i hukommelsen og overføres ikke til ESP32. En genstart af serveren
eller knappen **Genstart med startværdier** nulstiller testdata.

Knapperne under **Simulerede testdata** leverer faste testresultater til layouttests.
**Foto- og kamerafunktionen kører den rigtige model.**
Se [PREVIEW.md](KalorieApp/PREVIEW.md) for hot reload og fejlfinding.

## Design og betjening

![Det implementerede design, tegnet af appens C++-kode](docs/final-design.png)

Skærmen har **ikke touch**. De viste knapper angiver handlinger, som vælges med
sidebetjeningen. Pile og den grønne prik ved højre kant viser swipe/tryk;
en nedtonet pil betyder, at den retning ikke ændrer valget.

| Side | Swipe op/ned | Kort tryk |
| --- | --- | --- |
| Forside | Åbn indstillinger | Åbn indstillinger |
| Indstillinger | Flyt mellem rækker og Tilbage | Åbn markeret punkt |
| Ugentligt mål | Ændr med 100 kcal | Gem med ét tryk |
| Lysstyrke | Ændr med 5 procentpoint | Gem med ét tryk |
| Bekræft måltid | Op: Accepter · Ned: Afvis | Udfør det markerede valg |
| Nulstil data | Op: Nulstil · Ned: Fortryd | Udfør det markerede valg |
| Ingen frugt / usikker genkendelse | Ingen ændring | Prøv igen: tilbage, klar til et nyt billede |

Betjeningen bruger kun swipe og kort tryk. Menuen har en Tilbage-række nederst.
I browseren bruges **↑ / ↓ / Enter** eller de tilsvarende testknapper.
Der er ingen berøringsstyring på den virtuelle skærm.

Forsiden viser **spiste kalorier i dag / dagsmål** med teksten **kcal indtaget**.
Tallet og ringen starter på 0 og stiger efter Accepter. Ved dagsmålet er ringen
fuld; tallet kan fortsætte over målet. Ugens tal viser spiste kalorier i forhold til ugemålet.
Dagsmålet beregnes som ugemålet delt med syv. Startværdier er **14.000 kcal pr. uge,
0 kcal registreret og 75 % lysstyrke**; eksisterende gemte data på ESP32 bevares.
Billedoversigten ovenfor bruger 1.000 registrerede kcal for at vise en delvist fyldt ring.

Menupunktet **Registrer kalorier** åbner ugemålet, som i designreferencen.
**Afvis** og **Fortryd** er sikre standardvalg. Et nyt billede registrerer aldrig
kalorier automatisk. Prøv igen genbruger heller ikke det forrige billede automatisk.

På lysstyrkesiden vises det valgte procenttal i hvidt og naboværdierne, fx
**80 % og 70 % omkring 75 %**, i en lysere gråtone. Naboværdiernes farve er
`AppConfig::rgb(100, 100, 100)` i [app_visning.h](KalorieApp/app_visning.h).
Gem ændringer for at opdatere localhost-previewet; upload koden igen for at
opdatere den fysiske skærm.

## ESP32-version og byggeopsætning

ESP32-programmet samler skærm, billedmodtagelse via Wi-Fi, Edge Impulse og
bekræftelsesflowet. Appen modtager swipe op/ned og kort tryk
fra sidebetjeningen. Sensordriveren læser fem kapacitive felter på **GPIO 32, 33, 4, 14 og 13**
(GPIO 27 er skærmens CS-ben). Der genkendes to bevægelser, swipe op/ned og kort
tryk. Følsomheden skal verificeres mod jeres fysiske sidebetjening. Det er
separate sensorfelter, ikke berøring på skærmen. Events sendes fra sensoropgaven
til appen via en FreeRTOS-kø, mens den serielle port bruges til test.

Den samlede version er kompileret med følgende opsætning:

1. **esp32 by Espressif Systems 3.3.12** samt **Adafruit GFX**,
   **Adafruit ST7735 and ST7789** og **Adafruit BusIO**.
2. Installer **[RGB-model 1.0.8](models/ei-image-classification-(fruits)-arduino-1.0.8-impulse-3.zip)**
   via **Sketch → Include Library → Add .ZIP Library…** i Arduino IDE.
   Den gamle modelzip i repositoryets rod bruges ikke af det samlede program.
3. Åbn **[KalorieApp/KalorieApp.ino](KalorieApp/KalorieApp.ino)**, og behold alle
   `.h`-filer i mappen.
4. Vælg **ESP32 Dev Module**, **Flash Size: 4MB (32Mb)** og
   **Partition Scheme: Huge APP (3MB No OTA/1MB SPIFFS)** til et kort med 4 MB flash.
   Standardens 1,3 MB programpartition er for lille til modellen og Wi-Fi sammen med appen.
5. Kompilér med **Verify**, og upload til kortet. Skærmdesignet er allerede
   afprøvet fysisk; upload igen efter ændringer af pile, farver eller betjening.

Telefonen sender billeder til ESP32 via netværket
**FruitClassifier**, kode **fruit1234**, og siden **http://192.168.4.1**.
Siden beskærer det centrale kvadrat og skalerer til 96 × 96 RGB. Modellen kører
på ESP32, og resultatet bekræftes på enhedens skærm med sidebetjeningen. Det
lokale Wi-Fi kræver ikke internet.

**Bemærk.** `KalorieApp.ino` kan kun kompileres til et klassisk ESP32-kort
(ESP32-WROOM-32). Den live test i [Evaluering](#evaluering) blev kørt på et
ESP32-S3 (M5Stack AtomS3 Lite) med samme RGB-model.

[LAES_MIG.md](KalorieApp/LAES_MIG.md) beskriver ledninger, sensordriver og
betjeningsflowet på kortet.

## Standardportioner

| Modelklasse | Standardportion, spiselig del | kcal pr. 100 g | Beregnede kcal |
| --- | ---: | ---: | ---: |
| Æble | 150 g | 46 | 69 |
| Banan | 120 g | 88 | 106 |

Portionsstørrelserne er **faste prototypevalg** og bliver ikke målt af kameraet.
Bananvægten er uden skræl; æblevægten er den del, der spises. Kcal afrundes til hele tal.
Værdier og portionsstørrelser kan ændres i
[frugt_kalorier.h](KalorieApp/frugt_kalorier.h).
Energikilder: Mattilsynets Matvaretabellen for
[æble](https://www.matvaretabellen.no/eple-uspesifisert-ra/) og
[banan](https://www.matvaretabellen.no/en/banana-raw/), tilgået 17. november 2026.

## Evaluering

Modellen er trænet i Edge Impulse (projekt 1143951, deploy-version 8) som en
MobileNetV1 med width 0,1 på 96 × 96 RGB-billeder og tre klasser (Baggrund,
Banan, Æble). Sikkerhedsgrænsen er 60 %.

**Træningsdata.** Datasættet består af 827 billeder fra ECUSTFD, Fruits-360,
Roboflow og DataCluster Labs. 615 billeder bruges til træning og 164 til test.
48 billeder er deaktiveret.

**Offline evaluering på testsættet (164 billeder).**

| Model | Korrekte | Nøjagtighed |
| --- | ---: | ---: |
| Int8 (den der kører på enheden) | 142 / 164 | 86,6 % |
| Float32 | 151 / 164 | 92,1 % |

**Live test på ESP32-S3.** Testen brugte int8-RGB-modellen på et M5Stack
AtomS3 Lite. En telefon sendte 96 × 96 RGB-billeder over det lokale Wi-Fi.
21 ud af 30 billeder blev genkendt korrekt (70 %), dvs. rigtig label med
mindst 60 % konfidens. 8 billeder blev forkert klassificeret, og alle 8 blev
forudsagt som æble. 1 billede var usikkert (en banan med rigtig label, men kun
49,6 % konfidens). Grænsen afviste altså ingen af de forkerte forudsigelser. Én klassifikation tog ca. 4,7 sekunder. Efter modelkørsel var der
201.580 bytes fri heap, og den største ledige blok var 155.636 bytes.

**Afgrænsning.** Evalueringen dækker kun modellen. Den samlede vedhængsenhed
med kameramodul og brugerbetjening er ikke evalueret, og brugervenlighed er
ikke testet med brugere endnu.

## Kode og model

| Mappe / fil | Rolle |
| --- | --- |
| `KalorieApp/KalorieApp.ino` | ESP32-program med skærm, swipe/tryk-input, Wi-Fi, model og bekræftelse |
| `KalorieApp/preview/` | Localhost-server, kamera/foto, lokal modelkørsel og virtuel skærm |
| `KalorieApp/preview/native_classifier.py` | Bygger og kører modelbiblioteket på computeren |
| `KalorieApp/frugt_scanner.h` | ESP32-billedmodtagelse og kald til Edge Impulse |
| `KalorieApp/frugt_kalorier.h` | Klasser, portioner, energi og sikkerhedsgrænse |
| `KalorieApp/app_model.h` | Midlertidigt forslag og registrering efter accept |
| `KalorieApp/telefon_side.h` | Telefonens foto- og scanningsside til ESP32 |
| `models/` | RGB-model 1.0.8 fra branch `Classifier-with-RGB` |
| `Edge_impulse_WIP/` | Tidligere selvstændig prototype, bevaret som reference |
| `tests/` | Tests af navigation, bekræftelse, RGB-data, rendering, hot reload og rigtig lokal inferens |

På ESP32 bruger billedet midlertidigt skærmbufferens 40 KB; der tegnes ikke samtidigt.
Animationsbufferen allokeres kun under sideskift og frigives før scanning.
Den eksisterende slider-sampling fortsætter, men skærm/navigation venter under
upload og inferens. Events fra ventetiden kasseres, før bekræftelsessiden betjenes.

## Verifikation og næste trin

Softwareflowet og RGB-bufferen er testet med address/undefined-sanitizer.
Previewets hot reload, rigtig lokal modelkørsel og foto → Banan → Accepter er afprøvet.
Kameragenkendelse af både æble og banan er desuden afprøvet med egne billeder.
ESP32-programmet er kompileret med Arduino-ESP32 3.3.12 og Huge APP.

Det nye layout er visuelt kontrolleret med appens faktiske RGB565-rendering.
Navigation, direkte Gem, annullering og nulstilling er testet med sanitizer.
**Skærmdesignet er desuden afprøvet på den fysiske skærm og vurderet til at virke
og se korrekt ud.** Dette blev bekræftet 8. december 2026.

Modelkørsel og fri hukommelse er målt i live testen på ESP32-S3
(se [Evaluering](#evaluering)). Næste trin er at dokumentere en samlet test på
ESP32-WROOM-32 af
**foto → genkendelse → Afvis/Accepter → korrekt registrering efter genstart**
og at evaluere den samlede enhed med kameramodul og brugere. Knapbetjening under
Wi-Fi og gentagne fotos skal kontrolleres på udstyret. Serial Monitor (115200 baud) viser modelresultater, fejlkoder,
fri heap og største ledige hukommelsesblok. En modelfejl giver ingen registrering.
Dato og automatisk dag-/ugeskift er fortsat ikke tilkoblet.

Kør softwaretests som beskrevet i [tests/README.md](tests/README.md).
`KalorieApp/KONTROL.txt` er historiske testresultater fra versionen før integrationen.
