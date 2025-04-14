Welcome to the librescoot wiki!

# Installation

TBD

# Integrate your scooter into Home Assistant

Follow the steps to add your scooter data to Home Assistant.

1. Replace `:id` with your scooter ID from Sunshine Cloud
2. Replace `:token` with your authentication token from Sunshine Cloud
3. Append Home Assistant's `configuration.yml` with the following content:

```yaml
rest:
  - resource: "https://sunshine.rescoot.org/api/v1/scooters/:id"
    method: GET
    headers:
      Authorization: "Bearer :token"
    scan_interval: 21600  # run every 6 hours
    sensor:
      - name: "Scooter Odometer"
        unique_id: "scooter_odometer"
        value_template: "{{ value_json.odometer | float / 1000 }}"
        unit_of_measurement: "km"

      - name: "Scooter Aux Battery Level"
        unique_id: "scooter_aux_level"
        value_template: "{{ value_json.batteries.aux.level }}"
        unit_of_measurement: "%"

      - name: "Scooter CBB Battery Level"
        unique_id: "scooter_cbb_level"
        value_template: "{{ value_json.batteries.cbb.level }}"
        unit_of_measurement: "%"

      - name: "Scooter Last Seen Timestamp"
        unique_id: "scooter_timestamp"
        value_template: "{{ value_json.last_seen_at }}"
        device_class: timestamp
```

4. Restart Home Assistant

This creates many sensors which you can use, e.g. creating your scooter dashboard.