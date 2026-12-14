# ESP LED-matrix klok (esp-leddisplay-tt)

Een ESPHome-config voor een LED-matrix van 29x5 WS2812-leds op een ESP32-S3. Het display is een rode klok die automatisch wisselt naar deurmeldingen met animaties, een thermometer met de buitentemperatuur en in de decembermaand een kerstboom met sneeuw. Alles wordt aangestuurd via Home Assistant.

![Voorbeeld van het display](docs/display-preview.gif)

> **Let op:** de GIF is een simulatie en geen foto van het echte display. De letters zijn getekend in een eigen 3x5-pixelfont (dus iets anders dan `cg-pixel-4x5.ttf`), de ledgloed is een benadering en de tijden zijn ingekort zodat alle schermen snel te zien zijn. De tijd en temperaturen zijn voorbeeldwaarden.

## Inhoud

- [Wat doet het display?](#wat-doet-het-display)
- [Benodigdheden](#benodigdheden)
- [Bedrading](#bedrading)
- [Home Assistant-entiteiten](#home-assistant-entiteiten)
- [Installatie](#installatie)
- [Aanpassen](#aanpassen)
- [Entiteiten in Home Assistant](#entiteiten-in-home-assistant)
- [Problemen oplossen](#problemen-oplossen)

## Wat doet het display?

Het display kiest elke 50 ms wat er getoond wordt. Bovenaan staat de hoogste prioriteit.

| Prioriteit | Scherm | Wanneer | Weergave |
|---|---|---|---|
| 1 | **Deurbel** | `input_boolean.deurbel_1min` staat aan | Zwaaiende bel met geluidsgolven, knipperend rood en geel, plus de tekst "Bel" |
| 2 | **Voordeur open** | Voordeursensor staat open | Deurkozijn waarin de deur open- en dichtzwaait, plus de tekst "Voor" |
| 3 | **Garagedeur open** | Garagedeursensor staat open | Kantelpoort die omhoog rolt, afgewisseld (2,5 s) met de tekst "Garage" |
| 4 | **Kerstboom** | 1 december t/m 6 januari, op elke 5e minuut (xx:00, xx:05, ...), seconde 30 t/m 39 | Boom met knipperende lampjes en vallende sneeuw |
| 5 | **Buitentemperatuur** | Elke minuut, seconde 50 t/m 54 | Thermometer die zich vult met de temperatuur, plus het getal |
| 6 | **Klok** | Altijd, als niets anders aan de beurt is | Rode klok `UU:MM` met een knipperende dubbele punt |

Verder:

- **Nachtstand:** van 23:00 tot 07:00 gaat alles naar 25% helderheid.
- **Thermometer:** de buis loopt van -5 °C (leeg) tot 25 °C (vol) in vijf standen. De kleur volgt de temperatuur:

  | Temperatuur | Kleur |
  |---|---|
  | onder 5 °C | blauw |
  | 5 t/m 14,9 °C | cyaan |
  | 15 t/m 23,9 °C | groen |
  | 24 °C en hoger | oranje |

- **Tijd niet gesynchroniseerd:** zolang Home Assistant de tijd nog niet heeft doorgegeven toont het display `...`.

## Benodigdheden

- ESP32-S3 board (getest met een **DFRobot FireBeetle 2 ESP32-S3**)
- 145 WS2812-leds in een 29x5-matrix, in serpentine-volgorde (zie [Bedrading](#bedrading))
- AHT20-temperatuur- en vochtsensor (I²C)
- Een 5 V-voeding die genoeg stroom levert voor de leds
- [ESPHome](https://esphome.io) (gebouwd met 2026.11) en [Home Assistant](https://www.home-assistant.io)
- Het lettertype `cg-pixel-4x5.ttf` (zie [Installatie](#installatie))

## Bedrading

| Onderdeel | Pin |
|---|---|
| Ledstrip, data | `GPIO42` |
| AHT20, SDA | `GPIO6` |
| AHT20, SCL | `GPIO7` |

De matrix is 29 kolommen breed en 5 rijen hoog (145 leds). De leds lopen in een slingerpatroon: kolom 0 loopt van boven naar beneden, kolom 1 van onder naar boven, enzovoort. Dat wordt in de config opgelost met de `pixel_mapper`:

```yaml
pixel_mapper: |-
  if (x % 2 == 0) {
    return (x * 5) + y;
  }
  return (x * 5) + (4 - y);
```

Bij een andere bedrading (bijvoorbeeld rij voor rij) moet je deze mapper aanpassen.

## Home Assistant-entiteiten

De config verwacht deze entiteiten. Pas ze aan naar de jouwe in `esp-leddisplay-tt.yaml`.

| Doel | Entiteit in de config |
|---|---|
| Voordeur open (contactsensor) | `binary_sensor.voordeur_aqara_contact` |
| Garagedeur open (contactsensor) | `binary_sensor.garage_garagedeur_aqara_contact` |
| Deurbel (staat 1 minuut aan na het bellen) | `input_boolean.deurbel_1min` |
| Buitentemperatuur | `sensor.achtertuin_buitentemperatuur` |

De deurbel-`input_boolean` moet je zelf in Home Assistant aanmaken en na een belsignaal een minuut aanzetten, bijvoorbeeld met een automatisering die hem na 1 minuut weer uitzet.

## Installatie

1. Maak een map voor het project en zet hier `esp-leddisplay-tt.yaml` in.
2. Kopieer `secrets.yaml.example` naar `secrets.yaml` en vul je wifi-gegevens in. Dit bestand staat in `.gitignore` en komt dus niet in je repo.
3. Leg het lettertype `cg-pixel-4x5.ttf` naast de yaml. Het lettertype zit niet in deze repo (ook `*.ttf` staat in `.gitignore`), dus controleer de licentie voordat je het zelf publiceert.
4. Pas het IP-adres onder `wifi: manual_ip` aan, of verwijder dat blok als je DHCP wilt gebruiken.
5. Pas de entiteiten aan, zie [Home Assistant-entiteiten](#home-assistant-entiteiten).
6. Compileer en flash met ESPHome. De eerste keer via USB, daarna kan het draadloos (OTA).
7. Voeg het apparaat toe in Home Assistant. Het wordt automatisch gevonden.

## Aanpassen

Alle aanpassingen zitten in de `lambda` van het `display:`-blok.

| Wat | Waar |
|---|---|
| Kleur van de klok | `Color basis(...)`, nu `(255 * f, 0, 0)` voor rood |
| Nachtstand, tijden en helderheid | `bool nacht = ...` en `float fa = nacht ? 0.25f : 1.0f;` |
| Kerstperiode | `bool kerst = (t.month == 12) \|\| (t.month == 1 && t.day_of_month <= 6);` |
| Hoe vaak en hoe lang de kerstboom verschijnt | `(t.minute % 5 == 0) && sec >= 30 && sec < 40` |
| Wanneer de buitentemperatuur verschijnt | `sec >= 50 && sec < 55` |
| Bereik van de thermometer | `(temp + 5.0f) / 30.0f`: -5 °C is leeg, 25 °C is vol |
| Temperatuurkleuren | De functie `tk` |
| Snelheid van de animaties | De `200` (bel, deuren), `300` en `180` (kerst) in `ms / ...` |
| Teksten bij de meldingen | De strings `"Bel"`, `"Voor"`, `"Garage"` |
| Positie van de klok | De `4` (uren), `16` (minuten) en de `14` van de dubbele punt |

### Helderheid

De light `Matrix Color` is bedoeld als helderheidsregeling. De klok is altijd rood, dus de kleurkiezer doet niets. De helderheidsslider werkt wel op de klok en de thermometer. De meldingen (deurbel, deuren) en de kerstscène gebruiken vaste kleuren en negeren de slider. Alleen de nachtstand dimt ze.

### Led-instellingen

```yaml
light:
  - platform: esp32_rmt_led_strip
    chipset: WS2812
    channel_colors: GRB
    pin: GPIO42
    num_leds: 145
    color_correct: [50%, 50%, 50%]
```

`color_correct: [50%, 50%, 50%]` beperkt de maximale helderheid tot de helft. Dat beschermt de voeding en maakt het display minder fel. Verhoog het naar 100% voor maximale helderheid, als je voeding dat aankan.

## Entiteiten in Home Assistant

| Entiteit | Soort | Beschrijving |
|---|---|---|
| `Matrix Color` | Light | Helderheid van de klok en thermometer |
| `Temperature` | Sensor | Temperatuur van de AHT20 |
| `Humidity` | Sensor | Luchtvochtigheid van de AHT20 |

De temperatuur en luchtvochtigheid van de AHT20 worden alleen aan Home Assistant doorgegeven en niet op het display getoond.

## Problemen oplossen

| Probleem | Oplossing |
|---|---|
| Rode klok is groen of blauw | Pas `channel_colors` aan, bijvoorbeeld naar `RGB` |
| Letters staan gespiegeld of door elkaar | Controleer de `pixel_mapper` en de bedrading van de matrix |
| Cijfers staan niet netjes in het midden | Pas de x-posities van uren (`4`), minuten (`16`) en dubbele punt (`14`) aan |
| Display toont alleen `...` | De tijd is nog niet gesynchroniseerd. Controleer de verbinding met Home Assistant |
| Geen buitentemperatuur | Controleer de entiteit `sensor.achtertuin_buitentemperatuur`. Zonder waarde wordt dit scherm overgeslagen |
| Display flikkert of leds gaan raar doen | Controleer de voeding en de gemeenschappelijke massa tussen voeding en ESP32 |
| Build geeft een fout over `draw_pixel_at` | In nieuwere ESPHome-versies heeft die functie een kleur als derde argument nodig. De config gebruikt daarom de hulpfunctie `px` |
| Waarschuwing over `neopixelbus` of `rgb_order` | Dit zijn verouderde opties. Deze config gebruikt de nieuwe `esp32_rmt_led_strip` met `channel_colors` |

## Licentie

Nog niet gekozen. Voeg een `LICENSE`-bestand toe naar keuze (bijvoorbeeld MIT) voordat je de repo publiek maakt.
