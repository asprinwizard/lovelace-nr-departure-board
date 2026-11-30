# NR Departure Board card

A Home Assistant dashboard card that shows upcoming train and bus departures as a departure board. It merges departures from several sensors into one list sorted by time, and can pull from three different integrations:

| Source | Integration | Sensors it reads |
|---|---|---|
| `tfl_bus` | [London TfL](https://github.com/morosanmihail/HA-LondonTfL) | `sensor.london_tfl_*` |
| `my_rail_commute` | My Rail Commute | `sensor.*_summary` |
| `national_rail` | National Rail train schedule | `sensor.train_schedule_*` |

There are two layouts:

- **`train`** (default): scheduled time, destination and status (On time / expected time / Delayed / Cancelled), with optional operator and calling points, and a coloured service status bar along the top.
- **`bus`**: route number, destination and minutes until departure ("Due" when it's under a minute away).

The first few departures are shown, and a chevron at the bottom expands the rest.

## Installation

The card is a single file, `national-rail-card.js`. It isn't in HACS or the Marketplace.

1. Copy `national-rail-card.js` to `/config/www/` on your Home Assistant server.
2. Add it as a dashboard resource: **Settings → Dashboards → ⋮ → Resources → Add resource**
   - URL: `/local/national-rail-card.js?v=1`
   - Type: **JavaScript module**
3. Refresh your browser.

> **Updating the file:** Home Assistant tells browsers to cache everything under `/local/` for up to 31 days. After you change the file, bump the `?v=` number on the resource URL, or browsers will keep running the old copy.

## Configuration

```yaml
type: custom:nr-departure-board
entities:
  - sensor.new_barnet_to_finsbury_park_summary
  - sensor.new_barnet_to_potters_bar_summary
```

### Options

| Option | Default | Description |
|---|---|---|
| `entities` | `[]` | Sensors to read. Each entry is an entity ID or an object (see [Choosing the data source](#choosing-the-data-source)). |
| `entity` | — | Shorthand for a single sensor. It's added to `entities`. |
| `layout` | `train` | `train` or `bus`. |
| `limit` | `10` | Maximum number of departures to list. |
| `initial_visible` | `3` | How many departures show before you expand the list. |
| `show_icon` | `true` | Show the train or bus icon on each row. |
| `icon` | — | Override the icon, for example `mdi:tram`. Defaults to `mdi:train`, or `mdi:bus` in the bus layout. |
| `show_train_operator` | `true` | Train layout: show the operator under each row. |
| `show_calling_points` | `false` | Train layout: show calling points under each row. |
| `show_service_status` | `true` | Train layout: show the green/amber/red status bar. |
| `minor_delay_threshold` | `1` | Minutes late before a departure counts as delayed (amber). |
| `major_delay_threshold` | `10` | Minutes late before a departure counts as badly delayed (red). |
| `departed_train_threshold` | `1` | Keep showing a departure for this many minutes after it leaves. |

The status bar turns **red** if any departure is cancelled or more than `major_delay_threshold` minutes late, and **amber** if any is more than `minor_delay_threshold` minutes late or shows as "Delayed". Otherwise it's **green**.

### Choosing the data source

The card works out which integration a sensor comes from by its entity ID:

- starts with `sensor.london_tfl_` → `tfl_bus`
- ends with `_summary` → `my_rail_commute`
- starts with `sensor.train_schedule_` → `national_rail`

Sensors that match none of these are ignored. If one of yours is named differently, set the type yourself:

```yaml
entities:
  - entity: sensor.my_renamed_commute
    type: my_rail_commute
```

## Examples

### Trains

```yaml
type: custom:nr-departure-board
entities:
  - sensor.new_barnet_to_finsbury_park_summary
  - sensor.new_barnet_to_potters_bar_summary
limit: 10
```

### Buses (London TfL)

```yaml
type: custom:nr-departure-board
layout: bus
entities:
  - sensor.london_tfl_307_490010193b_all
  - sensor.london_tfl_307_490010193c_all
  - sensor.london_tfl_184383326626_490010193b_all
  - sensor.london_tfl_184383326626_490010193c_all
limit: 10
initial_visible: 4
```

#### Live and timetable times

For each stop, London TfL creates three sensors:

| Sensor | Contains |
|---|---|
| `sensor.london_tfl_<line>_<stop>` | Live arrival predictions only |
| `..._scheduled` | Timetable times only |
| `..._all` | Live times, with timetable times when there aren't any |

**Use the `_all` sensors.** The live-only sensors have nothing to show whenever TfL's live feed for the stop is down, so the card goes blank.

Departures taken from the timetable have 🕒 in front of the destination, so you can tell them apart from live ones. The 🕒 comes from the integration; the card just shows the destination text it's given.

## Known limitations

- **No visual editor.** The card has to be configured in YAML.
- **The bus layout shows no delay information.** It has no status bar and no On time/Late labels. TfL only gives an expected time, so there's nothing to compare against.
- **`show_destination` does nothing.** The option is defined, but the destination is always shown.
- **My Rail Commute times near midnight.** That integration only gives times like `23:58`, which the card assumes are today. Just after midnight, a train due at `00:05` can sort or display incorrectly.
- **Errors aren't explained on the card.** If a sensor's data can't be read, the card shows "Error parsing data". Check the browser console for the details.
- **An empty card means no departures.** If every sensor is missing, unavailable or has no upcoming departures, the card shows a blank board rather than a message.
