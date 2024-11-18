# Deployment with Docker Compose

1. Create a `compose.yaml` file:
   ```yaml
   name: qingping-collector
   services:
     qingping_collector:
       command:
         - python
         - main.py
       container_name: qingping_collector
       environment:
         INFLUXDB_BUCKET: qingping
         INFLUXDB_ORG: YourOrg
         INFLUXDB_TOKEN: your-influxdb-token
         INFLUXDB_URL: http://your-influxdb-server:8086/
         LOG_LEVEL: INFO
         MAX_RECONNECT_DELAY: "60"
         MQTT_BROKER_ADDRESS: your-mqtt-broker
         MQTT_BROKER_PORT: "1883"
         MQTT_KEEPALIVE: "60"
         MQTT_PASSWORD: your-mqtt-password
         MQTT_TOPIC: qingping/#
         MQTT_USERNAME: your-mqtt-username
         TZ: America/Chicago
       image: lux4rd0/qingping-collector:latest
       restart: always
       networks:
         default: null
   networks:
     default:
       name: qingping-collector_default
   ```

2. Run the service:
   ```bash
   docker-compose up -d
   ```