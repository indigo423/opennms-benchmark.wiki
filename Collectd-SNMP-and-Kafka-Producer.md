This scenario for this experiment is for the use case when OpenNMS is running in a larger monitoring application stack.
The Core service is used as an SNMP performance metric collector.
Collected metrics are forwarded via the "metrics" topic to a northbound monitoring system via Kafka.
The OpenNMS server itself is not persisting any performance metrics itself.

![](./assets/collectd-mediation.drawio.png)

For testing the deployment is used described in [[Core-Kafka-1-Minion]].

## 🎯 Goals

* Provide an optimal performance baseline about the maximum handled SNMP metrics collected from a set of Nodes running Net-SNMP with default settings, through a Minion via Apache Kafka.
* Provide an Optimal Performance Baseline about the maximum of receivable SNMPv2 traps through one Minion via Apache Kafka with default settings.
* Provide an Optimal Performance Baseline about the maximum receivable Syslog messages through one Minion via Apache Kafka with default settings.
* Build a GitHub repository which makes this tasks repeatable with different hardware specifications
* Build a framework where we can add experiments with additional features and allows increasing the complexity
* Deployment of the components can be done using [Ansible OpenNMS](https://github.com/opennms-forge/ansible-opennms) roles on the VM's natively
* If k8s is required, the Core instance could run a single node k8s cluster and  [OpenNMS Helm charts](https://github.com/opennms/helm-charts) can be used.

## 🧟 Non-Goals

* For the first iteration to build out this environment. We ignore a few parts to reduce complexity and speed up progress and preserve some of these topics for further iterations.
* We would ignore for now workload mixes because of a large set of combinations, e.g. Pollerd + Collectd, Syslog + SNMP Traps, Flows and Traps
* Ignore service outages and network latency to provide a base line as an orientation



## Experiment 1
