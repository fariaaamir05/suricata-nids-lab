# Suricata NIDS Lab

A hands-on Network Intrusion Detection System (NIDS) lab using **Suricata on Kali Linux**. This exercise covers installation, interface identification, rule management, packet monitoring, custom ICMP detection, and alert analysis.

## Objectives

- Understand the role and operation of a Network Intrusion Detection System.
- Install and verify Suricata on Kali Linux.
- Identify the active network interface, IP address, subnet, and default gateway.
- Update and configure Suricata detection rules.
- Monitor network traffic and generate test ICMP, DNS, and HTTP traffic.
- Create and validate a custom Suricata rule.
- Inspect alerts and structured events in `fast.log` and `eve.json`.

## Environment

| Component | Lab configuration |
|---|---|
| Operating system | Kali Linux |
| NIDS | Suricata 8.0.8 |
| Network interface | `eth0` |
| Interface IP | `10.0.2.15` |
| Network | `10.0.2.0/24` |
| Default gateway | `10.0.2.2` |

These network values describe the environment shown in this lab report. Your values may differ.

## Tools

- Suricata
- `suricata-update`
- `jq`
- Kali Linux terminal

## Lab workflow

### 1. Update Kali and install Suricata

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install suricata suricata-update jq -y
```

Verify the installation:

```bash
suricata --version
sudo suricata --build-info
```

### 2. Identify the network interface

```bash
ip addr
ip route
```

Record the active interface, IP address, CIDR prefix, and default gateway. In this lab, the interface was `eth0`.

### 3. Update Suricata rules

```bash
sudo suricata-update
ls -lh /var/lib/suricata/rules/
```

The downloaded rules are stored under `/var/lib/suricata/rules/`.

### 4. Review the configuration

The main configuration file is:

```text
/etc/suricata/suricata.yaml
```

Review the following settings:

- `HOME_NET` — the protected local network.
- `af-packet` — the interface used for packet capture.
- `default-rule-path` and `rule-files` — the rule directory and rule file.

Set these values to match your own lab network and interface.

### 5. Validate and start Suricata

Validate the configuration:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

Stop the background service before starting a separate foreground instance:

```bash
sudo systemctl stop suricata
sudo suricata -c /etc/suricata/suricata.yaml -i eth0
```

### 6. Generate test network traffic

In a second terminal, generate ordinary test traffic:

```bash
ping -c 5 8.8.8.8
nslookup google.com
curl -I http://example.com
```

### 7. Inspect Suricata logs

Suricata writes its logs to:

```text
/var/log/suricata/
```

Useful files:

| File | Purpose |
|---|---|
| `fast.log` | Human-readable alerts |
| `eve.json` | Structured network events and alerts |
| `stats.log` | Performance and packet statistics |
| `suricata.log` | Operational messages |

Monitor alerts and inspect JSON alert events:

```bash
sudo tail -f /var/log/suricata/fast.log
sudo tail -f /var/log/suricata/eve.json
sudo jq 'select(.event_type=="alert")' /var/log/suricata/eve.json
```

### 8. Create a custom ICMP detection rule

Create a local rules directory and file:

```bash
sudo mkdir -p /etc/suricata/rules
sudo nano /etc/suricata/rules/local.rules
```

Add this rule:

```text
alert icmp any any -> any any (msg:"LAB ICMP Traffic Detected"; sid:1000001; rev:1;)
```

Rule components:

| Component | Meaning |
|---|---|
| `alert` | Generate an alert |
| `icmp` | Match ICMP traffic |
| `any any` | Any source address and port |
| `->` | Traffic direction |
| `any any` | Any destination address and port |
| `msg` | Alert message |
| `sid` | Unique signature ID |
| `rev` | Rule revision |

Validate the custom rule:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -S /etc/suricata/rules/local.rules
```

Run Suricata with the custom rule:

```bash
sudo suricata -c /etc/suricata/suricata.yaml -i eth0 -S /etc/suricata/rules/local.rules
```

In another terminal, generate ICMP traffic and monitor the alert log:

```bash
ping -c 5 8.8.8.8
sudo tail -f /var/log/suricata/fast.log
```

## Results

The lab report records successful Suricata configuration and ICMP traffic detection. The alert analysis identifies:

| Field | Observed value |
|---|---|
| Event type | `alert` |
| Source IP | `10.0.2.15` |
| Destination IP | `8.8.8.8` |
| Protocol | `ICMP` |
| Signature ID | `1000001` |
| Severity | `3` |

The report also demonstrates reviewing alerts in both `fast.log` and `eve.json`.

## Repository contents

- `Lab6_NIDS_Suricata.pdf` — lab report with student name and roll number removed.
- `screenshots/` — evidence images extracted from the report.

## Learning outcomes

This practical provided experience with deploying a NIDS, configuring network monitoring, managing detection rules, generating test traffic, and investigating alerts in Suricata logs.

## Notes

- Run these exercises only on systems and networks you own or are authorized to monitor.
- Network interfaces, IP addresses, gateways, and configuration paths may vary between environments.
- This is a learning lab, not a production Suricata deployment guide.
