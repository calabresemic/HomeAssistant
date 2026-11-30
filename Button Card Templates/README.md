# Button Card Templates

Each file here is a [button-card](https://github.com/custom-cards/button-card) template file: a top-level map of `template_name: config`, ready to load by URL ([docs](https://custom-cards.github.io/button-card/stable/advanced/config-templates/)).

## Using them in a dashboard

Add `button_card_templates_url` at the top level of the dashboard's raw config (Edit dashboard → ⋮ → Raw configuration editor), next to `views:`:

```yaml
button_card_templates_url:
  - https://raw.githubusercontent.com/calabresemic/HomeAssistant/main/Button%20Card%20Templates/calendar_event_card.yaml
  - https://raw.githubusercontent.com/calabresemic/HomeAssistant/main/Button%20Card%20Templates/fuel_station_cards.yaml
views:
  ...
```

Then remove the matching entries from that dashboard's `button_card_templates:` block. Any template still defined inline wins over one loaded by URL, and later URLs in the list win over earlier ones.

Every button-card on the page loads each URL, so only list the files a dashboard actually uses.

## Templates

| File | Templates |
| --- | --- |
| `calendar_event_card.yaml` | `calendar_event_card` |
| `fuel_station_cards.yaml` | `fuel_station_card`, `triple_fuel_station_card` |
| `grocy_product_card.yaml` | `grocy_product_card` |
| `ostation_slot_card.yaml` | `ostation_slot_card` |
| `product_display.yaml` | `product_display` |
| `proxmox_cards.yaml` | `proxmox_qemu_card`, `proxmox_lxc_card`, `proxmox_node_card` |
| `room_card.yaml` | `room_card` |
| `weather_forecast_card.yaml` | `weather_forcast_card` |
