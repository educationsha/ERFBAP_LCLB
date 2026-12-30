# ERFBAP — QoS-Aware Bandwidth Allocation for Network Mobility and UAV/FANET Systems

**Extended Race Free Bandwidth Allocation Protocol (ERFBAP) for QoS-aware resource allocation in mobile and UAV-enabled ad hoc networks.**

This repository contains implementations and simulation artifacts for evaluating ERFBAP against **Least Connections Load Balancing (LCLB)** in dynamic network environments.

## Research Focus

The work addresses Quality of Service (QoS) challenges arising from:

- high node mobility;
- dynamic topology changes;
- bandwidth allocation;
- load balancing;
- resource contention; and
- reliable communication in mobile/UAV networks.

The project is particularly relevant to **Network Mobility (NEMO), MANET/FANET architectures, and UAV swarm communication**.

## Research Context

ERFBAP was developed in the context of research on resource provisioning and QoS maintenance for network mobility. The repository also includes UAV/swarm-network simulation material that demonstrates the applicability of QoS-aware networking concepts to dynamic aerial systems.

## 📚 Publication

### Conference Paper

**Title:** *ERFBAP: An Extended Race Free Bandwidth Allocation Protocol for QoS Routing in NEMO*

**Authors:** Shahul Hameed; Dr. A. Rengarajan

**Year:** 2020

**Semantic Scholar Corpus ID:** 250583454

**Reference:** https://api.semanticscholar.org/CorpusID:250583454

#### BibTeX

```bibtex
@inproceedings{Hameed2020ERFBAPAE,
  title={ERFBAP: An Extended Race Free Bandwidth Allocation Protocol for QoS Routing in NEMO},
  author={Shahul Hameed and Dr. A.Rengarajan},
  year={2020},
  url={https://api.semanticscholar.org/CorpusID:250583454}
}
```

This publication establishes the scholarly context for the ERFBAP protocol represented by the implementation and simulation artifacts in this repository.

## Architecture / Workflow

```text
Mobile / UAV Nodes
       │
       ▼
Dynamic Network Topology
       │
       ▼
QoS / Bandwidth Requirements
       │
       ▼
ERFBAP Resource Allocation
       │
       ├── Bandwidth allocation
       ├── Load balancing
       └── QoS-aware routing
       │
       ▼
Network Performance
       │
       ├── Throughput
       ├── Packet delivery / loss
       ├── Delay
       └── Resource utilization
```

## Implementations

The repository contains simulation implementations for two network-simulation environments:

### OMNeT++

`EFRBAP_Omnet.cpp`

### NS-3

`ERFBAP.cpp`

These implementations allow the protocol to be evaluated under simulated network conditions and compared against the reference LCLB approach.

## Dataset and Simulation Material

The repository includes:

- ERFBAP/LCLB dataset material
- Network-test visualizations
- QoS evaluation plots
- UAV/swarm task-allocation visualization
- Mobility simulation animations
- C++ simulation implementations

## Reported Results

The current research documentation reports:

| Metric | ERFBAP | LCLB |
|---|---:|---:|
| Mean throughput | **0.63 Mbps** | 0.21 Mbps |

The reported analysis indicates a statistically significant difference between the evaluated approaches (**t-test, p < 0.001**).

> **Research note:** These values are reported results from the associated experimental work. They should not be interpreted as universal performance guarantees across different network topologies, mobility models, traffic loads, or simulator configurations.

## Why This Matters for UAV Systems

UAV/FANET networks differ from conventional static networks because nodes may move rapidly, links can appear and disappear, and communication resources can change continuously.

QoS-aware bandwidth allocation can therefore support applications such as:

- UAV swarm coordination
- aerial surveillance
- disaster-response communication
- autonomous UAV task allocation
- mobile sensor networks
- emergency communication infrastructure

## Visualization

### Network Test

![Network Test](https://github.com/educationsha/ERFBAP_LCLB/blob/main/Network_Test.jpeg)

### Swarm Drone Task Allocation

![Swarm Drone Task Allocation](https://github.com/educationsha/ERFBAP_LCLB/blob/main/SWARMDRONETASKALLOCATION.png)

### Mobility Simulations

![Mobility Simulation](https://github.com/educationsha/ERFBAP_LCLB/blob/main/shahmobility_with_clusters.gif)

## Reproducibility

A complete reproduction should document:

- [ ] OMNeT++ version
- [ ] NS-3 version
- [ ] Operating-system environment
- [ ] Network topology
- [ ] Number of nodes
- [ ] Mobility model
- [ ] Traffic/application model
- [ ] Bandwidth configuration
- [ ] QoS parameters
- [ ] Simulation duration
- [ ] Random seeds
- [ ] Evaluation metrics
- [ ] Statistical-test procedure

## Running the Implementations

The primary source files are:

```text
EFRBAP_Omnet.cpp   # OMNeT++ implementation
ERFBAP.cpp         # NS-3 implementation
```

Before execution, configure the simulator environment and network parameters appropriate to the experiment. The repository currently contains research-oriented simulation code rather than a packaged command-line application.

## Research Contributions

1. **QoS-aware bandwidth allocation** for dynamic mobile networks.
2. **ERFBAP implementation** for experimental evaluation.
3. **Comparison with LCLB** under simulated network conditions.
4. **UAV/FANET relevance** through dynamic aerial-network scenarios.
5. **Simulation and dataset artifacts** supporting quantitative evaluation.
6. **Published research foundation** for ERFBAP-based QoS routing in NEMO.

## Future Research

Potential extensions include:

- AI/ML-assisted routing and bandwidth prediction
- Reinforcement-learning-based resource allocation
- Multi-UAV swarm communication
- 5G/6G-enabled UAV networking
- SDN-assisted FANET control
- Energy-aware routing
- Adversarially robust UAV networking
- Real-world UAV/edge-network validation

## PhD Research Connection

The ERFBAP work is related to research on **resource provisioning, network mobility, QoS maintenance, and mobile-network routing**, providing a networking foundation that complements the computer-vision and UAV-intelligence projects in this portfolio.

## Sustainable Development Relevance

Potential application areas include:

- **SDG 9:** Industry, Innovation and Infrastructure
- **SDG 11:** Sustainable Cities and Communities
- **SDG 13:** Climate Action

The SDG mapping represents potential application relevance rather than a claim of direct SDG impact measurement.

## Author
**Dr. Shahul Hameed C**  
AI & Autonomous System Software Lead, **EducationSha Tech Solutions**, Chennai, India  
Ph.D. in Computer Science & Engineering
  
AI & Autonomous System Software Lead, **EducationSha Tech Solutions**, Chennai, India  
Ph.D. in Computer Science & Engineering
  
AI Researcher & Engineer | UAV Intelligence | Computer Vision | Edge AI | Intelligent Networking

GitHub: https://github.com/educationsha

## License

No explicit open-source license is currently declared. Verify the licensing status of the simulation code, datasets, and third-party simulator components before redistribution.
