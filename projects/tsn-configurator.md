---
layout: case-study
title: Heterogeneous TSN Configurator
category: Embedded & industrial networking
summary: A centralized CNC that unifies wireless ESP32 nodes and a wired STM32 TSN endpoint under one IEEE 802.1Qcc control plane — running entirely on a Raspberry Pi 5.
tags: [TSN, IEEE 802.1Qcc, ESP32, STM32, OPC UA, MQTT, C11]
repo: https://github.com/SMK-Services/time-sensitive-network-configurator
permalink: /projects/tsn-configurator/
---

## Overview

The Heterogeneous TSN Configurator (H-TSN) is a centralized network controller
(CNC) for mixed wired + wireless Time-Sensitive networks. Instead of treating
Wi-Fi and TSN Ethernet as separate worlds, it manages both from one control
plane: ESP32 wireless nodes and a wired STM32 endpoint are configured,
time-synchronized and monitored together against **IEEE 802.1Qcc**.

The control-plane core is written in pure **C11** and runs as a headless service
on a **Raspberry Pi 5**, which is the CNC for the whole network. The RPi connects
**directly** to the STM32 over Ethernet (OPC UA + PTP), and wirelessly over MQTT
to **ESP32 sensor nodes** and an **ESP32-CAM** — no TSN switch in between. NXP and
Linux nodes are supported as well.

<div class="cs-metrics">
  <div class="cs-metric"><div class="k">2</div><div class="l">Data planes: Wi-Fi/MQTT + wired/OPC UA</div></div>
  <div class="cs-metric"><div class="k">ESP32 · STM32</div><div class="l">Wireless nodes + wired TSN endpoint</div></div>
  <div class="cs-metric"><div class="k">C11</div><div class="l">Control-plane core on Raspberry Pi 5</div></div>
  <div class="cs-metric"><div class="k">0-touch</div><div class="l">Provisioning and onboarding</div></div>
</div>

## Two data planes

- **Wireless plane — ESP32:** sensor nodes and an **ESP32-CAM** speak **MQTT over
  Wi-Fi**, with QoS and gPTP time synchronization managed by the CNC.
- **Wired plane — STM32:** connected **directly** to the Raspberry Pi, the TSN
  endpoint speaks **OPC UA over Ethernet**, synchronized with **PTP (IEEE 802.1AS
  / gPTP)** for deterministic data exchange.

## Architecture

<figure class="cs-figure">
  <img src="{{ '/assets/img/tsn-configurator-architecture.svg' | relative_url }}" alt="Architecture: Raspberry Pi 5 CNC directly connected to an STM32 endpoint over OPC UA/PTP, and wirelessly over MQTT to ESP32 sensor nodes and an ESP32-CAM, plus firmware OTA">
  <figcaption>The RPi 5 CNC connects directly to the STM32 over OPC UA/PTP and wirelessly over MQTT to ESP32 sensor nodes and the ESP32-CAM — no TSN switch, with firmware agents and OTA.</figcaption>
</figure>

## Capabilities

- **IEEE 802.1Qcc** — QoS, VLAN, TAS/GCL, gPTP time-sync and stream reservation.
- **Zero-touch onboarding** — flash an agent, power it on, and it provisions and
  connects itself.
- **Firmware OTA, monitoring/trace** and a node simulator for testing.
- **Edge AI on the Raspberry Pi 5** — local LLM assistant, autonomous policy
  engine and camera-based vision, with auditable decisions.
- **C11 headless core + `htsn-cli`** terminal dashboard and SQLite persistence.

## Stack

C11 · SQLite · MQTT (FXMQTT) · OPC UA FX (PubSub / C2C) · ESP-IDF (ESP32) ·
STM32 · Raspberry Pi 5 · Raspberry Pi OS with a PREEMPT_RT kernel

## Repository

The full source, firmware agents and documentation live in the repository linked
above.
