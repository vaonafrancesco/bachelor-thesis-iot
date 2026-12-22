# Safeguarding Urban Greenery via Internet of Things
**Design of a Wireless Architecture for Tree Collapse Prevention**

Bachelor's Thesis in Computer, Communications and Electronic Engineering (L-8) — **University of Trento**, November 2026.

📄 **[Download Full Thesis (PDF)](./thesis.pdf)**

## Overview
Design and experimental validation of an end-to-end, low-power IoT wireless architecture for continuous urban tree stability monitoring and collapse prevention.

- **Edge Node:** ESP32 + LSM6DS3TR-C IMU (104 Hz sampling), on-device signal processing (independent 1D scalar Kalman filters on Pitch/Roll + Welford online variance in O(1) time and 12 B RAM).
- **Wireless & Cloud Pipeline:** ESP-NOW (<20 ms alert transmission), LTE gateway with LittleFS local buffering and asynchronous MQTT QoS 0 with application-level deduplication.
- **Backend, App & Security:** Laravel + MySQL 8.0 event-driven backend, Flutter mobile app for field provisioning, hardware-gated BLE (reed switch) with SHA-256 authentication.
- **Validation:** 100% specificity across 28,343 consecutive real observation windows (7-hour outdoor storm campaign, gusts up to 43 km/h) plus trace-driven synthetic fault injection.
