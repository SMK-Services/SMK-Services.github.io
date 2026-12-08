---
layout: page
title: Projects
permalink: /projects/
---

Engineering work spanning embedded systems, industrial networking and the web.
From a heterogeneous Time-Sensitive Networking control plane to full-stack
dashboards and an AI-powered robot.

<div class="project-grid">

  <article class="project-card">
    <img src="{{ '/assets/images/projects/tsn.svg' | relative_url }}" alt="Heterogeneous TSN network diagram">
    <div class="project-body">
      <h3>Heterogeneous TSN Configurator</h3>
      <div class="project-tags">
        <span class="project-tag">TSN</span>
        <span class="project-tag">IEEE 802.1Qcc</span>
        <span class="project-tag">C11</span>
        <span class="project-tag">MQTT</span>
        <span class="project-tag">RPi 5</span>
      </div>
      <p>A centralized controller (CNC) that manages a mixed wired + wireless
      Time-Sensitive Network from a single control plane — spanning ESP32,
      Raspberry Pi, STM32, NXP and Linux nodes.</p>
      <ul>
        <li>QoS, VLAN, TAS/GCL, gPTP time-sync and stream reservation</li>
        <li>Two data planes: ESP32 over MQTT, STM32 over OPC UA</li>
        <li>Zero-touch onboarding, firmware OTA and a node simulator</li>
        <li>Edge AI: local LLM assistant, policy engine and vision</li>
      </ul>
      <div class="project-links">
        <a href="https://github.com/SMK-Services/time-sensitive-network-configurator">GitHub →</a>
      </div>
    </div>
  </article>

  <article class="project-card">
    <img src="{{ '/assets/images/projects/opcua.svg' | relative_url }}" alt="OPC UA publish-subscribe data plane">
    <div class="project-body">
      <h3>OPC UA (FX) Data Plane</h3>
      <div class="project-tags">
        <span class="project-tag">OPC UA FX</span>
        <span class="project-tag">PubSub</span>
        <span class="project-tag">C2C</span>
        <span class="project-tag">802.1AS PTP</span>
      </div>
      <p>The wired TSN endpoint speaks OPC UA over Ethernet, synchronized with
      PTP/gPTP and integrated into the TSN control plane.</p>
      <ul>
        <li>OPC UA FX PubSub / C2C transported over MQTT</li>
        <li>Structured information modeling for field devices</li>
        <li>Precise time synchronization with IEEE 802.1AS</li>
        <li>Secure, auditable publish/subscribe messaging</li>
      </ul>
      <div class="project-links">
        <a href="https://github.com/SMK-Services/time-sensitive-network-configurator#opc-ua-data-plane--ptp">Read more →</a>
      </div>
    </div>
  </article>

  <article class="project-card">
    <img src="{{ '/assets/images/projects/lifi.svg' | relative_url }}" alt="LiFi optical wireless link">
    <div class="project-body">
      <h3>LiFi Network Configuration</h3>
      <div class="project-tags">
        <span class="project-tag">LiFi</span>
        <span class="project-tag">Optical Wireless</span>
        <span class="project-tag">Networking</span>
      </div>
      <p>Configuration and integration of LiFi (light-fidelity) optical
      wireless links, bringing light-based communication into a heterogeneous
      network testbed.</p>
      <ul>
        <li>LiFi link setup and network integration</li>
        <li>Coexistence with wireless TSN nodes and gateways</li>
        <li>Traffic, addressing and connectivity configuration</li>
      </ul>
      <div class="project-links">
        <a href="https://github.com/SMK-Services">GitHub →</a>
      </div>
    </div>
  </article>

  <article class="project-card">
    <img src="{{ '/assets/images/projects/network.svg' | relative_url }}" alt="Network configuration and security">
    <div class="project-body">
      <h3>Network Configuration &amp; Security</h3>
      <div class="project-tags">
        <span class="project-tag">WireGuard</span>
        <span class="project-tag">nftables</span>
        <span class="project-tag">DNS</span>
        <span class="project-tag">Suricata</span>
      </div>
      <p>Hands-on setup and operation of networks — VPNs, firewalls, filtering
      and intrusion detection. WireVault bundles this into one audited system
      for a Raspberry Pi 5.</p>
      <ul>
        <li>WireGuard VPN managed from a single control daemon</li>
        <li>nftables traffic filtering and DNS ad/tracker blocking</li>
        <li>Suricata IDS + fail2ban security watch</li>
        <li>C++20 daemon with a TypeScript dashboard</li>
      </ul>
      <div class="project-links">
        <a href="https://github.com/SMK-Services/wirevault">GitHub →</a>
      </div>
    </div>
  </article>

  <article class="project-card">
    <img src="{{ '/assets/images/projects/fullstack.svg' | relative_url }}" alt="Full-stack web application layers">
    <div class="project-body">
      <h3>Full-Stack Web Development</h3>
      <div class="project-tags">
        <span class="project-tag">Flask</span>
        <span class="project-tag">Chart.js</span>
        <span class="project-tag">TypeScript</span>
        <span class="project-tag">Node</span>
        <span class="project-tag">Jekyll</span>
      </div>
      <p>End-to-end web applications — dashboards, APIs, streaming and static
      sites — from the database up to the UI.</p>
      <ul>
        <li>Arduino Sensor Monitor: Flask + Chart.js + SQLite live charts</li>
        <li>TypeScript dashboards for WireVault and SKYSENTRY</li>
        <li>Self-hosted IPTV: nginx-rtmp with an M3U / XMLTV API</li>
        <li>This site, built with Jekyll and deployed via GitHub Actions</li>
      </ul>
      <div class="project-links">
        <a href="https://github.com/SMK-Services/arduino-sensor-monitor">Sensor Monitor →</a>
        <a href="https://github.com/SMK-Services/iptv-provider">IPTV →</a>
      </div>
    </div>
  </article>

  <article class="project-card">
    <img src="{{ '/assets/images/projects/ai-robot.svg' | relative_url }}" alt="AI robot">
    <div class="project-body">
      <h3>AI Robot</h3>
      <div class="project-tags">
        <span class="project-tag">AI</span>
        <span class="project-tag">Robotics</span>
        <span class="project-tag">Embedded</span>
      </div>
      <p>An autonomous AI robot project with on-board intelligence, built from
      the hardware up and developed in the open on GitHub.</p>
      <ul>
        <li>On-board AI for perception and decision making</li>
        <li>Embedded hardware and software integration</li>
        <li>Iterating in the open on GitHub</li>
      </ul>
      <div class="project-links">
        <a href="https://github.com/SMK-Services">GitHub →</a>
      </div>
    </div>
  </article>

</div>

## More on GitHub

- [SKYSENTRY](https://github.com/SMK-Services/skysentry-drone-warning) — passive drone early-warning mesh (ESP32 + RPi 5 + micro:bit)
- [WireVault](https://github.com/SMK-Services/wirevault) — VPN vigilance and network security control system
- [IPTV Provider](https://github.com/SMK-Services/iptv-provider) — self-hosted IPTV for Raspberry Pi 5
- [Arduino Sensor Monitor](https://github.com/SMK-Services/arduino-sensor-monitor) — real-time Flask + Chart.js dashboard
