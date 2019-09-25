Welcome to the eewd wiki!

 
Config query

`host/devices/get_config.php?device_code_type=DEVT&config_id=0&config_type=l&device_code_version=v0.0.5-8-gd9e4587&Device_mac_id_str=2C3AE806C203`

Response
JavaScript Object Notation: application/json

```json
[{"config_id":"0","whether_update_available":"0","device_code_to_update_to":"v0.0.5-8-gd9e4587","device_code_type":"DEVT","server_host_address_data":"device1-eews.000webhostapp.com","server_host_port_data":"80","host_server_query_path":"\/devices\/insert_new_data.php?","server_host_address_config":"device1-eews.000webhostapp.com","server_host_port_config":"80","host_config_server_query_path":"\/devices\/get_config.php?","device_min_code_version":"0.0.3-3","device_max_code_version":"0.0.3-5","available_sensor_count":"3","sensor_current_enabled":"0","sensor_temperature_enabled":"1","sensor_vibration_enabled":"1","sensor_current_threshold_normal":"1","sensor_current_threshold_alert":"8","sensor_current_threshold_warning":"16","sensor_current_threshold_critical":"20","sensor_vibration_threshold_normal":"0.085","sensor_vibration_threshold_alert":"1","sensor_vibration_threshold_warning":"3","sensor_vibration_threshold_critical":"5","sensor_temperature_threshold_normal":"25","sensor_temperature_threshold_alert":"35","sensor_temperature_threshold_warning":"40","sensor_temperature_threshold_critical":"55","sensor_current_sample_time_duration":"400000","sensor_vibration_sample_time_duration":"80000","sensor_temperature_sample_time_duration":"0","sensor_current_total_time_duration":"1000","sensor_vibration_total_time_duration":"3300","sensor_temperature_total_time_duration":"0","sensor_current_buzzer_light_notify_level":"255","sensor_temperature_buzzer_light_notify_level":"255","sensor_vibration_buzzer_light_notify_level":"255","development_print_level":"0","device_id":"1"}]
```

----------

Data insert query

`host/devices/insert_new_data.php?sr=2&dt=0&time=0000-00-00T00:00:00&uptm=21231&temp_filter=35.26&temp_raw=35.26&curr_filter=0.00&curr_raw=0.00&accel_filter=0.03&accel_raw=0.00&device_code_type=DEVT&device_code_version=v0.0.5-8-gd9e4587&config_id=0&config_type=s&device_id=1`

Response
```json
[{"config_id":"0","whether_update_available":"0","device_code_to_update_to":"v0.0.5-8-gd9e4587","server_host_address_config":"device1-eews.000webhostapp.com","server_host_port_config":"80","host_config_server_query_path":"\/devices\/get_config.php?","device_id":"1"}]
```
