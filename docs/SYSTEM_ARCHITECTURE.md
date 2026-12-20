# System Architecture

The SAR Drone is a UAV-based search-and-rescue support concept intended to collect aerial observations and help a response team review, organize, and verify useful information. This is a reference architecture; update it to match the actual hardware and software selected.

## Layers
1. **Flight platform:** airframe, propulsion, battery, flight controller, navigation sensors, and safety mechanisms.
2. **Observation payload:** camera or other suitable sensor. RGB is one possible starting point; thermal or additional payloads must only be listed if integrated.
3. **Onboard processing:** optional companion computer for image processing or data preparation.
4. **Communications:** telemetry and payload-data links. Range, latency, and reliability require platform-specific testing.
5. **Ground station:** operator monitoring, image review, observation recording, and mission coordination.
6. **Mission records:** timestamps, permitted location references, evidence, operator notes, and verification status.

## Concept diagram

```text
 [Mission Operator / Team]
            |
     [Ground Station]
       /          \
 telemetry      imagery/data
     /              \
 [Flight System]  [Observation Review]
       |                 |
  [UAV Platform]   [Optional AI Assist]
       |                 |
 [Camera / Sensor]-------+
            |
      [Human Review]
            |
 [Responder Coordination]
```

## Information flow
1. Define an authorized task and operating boundaries.
2. Inspect and configure the platform using manufacturer guidance.
3. A qualified operator conducts the flight.
4. The payload captures data.
5. Data is transferred or processed according to the selected design.
6. Candidate observations are presented for human review.
7. The operator records observation, confidence, and verification state.
8. The responsible response team decides whether and how to investigate.

## Questions to close
- Which airframe and flight controller are selected?
- Which sensors are carried?
- Is there a companion computer?
- Does processing occur onboard or at the ground station?
- Which ground-control software is used?
- How are telemetry and imagery transferred?
- How are observations timestamped and geotagged?
- What are the lost-link and low-battery behaviors?
- How are mission data secured, retained, and deleted?

Do not publish platform-specific flight parameters until checked against manufacturer documentation and reviewed for safety.
