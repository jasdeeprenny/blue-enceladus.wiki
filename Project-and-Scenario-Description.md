# Skyguard - ADS-B-Based Aircraft Awareness and Advisory Alert System for Safer Drone Operations

![](https://csse4011-gitea.uqcloud.net/s4748671/blue-enceladus/raw/branch/main/images/radar.jpg)

## Project and Scenario Description

Skyguard is a local airspace awareness system designed for drone flyers operating in open outdoor areas. When flying a drone, one of the key safety concerns is knowing whether crewed aircraft are nearby or approaching the operating area. Skyguard provides an additional situational-awareness layer by monitoring real aircraft ADS-B broadcasts and warning the drone operator when an aircraft may enter the local airspace.

In a typical use case, a drone team sets up SkyGuard beside their launch area before flight. The system establishes the drone operating zone using its local GNSS position, then continuously monitors nearby ADS-B-equipped aircraft. Instead of only showing raw aircraft locations, SkyGuard interprets the aircraft data from the perspective of the drone operator: how far away the aircraft is, what direction it is coming from, whether it is entering the protected area, and whether it is predicted to pass close to the flight zone.

If an aircraft is detected nearby or predicted to approach the geofenced operating area, SkyGuard classifies the situation as safe, warning, or danger. The operator receives this information through a web dashboard showing a radar-style airspace view, aircraft table, geofence boundary, closest-approach prediction, and alert history. A separate M5 Core2 alert node provides local audible and visual warnings, allowing the drone team to quickly pause, land, or delay flight if needed.

### Project Design Overview
The system uses a TV tuner (RTL2832U) RTL-SDR receiver connected to a Raspberry Pi SDR gateway. The Raspberry Pi receives ADS-B signals using dump1090, extracts useful aircraft telemetry, and publishes simplified aircraft messages to an MQTT broker. An ESP32-C3 DevKitM running Zephyr acts as the main embedded compute node. It subscribes to the raw ADS-B aircraft messages, reads the drone operating site location from a GNSS module, calculates distance, bearing, aircraft approach risk, closest point of approach, and classifies the risk level. The processed risk messages are then published back to the MQTT broker. A web dashboard and an M5 Core2 actuator node subscribe to these MQTT messages and display alerts to the drone operator.

### Algorithm Implemented

SkyGuard’s main prediction algorithm is the Closest Point of Approach (CPA) calculation. 
1. The ESP32-C3 converts each aircraft’s ADS-B latitude/longitude into a local coordinate frame relative to the GNSS-defined drone operating site, then uses the aircraft’s speed and track angle to estimate its future path. 
2. From this, the system predicts how close the aircraft will pass to the operating area and how soon that closest approach will occur. This allows SkyGuard to warn the drone operator before an aircraft actually enters the geofence. 
3. If received ADS-B positions are noisy or inconsistent, a Kalman filter can be applied to smooth aircraft position and velocity estimates before CPA and risk classification are performed.

### System Validation

The system was validated by comparing raw aircraft data against processed dashboard outputs and actuator responses. Successful operation was confirmed when aircraft appeared on the map and updated in real time, risk levels were displayed in the processed table, and actuator commands were generated from the processed data. Testing shows the full pipeline works from ADS-B input through to visual and embedded output.
