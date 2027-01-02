# Using the Arc Control monitoring API with Home Assistant

Arc Control can generate a Home Assistant configuration from a test of the monitoring API on your NAS. Start there so that the sensor names and available devices match your hardware.

## Set up monitoring

1. In Arc Control, open **Settings** and select the monitoring API. Enable only the groups you want to share, save, then run **Test**.
2. Check that the response shows a successful request and a recent measurement. Select **Home Assistant** to obtain the generated REST configuration.
3. Keep the token private. Store the complete authorization header value in Home Assistant’s `secrets.yaml` and reference it with `!secret`. Use a trusted HTTPS endpoint accessible from Home Assistant.
4. In `configuration.yaml`, add the generated resource to the existing `rest` list, or create that list if needed. Keep sensors for one NAS together under one resource. Remove unwanted sensors before loading the configuration.
5. Check the configuration in Home Assistant, then load it. After two polling intervals, confirm that readings change and the measurement timestamp advances.

## Minimal example

The example uses a single read-only request every 60 seconds. Define both referenced secrets in your own `secrets.yaml`. The first holds the full monitoring API URL shown in Arc Control. The second holds the word `Bearer`, a space and your token. Use a distinct resource and unique IDs for each NAS.

```yaml
rest:
  - resource: !secret arc_demo_monitoring_url
    headers:
      Authorization: !secret arc_demo_authorization
    scan_interval: 60
    timeout: 10
    sensor:
      - name: "Demo NAS CPU clock"
        unique_id: arc_demo_cpu_clock
        device_class: frequency
        unit_of_measurement: "MHz"
        state_class: measurement
        availability: >-
          {{ value_json is mapping and value_json.get('success') == true
             and value_json.get('system', {}).get('cpu', {}).get('clock') is number
             and -90 <= as_timestamp(now()) - (value_json.get('updated') | float(0)) <= 180 }}
        value_template: "{{ value_json.system.cpu.clock }}"
```

This example assumes the System group is enabled. The timestamp check allows for a small difference between clocks and rejects readings older than three minutes. Adjust it if you change the data collection interval.

## Choose complementary sensors

Check the entities already provided by [Synology DSM](https://www.home-assistant.io/integrations/synology_dsm/), including disabled ones. A useful starting set includes CPU frequency, CPU temperature, populated fan headers, disk activity, reported SATA power states, free volume space and the health checks. Keep missing or unsupported values unavailable. A missing fan reading and a measured zero RPM have different meanings.

In our installation, we used a local collector with certificate pinning. We tested the monitoring API and the resulting Home Assistant entities. The YAML snippet above illustrates the built-in REST alternative.

[Home Assistant REST documentation](https://www.home-assistant.io/integrations/rest/) · [Using secrets](https://www.home-assistant.io/docs/configuration/secrets/)

## Dashboard concepts

These mockups use synthetic data. They show how monitoring data could look in Home Assistant. The menu illustrates possible navigation. Management actions are outside the read-only API.

**Desktop**

![Desktop Home Assistant concept with a hardware diagram, CPU, fans, storage and network readings](arc-desktop.png)

**Mobile**

<img src="arc-mobile.png" width="360" alt="Mobile Home Assistant concept with a single column of monitoring cards">
