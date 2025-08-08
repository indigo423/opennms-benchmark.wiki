This scenario for this experiment is for the use case when OpenNMS is running in a larger monitoring application stack.
The Minion is used as an SNMP v2c Trap receiver.
Received SNMP Traps are persisted in the OpenNMS database and forwarded to Kafka into the events topic.
OpenNMS Alarmd is not configured to create or manage alarm lifecycles.
As a SNMP trap example the `uei.opennms.org/generic/traps/SNMP_Cold_Start` is generated.

![](./assets/experiment-02/snmp-trap-load-test.drawio.png)

For this experiment the deployment is used from [[Core-Kafka-1-Minion]].

## 🎯 Goals

* Identify how many SNMP Traps can be reliably processed without data loss
* Use standard settings for Trapd
* Capture performance characteristics for the main parts:
  * Database: CPU, Memory, Load, Network
  * Core: CPU,Memory, Load, Network
  * Kafka: CPU,Memory, Load, Network
  * Minion: CPU,Memory, Load, Network
  * SNMP Simulator: CPU,Memory, Load, Network

## 🧟 Non-Goals

* Variables for tuning Trapd with queue/batch sizes, and batch interval
* Mixed workloads because of a large set of combinations, e.g. Pollerd + Collectd, Syslog + SNMP Traps, Flows and Traps
* Service outages and network latency
* Alarm lifecycle processing based on SNMP Traps
* Kernel parameters for UDP socket tuning 

# Experiment 02

## Goal

* Collectd load behavior by increasing workload incrementally
* Identify resource constraints by increasing workload affecting, Core, PostgreSQL, Minion and Kafka
* Identify the number of SNMP Traps per second the system is saturated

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

| Component       | Description                                                      |
|:----------------|------------------------------------------------------------------|
| Trapd           | 0 threads, 10000 queue size, 1000 batch size, 500 batch interval |
| Kafka Producer  | Enabled with event forwarding                                    |
| Network Latency | Low latency                                                      |

## OpenNMS Core Services

For this experiment the following daemons in the `service-configuration.xml` where enabled:
- Manager
- TestLoadLibraries
- Eventd
- Alarmd
- Provisiond
- JettyServer
- KarafStartupMonitor
- Trapd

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

* [OpenNMS Core](https://github.com/opennms-forge/opennms-benchmark/tree/main/experiments/c1km1_4c16g_kfk_pm_snmptraps/roles/core/files)
* [OpenNMS Minion](https://github.com/opennms-forge/opennms-benchmark/tree/main/experiments/c1km1_4c16g_kfk_pm_snmptraps/roles/minion/files)

## Requisition

A network inventory with 10229 Linux nodes is provisioned.
The SNMP traps for a load test are sent to a single node.

* [Requisitions](https://github.com/opennms-forge/opennms-benchmark/tree/main/experiments/c1km1_4c16g_kfk_pm_snmptraps/requisition)
* Provisioning via ReST using the [provisioning.sh](https://github.com/opennms-forge/opennms-benchmark/blob/main/experiments/c1km1_4c16g_kfk_pm_snmp/requisition/provisioning.sh) script

## SNMP v2c Trap load test

Load is increased by sending various SNMP traps in batches to the Minion.

> [!NOTE]
> The traps per second measurements are taken from a 15 second sampling window.

| Batch | volume                 | Traps total per batch | Load Duration |
|:-----:|------------------------|:----------------------|---------------|
|  01   | ~100 traps per second  | 90.000                | 16m 15s       |
|  02   | ~500 traps per second  | 450.000               | 17m 30s       |
|  03   | ~1000 traps per second | 900.000               | 17m 45s       |
|  04   | ~2000 traps per second | 1.800.000             | 18m           |
|  05   | ~4000 traps per second | 3.600.000             | 17m 45s       |

# Result Assets

Measurements taken from Trapd running on the Core system, persisting the events into the PosgreSQL database.

| Test plan           | Action         | Finished Sending              | Trapd Processing time  | Traps per second | In database |
|:--------------------|:---------------|:------------------------------|:----------------------:|:----------------:|:-----------:|
| 2025-08-05 22:23:00 | start batch 01 | 2025-08-05 22:39:15 [16m 15s] |        16m 30s         |       ~97        |   90.000    |
| 2025-08-05 22:45:15 | start batch 02 | 2025-08-05 23:02:45 [17m 30s] |        17m 30s         |       ~460       |   450.000   |
| 2025-08-05 23:08:00 | start batch 03 | 2025-08-05 23:25:45 [17m 45s] |        17m 45s         |       ~890       |   900.000   |
| 2025-08-05 23:31:30 | start batch 04 | 2025-08-05 23:49:30 [18m]     |          18m           |      ~1780       |  1.800.000  |
| 2025-08-05 23:55:45 | start batch 05 | 2025-08-05 00:13:30 [17m 45s] |        23m 15s         |      ~2800       |  3.600.000  |

> [!IMPORTANT]
> We can see a limit with the default settings around 2800 traps per second.
> What's interesting, we don't see any saturation on dependencies like PostgreSQL, Core, Kafka or the Minion.
> As all traps are forwarded from the Minion to Kafka in time, we don't lose traps.

| Reporting time | 2025-08-05 22:10:00 to 2025-08-06 00:25:00 |
|:---------------|:-------------------------------------------|

> [!NOTE]
> The time for the systems and database is UTC.
> Grafana used UTC+2 for the reporting which explains the 2 hour time difference in the SQL queries.

![](assets/experiment-02/sql-verification-90000.png)

![](assets/experiment-02/sql-verification-450000.png)

![](assets/experiment-02/sql-verification-900000.png)

![](assets/experiment-02/sql-verification-1800000.png)

![](assets/experiment-02/sql-verification-3600000.png)

## OpenNMS Internal Metrics

![](assets/experiment-02/snmp-trap-reception.png)

[Full internal OpenNMS Core](assets/experiment-02/snmp-trap-reception-full-internal.png)

## System Metrics

### Database

![](assets/experiment-02/cpu-basic-database.png)

![](assets/experiment-02/context-switches-database.png)

![](assets/experiment-02/memory-database.png)

![](assets/experiment-02/network-database.png)

[Full Node Exporter Database](assets/experiment-02/full-node-exporter-database.png)

### OpenNMS Core

![](assets/experiment-02/cpu-basic-core.png)

![](assets/experiment-02/context-switches-core.png)

![](assets/experiment-02/memory-core.png)

![](assets/experiment-02/network-core.png)

[Full Node Exporter Core](assets/experiment-02/full-node-exporter-core.png)

### Kafka

![](assets/experiment-02/cpu-basic-kafka.png)

![](assets/experiment-02/context-switches-kafka.png)

![](assets/experiment-02/memory-kafka.png)

![](assets/experiment-02/network-kafka.png)

[Full Node Exporter Kafka](assets/experiment-02/full-node-exporter-kafka.png)

### OpenNMS Minion

![](assets/experiment-02/cpu-basic-minion.png)

![](assets/experiment-02/context-switches-minion.png)

![](assets/experiment-02/memory-minion.png)

![](assets/experiment-02/network-minion.png)

[Full Node Exporter Minion](assets/experiment-02/full-node-exporter-minion.png)

### SNMP Simulator

![](assets/experiment-02/cpu-basic-snmpsim.png)

![](assets/experiment-02/context-switches-snmpsim.png)

![](assets/experiment-02/memory-snmpsim.png)

![](assets/experiment-02/network-snmpsim.png)

[Full Node Exporter SNMP Simulator](assets/experiment-02/full-node-exporter-snmpsim.png)
