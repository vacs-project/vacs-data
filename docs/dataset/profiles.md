# Profile Configuration

Profiles define the layout and organization of direct access keys for voice communication. They provide a customizable interface that determines how controllers access and call stations within vacs.

Profile configuration is stored as individual JSON files in the `profiles/` directory inside an FIR's dataset directory.

## File Location

```
dataset/{FIR_CODE}/profiles/{PROFILE_ID}.json
```

Each profile is stored in a separate JSON file named after the profile's `id`.

## File Structure

Each profile file must contain a single profile object. There are two types of profiles available:

- **Tabbed Profile**: Organizes keys into multiple tabs with a grid layout
- **Geo Profile**: Uses a flexible geometric layout with containers, buttons, and dividers

## Key Terms

- **Profile**: A layout configuration that defines how direct access keys are organized and displayed
- **Direct Access Key**: A button that allows calling a specific station
- **Station ID**: Reference to a station defined in the stations configuration
- **Conference Key**: A direct access key or geo button that calls several stations at once. See [Conference Keys](#conference-keys).
- **Tab**: A page in a tabbed profile containing a grid of keys
- **Geo Node**: A building block in a geo profile (container, button, or divider). See [Geo Profile Components](#geo-profile-components).
- **Container**: A layout element that groups and arranges child nodes
- **Client Page**: A specialized page displaying a list of all online clients, filtered and prioritized based on the client page configuration

## Profile Types

### Tabbed Profile

A tabbed profile organizes keys into multiple tabs, each containing a grid of direct access keys.

![Tabbed Profile Example](../images/tabbed.png "Tabbed Profile Example")

**Required fields:**

- `id` (string): Unique profile identifier
- `type` (string): Must be `"Tabbed"`
- `tabs` (array): One or more tabs, each with a label and page

**Optional fields:**

- `view` (string): How the client arranges the radio and phone pages, see [View Modes](#view-modes)
- `mixed_view_phone_columns` or `mixed_view_radio_columns` (integer): How wide the phone page
  starts out in the mixed view, see [Mixed view width](#mixed-view-width)

**Structure:**

```jsonc
{
  "id": "LOWW",
  "type": "Tabbed",
  "view": "split",
  "tabs": [
    {
      "label": "Tab Name",
      "page": {
        "rows": 4,
        "keys": [
          /* array of direct access keys */
        ],
      },
    },
  ],
}
```

### Geo Profile

A geo profile uses a flexible container-based layout system, allowing for custom geometric arrangements of buttons and dividers.

![Geo Profile Example](../images/geo_page.png "Geo Profile Example")

**Required fields:**

- `id` (string): Unique profile identifier
- `type` (string): Must be `"Geo"`
- `direction` (string): Flex direction (`"row"` or `"col"`)
- `children` (array): One or more [geo nodes](#geonode) (containers, buttons, or dividers)

Geo profiles only support the `"page"` [view mode](#view-modes), so `view` is left out.

**Structure:**

```jsonc
{
  "id": "LOVV",
  "type": "Geo",
  "direction": "col",
  "children": [
    /* array of geo nodes */
  ],
}
```

## Profile Fields

### Common Profile Fields

| Field                      | Type    | Required | Description                                                                                                                                                                                                                                                 |
| :------------------------- | :------ | :------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                       | String  | Yes      | Unique profile identifier. Must start with the FIR's country code (e.g., `LOWW`, `LOVV`).                                                                                                                                                                   |
| `type`                     | String  | Yes      | Profile type. Must be either `"Tabbed"` or `"Geo"`.                                                                                                                                                                                                         |
| `view`                     | String  | No       | How the client arranges the radio and phone pages. One of `"page"` (default), `"split"` or `"cycle"`. Geo profiles only support `"page"`. See [View Modes](#view-modes).                                                                                    |
| `mixed_view_phone_columns` | Integer | No       | Tabbed profiles with `view` `"split"` or `"cycle"` only. Number of key columns the phone page is sized for in the mixed view (minimum 1, maximum 255). Cannot be combined with `mixed_view_radio_columns`. See [Mixed view width](#mixed-view-width).       |
| `mixed_view_radio_columns` | Integer | No       | Tabbed profiles with `view` `"split"` or `"cycle"` only. Number of frequency columns the radio page is sized for in the mixed view (minimum 1, maximum 255). Cannot be combined with `mixed_view_phone_columns`. See [Mixed view width](#mixed-view-width). |

### View Modes

The radio page shows the controller's radio stack, the phone page shows the direct access keys of
the profile. `view` decides how the client offers the two:

- `"page"`: the Radio and Phone buttons switch between two full-size pages. This is the default
  when `view` is omitted, and the behavior of clients before vacs 2.8.0, which ignore the field.
- `"split"`: the Radio and Phone buttons are replaced by a Phone and a Radio tab. The Phone tab
  shows the phone page across the whole main area, the Radio tab shows the radio page with the
  phone page to its right.
- `"cycle"`: the Radio and Phone buttons are replaced by a single Page button with R, P and M
  cells that cycles through the radio page, the phone page and the mixed view. The highlighted
  cell marks the current one.

With `"split"` and `"cycle"`, the client opens the mixed view when the profile loads.

The mixed view is currently only available with the TrackAudio radio integration. With other
integrations the profile behaves like `"page"`.

#### Mixed view width

In the mixed view the radio page and the phone page share the main area. By default the phone
page is sized for four key columns and the radio page takes the remaining width. A tabbed profile
can change that starting width with one of two fields:

- `mixed_view_phone_columns`: the number of key columns the phone page is sized for. Pick this
  when your tabs have a fixed width and you want a whole tab visible next to the radio page.
- `mixed_view_radio_columns`: the number of frequency columns the radio page is sized for, and the
  phone page takes the rest. Pick this when controllers should see a set number of frequency
  columns and the keys should adapt to the window size. The phone page always keeps room for at
  least one key column, so in a narrow window or with a large value the radio page shows fewer
  frequency columns than set.

Set at most one of the two; a profile with both is rejected. Both take a value from 1 to 255, are
only allowed on tabbed profiles, and require `view` to be `"split"` or `"cycle"`. A profile that
sets either field with `"page"` (or no `view`) is rejected.

```jsonc
{
  "id": "LOWW",
  "type": "Tabbed",
  "view": "split",
  "mixed_view_phone_columns": 5,
  "tabs": [
    /* tabs with five key columns */
  ],
}
```

The field only sets the starting width. Controllers can still drag the divider between the two
pages to make the phone page wider or narrower. The client remembers a dragged width for each
profile, also across restarts, and that width wins over the profile's value until the controller
double-clicks the divider, which returns the phone page to the width from the profile. If a tab
has more key columns than fit, it scrolls sideways.

A wider phone page leaves less room for frequencies. As a rough guide, this is what the radio page
shows next to the phone page in the client's default window size (1000 pixels wide) at 100% zoom:

| `mixed_view_phone_columns` | Frequency columns on the radio page (approximate)            |
| :------------------------- | :----------------------------------------------------------- |
| 4 (default)                | 3                                                            |
| 5                          | 2                                                            |
| 6 or 7                     | 1                                                            |
| 8 or more                  | 1; the phone page is capped at its maximum width and scrolls |

Larger windows fit more frequency columns. If your tabs are wider than about five key columns,
consider `mixed_view_radio_columns` instead, so the radio page keeps a usable width and the tabs
scroll.

## Shared Profile Components

### DirectAccessPage

Defines a grid layout of direct access keys.

| Field         | Type                                           | Required | Description                                                                                                               |
| :------------ | :--------------------------------------------- | :------- | :------------------------------------------------------------------------------------------------------------------------ |
| `rows`        | Integer                                        | Yes      | Number of rows in the grid (minimum 1).                                                                                   |
| `keys`        | Array of [DirectAccessKey](#directaccesskey)   | No       | Array of keys to display in the grid. Mutually exclusive with `client_page`. One of `keys` or `client_page` must be set.  |
| `client_page` | [ClientPageConfig](#client-page-configuration) | No       | Configuration for a dynamic client list page. Mutually exclusive with `keys`. One of `keys` or `client_page` must be set. |

### Client Page Configuration

A client page displays a dynamic list of online clients instead of a static grid of keys.

| Field         | Type                 | Required | Description                                                                                                                                                    |
| :------------ | :------------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `include`     | Array of Strings     | No       | List of callsign patterns to include. Supports glob syntax (e.g., `"LO*"`, `"*_APP"`). If empty, all clients are eligible.                                     |
| `exclude`     | Array of Strings     | No       | List of callsign patterns to exclude. Clients matching these patterns are never shown. Supports glob syntax.                                                   |
| `priority`    | Array of Strings     | No       | Ordered list of callsign patterns to determine sort priority. Earlier patterns have higher priority. Default: `["*_FMP", "*_CTR", "*_APP", "*_TWR", "*_GND"]`. |
| `frequencies` | FrequencyDisplayMode | No       | Controls frequency display on keys.                                                                                                                            |
| `grouping`    | ClientGroupMode      | No       | Controls how keys are grouped.                                                                                                                                 |

**Valid `frequencies` values:**

- `"ShowAll"` (default), `"HideAll"`

**Valid `grouping` values:**

- `"None"`: Do not group
- `"Fir"`: Group by first 2 chars
- `"Icao"`: Group by first 4 chars
- `"FirAndIcao"` (default): Group by FIR then ICAO code

### CustomButtonColor

**Valid `color` values:**

- `"clay"`
- `"blush"`
- `"lilac"`
- `"mint"`
- `"lavender"`
- `"taupe"`
- `"cadet"`
- `"steel"`
- `"umber"`
- `"lagoon"`
- `"snow"`
- `"azure"`

See [button color reference](#button-colors) for a visual representation of these colors.

### DirectAccessKey

Represents a single callable button.

| Field         | Type                                    | Required | Description                                                                                                                                                             |
| :------------ | :-------------------------------------- | :------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `label`       | String or Array of strings              | Yes      | Multi-line label (up to 3 lines). Can be empty string or empty array for blank keys.                                                                                    |
| `color`       | [CustomButtonColor](#custombuttoncolor) | No       | The background color of the key, which may be overridden dynamically by state changes (e.g., incoming call). Defaults to gray if unspecified.                           |
| `station_id`  | String                                  | No       | Station ID to call when pressed. Use at most one of `station_id`, `station_ids` and `page`. If none is specified, the button will be disabled.                          |
| `station_ids` | Array of strings                        | No       | 2 to 7 station IDs to call together when pressed, turning the key into a [conference key](#conference-keys). Use at most one of `station_id`, `station_ids` and `page`. |
| `page`        | [DirectAccessPage](#directaccesspage)   | No       | Subpage to open when pressed. Use at most one of `station_id`, `station_ids` and `page`. If none is specified, the button will be disabled.                             |

### Conference Keys

A conference key calls several stations with a single press, for example all sectors that take
part in a regular coordination. Any direct access key or geo button becomes a conference key when
it lists its stations in `station_ids` instead of a single `station_id`.

- Pressing the key calls every listed station that is online at that moment. Everyone who answers
  joins the same call.
- Stations you are covering yourself are skipped. If none of the other listed stations is online,
  the key shows as offline, just like a regular station key.
- During a call, pressing the key in conference modify mode invites its stations into that call,
  as if you had added each of them yourself. Stations already in the call or already ringing are
  left out.
- The key lights up only when every one of its stations is ringing or in the call: it is shown
  in green with a gray border while at least one is still ringing, and turns green once all of
  them have answered. A call with only some of its stations does not light it. Each station
  also shows its own state on its own key.
- List between 2 and 7 different stations. With default server settings, a call holds at most 8
  controllers, and the controller pressing the key is one of them. The stations can belong to
  any FIR.
- A key carries only one of `station_id`, `station_ids` and `page`.
- Conference keys need vacs 3.1 or newer. Older clients show the key with its label but cannot
  use it to call anyone.

See [Conference key definition](#conference-key-definition) for an example.

## Tabbed Profile Components

### Tab

Represents a single tab in a tabbed profile.

| Field   | Type                                  | Required | Description                                                                  |
| :------ | :------------------------------------ | :------- | :--------------------------------------------------------------------------- |
| `label` | String or Array of strings            | Yes      | Multi-line tab name (1-3 lines, cannot be empty) displayed in the interface. |
| `page`  | [DirectAccessPage](#directaccesspage) | Yes      | The page containing the grid of keys.                                        |

## Geo Profile Components

### GeoNode

A `GeoNode` is one of the following:

- [GeoPageContainer](#geopagecontainer)
- [GeoPageButton](#geopagebutton)
- [GeoPageDivider](#geopagedivider)

### GeoPageContainer

A layout container that arranges child nodes using flexbox.

| Field             | Type                          | Required | Description                                     |
| :---------------- | :---------------------------- | :------- | :---------------------------------------------- |
| `direction`       | FlexDirection                 | Yes      | Flex direction.                                 |
| `children`        | Array of [GeoNodes](#geonode) | Yes      | Child nodes (containers, buttons, or dividers). |
| `height`          | String                        | No       | Container height (e.g., `"100%"`, `"20rem"`).   |
| `width`           | String                        | No       | Container width (e.g., `"100%"`, `"20rem"`).    |
| `padding`         | Number                        | No       | Padding on all sides (≥ 0).                     |
| `padding_left`    | Number                        | No       | Left padding (≥ 0).                             |
| `padding_right`   | Number                        | No       | Right padding (≥ 0).                            |
| `padding_top`     | Number                        | No       | Top padding (≥ 0).                              |
| `padding_bottom`  | Number                        | No       | Bottom padding (≥ 0).                           |
| `gap`             | Number                        | No       | Gap between child elements (≥ 0).               |
| `justify_content` | JustifyContent                | No       | Flexbox justify-content property.               |
| `align_items`     | AlignItems                    | No       | Flexbox align-items property.                   |

**Valid `FlexDirection` values:**

- `"row"`, `"col"`

**Valid `JustifyContent` values:**

- `"start"`, `"end"`, `"center"`, `"space-between"`, `"space-around"`, `"space-evenly"`

**Valid `AlignItems` values:**

- `"start"`, `"end"`, `"center"`

### GeoPageButton

A clickable button that can trigger a direct access page or call a station.

| Field         | Type                                    | Required | Description                                                                                                                                                                |
| :------------ | :-------------------------------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `label`       | String or Array of strings              | Yes      | Multi-line label (1-3 lines, cannot be empty).                                                                                                                             |
| `size`        | Number                                  | Yes      | Button size (> 0). Controls relative sizing in the layout.                                                                                                                 |
| `color`       | [CustomButtonColor](#custombuttoncolor) | No       | The background color of the button, which may be overridden dynamically by state changes (e.g., incoming call). Defaults to gray if unspecified.                           |
| `page`        | [DirectAccessPage](#directaccesspage)   | No       | Optional nested page to display when button is pressed. Use at most one of `page`, `station_id` and `station_ids`. If none is specified, the button will be disabled.      |
| `station_id`  | String                                  | No       | Station ID to call directly when pressed. Use at most one of `page`, `station_id` and `station_ids`. If none is specified, the button will be disabled.                    |
| `station_ids` | Array of strings                        | No       | 2 to 7 station IDs to call together when pressed, turning the button into a [conference key](#conference-keys). Use at most one of `page`, `station_id` and `station_ids`. |

### GeoPageDivider

A visual divider line used to separate sections.

| Field         | Type   | Required | Description                                               |
| :------------ | :----- | :------- | :-------------------------------------------------------- |
| `orientation` | String | Yes      | Line orientation: `"horizontal"` or `"vertical"`.         |
| `thickness`   | Number | Yes      | Line thickness in pixels (> 0).                           |
| `color`       | String | Yes      | CSS color (e.g., `"#000000"`, `"rgb(0,0,0)"`, `"black"`). |
| `oversize`    | Number | No       | Extension beyond container bounds in pixels (> 0).        |

## Validation Rules

The following validation rules apply:

- `id` must be unique across the entire dataset
- `id` must start with the FIR's two-letter country code
- For Tabbed Profiles:
  - Must have at least one tab
  - Each tab must have a non-empty label
  - Each page must have at least one row
- For Geo Profiles:
  - Must have a valid direction (`"row"` or `"col"`)
  - Must have at least one child node
  - All size values (`height`, `width`) must match pattern `^\d+(\.\d{1,5})?(%|rem)$`
  - All numeric values (padding, gap, size, thickness) must be appropriate to their type (non-negative or positive)
- Labels:
  - Can be provided as a single string or an array of strings
  - Can have up to 3 lines
  - Geo button labels must have at least 1 line
  - Direct access key labels can be empty (for blank keys)
- `station_id` references must exist in the stations configuration
- Keys and geo buttons carry at most one of `station_id`, `station_ids` and `page`
- `station_ids` lists 2 to 7 different stations, and each of them must exist in the stations configuration of any FIR
- `mixed_view_phone_columns` and `mixed_view_radio_columns`:
  - Must be at least 1 and at most 255
  - Only allowed on tabbed profiles
  - Require `view` to be `"split"` or `"cycle"`; a profile with `"page"` or no `view` is rejected
  - Cannot both be set on the same profile

## Common Pitfalls

When configuring profiles, watch out for these issues:

- **Invalid station references**: Ensure all `station_id` and `station_ids` values reference existing stations in your stations configuration.
- **Oversized conference keys**: A conference key can list at most 7 stations, because with default server settings a call holds at most 8 controllers, including the one pressing the key.
- **Size unit format**: Container sizes must include the unit (`%` or `rem`), e.g., `"100%"` not `"100"`.
- **Empty geo button labels**: Geo buttons require at least one line in their label (unlike direct access keys which can be blank).
- **Negative values**: Padding, gap, size, and thickness values must be non-negative (or positive where specified).
- **Invalid flexbox values**: Use only the documented values for `justify_content` and `align_items`.

## Examples

You can find simple examples for different types of profiles below.

For a more comprehensive [Geo Profile example](#geo-profile), see the [`LOVV` profile](../../dataset/LO/profiles/LOVV.json).  
For a more comprehensive [Tabbed Profile example](#tabbed-profile), see the [`LOWW` profile](../../dataset/LO/profiles/LOWW.json).

### Simple tabbed profile

This example defines a basic tabbed profile with one tab containing a 4-row grid of keys.

![Simple tabbed profile example](../images/example_simple_tabbed.png "Simple tabbed profile example")

```json
{
  "id": "LOWW",
  "type": "Tabbed",
  "tabs": [
    {
      "label": "Ground",
      "page": {
        "rows": 4,
        "keys": [
          {
            "label": ["LOWW", "Delivery"],
            "station_id": "LOWW_DEL"
          },
          {
            "label": ["LOWW", "Ground"],
            "station_id": "LOWW_GND"
          },
          {
            "label": ["LOWW", "Tower"],
            "station_id": "LOWW_TWR"
          },
          {
            "label": []
          }
        ]
      }
    }
  ]
}
```

What this means in practice:

- The profile is identified as `LOWW` and can be referenced by positions
- It displays a single tab labeled "Ground"
- The tab contains a 4-row grid with three active keys and one blank key
- Each active key has a two-line label and calls the corresponding station when pressed
- The blank key (empty label array) occupies space but is not callable

### Multi-tab profile

This example shows a tabbed profile with multiple tabs for different operational areas.

![Multi-tab profile example](../images/example_multi_tabbed.png "Multi-tab profile example")

```json
{
  "id": "LOWW",
  "type": "Tabbed",
  "tabs": [
    {
      "label": "Aerodrome",
      "page": {
        "rows": 3,
        "keys": [
          {
            "label": ["LOWW", "Delivery"],
            "station_id": "LOWW_DEL"
          },
          {
            "label": ["LOWW", "Ground"],
            "station_id": "LOWW_GND"
          },
          {
            "label": ["LOWW", "Tower"],
            "station_id": "LOWW_TWR"
          }
        ]
      }
    },
    {
      "label": "Approach",
      "page": {
        "rows": 2,
        "keys": [
          {
            "label": ["LOWW", "Approach"],
            "station_id": "LOWW_APP"
          },
          {
            "label": ["LOWW", "Arrival"],
            "station_id": "LOWW_F_APP"
          }
        ]
      }
    }
  ]
}
```

What this means in practice:

- The profile has two tabs that controllers can switch between
- The "Aerodrome" tab contains a 3-row grid with ground operations keys
- The "Approach" tab contains a 2-row grid with approach control keys
- Controllers can quickly navigate between different operational contexts

### Basic geo profile

This example demonstrates a simple geo profile using a vertical container layout.

![Basic Geo Profile example](../images/example_basic_geo.png "Basic Geo Profile example")

```json
{
  "id": "LOVV",
  "type": "Geo",
  "direction": "col",
  "height": "100%",
  "width": "100%",
  "gap": 8,
  "children": [
    {
      "direction": "row",
      "gap": 8,
      "padding": 2,
      "children": [
        {
          "label": ["LOVV", "N5"],
          "size": 10,
          "page": {
            "rows": 2,
            "keys": [
              {
                "label": ["LOVV N5"],
                "station_id": "LOVV_N5"
              },
              {
                "label": ["LOVV N6"],
                "station_id": "LOVV_N6"
              }
            ]
          }
        },
        {
          "label": ["LOVV", "S5"],
          "size": 10,
          "page": {
            "rows": 2,
            "keys": [
              {
                "label": ["LOVV S5"],
                "station_id": "LOVV_S5"
              },
              {
                "label": ["LOVV S6"],
                "station_id": "LOVV_S6"
              }
            ]
          }
        },
        {
          "label": ["FMP"],
          "size": 10,
          "station_id": "LOVV_FMP"
        }
      ]
    }
  ]
}
```

What this means in practice:

- The profile uses a geometric layout instead of fixed tabs
- The root container is a vertical column (`"col"`) that fills the full available space
- Inside is a horizontal row (`"row"`) containing two equally sized buttons (`size: 10`)
- Each button opens a nested direct access page when pressed
- The nested pages contain grids of station keys for different sectors
- The "FMP" button calls the `LOVV_FMP` station directly instead of opening another page with keys for calling

### Subpage definition

This example shows a profile with a key that opens another page (subpage) instead of calling a station.

```json
{
  "id": "LOWW",
  "type": "Tabbed",
  "tabs": [
    {
      "label": "EC",
      "page": {
        "rows": 4,
        "keys": [
          {
            "label": ["Other", "Sectors"],
            "page": {
              "rows": 4,
              "keys": [
                {
                  "label": ["LOVV", "W_CTR"],
                  "station_id": "LOVV_W_CTR"
                },
                {
                  "label": ["LOVV", "S_CTR"],
                  "station_id": "LOVV_S_CTR"
                }
              ]
            }
          }
        ]
      }
    }
  ]
}
```

What this means in practice:

- The profile contains one tab with a single key
- The key is labeled "Other Sectors"
- When pressed, it replaces the current grid with a new 4-row grid
- The new grid contains keys for `LOVV_W_CTR` and `LOVV_S_CTR`
- This allows creating hierarchical menus of stations

### Conference key definition

This example shows a profile with a [conference key](#conference-keys) next to the regular keys of
the stations it calls.

```json
{
  "id": "LOWW",
  "type": "Tabbed",
  "tabs": [
    {
      "label": "Approach",
      "page": {
        "rows": 4,
        "keys": [
          {
            "label": ["LOWW", "Approach"],
            "station_id": "LOWW_APP"
          },
          {
            "label": ["LOWW", "Arrival"],
            "station_id": "LOWW_F_APP"
          },
          {
            "label": ["LOWW", "Tower"],
            "station_id": "LOWW_TWR"
          },
          {
            "label": ["APP", "CONF"],
            "color": "lagoon",
            "station_ids": ["LOWW_APP", "LOWW_F_APP", "LOWW_TWR"]
          }
        ]
      }
    }
  ]
}
```

What this means in practice:

- The first three keys each call a single station
- The "APP CONF" key calls `LOWW_APP`, `LOWW_F_APP` and `LOWW_TWR` together, as far as they are
  online and not covered by the controller pressing the key
- Everyone who answers joins the same call
- A geo button becomes a conference button the same way, by listing its stations in `station_ids`

### Client page definition

This example shows a profile with a page that displays a dynamic list of online clients.

```json
{
  "id": "LOWW",
  "type": "Tabbed",
  "tabs": [
    {
      "label": "CWP",
      "page": {
        "rows": 6,
        "client_page": {
          "include": ["LO*", "ED*"],
          "exclude": ["LON*", "*_GND"],
          "grouping": "Fir",
          "priority": ["*_CTR", "*_APP"]
        }
      }
    }
  ]
}
```

What this means in practice:

- The profile contains a tab that shows a client list
- The page will automatically populate with online clients
- Only callsigns starting with `LO` or `ED` are included
- Callsigns starting with `LON` as well as all Ground positions are excluded
- Clients are grouped by their FIR (first 2 letters of callsign)
- Centers and Approach units are shown first in the list

## Component Visuals

### Direct Access Page states

![Direct Access Page states](../images/direct_access_page.png "Direct Access Page states")

The screenshot above shows a direct access page with three different states:

- **Station online, covered by own position**: The DA key is active with grey text (e.g., `380 E6 PLC`)
- **Station online, covered by different position**: The DA key is active with black text (e.g., `APP VB PLN`)
- **Station defined, but currently not covered by any position**: The DA key is inactive with black text (e.g., `APP VD1 PLN`)
- **Station not defined**: The DA key is inactive with grey text (see [Tabbed Profile](#tabbed-profile), e.g., `PRA LW EC`)

### Client Page

![Client Page Grouping - FIR](../images/client_page_fir.png "Client Page Grouping - FIR")

Client page grouped by FIR (two letters)

![Client Page Grouping - ICAO](../images/client_page_icao.png "Client Page Grouping - ICAO")

Client page grouped by ICAO (four letters)

![Client Page](../images/client_page.png "Client Page")

List of clients prioritized and displayed as per [Client Page Configuration](#client-page-configuration)

### Button Colors

![Button Colors](../images/button_colors.png "Button Colors")

The colors of the fourth and fifth row cannot be used as a custom button color. They are provided for reference only.
