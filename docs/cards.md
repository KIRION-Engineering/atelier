# KIRION Atelier Cards

[English](#english) · [Polski](#polski)

## English

Six minimal cards in the KIRION Atelier style. They work with any theme and look best with the KIRION Atelier theme and the glass effect.

The KIRION Atelier integration installs the cards (see the README). They appear in the card picker as “KIRION Atelier · …”.

### Hero
```yaml
type: custom:kirion-atelier-hero-card
weather: weather.home         # optional
entities:                     # optional quick statuses
  - sensor.living_room_temperature
  - media_player.sonos
name: Olek                    # default: first name of the signed-in user
show_clock: true
```

### Tile
```yaml
type: custom:kirion-atelier-tile-card
entity: light.living_room
name: Living room             # optional
icon: kirion:lamp-pendant     # optional; default: the Atelier icon for the state
show_state: false             # optional; hides the state below the name, default true
tap_action: { action: toggle }      # default: toggle for entities that can be toggled
hold_action: { action: more-info }  # default: more-info
```
Coloured lights tint the tile with their own colour; a thin bar shows brightness, blind position and volume. Climate entities add the current temperature to the state, and media players the track title.

### Room
```yaml
type: custom:kirion-atelier-room-card
name: Living room
icon: kirion:couch
temperature: sensor.living_room_temperature
humidity: sensor.living_room_humidity
navigation_path: /dashboard-home/living-room
entities:
  - light.living_room
  - entity: cover.living_room_blinds
    icon: kirion:rows
```

### Chips
```yaml
type: custom:kirion-atelier-chips-card
alignment: start              # start | center | end
chips:
  - entity: person.olek
    content: name             # state (default) | name | both
  - binary_sensor.alarm
  - sensor.power
  - icon: kirion:gear
    tap_action: { action: navigate, navigation_path: /config }
```

Actions: `toggle`, `more-info`, `navigate`, `url`, `perform-action`, `none` (+ `confirmation`). Interface texts are in English or Polish, depending on the HA user's language.

### Title
A title and subtitle without a background, border or glass edge, modelled on the Mushroom Title Card and with the same spacing. Both lines accept Home Assistant templates, and `{{ user }}` is the name of the person viewing. An empty card works as a 40 px gap.
```yaml
type: custom:kirion-atelier-title-card
title: "Good morning, {{ user }}"
subtitle: "{{ states.light | selectattr('state', 'eq', 'on') | list | count }} lights on"
alignment: start              # start | center | end | justify
title_tap_action:             # optional, also subtitle_tap_action
  action: navigate
  navigation_path: /dashboard-home/0
```
Change the text size with `card_mod` or the variables `--title-font-size`, `--subtitle-font-size` and `--title-padding`.

### Spacer
An empty, invisible gap between cards. It draws nothing on the dashboard. In the editor preview it has a dashed outline with a label, so it is easy to find.
```yaml
type: custom:kirion-atelier-spacer-card
height: 40                    # px (default 40, like an empty Mushroom Title card)
# height: 2rem                # or with a unit: px, rem, em, vh, %
```

---

## Polski

Sześć minimalistycznych kart w stylu KIRION Atelier. Działają z każdym motywem, najlepiej wyglądają z motywem KIRION Atelier i efektem szkła.

Karty instaluje integracja KIRION Atelier (patrz README). Pojawią się w selektorze kart jako „KIRION Atelier · …”.

### Hero
```yaml
type: custom:kirion-atelier-hero-card
weather: weather.dom          # opcjonalnie
entities:                     # opcjonalne szybkie statusy
  - sensor.salon_temperatura
  - media_player.sonos
name: Olek                    # domyślnie imię zalogowanego użytkownika
show_clock: true
```

### Tile
```yaml
type: custom:kirion-atelier-tile-card
entity: light.salon
name: Salon                   # opcjonalnie
icon: kirion:lamp-pendant      # opcjonalnie; domyślnie ikona Atelier dla stanu
show_state: false             # opcjonalnie; ukrywa stan pod nazwą, domyślnie true
tap_action: { action: toggle }      # domyślnie toggle dla przełączalnych
hold_action: { action: more-info }  # domyślnie more-info
```
Światła z kolorem barwią kafel swoim kolorem; jasność, pozycję rolety i głośność pokazuje cienki pasek. Klimat dopisuje do stanu bieżącą temperaturę, a odtwarzacz tytuł utworu.

### Room
```yaml
type: custom:kirion-atelier-room-card
name: Salon
icon: kirion:couch
temperature: sensor.salon_temperatura
humidity: sensor.salon_wilgotnosc
navigation_path: /dashboard-dom/salon
entities:
  - light.salon
  - entity: cover.rolety_salon
    icon: kirion:rows
```

### Chips
```yaml
type: custom:kirion-atelier-chips-card
alignment: start              # start | center | end
chips:
  - entity: person.olek
    content: name             # state (domyślnie) | name | both
  - binary_sensor.alarm
  - sensor.moc
  - icon: kirion:gear
    tap_action: { action: navigate, navigation_path: /config }
```

Akcje: `toggle`, `more-info`, `navigate`, `url`, `perform-action`, `none` (+ `confirmation`). Teksty interfejsu po polsku lub angielsku, wg języka użytkownika HA.

### Title
Tytuł i podtytuł bez tła, ramki ani krawędzi szkła, wzorowany na Mushroom Title Card i z tymi samymi odstępami. Obie linie przyjmują szablony Home Assistanta, a `{{ user }}` to imię oglądającego. Pusta karta działa jak odstęp 40 px.
```yaml
type: custom:kirion-atelier-title-card
title: "Dzień dobry, {{ user }}"
subtitle: "{{ states.light | selectattr('state', 'eq', 'on') | list | count }} świateł włączonych"
alignment: start              # start | center | end | justify
title_tap_action:             # opcjonalnie, też subtitle_tap_action
  action: navigate
  navigation_path: /panel-olek/0
```
Rozmiar tekstu zmienisz przez `card_mod` albo zmienne `--title-font-size`, `--subtitle-font-size` i `--title-padding`.

### Spacer
Pusty, niewidoczny odstęp między kartami. Na dashboardzie nic nie rysuje. W podglądzie edytora ma przerywaną ramkę z podpisem, żeby łatwo go znaleźć.
```yaml
type: custom:kirion-atelier-spacer-card
height: 40                    # px (domyślnie 40, jak pusta karta Mushroom Title)
# height: 2rem                # albo z jednostką: px, rem, em, vh, %
```
