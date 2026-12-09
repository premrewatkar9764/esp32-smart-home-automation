## IoT-Based Smart Home Automation Module (ESP32 + Blynk IoT)
4-channel remote appliance switching firmware over 2.4 GHz Wi-Fi using **ESP32 DevKit V1**, **Blynk IoT Cloud**, **PC817 optical isolation**, and a **5V electromagnetic relay module**.

### Pin Mapping
| Relay Channel | ESP32 GPIO | Virtual Pin | Default Boot State |
| :--- | :--- | :--- | :--- |
| Relay 1 | `GPIO 2 (D2)` | `V0` | `HIGH` (Relay OFF) |
| Relay 2 | `GPIO 4 (D4)` | `V1` | `HIGH` (Relay OFF) |
| Relay 3 | `GPIO 5 (D5)` | `V2` | `HIGH` (Relay OFF) |
| Relay 4 | `GPIO 18 (D18)` | `V3` | `HIGH` (Relay OFF) |

### Key Specifications
- **Observed Cloud-to-Relay Latency:** 350–600 ms over 2.4 GHz Wi-Fi
- **Isolation & Protection:** PC817 optocoupler stage + active-low safe boot initialization
- **Firmware Design:** Non-blocking `BLYNK_WRITE()` callbacks with cloud state synchronization
