# Scooter dashboard

Live battery and range, time to 90% while charging, last seen reading when the scooter is off, and long-term mileage and battery graphs.

## Setup
1. In both YAML files, replace `myscooter` with your scooter's entity prefix (e.g. `sensor.<prefix>_battery_level`).
2. Optional charger control: replace `switch.scooter_charger`, `sensor.scooter_charger_power` and `notify.mobile_app_your_phone` with your smart plug and phone. Without a smart plug, delete the two charger tiles and the "stop at 90%" automation.
3. Add `scooter-package.yaml` as a [package](https://www.home-assistant.io/docs/configuration/packages/) and restart Home Assistant. It creates `sensor.scooter_last_battery`, which keeps the last reading while the scooter is off.
4. Create a new dashboard and paste `scooter-dashboard.yaml` into the raw configuration editor.

The 90% stop only works while the scooter is being read. It is a convenience, not a safety cut-off.
