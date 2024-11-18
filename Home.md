# Qingping Air Monitor Lite MQTT to InfluxDB Collector

Welcome to the ** Qingping Air Monitor Lite MQTT to InfluxDB Collector** project! This tool allows you to collect, process, and analyze real-time environmental and diagnostic data from Qingping Air Monitor Lite. By leveraging the power of **MQTT** for data transmission and **InfluxDB** for time-series storage, this solution provides a robust and scalable setup for monitoring environmental conditions.

![](https://labs.lux4rd0.com/wp-content/uploads/2024/11/qingping_air_quality_overview.png)


---

## **Key Features**

- **Real-Time Data Collection**  
  Collects sensor data such as temperature, humidity, CO2 levels, PM2.5/PM10, and battery status.
  
- **Device Diagnostics**  
  Collects diagnostic data, including WiFi signal strength, channel, AP details, and device versioning.

- **Seamless Integration**  
  Works with any **MQTT broker** and **InfluxDB** instance for secure and efficient data handling.

- **Error Handling & Recovery**  
  Built-in reconnection logic and robust error handling to ensure continuous operation.

- **Secure & Configurable**  
  Supports **MQTT v5**, **TLS encryption**, and customizable logging levels.

- **Performance Optimizations**  
  Batched writes to InfluxDB, reducing overhead and ensuring efficient data storage.

---

## **How It Works**

1. **Connects to MQTT Broker**  
   Subscribes to Qingping data streams via the `qingping/#` topic.

2. **Processes Data**  
   Handles two types of messages:
   - **Sensor Data (Type 17)**: Environmental metrics.
   - **Diagnostic Data (Type 13)**: Device and network diagnostics.

3. **Stores Data in InfluxDB**  
   Writes structured data points to InfluxDB with relevant tags and fields for easy querying and visualization.

---

## **Why Use This Collector?**

- **Scalability**: Collect data from multiple Qingping devices simultaneously.
- **Flexibility**: Works with any MQTT-compatible device and broker setup.
- **Actionable Insights**: Store and analyze time-series data using powerful tools like Grafana for visualization.
- **Enhanced Privacy**: Use your **local MQTT broker** to keep data within your network.

---

## **Get Started**

### 1. [Configure Your Qingping Devices](setup-devices)  
Redirect your Qingping devices to your local MQTT broker for full control over data streaming.

### 2. [Deploy with Docker](deployment)  
Set up the collector using Docker Compose for a fast and reliable deployment.

---

## **Useful Links**

- [Configuration Parameters](configuration)  
- [Additional Resources](additional-resources)  
