# Setting Up Qingping Devices to Publish to Local MQTT

### Step 1: Request Private MQTT Access
- Contact Qingping to enable **Private MQTT** for your devices.  
  For details, refer to their [Private MQTT Protocols Guide](https://developer.qingping.co/private/communication-protocols/public-mqtt-json).

### Step 2: Set Up Local MQTT Broker
- Choose a broker like **Mosquitto**, **EMQX**, or **HiveMQ**.
- Configure with:
  - Address: `tcp://192.168.x.x:1883`
  - Enable TLS if needed.

### Step 3: Configure Devices in Qingping Portal
1. **Login to Qingping Portal**.
2. **Select Your Devices**.
3. **Update MQTT Server Settings**:
   - Server: `tcp://<broker_address>:<port>`
   - Username and Password for your broker.
4. Save and Apply changes.