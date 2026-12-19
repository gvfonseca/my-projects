# Fault-Tolerant Drive-by-Wire Car

**Yash Watal, Gustavo Fonseca, Yuyang Wu** · 18-649 Distributed Embedded Systems, Carnegie Mellon University (Fall 2026)

<table>
  <tr>
    <td width="38%"><img src="./media/demo.gif" alt="The car driving across the lab floor" width="100%"></td>
    <td width="62%"><img src="./images/car_photo.jpg" alt="The car with our custom PCB mounted on the chassis" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><i>Driving the car from a steering wheel (<a href="./media/demo.mov">full video</a>)</i></td>
    <td align="center"><i>The custom PCB on the chassis, connected to the Raspberry Pi by the ribbon cable</i></td>
  </tr>
</table>

## Description

A tabletop car with no mechanical link between the driver and the wheels. A Logitech steering wheel and pedals on a laptop send commands over Wi-Fi to a Raspberry Pi "cockpit". The Pi turns them into control frames on **two redundant CAN buses**. Two STM32 zone controllers on those buses drive the car: the front one steers, the rear one runs the motors.

The aim was to build it the way a real vehicle network is built: deadlines on every path, a defined safe state for every fault, and no single failure that can make the car do something the driver didn't ask for. We designed the full stack ourselves, from a custom 4-layer PCB to the real-time firmware and a Raft consensus layer that runs over CAN.

**Highlights**
- **Custom 4-layer PCB** (250 × 118 mm, 280+ parts) that holds the whole car's electronics: power, two STM32 zone controllers, six CAN interfaces, and the Pi interface
- **Dual CAN buses with relaying**: the car keeps driving through any single bus fault, and through any double fault that still leaves a path through a third node
- **Brake command in 700 µs** end to end (1.18 ms when relayed through a third node), against a 2 ms deadline, measured on the oscilloscope
- **Raft consensus over CAN**: the nodes elect a leader, keep a replicated log of faults and link changes, and share one global clock
- **Fail-safe by design**: on any fault the rear zone brakes, the steering centers, and hazards flash. Bus and node failures are detected within 44 to 90 ms, and the car recovers on its own once the fault clears

## System Architecture

![System architecture](./diagrams/system_architecture.svg)

- **N1, Cockpit (Raspberry Pi 4, Linux):** reads the wheel packets and sends CRC-protected control frames on both buses. It also drives the blinkers and monitors the health of the whole network.
- **N2, Front zone (STM32F401RE, Zephyr RTOS):** steering servo with current sensing, front blinkers.
- **N3, Rear zone (STM32F401RE, Zephyr RTOS):** two DC motors through an H-bridge, a speed PID loop on the wheel encoders, current sensing for each motor, rear blinkers.
- Every node sends a heartbeat on both buses every 20 ms. Each node tracks which peers it hears on which bus, and any node can relay frames from one bus to the other when a link is down.

## Hardware: Custom PCB

We replaced the breadboards and Nucleo dev boards with one board for the whole car. The schematic is organized in four sheets: Power, Cockpit, Steering, and Drivetrain. The board was laid out in KiCad, passed DRC, and was fabricated and assembled for the final demo.

![PCB hardware block diagram](./diagrams/pcb_hardware_blocks.svg)

**Design points**
- **Power:** a 12 V battery comes in through an XT60 connector, a 12 A fuse, and a P-MOSFET for reverse-polarity protection. Three TPS564252 buck converters make 5 V (Pi), 3.3 V (logic and CAN), and 8 V (servo). The raw 12 V feeds the L298P H-bridge.
- **CAN:** each node has two MCP2515 controllers and two SN65HVD230 transceivers, one pair per bus, each with its own 16 MHz crystal. On-board slide switches can cut either bus or toggle its 120 Ω termination, so faults can be injected by hand during testing.
- **Sensing:** an INA180 with a 40 mΩ shunt measures servo current. Two ACS712 Hall-effect sensors measure the current of each motor. Both feed overload trips in the firmware.
- **Stackup:** 4 layers, with a solid ground plane on In1 and a 3.3 V plane on In2. Signals run mostly on the outer layers.
- **Testability:** 48 labeled test points on every CAN TX/RX line, status LED, and power rail, plus CAN probe headers and SWD headers. Every timing number below was measured with an oscilloscope at these test points.

<table>
  <tr>
    <td><img src="./images/pcb_3d_top.png" alt="3D render of the PCB, top view"></td>
  </tr>
  <tr>
    <td align="center"><i>Top view. Left: drivetrain zone (H-bridge, current sensors, STM32). Middle: Pi header and cockpit CAN. Right: steering zone (STM32, servo current sensing).</i></td>
  </tr>
  <tr>
    <td><img src="./images/pcb_3d_iso.png" alt="3D render of the PCB, angled view"></td>
  </tr>
  <tr>
    <td><img src="./images/pcb_copper_layers.png" alt="The four copper layers of the PCB"></td>
  </tr>
  <tr>
    <td align="center"><i>The four copper layers: top signals, ground plane, 3.3 V plane, bottom signals</i></td>
  </tr>
</table>

<details>
<summary><b>Schematic sheets</b> (click to expand)</summary>

**Power**
![Power schematic](./images/schematic_power.png)

**Cockpit (Raspberry Pi interface)**
![Cockpit schematic](./images/schematic_cockpit.png)

**Steering zone**
![Steering schematic](./images/schematic_steering.png)

**Drivetrain zone**
![Drivetrain schematic](./images/schematic_drivetrain.png)

</details>

## Software

![Software architecture](./diagrams/software_architecture.svg)

The firmware is about 20,000 lines of C and Python. It has three parts:

- **Zone controllers (Zephyr RTOS):** preemptive threads with priorities set from a response-time analysis. The CAN driver, relay, and command dispatch run above the actuator tasks, so a brake command never waits behind lower-priority work. Each frame is deduplicated across the two buses by (ID, sequence number) and checked with a CRC-8 and range checks. A hardware watchdog resets the MCU if the heartbeat or actuator task stops checking in.
- **Cockpit (Linux, C with SocketCAN):** real-time threads for the wheel input, CAN receive, and timers. CAN writes never block, so a dead bus fails fast instead of stalling the brake path. Linux socket priorities keep control frames ahead of bulk traffic in the transmit queue.
- **Shared distributed layer** (the same C sources built into all three nodes):
  - **Raft consensus:** leader election with pre-vote, log replication, and log compaction. The committed log records faults and link changes, and every node agrees on the current bus topology from it.
  - **Transport:** larger Raft messages are split into 8-byte CAN frames and reassembled. Bulk traffic sits at a lower CAN priority than control frames and heartbeats, and is limited in how many frames it can have in flight, so it never delays them.
  - **Global time sync:** the leader broadcasts a reference time every 20 ms. Followers slew small offset errors instead of stepping the clock, and estimate drift. A newly elected leader keeps the same clock.
  - **Routing:** the agreed link graph decides which node, if any, must relay frames between the buses.

![Fault handling state machine](./diagrams/fault_state_machine.svg)

## Results: Measured Timing

All paths were measured on the assembled PCB with an oscilloscope, from the event that starts the path to the output it drives.

| Path | Measured | Deadline |
|---|---:|---:|
| Brake: wheel packet at the Pi → H-bridge brake | **700 µs** | 2 ms |
| Brake, relayed through a third node | **1.18 ms** | 2 ms |
| Brake command at the zone → H-bridge brake | 55 µs | — |
| Steering, end to end | 13.2 ms | 50 ms |
| Test button → local fail state | 91 µs | 10 ms |
| Self-test command → fail-safe (brake + hazards) | 7.6 ms | 10 ms |
| Link loss → fail-safe | 90 ms | 100 ms |

Every measured path met its deadline. Before measuring, we ran a worst-case response-time analysis of every task and CAN frame. It flagged the 2 ms brake chain as at risk and proposed four fixes. We implemented the simplest one, raising the SPI clock to the CAN controllers to 5.25 MHz, and the measured chains met every deadline with margin.

## Skills Used

PCB design (KiCad, 4-layer, power and mixed-signal layout), embedded C, Zephyr RTOS, Linux SocketCAN, CAN bus, real-time scheduling and response-time analysis, distributed consensus (Raft), clock synchronization, fault-tolerant system design, motor control (PID), current sensing, oscilloscope debugging, Python

## Code Availability

This was a graded project for a course that is still offered, so the source code and design files are not public. Short excerpts or a walkthrough of the design are available on request.
