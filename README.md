# Unified Infrastructure Monitoring System (UIMS)

A small, self-hosted "mini NOC": one place to watch the health, performance and availability of a Linux host, Docker containers, network services and a router, with alerting to Telegram.

Everything runs locally with Docker Compose on a single Ubuntu laptop. The network part uses a virtual MikroTik router (RouterOS CHR) running in GNS3, so no physical network gear is needed.

## What it answers

- Is the server up? How much CPU, RAM and disk is it using?
- Is any container crashing or using too many resources?
- Can users still reach my services (HTTP, ping)?
- Is a router interface down, and how much traffic does it carry?
- Who gets told when something breaks, and how fast?

## Architecture

```mermaid
flowchart LR
  subgraph Targets
    H[Linux host]
    C[Docker containers]
    S[Services<br/>HTTP and ICMP]
    R[MikroTik CHR router<br/>GNS3 lab]
  end

  H --> NE[Node Exporter]
  C --> CA[cAdvisor]
  S --> BB[Blackbox Exporter]
  R --> SN[SNMP Exporter]

  NE --> P[(Prometheus)]
  CA --> P
  BB --> P
  SN --> P

  P --> G[Grafana dashboards]
  P --> AM[Alertmanager]
  AM --> T[Telegram]
```

Prometheus scrapes the exporters, evaluates the alert rules and stores the metrics. Grafana only reads from Prometheus. Alertmanager groups alerts and sends them to Telegram.

## Components

| Category | Tool | Version | What it watches |
|---|---|---|---|
| Collection and storage | Prometheus | v3.16.0 | Scrapes everything, evaluates alert rules, keeps 7 days of data |
| Dashboards | Grafana | 13.3.1 | Visualisation |
| Server | Node Exporter | latest | CPU, RAM, disk, network of the host |
| Containers | cAdvisor | v0.61.1 | CPU, memory, network per container |
| Service availability | Blackbox Exporter | v0.28.0 | HTTP and ICMP probes from the outside |
| Network devices | SNMP Exporter | v0.30.1 | Interface status and traffic of a MikroTik CHR |
| Alerting | Alertmanager | v0.35.1 | Routing and Telegram notifications |
| Lab | GNS3 and RouterOS CHR | 2.2.63 and 7.24.6 | Virtual router with VPCS nodes |

## Dashboards

| Dashboard | Source |
|---|---|
| Node Exporter Full | Grafana.com ID 1860 |
| cAdvisor Docker Insights | Grafana.com ID 19908 |
| Prometheus Blackbox Exporter | Grafana.com ID 7587 |
| UIMS Network Overview | `grafana/dashboards/network-overview.json` (custom) |
| UIMS Alert Overview | `grafana/dashboards/alert-overview.json` (custom) |

### Screenshots

**Server (Node Exporter)**

![Server dashboard](docs/images/dashboard-server.png)

**Containers (cAdvisor)**

![Container dashboard](docs/images/dashboard-container.png)

**Service availability (Blackbox)**

![Blackbox dashboard](docs/images/dashboard-blackbox.png)

**Network (SNMP, MikroTik CHR)**

![Network dashboard](docs/images/dashboard-network.png)

**Alert overview**

![Alert overview dashboard](docs/images/dashboard-alerts.png)

**Telegram notification**

![Telegram alert](docs/images/telegram-alert.png)

**GNS3 lab topology**

![GNS3 topology](docs/images/gns3-topology.png)

## Alert rules

| Alert | Condition | Wait | Severity |
|---|---|---|---|
| `ProbeFailed` | `probe_success == 0` | 2 min | critical |
| `TargetDown` | `up == 0` | 2 min | critical |
| `DiskAlmostFull` | root filesystem above 90% | 10 min | warning |
| `InterfaceDown` | `ifOperStatus != 1` on `ether1` to `ether4` | 1 min | critical |
| `InterfaceErrors` | interface errors above 0 per second | 5 min | warning |

Every rule has a `for:` wait so that a short glitch does not wake anybody up.

## Repository layout

```text
.
├── alerts/                  Prometheus alert rules
│   ├── rules.yml
│   └── network-rules.yml
├── alertmanager/
│   ├── alertmanager.yml     Routing and Telegram receiver
│   └── secrets/             Telegram token and chat id (git-ignored)
├── compose/
│   ├── compose.yaml         The whole stack
│   └── .env.example         Template for Grafana admin credentials
├── exporters/
│   ├── blackbox/blackbox.yml
│   └── snmp/
│       ├── auths.example.yml
│       └── secrets/         Real SNMP auth (git-ignored)
├── grafana/dashboards/      Custom dashboards (JSON)
├── prometheus/prometheus.yml
└── docs/images/             Screenshots used in this README
```

## Getting started

### Requirements

- Linux with Docker and Docker Compose
- A Telegram bot (create one with `@BotFather`) and your chat id
- Optional, for the network part: GNS3 2.2.x with KVM, libvirt's default network (`virbr0`) and a MikroTik CHR 7.x image

### 1. Clone

```bash
git clone https://github.com/pikipik5758/unified-infra-monitoring.git
cd unified-infra-monitoring
```

### 2. Create the secret files

These files are ignored by git on purpose.

```bash
# Grafana admin credentials
cp compose/.env.example compose/.env
nano compose/.env            # set GF_SECURITY_ADMIN_USER and a strong GF_SECURITY_ADMIN_PASSWORD

# Telegram (the container runs as a normal user, so the files must be readable)
mkdir -p alertmanager/secrets && chmod 700 alertmanager/secrets
printf '%s' 'YOUR_BOT_TOKEN' > alertmanager/secrets/telegram_bot_token
printf '%s' 'YOUR_CHAT_ID'   > alertmanager/secrets/telegram_chat_id
chmod 644 alertmanager/secrets/telegram_*

# SNMP community
mkdir -p exporters/snmp/secrets && chmod 700 exporters/snmp/secrets
cp exporters/snmp/auths.example.yml exporters/snmp/secrets/auths.yml
nano exporters/snmp/secrets/auths.yml   # replace CHANGE_ME with your community
chmod 644 exporters/snmp/secrets/auths.yml
```

### 3. Adjust the targets

- In `prometheus/prometheus.yml`, set the `snmp-router` target to the IP of your router.
- The Node Exporter and SNMP Exporter run on the host network and listen on `172.17.0.1` (the default Docker bridge gateway). Change it if your bridge uses another address.

### 4. Start the stack

```bash
cd compose
docker compose config -q      # validate
docker compose up -d
docker compose ps
```

### 5. Open the tools

| Tool | URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Alertmanager | http://localhost:9093 |
| cAdvisor | http://localhost:8080 |
| Blackbox Exporter | http://localhost:9115 |

All published ports are bound to `127.0.0.1`. Node Exporter (9100) and SNMP Exporter (9116) are reachable only on the Docker bridge gateway.

### 6. Add the dashboards

In Grafana, add a Prometheus data source with the URL `http://prometheus:9090`, then import dashboards 1860, 19908 and 7587 by ID, and upload the two JSON files from `grafana/dashboards/`.

## Testing the alerts

These drills prove the whole chain works from the failing component to the phone.

1. **Fake service**: add `http://prometheus:9999` to the `blackbox-http` targets. `ProbeFailed` goes pending, then firing after about 2 minutes, and a Telegram message arrives.
2. **Internet loss**: turn the hotspot off. Ping and Google probes fail while internal services stay green.
3. **Cable pulled**: delete the link between the router and a VPCS node in GNS3. `InterfaceDown` fires for that interface and Telegram is notified.

## Lessons learned

- **`UP` does not mean healthy.** For a probe, `up` only says Prometheus could talk to the exporter. `probe_success` says whether the service itself works.
- **IPv6 and Docker.** Blackbox picked IPv6 first and failed instantly inside Docker. Setting `preferred_ip_protocol: ip4` fixed it.
- **Rejected samples.** On a few occasions Prometheus rejected most incoming samples as out of bounds or out of order for a short time, so queries such as `up` came back empty even though the targets looked healthy. The exact root cause was not established; it recovered by itself. The `prometheus_target_scrapes_sample_out_of_bounds_total` and `..._out_of_order_total` counters are worth watching.
- **Monitoring depends on the thing it monitors.** An alert about a lost internet connection cannot be delivered until the internet returns. Real setups use an out-of-band channel or a dead man's switch.
- **Management path.** The router is polled through `ether1`. If that link dies, the router disappears from SNMP entirely, so interface alerts cannot fire for it and `TargetDown` has to cover that case.
- **Every alert needs a wait.** Short glitches are normal. A `for:` duration separates noise from incidents.

## Security notes

- Secrets (`.env`, Telegram token and chat id, SNMP community) are never committed.
- Services publish ports on `127.0.0.1` only.
- SNMP v2c sends the community string in clear text, so it is only suitable for a lab. Use SNMPv3 in production.
- The router community is read-only and restricted to the host address.

## Known limitations

- It runs on a laptop that is not on 24/7. Gaps in graphs usually mean the laptop was off, not that everything was healthy.
- Only one virtual router is monitored.
- Alerts depend on the same internet connection as Telegram.

## Roadmap

- SNMPv3
- CPU and memory of the router through a custom SNMP module
- A dead man's switch alert to an external heartbeat service
- Log collection

## Contributing

Contributions are welcome. Open an issue to discuss an idea or send a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE).
