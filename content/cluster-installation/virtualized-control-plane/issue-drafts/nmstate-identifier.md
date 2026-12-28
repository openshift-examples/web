---
title: "Issue draft: static network examples without identifier: mac-address"
description: "documentation bug, OCPBUGS, component: Documentation / Installer"
tags: ['ocp-v','v5.0','ipi','abi','issue-draft']
---
# Issue draft: static network examples without identifier: mac-address

Type: documentation bug, OCPBUGS, component: Documentation (Installing on bare metal, Agent-based Installer)

!!! info "Status"

    Filed as [OCPBUGS-161959](https://redhat.atlassian.net/browse/OCPBUGS-161959).
    See the ToDo list of [Virtualized control planes](../index.md#todo).

## Title

Docs: static network (NMState) examples use the interface name `eth0` without
`identifier: mac-address`, the configuration silently fails when the kernel name differs

## Affected

OpenShift Container Platform 5.0 documentation, NMState examples that identify the interface
only by `name` (for example `name: eth0`):

- Installing on bare metal, 3.3.15 Configuring the install-config.yaml file, `hosts[].networkConfig`,
  for example 3.3.15.13 Configuring host network interfaces for subnets
  ([link](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-ipi_install_configuring_host_network_interfaces_for_subnets_install_a_bare_metal_ipi_cluster))
- Installing an on-premise cluster with the Agent-based Installer, 1.5.3 Static networking,
  sample `nmstateconfig.yaml`
  ([link](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-agent_install_networking_static_prepare_to_install_with_agent_based_installer))
- Nodes, 6.4.1 Add one or more nodes using a configuration file, example `nodes-config.yaml`
  ([link](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/administer-adding_node_iso_yaml_2))
- Install a virtualized control plane cluster, Deploying a virtualized control plane with
  the Agent-based installer, example `install-config.yaml`, `platform.baremetal.hosts[].networkConfig`
  ([link](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-proc_virt_installing_vcp_abi_vcp_deploy)):

    ```yaml title="install-config.yaml, host master-0"
          networkConfig:
            interfaces:
              - name: enp1s0
                mac-address: 52:54:00:00:00:01
                type: ethernet
                state: up
    ```

    The worker hosts use `name: ens1f0` the same way. The `agent-config.yaml` example of this
    page has no `networkConfig`.

Some examples set `mac-address`, but none sets `identifier: mac-address`.

## Description

Without `identifier: mac-address`, NMState identifies the interface by `name`. The example name
`eth0` only works if RHEL CoreOS gives the NIC exactly this name. With predictable interface
names, the name usually differs (for example `enp1s0` in KubeVirt VMs, `eno1` or `ens1f0` on
bare metal). The generated connection profile then never matches a device, the node gets no IP
address in the initramfs and `ignition-fetch.service` retries the machine config server URL
forever (`connect: network is unreachable`).

With `identifier: mac-address`, NMState identifies the interface by its MAC address and `name`
is only the name of the connection profile, see the KCS
[7055875](https://access.redhat.com/kb/7055875).

## Evidence

Bare metal IPI, OpenShift 5.0.5, KubeVirt VMs as hosts
([Virtualized control planes](../index.md#troubleshooting-no-ip-address-in-the-initramfs)):

- `networkConfig` with `name: eth0` and without `identifier: mac-address`: the NIC is `enp1s0`,
  `/run/NetworkManager/system-connections/` only contains `eth0.nmconnection`, the node stays
  without an IP address and the installation hangs.
- `networkConfig` with `identifier: mac-address` and `mac-address`: installation succeeded with
  bare metal IPI, the agent-based installer and the static network configuration of the
  assisted installer.

## Steps to reproduce

1. Use the `networkConfig` example from the documentation (`name: eth0`, no
   `identifier: mac-address`) on a host whose NIC is not named `eth0` by the kernel.
2. Install the cluster (bare metal IPI or agent-based).
3. On the console of the node: `ip -br link`, `ls /run/NetworkManager/system-connections/`.

## Actual result

The connection profile is generated for `eth0`, the NIC has a different name, the node gets no
IP address and the installation hangs.

## Expected result

The examples work regardless of the kernel interface name, or the documentation clearly states
that `name` must match the name RHEL CoreOS gives the NIC.

## Suggested fix

- Add `identifier: mac-address` and `mac-address: <NIC_mac_address>` to the interfaces in the
  NMState examples, and explain that `name` is then only the profile name.
- Or add a note that, without `identifier: mac-address`, `name` must be the interface name of
  RHEL CoreOS (predictable names, not `eth0`).
- Link the KCS [7055875](https://access.redhat.com/kb/7055875).
