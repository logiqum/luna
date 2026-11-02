<p align="center">
  <a href="https://logrok.com/download"><img src=".github/assets/luna-banner.png" alt="LUnA, the logrok universal agent: one static binary, every endpoint, any SIEM" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/logiqum/luna/releases/latest"><img src="https://img.shields.io/github/v/release/logiqum/luna?label=release&color=22c55e" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS%20%7C%20BSD%20%7C%20Solaris%20%7C%20AIX-1d4ed8" alt="Platforms: Windows, Linux, macOS, BSD, Solaris, AIX">
  <img src="https://img.shields.io/badge/FIPS%20140--3-default%20build-0f766e" alt="FIPS 140-3 mode in the default build">
  <img src="https://img.shields.io/badge/output-RFC%205424%20syslog%20%C2%B7%20OTLP%20%C2%B7%20SIEM-6d28d9" alt="Outputs: RFC 5424 syslog, OTLP and native SIEM destinations">
</p>

# LUnA — the logrok universal agent

The cross-platform, vendor-neutral endpoint **log-forwarding agent**: a single static, dependency-free binary
that collects endpoint logs (Windows Event Log, ETW, WMI, files, journald, syslog, MQTT, HTTP, Linux audit,
macOS unified logs, SNMP traps, Modbus equipment, …) and forwards them as standard **syslog (RFC 5424) over
TCP/TLS** to any aggregator — a [logrok](https://logrok.com) deployment by default, or any third-party syslog
collector / SIEM. It also delivers natively to **Splunk HEC, Microsoft Sentinel, Cortex XSIAM, Elasticsearch /
OpenSearch, Kafka, S3, Grafana Loki, OTLP, Logstash (Beats) and Fluentd (Forward)** when you would rather skip
the syslog hop. As a gateway it receives from Filebeat and Winlogbeat, Fluent Bit, OpenTelemetry Collectors,
Splunk HEC senders and GELF, and from Windows hosts with no agent installed, through Windows Event Forwarding
and an OpenWEC collector. Disk store-and-forward keeps data safe across air-gapped or intermittent links, and
the Linux, Windows, macOS, FreeBSD, NetBSD and Solaris binaries run in FIPS 140-3 mode by default.

**This repository hosts the public downloads and the operator docs.** The friendly landing page is
**[logrok.com/download](https://logrok.com/download)**.

## Download

**Download: [logrok.com/download](https://logrok.com/download)** — installers for every platform, checksums and
install commands.

The same files are attached to every release under **stable, version-less names** (so links never change) —
the [**latest release**](https://github.com/logiqum/luna/releases/latest) has them all:

| Platform | Files |
|---|---|
| **Windows** x64 / arm64 | `luna-windows-amd64.msi` · `luna-windows-arm64.msi` (or the raw `.exe`) — Authenticode-signed |
| **Linux** x64 / arm64 / armv7 | `.deb` · `.rpm` · `.tar.gz` · or the raw static binary (`luna-linux-amd64`, …) |
| **macOS** Intel / Apple Silicon | `luna-darwin-amd64.pkg` · `luna-darwin-arm64.pkg` |
| **Container** (multi-arch) | `docker pull ghcr.io/logiqum/luna:latest` |
| **Other** | FreeBSD / NetBSD / OpenBSD / Solaris / AIX static binaries |
| **LUnA Crescent** (constrained hosts) | `luna-crescent-<os>-<arch>` for Linux (amd64, arm64, armv7, riscv64, mipsle), FreeBSD, OpenBSD and NetBSD, plus `.deb` / `.rpm` / `.tar.gz` — a smaller build with the core inputs, the syslog output and disk store-and-forward |
| **luna-migrate** (converter) | `luna-migrate-<os>-<arch>` for Linux, Windows and macOS — see below |

Quick starts:

```sh
# Debian/Ubuntu
sudo dpkg -i luna-linux-amd64.deb

# RHEL/SUSE
sudo rpm -i luna-linux-x86_64.rpm

# Windows (elevated)
msiexec /i luna-windows-amd64.msi /qn

# macOS
sudo installer -pkg luna-darwin-arm64.pkg -target /

# Container (gateway / Kubernetes)
docker run -d --name logrok-universal-agent \
  -v /etc/logrok-universal-agent/agent.yaml:/etc/logrok-universal-agent/agent.yaml:ro \
  -v logrok-spool:/var/lib/logrok-universal-agent \
  -p 5514:5514 \
  ghcr.io/logiqum/luna:latest
```

## Moving from another forwarder

`luna-migrate` turns another forwarder's configuration into a LUnA configuration, plus a report of everything
it could not carry over, and checks the result with the installed agent. Credentials are never copied. Sources:
Splunk Universal Forwarder, Filebeat, Winlogbeat, NXLog, Fluent Bit, Fluentd, Promtail, the OpenTelemetry
Collector, Graylog Sidecar, Elastic Agent, Wazuh / OSSEC, Datadog Agent, Azure Monitor Agent, Logstash,
rsyslog, Vector and syslog-ng. Each [migration guide](docs/migration/) says what the converter was verified
against. The converter is free; the modules a converted configuration uses are licensed as usual.

## Verify what you downloaded

On a security agent, don't skip this. Every release ships `SHA256SUMS`, and the container image is
cosign-signed.

```sh
# Checksums
curl -LO https://github.com/logiqum/luna/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing

# Container signature (key-based cosign; public key lives in this repo)
cosign verify --key https://raw.githubusercontent.com/logiqum/luna/main/cosign.pub \
  ghcr.io/logiqum/luna:latest
```

## Documentation

- **[User guide](docs/USER-GUIDE.md)** — install, run, deploy, operate, troubleshoot, and platform notes.
- **[Configuration reference](docs/CONFIGURATION.md)** — every input, processor, and output with all options.
- **[Licensing](docs/LICENSING.md)** — the Core/Apex split, the license file, and how offline validation works.
- **[Compliance mappings](docs/compliance/README.md)** — PCI DSS, NERC CIP, NIS2, DORA and CMMC, honestly scoped.

These docs are kept in sync with each release automatically.

## What this repository contains

This is LUnA's **public download and documentation** home: signed release binaries, the operator docs above,
example configurations, and the `cosign.pub` verification key. Verify any download with `SHA256SUMS` and
`cosign`.

## License

LUnA is licensed under the **[End-User License Agreement](LICENSE)**. The free **Core** capability set runs
with no license for non-commercial use, for use alongside a licensed logrok deployment, and for commercial
use on up to **10 agents**.

The line is simple: **Core collects from the host and forwards one open standard — RFC 5424 syslog over
TCP/TLS — to one destination.** Anything that reads a privileged or proprietary operating-system subsystem
(Windows Event Log, ETW, WMI, Linux audit, macOS unified logs), or speaks a named vendor or platform API
(Splunk HEC, Microsoft Sentinel, Cortex XSIAM, Elasticsearch, Kafka, S3, Grafana Loki, OTLP, Beats, Fluent), is **Apex** — as are disk
store-and-forward, central fleet management, per-agent mTLS, edge reduction, redaction, Kubernetes container
logs, the UDP data-diode output and multi-destination fan-out. **TLS is never gated.** Apex is included at no
charge with a licensed logrok deployment, or purchased standalone. Validation is fully offline — no
phone-home. See **[docs/LICENSING.md](docs/LICENSING.md)** for the full split.
