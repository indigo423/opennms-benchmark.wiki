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

## Experiment 1

# Configuration

| Daemon         | Key configuration                                                                                  |
|:---------------|----------------------------------------------------------------------------------------------------|
| Collectd       | 50 threads, 300 s interval SNMP, retries/timeout defaults                                          |
| Kafka Producer | Enabled and metric forwarding enabled                                                              |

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

- `JAVA_HEAP_SIZE: 8192`
- `JAVA_INITIAL_HEAP_SIZE: 8192`
- `ADDITIONAL_MANAGER_OPTIONS: "-XX:+UseZGC -javaagent:/opt/prom-jmx-exporter/jmx_prometheus_javaagent.jar=9299:/opt/prom-jmx-exporter/config.yaml"`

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
./provisioning.sh 02
```

## SNMP Metric Collection

| Nodes                    | Metrics per 5 minutes | Metrics per second |
|:-------------------------|:----------------------|:-------------------|
| 1022 Nodes * 176 Metrics | 179.872               | ~600               |
| 2045 Nodes * 176 Metrics | 359.920               | ~1200              |


# Result Assets
