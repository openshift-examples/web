---
title: "Issue draft: VCP agent-based installation, boot steps missing"
description: "docs bug, OCPBUGS, component: Documentation / Virtualized control planes"
tags: ['ocp-v','v5.0','agent-based','issue-draft']
---
# Issue draft: VCP agent-based installation, boot steps missing

Type: docs bug, OCPBUGS, component: Documentation / Virtualized control planes

!!! info "Status"

    Draft, not filed yet. See the ToDo list of [Virtualized control planes](../index.md#todo).

## Title

[docs] Virtualized control planes 4.1 "Deploying a virtualized control plane with the Agent-based installer": step 5 "Boot each node from the agent ISO" has no sub-steps

## Affected documentation

- OpenShift Container Platform 5.0, Virtualized control planes, 4.1 "Deploying a virtualized control
  plane with the Agent-based installer", step 5:
  <https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html-single/virtualized_control_planes/index#vcp-installing-cluster>

## Description

Step 5 reads "Boot each node from the agent ISO:" and ends with the colon. The sub-steps are
missing. A reader does not learn how to get the ISO into the VMs through KubeVirt Redfish, how to
boot from it once, and what to do with the virtual media after the installation.

The procedure also does not mention that `hosts` in `agent-config.yaml` replace the hosts of
`install-config.yaml`. The installer then prints `hosts from install-config.yaml are ignored` and
the BMC data is lost, so the new cluster has no BareMetalHosts with BMC credentials.

## Proposed sub-steps (tested with OpenShift 5.0.5, KubeVirt Redfish 5.0)

1. Copy `agent.x86_64.iso` to an HTTP server that the hosting cluster can reach. The ISO contains
   the pull secret and the BMC credentials, remove it after the installation.
2. Insert the ISO into each node:
   `POST /redfish/v1/Systems/<namespace>.<vm>/VirtualMedia/Cd/Actions/VirtualMedia.InsertMedia`
   with `{"Image": "<iso url>"}`. KubeVirt Redfish downloads the ISO into a PVC
   (storage class `datavolume.storage_class` of the KubeVirt Redfish configuration, shared storage).
3. Wait until `GET .../VirtualMedia/Cd` shows `"Inserted": true` for every node.
4. Set a one-time boot override to the CD:
   `PATCH /redfish/v1/Systems/<namespace>.<vm>` with
   `{"Boot": {"BootSourceOverrideTarget": "Cd", "BootSourceOverrideEnabled": "Once"}}`.
5. Power on the nodes, the rendezvous host first:
   `POST /redfish/v1/Systems/<namespace>.<vm>/Actions/ComputerSystem.Reset` with `{"ResetType": "On"}`.
6. After `agent wait-for install-complete`: Ironic in the new cluster ejects the virtual media when it
   registers the BareMetalHosts (platform `baremetal` with BMC data). The running VMs keep the CD-ROM
   until they restart (`RestartRequired=True` on the VM, the ISO PVC stays `Terminating`). Restart the
   VMs one at a time and wait for the node to be `Ready` before the next one.

Add a note to step 2 or to the `agent-config.yaml` example: keep the host settings (including `bmc`)
in `install-config.yaml` `platform.baremetal.hosts` and do not add `hosts` to `agent-config.yaml`.

## Evidence

- Lab installation with 3 control plane and 2 worker VMs, OpenShift 5.0.5: install complete 42m46s
  after power on, 5 BareMetalHosts `externally provisioned` with the KubeVirt Redfish BMC addresses.
- Write-up: [Virtualized control planes, Agent-based installer](../index.md#agent-based-installer).
