# Development of an Integrated Campus Network Infrastructure with Reliable Communication and QoS Management

## Project overview
This project proposes a scalable campus network that connects academic, administrative, laboratory, library, hostel, and shared facilities. It combines a hierarchical network architecture with VLAN segmentation, reliable connectivity, security controls, monitoring, and Quality of Service (QoS).

## Repository contents
- `2_Abstract.pdf` — project abstract and keywords.
- `3_Introduction.pdf` — background, problem statement, aim, objectives, scope, and significance.
- `4_Project_Outcomes.pdf` — expected deliverables, benefits, and acceptance criteria.
- `5_Model_Diagram.pdf` — conceptual architecture diagram and component descriptions.

## Main design elements
1. **Hierarchical topology:** core, distribution, and access layers.
2. **Segmentation:** separate VLANs/subnets for students, faculty, administration, laboratories, guests, and network management.
3. **Reliable communication:** redundant links and resilient routing/gateway options where supported.
4. **QoS:** classification and prioritization for voice, video, critical applications, and best-effort traffic.
5. **Security:** access control, guest isolation, secure management, and configuration backups.
6. **Monitoring:** track availability, latency, jitter, packet loss, throughput, and utilization.

## Suggested validation
- Verify DHCP addressing and DNS resolution for each VLAN.
- Test permitted and denied inter-VLAN communication.
- Measure latency, jitter, packet loss, throughput, and link utilization.
- Generate competing traffic and verify QoS behavior.
- Simulate or test a link/device failure and record recovery behavior.
- Confirm wireless coverage and guest isolation.

## Customization required before implementation
The documents describe a reference design. Replace or confirm assumptions using the actual campus layout, number of users and devices, applications, budget, available equipment, link speeds, IP addressing policy, and security requirements. Do not report performance figures until they have been measured in a real deployment or simulation.
