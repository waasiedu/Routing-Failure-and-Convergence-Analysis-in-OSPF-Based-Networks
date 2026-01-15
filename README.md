# OSPF Under Failure  
**Routing Failure & Convergence Analysis in an OSPF-Based Network**

> _How quickly does a network actually recover when something breaks — and what happens in the meantime?_

This project explores the **real operational behavior of OSPF** during network failures. Rather than treating routing protocols as static textbook mechanisms, I focused on how OSPF behaves **under stress**: link failures, reconvergence delays, transient packet loss, and control-plane churn.

The goal was to understand what *actually happens* in an IP network when links flap — the same conditions operators face in production environments.

---

## 🧠 Motivation

In real networks, failures are not rare or clean:
- Links drop unexpectedly
- Paths reconverge at different speeds
- Traffic experiences loss long before routing tables stabilize

This project was driven by an interest in:
- **Operational resilience**
- **Failure recovery behavior**
- **Control-plane vs data-plane interactions**
- **The hidden costs of convergence**

---

## 🛠️ Network Setup

- **Emulation Platform:** GNS3  
- **Routing Protocol:** OSPF (single-area topology)  
- **Topology:** Multi-router IP network with redundant paths  
- **Traffic:** Continuous ICMP and IP traffic flows for measurement  

Routers were configured to mirror realistic OSPF deployments, including:
- Standard hello/dead timers
- Multiple equal-cost and unequal paths
- Shared broadcast and point-to-point links

---

## 🔬 Experiment Design

The experiments followed a repeatable structure:

1. Establish steady-state routing
2. Inject **controlled link failures**
3. Observe routing updates and SPF recalculation
4. Measure:
   - Convergence time
   - Packet loss during transition
   - Temporary routing inconsistencies

Failures were introduced manually and deliberately to simulate:
- Fiber cuts
- Interface shutdowns
- Sudden topology changes

---

## 📊 Metrics Collected

- **OSPF Convergence Time**
  - Time from link failure to routing table stabilization
- **Packet Loss**
  - Lost ICMP packets during reconvergence
- **Routing Behavior**
  - Short-lived loops, blackholes, or path oscillations
- **Control-Plane Activity**
  - LSA flooding and SPF recalculation behavior

---

## 🔎 Key Observations

- OSPF convergence is **not instantaneous**, even in small topologies
- Packet loss occurs **before** routing tables fully converge
- Redundant links reduce downtime but do not eliminate transient loss
- Control-plane stability directly impacts data-plane reliability

These behaviors highlight why tuning OSPF timers and topology design matters in production networks.

---

## 🔐 Why This Matters

Understanding routing convergence is critical for:
- High-availability network design
- Failure-domain isolation
- Latency-sensitive applications
- Secure and resilient infrastructure

Routing protocols are part of the **attack surface** and the **failure surface** of a network. Observing how they behave under stress provides insight into both reliability and security risks.

---

## 📁 Repository Structure

