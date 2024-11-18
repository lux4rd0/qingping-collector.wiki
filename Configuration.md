# Configuration Parameters

| Parameter               | Description                            | Default               | Required | Example                   |
|--------------------------|----------------------------------------|------------------------|----------|---------------------------|
| **MQTT Settings**        |                                        |                        |          |                           |
| `MQTT_BROKER_ADDRESS`    | Address of the MQTT broker             | -                      | Yes      | `mqtt.example.com`        |
| `MQTT_BROKER_PORT`       | Port number for MQTT broker            | `1883`                 | No       | `1883`                    |
| `MQTT_USERNAME`          | Username for MQTT authentication       | -                      | Yes      | `mqttuser`                |
| `MQTT_PASSWORD`          | Password for MQTT authentication       | -                      | Yes      | `password123`             |
| `MQTT_TOPIC`             | MQTT topic for subscription            | `qingping/#`           | No       | `qingping/#`              |
| **InfluxDB Settings**    |                                        |                        |          |                           |
| `INFLUXDB_URL`           | InfluxDB server URL                    | `http://localhost:8086/`| Yes      | `http://influxdb:8086/`   |
| `INFLUXDB_TOKEN`         | Token for InfluxDB                     | -                      | Yes      | `your-token`              |
| `INFLUXDB_ORG`           | InfluxDB organization                  | -                      | Yes      | `myorg`                   |
| `INFLUXDB_BUCKET`        | InfluxDB bucket for data               | -                      | Yes      | `qingping`                |