# Starlink High-Throughput Delivery & Deterministic SDN Routing

**Technical Architecture Briefing — V3**

Physical RF Engineering, SR-MPLS Forwarding Tables, Virtual Circuit VPNs, FEC, and Custom Satellite ASICs.

> [!WARNING]
> **AI-sourced content.** All of this briefing was gleaned from AI, specifically a Google Gemini (AI Mode) conversation, and it **may contain errors compared with the actual Starlink network**. It has not been verified against SpaceX or Starlink internal documentation. Please read the **Methodological Caveat & Verification Note** on the final page (page 5) of the PDF, which separates publicly verifiable facts from architectural inferences and illustrative models.

**Read the document:** [starlink-sdn-architecture-briefing.pdf](./starlink-sdn-architecture-briefing.pdf) (5 pages)

## Summary

The briefing describes how Starlink is understood to deliver high throughput and low latency from Low Earth Orbit (LEO) using a deterministic, software-defined networking (SDN) transport fabric. Rather than running distributed routing protocols on fast-moving satellites, ground controllers are described as pre-computing schedules every 15 seconds, binding user radio slots to forwarding tables and pre-staged backup paths.

It covers four main areas:

1. **Physical layer, FEC and custom silicon.** LEO altitudes of roughly 330–550 km, spot-beam frequency reuse across Ku, Ka and E bands, optical inter-satellite laser links rated up to 200 Gbps, adaptive coding and modulation with LDPC and Polar codes, and custom beamforming and switching silicon.
2. **Transport persistence and the virtual circuit ("Layer 1/2 VPN") model.** TCP sessions surviving 15-second satellite handovers because client IP and CGNAT state is anchored at terrestrial Points of Presence, with User Terminal IDs and radio time slots mapped into virtual circuits, and Layer 2 pseudowire or Layer 3 MPLS VPN tiers for enterprise customers.
3. **SR-MPLS forwarding tables and centralized SDN timing.** Ground controllers partitioning the constellation and pre-computing 15-second topology snapshots with CSPF, and satellites holding label-forwarding tables (LFIBs) that swap or pop Segment IDs across laser hops towards the regional PoP (AS14593).
4. **Unified TDM scheduling and TI-LFA resilience.** Joint scheduling of radio TDM micro-slots and label stacks, and onboard failover using pre-installed TI-LFA repair labels in under 50 ms for faults such as rain fade.

The document includes a protocol-stack table, a VPN-tier table and a simplified satellite forwarding table, which the document itself labels a conceptual model.

## Evidence tiers

The caveat on page 5 groups the briefing's claims into three tiers:

- **(a) Empirically grounded / publicly verifiable:** claims traceable to FCC filings, public AS14593 BGP and routing data, hardware teardowns of user terminals, and academic measurement and telemetry studies.
- **(b) Architectural inferences:** plausible reconstructions not publicly confirmed by SpaceX, such as SR-MPLS label switching, TI-LFA backup-path state machines, CSPF pre-computation, joint TDM/label scheduling and the virtual-circuit "Layer 1/2 VPN" framing.
- **(c) Conceptual / illustrative models:** the example satellite LFIB forwarding table and its specific label values, identifiers and timings, which are illustrations rather than real data.

Treat tiers (b) and (c) as hypotheses and check the primary sources before relying on them.

## Attribution / Source

This briefing was compiled with AI assistance from a Google Gemini (AI Mode) conversation:
<https://share.google/aimode/DNQDUGwpXQjbOONc4>

The original 4-page document is reproduced unchanged as pages 1–4 of the PDF. Page 5, the Methodological Caveat & Verification Note, was added afterwards to record the AI provenance and the evidence tiers.

## License

This work is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The full license text is in [LICENSE](./LICENSE).

You are free to share and adapt the material for any purpose, including commercially, provided that you:

- give appropriate attribution to this repository ([https://github.com/robinsmith3/starlink-sdn-architecture-briefing](https://github.com/robinsmith3/starlink-sdn-architecture-briefing)) and to the original document, *Starlink High-Throughput Delivery & Deterministic SDN Routing*;
- provide a link to the license; and
- indicate if changes were made.

Suggested attribution:

> "Starlink High-Throughput Delivery & Deterministic SDN Routing" by Robin Smith, from https://github.com/robinsmith3/starlink-sdn-architecture-briefing, licensed under CC BY 4.0. [Indicate any changes made.]
