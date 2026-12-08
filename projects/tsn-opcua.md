---
layout: case-study
title: TSN & OPC UA Configuration
category: Industrial networking
summary: Implementation and verification of a pilot Time-Sensitive Networking (TSN) workstation for modern industrial real-time communication.
tags: [TSN, OPC UA FX, IEEE 802.1AS, 802.1Qbv, B&R PLC, AMD Kria]
repo: https://github.com/SMK-Services/time-sensitive-network-configurator
permalink: /projects/tsn-opcua/
---

## Overview

A pilot Time-Sensitive Networking (TSN) workstation built to prove deterministic,
real-time industrial communication over a mixed set of commercial and edge
devices. The project covers the full path: centralized network configuration,
infrastructure setup, OPC UA data exchange, edge integration, and packet-level
verification of synchronization and QoS.

<div class="cs-metrics">
  <div class="cs-metric"><div class="k">ns-level</div><div class="l">Synchronization precision (802.1AS)</div></div>
  <div class="cs-metric"><div class="k">4</div><div class="l">Wired endpoints (PLC, I/O, Kria, RPi)</div></div>
  <div class="cs-metric"><div class="k">2</div><div class="l">OPC UA models (PubSub + FX)</div></div>
  <div class="cs-metric"><div class="k">1G</div><div class="l">ProfiShark capture for verification</div></div>
</div>

## What was delivered

- **TSN configuration & CNC** — Centralized Network Configuration using
  professional TSN Configurator tools.
- **Infrastructure setup** — Configuration of industrial components including a
  B&R PLC, remote I/O module and TSN-enabled switches.
- **Advanced architectures** — OPC UA PubSub and OPC UA FX models for
  deterministic data exchange.
- **Edge integration** — Integration of edge devices (AMD Kria KD240, Raspberry
  Pi 4) into the TSN ecosystem.
- **Traffic analysis & diagnostics** — Verification of nanosecond-level
  synchronization precision and QoS parameters using ProfiShark 1G and
  Wireshark (IEEE 802.1AS, 802.1Qbv, 802.1br).
- **Industrial software** — Commissioning with Automation Studio and UaExpert.

## Architecture

<figure class="cs-figure">
  <img src="{{ '/assets/img/tsn-architecture.svg' | relative_url }}" alt="Architecture: TSN CNC and switch connecting a B&R PLC, remote I/O, AMD Kria KD240 and Raspberry Pi 4, with ProfiShark monitoring">
  <figcaption>Centralized CNC configures the TSN switch; endpoints exchange data over OPC UA PubSub/FX while ProfiShark and Wireshark verify timing and QoS.</figcaption>
</figure>

## Verification & results

- Nanosecond-level time synchronization validated against **IEEE 802.1AS (gPTP)**.
- Scheduled traffic and forwarding checked with **IEEE 802.1Qbv** and
  **IEEE 802.1br**.
- Real-world capture and diagnostics with **ProfiShark 1G + Wireshark**.
- End-to-end deterministic behavior confirmed across PLC, remote I/O and edge
  nodes.

## Tools & stack

TSN Configurator · OPC UA PubSub / FX · B&R Automation Studio · UaExpert ·
ProfiShark 1G · Wireshark · AMD Kria KD240 · Raspberry Pi 4 · B&R PLC

## Gallery

<div class="cs-gallery">
  <a href="{{ '/assets/images/projects/tsn-kria.jpg' | relative_url }}"><img src="{{ '/assets/images/projects/tsn-kria.jpg' | relative_url }}" alt="TSN with AMD Kria FPGAs"></a>
  <a href="{{ '/assets/images/projects/tsn-rpi5.jpg' | relative_url }}"><img src="{{ '/assets/images/projects/tsn-rpi5.jpg' | relative_url }}" alt="TSN with Raspberry Pi end nodes"></a>
  <a href="{{ '/assets/images/projects/tsn-remoteio.jpg' | relative_url }}"><img src="{{ '/assets/images/projects/tsn-remoteio.jpg' | relative_url }}" alt="TSN with remote I/O"></a>
</div>
