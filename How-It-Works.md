## Message Processing
1. Connects to an MQTT broker and subscribes to a topic (default: `qingping/#`).
2. Processes two types of messages:
   - **Type 17**: Sensor data messages (temperature, humidity, etc.)
   - **Type 13**: Diagnostic messages (WiFi status, device version, etc.)
3. Extracts data and formats it into InfluxDB points with tags and fields.
4. Writes data to InfluxDB for further analysis.

## Data Structure
### Sensor Data Points
- **Measurement**: `sensor`
- **Tags**: `device_mac`
- **Fields**: `temperature`, `humidity`, `co2`, `pm25`, `pm10`, `battery`

### Diagnostic Data Points
- **Measurement**: `diagnostic`
- **Tags**: `device_mac`, `sw_version`, `module_version`, `hw_version`, `wifi_ap_name`, `wifi_ap_mac`
- **Fields**: `wifi_signal`, `wifi_channel`, `timezone`