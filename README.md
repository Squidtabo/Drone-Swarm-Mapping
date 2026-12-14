# Drone-Swarm-Mapping
![Centauri Prototype Drone](docs/Drone.jpg)
## Summary
**OSHE Drone Swarm Mapping** is a system of drones, mapping software, and communication technology aiming to become a low-cost alternative to commercial drone swarm mapping services. It uses the Centauri drone as a base, allowing users to build affordable, reusable drones specialized for drone swarm mapping that is compliant with FAA regulations. Data is then processed by the PyODM library, constructing an orthomosaic map for applications such as surveying large forests or farms.
## Architecture & Diagrams

### Component & Module Diagram
![Centauri Flight Controller Component and Module Diagram](docs/ComponentAndModuleDiagram.png)

### Flight Controller Activity Diagram
![Flight Controller Main Loop Activity Diagram](docs/ActivityDiagram.png)

## Bill(s) of Materials(s)

Drone BOM
| Part |	Order Size |	Req. Count |	Cost | Unit Cost | Optimal Cost |
| --- | --- | --- | --- | --- | --- |
| Brushless Motors | 4 |	4	| $36.99 | $9.25	| $36.99 |
| Propellers (2 CW, 2 CWW) |	8 |	4 |	$18.99 |	$2.37 |	$9.50 |
| Electronic Speed Controllers |	4 |	4 |	$37.99 |	$9.50 |	$37.99 |
| MPU-6050 IMU |	3 |	1 |	$11.79 |	$3.93 |	$3.93 |
| HC-12 |	1 |	1* |	$9.49 | <- | <- |
| TI.10.0111 433 MHz Antenna |	1 |	1 |	$7.19 | <- | <- |
| U.FL to SMA Coaxial Cable | 1 | 1 | $7.99| <- | <- |
| XT60 Connector | 1 | 1 | $7.99| <- | <- |
| 4S LiPo Battery | 1 | 1 | ? | <- | <- |
| LM2596 Buck Converter	| 1 |	1	| $12.99 |	$1.30 |	$1.30 |
| Raspberry Pi Pico	| 2	| 1*	| $13.13	| $6.57	| $6.57* |
| AKK BA3 | 1 | 1 |	$26.99 | <- | <- |
| Resistors | | | | | |
| Capacitors | | | | | |
| Ferrite Beads | | | | | |
| Wires & Solder | | | | | |

*Shared components with the drone and transceiver platform

Transceiver BOM
| Part |	Order Size |	Req. Count |	Cost | Unit Cost | Optimal Cost |
| --- | --- | --- | --- | --- | --- |
| Raspberry Pi Pico	| 2	| 1*	| $13.13	| $6.57	| $6.57* |
| HC-12 |	1 |	1* |	$9.49 | <- | <- |
| FLEXI-SMA-433 |	1 |	1 |	$5.34 | <- | <- |
| CP2102 | 2 | 1 | $9.99 | $5.00 | $5.00 |
| Wires & Solder | | | | | |

### Assembly
Due to a miscommunication, drone parts weren't *actually* ordered until relatively late in the semester. As such, the current prototype is still a WIP to be completed in tandem with the second drone next semester.
