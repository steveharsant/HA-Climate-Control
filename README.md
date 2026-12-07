# HA Climate Control

Automatic per-room climate control for Home Assistant, in a single Lovelace card.

<p>
  <img src="https://raw.githubusercontent.com/steveharsant/HA-Climate-Control/main/images/card.png" alt="HA Climate Control card" width="380" valign="top">
  <img src="https://raw.githubusercontent.com/steveharsant/HA-Climate-Control/main/images/card-more-settings.png" alt="HA Climate Control card with more settings open" width="380" valign="top">
</p>

Point the card at any `climate` entity. If the room has not been set up yet, the card shows a **Set up this room** button that creates everything it needs:

- 10 helpers (`input_boolean`, `input_number`, `input_datetime`, `input_select`, `timer`) named `<room>_hvac_*`
- 1 automation (`room_hvac_<room>`) that does the thermostat control

After setup the card becomes the control panel for that room:

- Mode buttons (Off / Heat / Cool / Fan)
- **Timer** (shown while the A/C is on): 15m, 30m, 1h, 2h, 3h or 5h. While it runs, Auto control leaves the A/C alone, so you can set it by hand. When it ends (or you press **Cancel**), Auto control takes over again: it heats or cools if the room is out of range, otherwise it switches the A/C off. With Auto control off, the A/C switches off when the timer ends.
- **Auto control** switch – when off, the rest of the card is hidden
- One dual-handle **comfort range** slider: heat below the low handle, cool above the high handle
- **More settings** (collapsed by default): how far past the limit to keep heating or cooling, optional fan-only start time, optional off time

## Installation (HACS)

1. HACS → ⋮ → **Custom repositories** → add `https://github.com/steveharsant/HA-Climate-Control`, category **Dashboard**.
2. Install **HA Climate Control** and reload the browser.
3. HACS adds the resource automatically (`/hacsfiles/HA-Climate-Control/ha-climate-control.js`). If you use YAML dashboards, add it manually as a `module`.

## Usage

Add the **HA Climate Control** card from the card picker (it has a visual editor), or in YAML:

```yaml
type: custom:smart-room-hvac-card
climate: climate.guest
temperature: sensor.guest_inside_temperature   # optional
name: Guest Room                               # optional
expanded: false                                # optional
```

The first time you open the card for a room, choose the fan speed / preset / swing the automation should apply when it starts heating or cooling, then press **Set up this room**. Setup needs an administrator account. It is safe to press again if something fails – existing helpers are reused.

`custom:room-hvac-card` (**HA Climate Control (manual helpers)** in the picker – the control panel on its own) is also registered for rooms whose helpers you made by hand; it takes `climate`, `prefix` (helper prefix, e.g. `guest_hvac`), optional `temperature`, `name`, `expanded` and an `entities` map to override individual helper ids.

### Rooms set up before v0.2.0

Rooms set up with an earlier version have no timer yet. The card shows **Add timer to this room** (administrators only). It rewrites the room's automation – keeping the fan speed, preset, swing and temperature source it already uses – and creates `timer.<room>_hvac_override`. Rooms that use the older *Room HVAC* blueprint are moved to the card's own automation in the same step.

## How it works

The settings live in Home Assistant helpers, so they survive restarts and can be used in other automations. The generated automation triggers on the temperature, any setting change, the two schedule times, and the timer ending or being cancelled. It does nothing while the timer runs. Auto control starts **off** after setup.

## Licence

GPL-3.0
