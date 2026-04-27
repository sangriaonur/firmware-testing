# Firmware Testing

Regression and validation testing for home networking firmware across multiple Verizon gateway platforms: **CHR series**, **Titan SU**, and **PRPL stack** devices.

---

## Platforms Tested

| Platform | Firmware | Description |
|----------|---------|-------------|
| **CHR (CHR30A)** | Multiple builds | Verizon home gateway |
| **Titan II** | SU 3.3.0.19+ | Dual-band home router |
| **PRPL** | Various | Open-source home gateway stack |
| **SSDI** | v1.5.1, v1.5.2, v2.0 | Service delivery platform |

---

## Test Types

### Regression Testing
Full functional regression suite run against each new firmware build:
- WAN connectivity (PPPoE, DHCP, Static)
- WiFi 2.4 GHz / 5 GHz association and throughput
- LAN switching and VLAN configuration
- NAT and firewall rule preservation
- QoS policy carryover
- Remote management (TR-069, REST API)
- IPv6 dual-stack functionality

### Upgrade / Downgrade Testing
- Firmware upgrade path validation (N → N+1)
- Rollback capability (N+1 → N)
- Factory reset post-upgrade
- Configuration persistence across upgrades

### Stability Testing
- 72-hour soak testing under traffic load
- Memory leak detection
- CPU utilization monitoring
- Crash recovery and watchdog validation

---

## SSDI Platform (v1.5.1 → v2.0)

SSDI (Service & Self-Service Delivery Infrastructure) regression campaigns:
- 30+ test directories per release
- UI/UX regression (ordering flows, provisioning)
- API contract testing
- Screenshot-based visual regression

---

## PRPL Stack Testing

PRPL is an open-source home gateway reference platform:
- Middleware layer validation
- OpenWrt package integration testing
- Security hardening verification
- SON (Self-Organizing Network) cloud API testing

Reference: `VZ BHRx1 SON Cloud API Specification for Agent - Issue 1.8R2.pdf`

---

## Titan SU Regression

| Build | Status | Notes |
|-------|--------|-------|
| SU 3.3.0.19 | Tested | Full regression pass |
| CHR firmware builds | Ongoing | Per-sprint regression |

---

## Test Tooling

```
Python          — test automation and data parsing
Wireshark       — packet capture during upgrade cycles
Jira            — defect tracking and test case management
Confluence      — test plan and results documentation
Screenshots     — visual evidence per test case
HTML Reports    — structured test result reports
```

---

## Defect Lifecycle

```
Found → Logged in Jira → Reproduced → Root Cause Analysis → Fix Verified → Closed
```

All defects include:
- Firmware build number
- Reproduction steps
- Expected vs actual result
- Screenshot/video evidence
- Severity classification
