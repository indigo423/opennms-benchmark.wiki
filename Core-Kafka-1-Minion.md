# 📐 Deployment

Efficiently use of hardware resources can be achieved with container deployments but introduce a lot of variables affecting the base line measurement. That makes it hard to predict how much of a workload a given deployment can handle.

## Compute and Storage

This benchmark lab is intended to give you a tool, that allows you to deploy 6 virtual machines.

| Component          | CPU | RAM  | Disk | Network | Description                 |
|:-------------------|:---:|:----:|:----:|:-------:|:----------------------------|
| OpenNMS Core       |  4  | 16GB | 30GB | 10Gbps  | OpenNMS Horizon 33.1.8      |
| PostgreSQL         |  4  | 8GB  | 30GB | 10Gbps  | PostgreSQL 15               |
| Apache Kafka       |  4  | 8GB  | 30GB | 10Gbps  | Kafka 3.9.1                 |
| OpenNMS Minion     |  4  | 8GB  | 30GB | 10Gbps  | Horizon Minion 33.1.8       |
| Net-SNMP Simulator |  4  | 8GB  | 30GB | 10Gbps  | Net-SNMP Agent              |
| Monitoring         |  4  | 8GB  | 30GB | 10Gbps  | Prometheus, Jaeger, Grafana |

| Component          | Azure SKU        | CPU Type                                      | IOPS Cap |
|:-------------------|:-----------------|:----------------------------------------------|:--------:|
| OpenNMS Core       | Standard_B4s_v2  | Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz |   3570   |
| PostgreSQL         | Standard_B4ls_v2 | Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz |   3570   |
| Apache Kafka       | Standard_B4ls_v2 | Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz |   3570   |
| OpenNMS Minion     | Standard_B4ls_v2 | Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz |   3570   |
| Net-SNMP Simulator | Standard_B4ls_v2 | Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz |   3570   |
| Monitoring         | Standard_B4ls_v2 | Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz |   3570   |

## ⛓️ Networking

![](./assets/ck1m.png)

### Testing network address plan

| Host       | Interface | IP Address       | Default gateway | Description               |
|:-----------|:----------|:-----------------|:----------------|:--------------------------|
| database   | ens0      | `192.0.2.4/26`   | 192.0.2.1       | PostgreSQL database       |
| core       | ens2      | `192.0.2.5/26`   | 192.0.2.1       | Core to PostgreSQL        |
| kafka      | ens0      | `192.0.2.68/26`  | 192.0.2.65      | Kafka Broker              | 
| core       | ens0      | `192.0.2.69/26`  | 192.0.2.65      | Core to Kafka             |
| minion     | ens2      | `192.0.2.70/26`  | 192.0.2.65      | Minion to Kafka           |
| minion     | ens0      | `192.0.2.133/26` | 192.0.2.129     | Minion to SNMP simulator  |
| netsim     | ens0      | `192.0.2.134/26` | 192.0.2.129     | SNMP Simulator            |

| Network      | Gateway Address | Default gateway | Description              |
|:-------------|:----------------|:----------------|:-------------------------|
| 10.42.0.0/16 | `192.0.2.201`   | `192.0.2.129`   | Network with SNMP Agents |

### Management network address plan

| Host       | Interface | IP Address       | Default gateway | Description               |
|:-----------|:----------|:-----------------|:----------------|:--------------------------|
| database   | ens1      | `192.0.2.196/26` | 192.0.2.193     | PostgreSQL Managament     |
| core       | ens1      | `192.0.2.197/26` | 192.0.2.193     | OpenNMS Core Managament   |
| kafka      | ens1      | `192.0.2.198/26` | 192.0.2.193     | Kafka Broker Managament   |
| minion     | ens1      | `192.0.2.199/26` | 192.0.2.193     | OpenNMS Minion Managament |
| monitoring | ens1      | `192.0.2.200/26` | 192.0.2.193     | Monitoring Managament     |
| netsim     | ens1      | `192.0.2.201/26` | 192.0.2.193     | SNMP Simulator            |


## Applications

* Grafana: http://192.0.2.200:3000
* OpenNMS Web UI: http://192.0.2.197:8980
* Jaeger: http://192.0.2.200:16686
* Kafka UI: http://192.0.2.198:8080


# Configuration

| Daemon           | Key configuration                                                                                  |
|:-----------------|----------------------------------------------------------------------------------------------------|
| Collectd         | 50 threads, 300 s interval SNMP, retries/timeout defaults                                          |
| Kafka Producer   | Enabled and metric forwarding enabled                                                              |

**Services enabled** 
- Manager
- TestLoadLibraries
- Eventd
- Alarmd
- Collectd
- Provisiond
- JettyServer
- KarafStartupMonitor

**Configuration file**
* [OpenNMS Core](https://github.com/indigo423/opennms-benchmark/tree/main/experiments/c1km1_4c16g_kfk_pm_snmp/roles/core/files)
* [OpenNMS Minion](https://github.com/indigo423/opennms-benchmark/tree/main/experiments/c1km1_4c16g_kfk_pm_snmp/roles/minion/files)

## SNMP Simulator

To simulate a larger set of network agents on the `netsim` Linux host, we can install a local route to a large set of IP addresses.

```bash
ssh azureuser@192.0.2.201 "sudo ip r a local 10.42.0.0/16 dev lo"
```

IPv4 forwarding needs to be enabled
```bash
ssh azureuser@192.0.2.201 "sudo sysctl -w net.ipv4.ip_forward=1"
```
Tha same can be achieved with IPv6 addresses.

```bash
ip -6 route add local 2001:db8:100::/64 dev lo
```

IPv6 address forwarding
```bash
sudo sysctl -w net.ipv6.conf.all.forwarding=1
```

### Minion

To access the 10.42.0.0/16 network a static route needs to be installed.

```bash
ssh azureuser@192.0.2.199 "sudo ip r a 10.42.0.0/16 via 192.0.2.134"
```
## 🕹️ Usage

Export your public SSH key in an enviornment variable SSH_PUBLIC_KEY:

```
export SSH_PUBLIC_KEY=$(cat ~/.ssh/id_rsa.pub)"
```

Deploy the lab in Azure using az cli.

```bash
cd azcli
./benchmark-lab.sh
```

SSH to the public IP for the monitoring host and install tailscale. Enable IPv4 forwarding and advertise the management network. You need to approve the advertised route in the machines "Edit Routes" section.

```bash
ssh azureuser@<public-ip>
sudo sysctl -w net.ipv4.ip_forward=1
```

```
sudo tailscale up --accept-routes --advertise-routes=192.0.2.192/26
```

Test connectivity to the monitoring VM's management IP

```
ping 192.0.2.200
```

Initialize the virtual machines

```bash
cd bootstrap
ansible-playbook -i inventory preparation-playbook.yml
```

Add routing entries for the SNMP simulation network

SNMP Simulator
```bash
ssh azureuser@192.0.2.201 "sudo ip route add local 10.42.0.0/16 dev lo"
```

Minion static route to SNMP simulation network

```bash
ssh azureuser@192.0.2.199 "sudo ip r a 10.42.0.0/16 via 192.0.2.134"
```

Deployment of the OpenNMS stack

```bash
cd ansible-opennms
ansible-playbook --user azureuser --become -i ../opennms-lab-inventory.yml opennms-playbook.yml --extra-vars="@../opennms-lab-vars.yml"
```
