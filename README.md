# EnerRoute-RL

**Energy-Aware Adaptive Routing in Wireless Sensor Networks Using Reinforcement Learning**

PBL Review 2 — Literature Survey and Research Gaps  
KL University, Department of Computer Science and Engineering · AY 2026–27  
**Course:** Computer Networks and Network Programming (25CS2208E)

## Team and faculty supervisors

- K. Jasmitha
- G. Gayathri
- Prabas

**Faculty supervisors:** Saidireddy Malgireddy and Rama Rao Narvaneni

## Problem statement

Wireless sensor nodes have limited batteries and often forward their packets to a sink through intermediate nodes. Reusing the same relays can deplete their batteries disproportionately, disconnect healthy sensors and reduce the network's service lifetime. A routing policy should balance residual energy, link reliability, delivery success and progress to the sink.

## Review 2 research contribution

Prior work already applies reinforcement learning, residual-energy awareness, neighbor-state information and hotspot-aware routing. The proposed contribution of EnerRoute-RL is a **compact 12-state, distributed tabular Q-learning policy with an explicitly defined candidate downstream-health score in a flat wireless sensor network**, evaluated using controlled comparisons and component ablations. This is a research hypothesis, not a claim of worldwide novelty or measured improvement.

### Downstream bottleneck awareness

For eligible next-hop candidate v, let its structural onward neighbors be the link-feasible nodes closer to the sink. Normalize each remaining battery by its initial battery, with failed nodes counted as zero.

- H(v) = 1 if v has a feasible direct link to the sink.
- H(v) = 0 if there are no structural onward neighbors.
- Otherwise, H(v) = mean normalized onward energy × min(1, alive onward-neighbor count / 2).

The current sensor uses the maximum H(v) among eligible candidates for its three-band downstream-health state and candidate-specific H(v) in the reward.

| Candidate | Own battery | Onward battery values | H(v) |
|---|---:|---|---:|
| A | 90% | 10%, 15%, 20% | 0.15 |
| B | 65% | 70%, 75%, 80% | 0.75 |

Illustrative values only, assuming comparable feasible links and three live onward neighbors per candidate. A battery-only rule would favor A. The health-aware agent may favor B because it has stronger onward forwarding options; delivery, cost and progress still influence the decision.

## Proposed architecture

```mermaid
flowchart LR
  A["WSN topology and finite batteries"] --> B["Local energy, links and onward summary"]
  B --> C["12-state per-node Q-learning"]
  C --> D["Eligible next-hop selection"]
  D --> E["Packet and radio-energy simulation"]
  E --> F["Packet outcome and energy feedback"]
  F --> C
  F --> G["Experiment runner and metrics"]
  G --> H["Interactive dashboard"]
```

## Q-learning design

- **State:** four own-energy bands × three downstream-health bands = 12 states.
- **Action:** select an eligible, alive next-hop neighbor with sufficient battery and positive sink progress; visited tracking and packet TTL prevent loops.
- **Reward:** delivery success, energy cost, relay battery, candidate H(v), link quality and sink progress, with a failure penalty.
- **Learning:** epsilon-greedy selection and tabular Q-value updates. Thresholds and weights are provisional until evaluated on development seeds.
- **Information assumption:** use local neighbor summaries; evaluate their staleness and the communication cost of obtaining them.

## Literature survey and identified gaps

| Research | Contribution | Project-relevant gap or question |
|---|---|---|
| Watkins & Dayan (1992) | Q-learning | Changing WSN observations may not meet stationary-state assumptions. |
| Boyan & Littman (1993) | Distributed Q-routing | Original objective emphasizes delay rather than battery balance. |
| Heinzelman et al. (2000) | LEACH and radio-energy model | Cluster assumptions differ from flat per-hop routing. |
| Li & Mohapatra (2007) | Energy-hole modeling | Measure relay failure and reachable service, not only aggregate energy. |
| De Couto et al. (2003) | ETX link reliability | Battery health is not a direct part of ETX. |
| Saqhib & Lakshmikanth (2025) | Decentralized Q-learning and fuzzy relay selection | Investigate a deliberately compact tabular policy. |
| Liu et al. (2025) | Game theory, graph convolution and DQN | Test the simpler flat-network complexity trade-off. |
| Chilukuri (2025) | Loss-aware RL clustering | Measure flat per-hop reliability and battery fairness. |
| Manasa & RamaKrishna (2025) | PSO and Q-learning | Isolate learning under matched traffic without hybrid optimization. |
| Soltani et al. (2025, preprint) | Multi-agent energy and hotspot-aware routing | Independently measure dispersion and survival. |
| Lata & Kang (2026) | DQN forwarder selection and duty-cycle model | Declare simplified radio assumptions and avoid hardware claims. |
| Daanoune & Baghdad (2026) | RL clustering and inter-cluster Q-routing | Test a distributed flat policy without reclustering. |
| Liu (2026) | QPSO and D3QN with neighbor observations | Test a compact, transparent alternative. |
| Wang et al. (2026, preprint) | Onward opportunities, hotspot risk and soft constraints | Closely related prior work; isolate downstream-score benefit and overhead in flat tabular routing. |

The Review-2 report includes 14 research studies (five foundational and nine from 2025–2026) plus the IETF RPL and NetworkX application references.

## Experimental design

Compare minimum-hop (BFS), minimum transmission energy (Dijkstra), ETX, energy-aware greedy and EnerRoute-RL. Use identical topology, batteries, packet generation, link/loss model and retry assumptions per paired seed.

- Network sizes: 50, 75 and 100 sensor nodes plus sink.
- Scenarios: varied topology/density, traffic, link loss and relay failure.
- Ablations: full 12-state policy vs four-state own-energy-only Q-learning; 12-state policy without H(v) reward; matched greedy scoring using the same visible features.
- Hold out evaluation seeds; report paired differences, variability and trade-offs.
- Metrics: FND, HND, service lifetime, reachable fraction, PDR, total energy, joules per delivered packet, energy variance, delay, throughput and Q-table/summary-exchange overhead.

## Proposed stack and development roadmap

Python, NetworkX, NumPy, Pandas, Streamlit, Plotly and Matplotlib.

- [x] Review 1 — project problem and proposed architecture
- [x] Review 2 — literature survey, gap analysis, proposed research contribution and evaluation plan
- [ ] Implement graph topology, energy and packet simulation
- [ ] Implement and validate comparison routing methods
- [ ] Implement tabular RL and downstream-health variants
- [ ] Run held-out experiments, ablations and summary-overhead tests
- [ ] Build visualization dashboard and report actual results

**Current status:** research and design stage. No measured performance results or completed implementation are claimed.

## Key references

1. [Q-learning, Watkins & Dayan (1992)](https://doi.org/10.1007/BF00992698)
2. [Q-routing, Boyan & Littman (1993)](https://proceedings.neurips.cc/paper/1993/file/4ea06fbc83cdd0a06020c35d50e1e89a-Paper.pdf)
3. [LEACH, Heinzelman et al. (2000)](https://pdos.csail.mit.edu/archive/decouto/papers/heinzelman00.pdf)
4. [Energy-hole modeling, Li & Mohapatra (2007)](https://doi.org/10.1016/j.pmcj.2006.11.001)
5. [ETX, De Couto et al. (2003)](https://homepages.dcc.ufmg.br/~mmvieira/cc/papers/ETX-p134-decouto.pdf)
6. [EADQR-QL, Saqhib & Lakshmikanth (2025)](https://doi.org/10.1016/j.compeleceng.2025.110068)
7. [EDRP-GTDQN, Liu et al. (2025)](https://doi.org/10.1016/j.adhoc.2024.103687)
8. [TEER-RL, Chilukuri (2025)](https://doi.org/10.1016/j.procs.2025.04.118)
9. [PSO-QLR, Manasa & RamaKrishna (2025)](https://doi.org/10.1016/j.aeue.2025.155848)
10. [Multi-agent RL, Soltani et al. (2025, preprint)](https://arxiv.org/abs/2508.14679)
11. [RLFS-OR, Lata & Kang (2026)](https://doi.org/10.3390/electronics15050910)
12. [IETF RFC 6550, RPL](https://www.rfc-editor.org/info/rfc6550/)
13. [NetworkX shortest paths](https://networkx.org/documentation/stable/reference/algorithms/shortest_paths.html)
14. [RLCR, Daanoune & Baghdad (2026)](https://doi.org/10.1016/j.adhoc.2026.104244)
15. [QPSODRL, Liu (2026)](https://doi.org/10.1038/s41598-026-35365-0)
16. [HERO-D3QN, Wang et al. (2026, preprint)](https://arxiv.org/abs/2611.13943)
