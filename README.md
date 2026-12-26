# KIRION Atelier

[English](#english) · [Polski](#polski)

![KIRION Atelier dashboard, dark mode](https://raw.githubusercontent.com/KIRION-Engineering/atelier/main/assets/screenshots/dashboard-dark.jpg)

<!-- ha-marketplace:exclude-start -->
[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=KIRION-Engineering&repository=atelier&category=integration)
<!-- ha-marketplace:exclude-end -->

## English

A modern, minimal glass look for Home Assistant. One integration installs everything:

- **KIRION Atelier theme:** light and dark mode that follow the system, cards without outlines, depth built from shadow alone.
- **Atelier Panel** in the sidebar: the colours of the whole home from a colour wheel or presets, background harmony, glass strength and a live preview.
- **Glass effect:** real background blur under cards, the header and dialogs.
- **6 cards:** Hero (greeting, clock, weather), Tile, Room, Chips, Title (a heading without a background, with templates) and Spacer (a gap of any height). They have a visual editor, with texts in English or Polish.
- **Atelier icons:** every MDI icon in HA takes its colours from the theme palette and gets a soft glow in active tiles, while Atelier cards use their own set of thin line icons.

### Screenshots

Light mode and the phone view (taken from the preview with sample data):

![KIRION Atelier, light mode](https://raw.githubusercontent.com/KIRION-Engineering/atelier/main/assets/screenshots/dashboard-light.jpg)

<img src="https://raw.githubusercontent.com/KIRION-Engineering/atelier/main/assets/screenshots/phone.jpg" alt="KIRION Atelier on a phone" width="300">

### Installation

Requires Home Assistant 2024.11 or newer.

1. Download the integration:
   - **Home Assistant 2026.11 or newer:** **Settings → Marketplace**, search for **KIRION Atelier** and install it. If it is not listed, choose **Add from link** and paste `https://github.com/KIRION-Engineering/atelier`.
   - **Older versions:** in [HACS](https://hacs.xyz) open ⋮ → **Custom repositories**, paste `https://github.com/KIRION-Engineering/atelier`, choose the type **Integration** → **Add**. Then find **KIRION Atelier** → **Download**.
2. **Restart** Home Assistant.
3. **Settings → Devices & services → Add integration → KIRION Atelier.** Decide whether KIRION Atelier should be the default theme.
4. Refresh your browser. **Atelier Panel** appears in the sidebar, and the cards are in the card picker as “KIRION Atelier · …”.

**Updates** appear in the Home Assistant settings (in older versions also in HACS). After you install an update and restart Home Assistant, browsers fetch the new files straight away: every version has its own addresses, so no browser, app or Cloudflare cache keeps the old one.

### Atelier Panel

Available to administrators. The settings apply to the whole home, on every device that uses the KIRION Atelier theme.

- **Accent colour:** any colour from the colour wheel, a HEX value or one of 8 presets (Ice, Sage, Amber, Rose, Lavender, Teal, Coral, Mono). From the chosen colour the integration derives two tones in the OKLCH colour space: a lighter one for dark mode and a deeper one for light mode. This keeps every colour readable in both modes.
- **Background:** the harmony of the glow (analogous, complementary or monochrome) and its strength.
- **Glass:** blur strength and card opacity.
- **Default theme for everyone:** devices without their own choice in the user profile get KIRION Atelier.

The preview shows sample Atelier cards (weather, light, climate, media, blinds) in light or dark mode. It is only a visualisation and does not control any device. A change reaches all devices only after you click **Apply to the whole home**, immediately and without a restart.

#### The theme did not appear?

The integration saves the theme in the `themes` folder. Home Assistant loads it only if `configuration.yaml` contains:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

New HA installations have this by default. If it is missing, the integration shows an issue in **Settings → Repairs** and Atelier Panel shows a warning. If `frontend:` is already there, add only the `themes:` line to it and do not create a second key.

#### Updating from 0.2

Version 0.2 had four separate themes (Ice, Sage, Amber, Mono). They are now presets of a single theme. The integration moves the previously chosen variant to Atelier Panel automatically. Users who had, for example, “KIRION Atelier Sage” selected in their profile need to choose “KIRION Atelier” once.

#### Uninstalling

Remove the integration in **Devices & services**. The theme and the saved palette are deleted, and the default theme returns to the standard one if the integration had set it. Then remove it from Marketplace or HACS.

### Icons

**All MDI icons** (about 7,000, in every HA card) stay, but the theme gives them colours from a palette derived from the accent colour in OKLCH:
- active devices use the accent colour,
- heating, cooling, drying and ventilation have their own harmonised tones,
- locks, alarms and batteries use a muted green, yellow and red,
- inactive icons are toned down.

The Glass module adds a soft glow in the icon's own colour under the icons of active HA tiles.

**The `kirion:` set** has 88 thin line icons plus the `kirion:atelier` icon. Atelier cards pick them automatically by domain, device class and state: a bulb, a flame when heating, a snowflake when cooling, a speaker, blind slats, a lock, an alarm shield, battery level, weather and more. Set your own icon with the card's `icon:` field. You can also use the `kirion:` set in any HA card, for example `icon: kirion:lamp-pendant`. The full list of names is in [assets/icons/phosphor/](assets/icons/phosphor/).

The line icons come from [Phosphor Icons](https://phosphoricons.com) (“light” weight), MIT licence, © 2023 Phosphor Icons. The licence text is in [assets/icons/phosphor/LICENSE](assets/icons/phosphor/LICENSE).

### Cards

YAML configuration of all cards: [docs/cards.md](docs/cards.md).

### Works with other cards

Checked with Atelier in light and dark mode:

| Add-on | Tested version | Notes |
|---|---|---|
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | 5.5.1 | all cards and chips |
| [Bubble Card](https://github.com/Clooos/Bubble-Card) | 3.4.3 | all card types, pop-ups included |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | 4.2.1 | your own styles, `::before` and `::after` included |
| [button-card](https://github.com/custom-cards/button-card) | 7.1.1 |  |
| [mini-graph-card](https://github.com/kalkih/mini-graph-card) | 0.14.0 |  |
| [ApexCharts Card](https://github.com/RomRider/apexcharts-card) | 3.2.0 |  |
| [Mini Media Player](https://github.com/kalkih/mini-media-player) | 1.17.0 |  |
| [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) | 1.16.1 |  |
| [layout-card](https://github.com/thomasloven/lovelace-layout-card) | 2.4.7 |  |
| [stack-in-card](https://github.com/custom-cards/stack-in-card) | 0.2.0 | merged cards share one sheet of glass |
| [Vertical Stack In Card](https://github.com/ofekashery/vertical-stack-in-card) | 1.1.4 | merged cards share one sheet of glass |
| [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) | 0.6.2 |  |

Other cards usually work too, because they take their colours from the theme. If one looks wrong, [open an issue](https://github.com/KIRION-Engineering/atelier/issues) with a screenshot and the card's YAML.

- **Bubble Card pop-ups** take their background from the theme, so the `bg_color` option of a pop-up has no effect with Atelier.
- **A card without glass:** when you remove a card's background with card-mod, remove the blur and the glass edge as well:

```yaml
card_mod:
  style: |
    ha-card {
      background: none;
      box-shadow: none;
      backdrop-filter: none;
      --atelier-edge: none;
    }
```

### Development

```bash
npm run build   # palette.py → demo/themes.generated.js; ikonaatelier.svg + assets/icons/phosphor → kirion set
npm run demo    # http://localhost:8787/demo/ — card preview without Home Assistant
npm test        # integration tests in a real Home Assistant
```

| Path | Contents |
|---|---|
| `custom_components/kirion_atelier/` | the integration (this is what gets installed) |
| `…/palette.py` | the single source of colour: palette → theme (OKLCH, presets, harmonies) |
| `…/websocket.py` | Atelier Panel API: `kirion_atelier/get`, `/preview`, `/save` |
| `…/frontend/` | the Glass, Cards and Atelier Panel modules |
| `ikonaatelier.svg` | the Atelier Panel sidebar icon (`kirion:atelier`); run `npm run build` after changing it |
| `demo/` | preview page with a mock Home Assistant |
| `tests/` | pytest tests |

For a release, bump `version` in `manifest.json` and the version in the JS file headers, then create a GitHub release with the tag `v<version>`. Users see releases as updates. Documentation and release notes are written in English first, with Polish below.

### Licence and attribution

The code is licensed under the **GNU GPL v3 or later** (see [LICENSE](LICENSE)). You may use and develop it, but anyone who copies it, changes it or builds their own project on it must:

- keep the [NOTICE](NOTICE) file and the copyright headers in the source files,
- credit **KIRION** as the author of the original in their documentation, with a link to https://github.com/KIRION-Engineering/atelier,
- mark their changes and not present a modified version as KIRION Atelier,
- publish their source code under the same licence.

The names “KIRION” and “KIRION Atelier”, the logo and the brand images (the `brand/` folder, `ikonaatelier.svg`, `logo atelier.svg`) are not covered by the code licence: all rights reserved. Details are in the [NOTICE](NOTICE) file.

---

## Polski

Nowoczesny, minimalistyczny i szklany wygląd dla Home Assistanta. Jedna integracja instaluje wszystko:

- **Motyw KIRION Atelier:** tryb jasny i ciemny przełączany razem z systemem, karty bez obrysów, głębia budowana tylko cieniem.
- **Atelier Panel** w pasku bocznym: kolorystyka całego domu z koła kolorów albo z presetów, harmonia tła, siła szkła i podgląd na żywo.
- **Efekt szkła:** prawdziwe rozmycie tła pod kartami, nagłówkiem i oknami.
- **6 kart:** Hero (powitanie, zegar, pogoda), Tile, Room, Chips, Title (nagłówek bez tła, z szablonami) i Spacer (odstęp o wybranej wysokości). Mają edytor wizualny, teksty są po polsku lub angielsku.
- **Ikony Atelier:** wszystkie ikony MDI w HA dostają kolory z palety motywu i delikatną poświatę w aktywnych kafelkach, a karty Atelier używają własnego zestawu cienkich ikon linii.

### Zrzuty ekranu

Tryb jasny i widok na telefonie (zrzuty z podglądu na przykładowych danych):

![KIRION Atelier, tryb jasny](https://raw.githubusercontent.com/KIRION-Engineering/atelier/main/assets/screenshots/dashboard-light.jpg)

<img src="https://raw.githubusercontent.com/KIRION-Engineering/atelier/main/assets/screenshots/phone.jpg" alt="KIRION Atelier na telefonie" width="300">

### Instalacja

Wymaga Home Assistanta 2024.11 lub nowszego.

1. Pobierz integrację:
   - **Home Assistant 2026.11 lub nowszy:** **Ustawienia → Marketplace**, wyszukaj **KIRION Atelier** i zainstaluj. Jeśli nie ma go na liście, wybierz dodawanie z linku i wklej `https://github.com/KIRION-Engineering/atelier`.
   - **Starsze wersje:** w [HACS](https://hacs.xyz) otwórz ⋮ → **Custom repositories**, wklej `https://github.com/KIRION-Engineering/atelier`, typ **Integration** → **Add**. Potem wyszukaj **KIRION Atelier** → **Download**.
2. **Zrestartuj** Home Assistanta.
3. **Ustawienia → Urządzenia i usługi → Dodaj integrację → KIRION Atelier.** Zdecyduj, czy KIRION Atelier ma być motywem domyślnym.
4. Odśwież przeglądarkę. W pasku bocznym pojawi się **Atelier Panel**, a karty znajdziesz w selektorze kart jako „KIRION Atelier · …”.

**Aktualizacje** pojawiają się w ustawieniach Home Assistanta (w starszych wersjach także w HACS). Po instalacji i restarcie Home Assistanta przeglądarki od razu pobierają nowe pliki: każda wersja ma własne adresy, więc cache przeglądarki, aplikacji ani Cloudflare nie trzyma starej wersji.

### Atelier Panel

Dostępny dla administratorów. Ustawienia obowiązują w całym domu, na każdym urządzeniu z motywem KIRION Atelier.

- **Kolor akcentu:** dowolny kolor z koła kolorów, wpis HEX albo jeden z 8 presetów (Ice, Sage, Amber, Rose, Lavender, Teal, Coral, Mono). Z wybranego koloru integracja wylicza w przestrzeni OKLCH dwa odcienie: jaśniejszy do trybu ciemnego i głębszy do jasnego. Dzięki temu każdy kolor jest czytelny w obu trybach.
- **Tło:** harmonia poświaty (analogiczna, dopełniająca lub jednolita) i jej siła.
- **Szkło:** siła rozmycia i krycie kart.
- **Motyw domyślny dla wszystkich:** urządzenia bez własnego wyboru w profilu dostają KIRION Atelier.

Podgląd pokazuje przykładowe karty Atelier (pogoda, światło, klimat, multimedia, rolety) w trybie jasnym albo ciemnym. To tylko wizualizacja i nie steruje żadnym urządzeniem. Zmiana trafia na wszystkie urządzenia dopiero po kliknięciu **Zastosuj w całym domu**, od razu i bez restartu.

#### Motyw się nie pojawił?

Integracja zapisuje motyw w folderze `themes`. Home Assistant wczytuje go tylko wtedy, gdy `configuration.yaml` zawiera:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Nowe instalacje HA mają to domyślnie. Jeśli tego brakuje, integracja pokaże zgłoszenie w **Ustawienia → Naprawy**, a Atelier Panel ostrzeżenie. Gdy `frontend:` już istnieje, dopisz do niego tylko linię `themes:`, nie twórz drugiego klucza.

#### Aktualizacja z 0.2

Wersja 0.2 miała cztery osobne motywy (Ice, Sage, Amber, Mono). Teraz to presety jednego motywu. Integracja przenosi wybrany wcześniej wariant do Atelier Panel automatycznie. Użytkownicy, którzy w profilu mieli wybrany np. „KIRION Atelier Sage”, muszą raz wybrać „KIRION Atelier”.

#### Odinstalowanie

Usuń integrację w **Urządzenia i usługi**. Motyw i zapisana paleta zostaną usunięte, a motyw domyślny wróci do standardowego, jeśli ustawiła go integracja. Potem usuń ją w Marketplace albo HACS.

### Ikony

**Wszystkie ikony MDI** (około 7000 w każdej karcie HA) zostają, ale motyw nadaje im kolory z palety liczonej w OKLCH z koloru akcentu:
- aktywne urządzenia mają kolor akcentu,
- grzanie, chłodzenie, osuszanie i wentylacja mają własne, zharmonizowane odcienie,
- zamki, alarm i baterie mają stonowaną zieleń, żółć i czerwień,
- nieaktywne ikony są wyciszone.

Moduł Glass dodaje pod ikonami aktywnych kafelków HA delikatną poświatę w ich własnym kolorze.

**Zestaw `kirion:`** to 88 cienkich ikon linii plus ikona `kirion:atelier`. Karty Atelier dobierają je automatycznie według domeny, klasy urządzenia i stanu: żarówka, płomień przy grzaniu, płatek przy chłodzeniu, głośnik, listwy rolet, zamek, tarcza alarmu, poziom baterii, pogoda i inne. Własną ikonę ustawisz polem `icon:` w karcie. Zestawu `kirion:` możesz też użyć w dowolnej karcie HA, np. `icon: kirion:lamp-pendant`. Pełna lista nazw jest w [assets/icons/phosphor/](assets/icons/phosphor/).

Ikony linii pochodzą z [Phosphor Icons](https://phosphoricons.com) (waga „light”), licencja MIT, © 2023 Phosphor Icons. Tekst licencji jest w [assets/icons/phosphor/LICENSE](assets/icons/phosphor/LICENSE).

### Karty

Konfiguracja YAML wszystkich kart: [docs/cards.md](docs/cards.md).

### Zgodność z innymi kartami

Sprawdzone z Atelier w trybie jasnym i ciemnym:

| Dodatek | Sprawdzona wersja | Uwagi |
|---|---|---|
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | 5.5.1 | wszystkie karty i chipy |
| [Bubble Card](https://github.com/Clooos/Bubble-Card) | 3.4.3 | wszystkie typy kart, także okna pop-up |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | 4.2.1 | własne style, także `::before` i `::after` |
| [button-card](https://github.com/custom-cards/button-card) | 7.1.1 |  |
| [mini-graph-card](https://github.com/kalkih/mini-graph-card) | 0.14.0 |  |
| [ApexCharts Card](https://github.com/RomRider/apexcharts-card) | 3.2.0 |  |
| [Mini Media Player](https://github.com/kalkih/mini-media-player) | 1.17.0 |  |
| [auto-entities](https://github.com/thomasloven/lovelace-auto-entities) | 1.16.1 |  |
| [layout-card](https://github.com/thomasloven/lovelace-layout-card) | 2.4.7 |  |
| [stack-in-card](https://github.com/custom-cards/stack-in-card) | 0.2.0 | połączone karty to jedna tafla szkła |
| [Vertical Stack In Card](https://github.com/ofekashery/vertical-stack-in-card) | 1.1.4 | połączone karty to jedna tafla szkła |
| [Power Flow Card Plus](https://github.com/flixlix/power-flow-card-plus) | 0.6.2 |  |

Inne karty zwykle też działają, bo biorą kolory z motywu. Jeśli któraś wygląda źle, [zgłoś to](https://github.com/KIRION-Engineering/atelier/issues) ze zrzutem ekranu i kodem YAML karty.

- **Okna pop-up Bubble Card** biorą tło z motywu, więc opcja `bg_color` okna nie działa z Atelier.
- **Karta bez szkła:** gdy usuwasz tło karty przez card-mod, usuń też rozmycie i szklaną krawędź:

```yaml
card_mod:
  style: |
    ha-card {
      background: none;
      box-shadow: none;
      backdrop-filter: none;
      --atelier-edge: none;
    }
```

### Rozwój

```bash
npm run build   # palette.py → demo/themes.generated.js; ikonaatelier.svg + assets/icons/phosphor → zestaw kirion
npm run demo    # http://localhost:8787/demo/ — podgląd kart bez Home Assistanta
npm test        # testy integracji w prawdziwym Home Assistancie
```

| Ścieżka | Zawartość |
|---|---|
| `custom_components/kirion_atelier/` | integracja (ta część jest instalowana) |
| `…/palette.py` | jedyne źródło kolorów: paleta → motyw (OKLCH, presety, harmonie) |
| `…/websocket.py` | API Atelier Panel: `kirion_atelier/get`, `/preview`, `/save` |
| `…/frontend/` | moduły Glass, Cards i Atelier Panel |
| `ikonaatelier.svg` | ikona Atelier Panel w pasku bocznym (`kirion:atelier`); po zmianie uruchom `npm run build` |
| `demo/` | strona podglądu z atrapą Home Assistanta |
| `tests/` | testy pytest |

Przy wydaniu podbij `version` w `manifest.json` i wersję w nagłówkach plików JS, potem utwórz release na GitHubie z tagiem `v<wersja>`. Użytkownicy widzą wydania jako aktualizacje. Dokumentację i opisy wydań piszemy najpierw po angielsku, poniżej po polsku.

### Licencja i oznaczenie autora

Kod jest na licencji **GNU GPL v3 lub nowszej** (plik [LICENSE](LICENSE)). Możesz go używać i rozwijać, ale każdy, kto kopiuje go, zmienia lub buduje na nim własny projekt, musi:

- zachować plik [NOTICE](NOTICE) i nagłówki z prawami autorskimi w plikach źródłowych,
- wskazać **KIRION** jako autora oryginału w swojej dokumentacji, z linkiem do https://github.com/KIRION-Engineering/atelier,
- oznaczyć swoje zmiany i nie przedstawiać zmienionej wersji jako KIRION Atelier,
- udostępnić swój kod źródłowy na tej samej licencji.

Nazwy „KIRION" i „KIRION Atelier" oraz logo i grafiki marki (folder `brand/`, `ikonaatelier.svg`, `logo atelier.svg`) nie są objęte licencją kodu: wszystkie prawa do nich zastrzeżone. Szczegóły w pliku [NOTICE](NOTICE).
