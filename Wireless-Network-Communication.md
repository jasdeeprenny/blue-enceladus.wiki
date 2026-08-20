# Wireless Communication Architecture

The system uses a Wi-Fi-based MQTT publish/subscribe architecture.

MQTT is a lightweight publish/subscribe messaging protocol well suited to embedded and IoT systems due to its low communication overhead and support for multiple subscribers.

The Raspberry Pi acts as:
- ADS-B gateway node 
- MQTT broker host

The MQTT broker running on the Raspberry Pi manages message routing between nodes. The Raspberry Pi publishes decoded aircraft telemetry, while the ESP32-C3 publishes processed risk and alert information. The M5 Core2 subscribes to alert commands and publishes node status information. Dashboard clients subscribe to relevant topics to receive telemetry and risk updates in real time.

The required data rate for the system is relatively low because ADS-B telemetry consists of small JSON messages transmitted periodically. Telemetry updates will be published at approximately 1-10 Hz depending on aircraft activity and processing requirements.

### Further improvement using TLS

The Wireless Network Communication were improved to also incorporate Transport Layer Security (TLS) using a broker CA certificate that is held by all nodes within the Skyguard ecosystem, allowing secure communication of processed telemetry data to ensure that the position of the use, encoded in the data is private. Further only authenticated users can connect to system in the case of there being multiple actuator nodes, while also maintaining data integrity. 

# Message Protocol Diagram
![](https://raw.githubusercontent.com/jasdeeprenny/blue-enceladus/main/images/msg_protocol.png)