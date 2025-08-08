This scenario for this experiment is for the use case when OpenNMS is running in a larger monitoring application stack.
The Core service is used as an SNMP performance metric collector.
Collected metrics are forwarded via the "metrics" topic to a northbound monitoring system via Kafka.
The OpenNMS server itself is not persisting any performance metrics itself.

![](./assets/collectd-mediation.drawio.png)

For testing the deployment is used described in [[Core-Kafka-1-Minion]].

## 🎯 Goals

* Identify how many nodes and metrics can be reliable collected
* Use standard data collection for a Linux Net-SNMP agent
* Capture performance characteristics for the main components:
  * Database: CPU, Memory, Load, Network
  * Core: CPU,Memory, Load, Network
  * Kafka: CPU,Memory, Load, Network
  * Minion: CPU,Memory, Load, Network
  * SNMP Simulator: CPU,Memory, Load, Network

## 🧟 Non-Goals

* For the first iteration to build out this environment. We ignore a few parts to reduce complexity and speed up progress and preserve some of these topics for further iterations.
* Ignore mixed workloads because of a large set of combinations, e.g. Pollerd + Collectd, Syslog + SNMP Traps, Flows and Traps
* Ignore service outages and network latency

# Experiment 01

## Goal

* Collectd load behaviour by increasing workload incrementally
* Identify resource constraints and increasing workload affecting, Core, PostgreSQL, Minion and Kafka
* Identify the number of nodes in the given setup when it turns into an overload situation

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

## Configuration

| Component       | Description                                              |
|:----------------|----------------------------------------------------------|
| Collectd        | 50 threads, 300s interval SNMP, retries/timeout defaults |
| Kafka Producer  | Enabled and metric forwarding enabled                    |
| Network Latency | Low latency no SNMP outages                              |

## OpenNMS Core Services

For this experiment the following daemons in the `service-configuration.xml` where enabled:
- Manager
- TestLoadLibraries
- Eventd
- Alarmd
- Collectd
- Provisiond
- JettyServer
- KarafStartupMonitor

## Java Virtual Machine Settings

Content: `opennms.conf` 
```
JAVA_HEAP_SIZE=8192
JAVA_INITIAL_HEAP_SIZE=8192
ADDITIONAL_MANAGER_OPTIONS="-XX:+UseG1GC -javaagent:/opt/prom-jmx-exporter/jmx_prometheus_javaagent.jar=9299:/opt/prom-jmx-exporter/config.yaml"
```

## PostgreSQL 15

Content: `postgresql.conf`
```
# DB Version: 15
# OS Type: linux
# DB Type: mixed
# Total Memory (RAM): 7 GB
# CPUs num: 4
# Connections num: 100
# Data Storage: hdd

max_connections = 100
shared_buffers = 1792MB
effective_cache_size = 5376MB
maintenance_work_mem = 448MB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 4
effective_io_concurrency = 2
work_mem = 8822kB
huge_pages = off
min_wal_size = 1GB
max_wal_size = 4GB
max_worker_processes = 4
max_parallel_workers_per_gather = 2
max_parallel_workers = 4
max_parallel_maintenance_workers = 2
```

## Configuration files

* [OpenNMS Core](https://github.com/opennms-forge/opennms-benchmark/tree/main/experiments/c1km1_4c16g_kfk_pm_snmp/roles/core/files)
* [OpenNMS Minion](https://github.com/opennms-forge/opennms-benchmark/tree/main/experiments/c1km1_4c16g_kfk_pm_snmp/roles/minion/files)

## Requisition

To increase the load to the system, requisition files in a batch size of 1022 nodes where created.
For each batch a foreign-source without any detectors and policies are provided.

* [Requisitions](https://github.com/opennms-forge/opennms-benchmark/tree/main/experiments/c1km1_4c16g_kfk_pm_snmp/requisition)
* Provisioning via ReST using the [provisioning.sh](https://github.com/opennms-forge/opennms-benchmark/blob/main/experiments/c1km1_4c16g_kfk_pm_snmp/requisition/provisioning.sh) script

Adding batch 02 to the inventory for nodes 1023 till 2045
```bash
./provisioning.sh [ 01 | 02 | 03 | 04 | 05 ]
```

## SNMP Metric Collection

Load is increased by deploying batches of nodes every 30 minutes.
I kept batch 06 running for a longer period of time to see if it's stable.

| Batch | Nodes                    | Metrics per 5 minutes | Metrics per second |
|:-----:|--------------------------|:----------------------|:-------------------|
|  01   | 1022 Nodes * 176 Metrics | 179.872               | ~600               |
|  02   | 2045 Nodes * 176 Metrics | 359.920               | ~1200              |
|  03   | 3068 Nodes * 176 Metrics | 539.968               | ~1800              |
|  04   | 4091 Nodes * 176 Metrics | 720.016               | ~2400              |
|  05   | 5114 Nodes * 176 Metrics | 900.064               | ~3000              |
|  06   | 6137 Nodes * 176 Metrics | 1.080.112             | ~3600              |
|  07   | 7160 Nodes * 176 Metrics | 1.260.160             | ~4200              |

# Result Assets

| Test plan        | Action                                       |
|:-----------------|:---------------------------------------------|
| 2025-07-31 15:50 | Startup with 2 nodes, OpenNMS and the Minion |
| 2025-07-31 16:00 | Provisioning batch 01                        |
| 2025-07-31 16:30 | Provisioning batch 02                        |
| 2025-07-31 17:00 | Provisioning batch 03                        |
| 2025-07-31 17:30 | Provisioning batch 04                        |
| 2025-07-31 18:00 | Provisioning batch 05                        |
| 2025-07-31 18:30 | Provisioning batch 06                        |
| 2025-07-31 20:00 | Provisioning batch 07 broke it               |

| Reporting time | 2025-07-31 15:52:00 to 2025-07-31 20:42:26 |
|:---------------|:-------------------------------------------|

## OpenNMS Internal Metrics

![](assets/experiment-01/collectd-threads.png)

![](assets/experiment-01/jvm-core-gc.png)

![](assets/experiment-01/jvm-core-heap.png)

## System Metrics

### Database

![](assets/experiment-01/cpu-basic-database.png)

![](assets/experiment-01/context-switches-database.png)

![](assets/experiment-01/memory-database.png)

![](assets/experiment-01/network-database.png)

[Full Node Exporter Database](assets/experiment-01/full-node-exporter-database.png)

### OpenNMS Core

![](assets/experiment-01/cpu-basic-core.png)

![](assets/experiment-01/context-switches-core.png)

![](assets/experiment-01/memory-core.png)

![](assets/experiment-01/network-core.png)

[Full Node Exporter Core](assets/experiment-01/full-node-exporter-core.png)

### Kafka

![](assets/experiment-01/cpu-basic-kafka.png)

![](assets/experiment-01/context-switches-kafka.png)

![](assets/experiment-01/memory-kafka.png)

![](assets/experiment-01/network-kafka.png)

[Full Node Exporter Kafka](assets/experiment-01/full-node-exporter-kafka.png)

### OpenNMS Minion

![](assets/experiment-01/cpu-basic-minion.png)

![](assets/experiment-01/context-switches-minion.png)

![](assets/experiment-01/memory-minion.png)

![](assets/experiment-01/network-minion.png)

[Full Node Exporter Minion](assets/experiment-01/full-node-exporter-minion.png)


### SNMP Simulator

![](assets/experiment-01/cpu-basic-snmpsim.png)

![](assets/experiment-01/context-switches-snmpsim.png)

![](assets/experiment-01/memory-snmpsim.png)

![](assets/experiment-01/network-snmpsim.png)

[Full Node Exporter SNMP Simulator](assets/experiment-01/full-node-exporter-snmpsim.png)
