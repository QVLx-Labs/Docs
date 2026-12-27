---
title: '# Architecture Studio'
excerpt: >-
  The Studio opens on a catalog of system templates. Each template is a graph of
  components and the connections between them, with a realistic initial set of
  enabled dimensions.
deprecated: false
hidden: false
icon: 🎩
metadata:
  robots: index
---
## Catalog

| Domain     | Count | Examples                                                                   |
| ---------- | ----- | -------------------------------------------------------------------------- |
| Automotive | 12    | Central Gateway, ADAS, BMS, Telematics, Key Fob, Cluster, Radar, LiDAR     |
| Medical    | 12    | Infusion Pump, Patient Monitor, Ventilator, Implantable, AED, Insulin Pump |
| Industrial | 13    | PLC, HMI, Robot, Safety Controller, CNC, SCADA RTU, VFD                    |
| Energy     | 10    | Smart Meter, Solar Inverter, EV Charger, Substation IED, BESS              |
| IoT        | 10    | Security Camera, Door Lock, Thermostat, Wearable, Edge Gateway             |
| Aerospace  | 6     | Avionics Computer, UAV Flight Controller, Satellite Payload                |
| Networking | 6     | Enterprise Router, Firewall, Managed Switch, SD-WAN                        |
| Consumer   | 6     | Printer, NAS, Wi-Fi Router, Smart TV, Game Console                         |
| Building   | 5     | Access Control, HVAC, Fire Alarm, Elevator                                 |
| Payment    | 5     | Payment Terminal, ATM Controller, Kiosk, SoftPOS                           |

The catalog is a review aid. It is not a certification claim.

## Canvas

Click a template to load it. The canvas draws each component as a node and each connection as a line. Solid lines are marked encrypted. Dashed lines are not. Click a node to select it.

Component types include MCU, secure element, sensor, radio, storage, interface, power, external, FPGA, and DSP.

## Dimensions

With a component selected, the right panel lists the hardening dimensions that apply to that component type. Each dimension has a category, a severity, a short description, a mitigation, and a reference to a standard or guidance document. Filter by category or by text. Click a row to enable or disable it.

| Severity | Examples                                         |
| -------- | ------------------------------------------------ |
| Critical | Secure boot, authenticated updates, locked debug |
| High     | Memory protection, quality RNG, tamper detection |
| Medium   | Measured boot, SBOM publication, secure logging  |
| Low      | Additional measures that complete the model      |

## The score

The posture score is derived from the ratio of enabled dimensions to applicable dimensions, with penalties for remaining critical and high gaps. A higher score means more of the applicable catalog is enabled and fewer high-severity gaps remain.

The score describes the model. It is not a measurement of a device.

## Next

Continue with [Working a Design](/docs/grayhat-working-a-design).
