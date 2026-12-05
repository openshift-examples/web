---
title: Virtualized control planes
linktitle: Virtualized control planes
description: Run OpenShift control plane nodes as VMs on OpenShift Virtualization with a virtual BMC
tags: ['cnv', 'kubevirt','ocp-v','v5.0','bmc','redfish','kubevirt-redfish','agent-based']
---
# Virtualized control planes

This page shows how to run the nodes of an OpenShift cluster as virtual machines
on another OpenShift cluster with OpenShift Virtualization (the hosting cluster).
[KubeVirt Redfish](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/virtualized_control_planes/vcp-preparing-environment#proc_virt-installing-kubevirt-redfish_vcp-preparing-environment)
runs on the hosting cluster and exposes a Redfish API for the VMs. You can then
manage the VMs like bare metal hosts (attach virtual media, power them on and off)
and install the cluster with the agent-based installer.

!!! warning "Lab setup, not production ready"

    This is a test setup to explore the concept. It is **not** meant to be production ready.
    For example, KubeVirt Redfish runs with a single replica, TLS is terminated at the route
    and all `curl` calls skip certificate verification (`-k`).

    For a production ready setup, follow the official Red Hat documentation:

    * [Virtualized control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/virtualized_control_planes/index)
    * [Deploying Highly Available Virtualized Control Planes on OpenShift Virtualization Cluster](https://access.redhat.com/kb/7137208)

Tested with:

|Component|Version|
|---|---|
|OpenShift|v5.0.3|
|OpenShift Virt|v5.0.3|

## Overview

The example cluster `rbohne-vcp1` consists of three control plane and two worker
VMs in the namespace `rbohne-vcp1` on the hosting cluster:

|VM|IP|MAC address|Redfish system ID|
|---|---|---|---|
|control-plane-0|10.32.98.13|0E:C0:EF:20:62:0D|rbohne-vcp1.control-plane-0|
|control-plane-1|10.32.98.14|0E:C0:EF:20:62:0E|rbohne-vcp1.control-plane-1|
|control-plane-2|10.32.98.15|0E:C0:EF:20:62:0F|rbohne-vcp1.control-plane-2|
|worker-0|10.32.98.16|0E:C0:EF:20:62:10|rbohne-vcp1.worker-0|
|worker-1|10.32.98.17|0E:C0:EF:20:62:11|rbohne-vcp1.worker-1|

The MAC addresses must match in the VM manifests and in `install-config.yaml`.

## Install KubeVirt Redfish

Create the namespace for the cluster:

```shell
oc new-project rbohne-vcp1
```

Adjust `kubevirt-redfish/secret.yaml` before you apply it:

* `chassis[].namespace`: the namespace of the VMs
* `authentication.users[].password.hash`: bcrypt hash of the Redfish password,
  for example created with `htpasswd -bnBC 5 "" '<password>' | tr -d ':\n'`
* `datavolume.storage_class`: storage class for the virtual media (ISO) DataVolumes

The `kustomization.yaml` deploys everything into the namespace `rbohne-vcp1`.
This is required because `clusterrole.yaml` contains a namespaced `Role`:
KubeVirt Redfish can only manage VMs in its own namespace.

```shell
oc apply -k kubevirt-redfish/
```

???+ note "KubeVirt Redfish manifests"

    === "kustomization.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/kubevirt-redfish/kustomization.yaml"
        ```

    === "secret.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/kubevirt-redfish/secret.yaml"
        ```

    === "deployment.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/kubevirt-redfish/deployment.yaml"
        ```

    === "clusterrole.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/kubevirt-redfish/clusterrole.yaml"
        ```

## Create the virtual machines

Important settings in the VM manifests:

* Label `redfish-enabled: "true"`: matches the `vm_selector` of KubeVirt Redfish
* Label `vcp-cluster: vcp1` plus a required pod anti-affinity rule: every VM runs on a
  different hypervisor node. The hosting cluster needs at least five nodes for this example.
* `runStrategy: Halted`: the VMs are powered on later via Redfish
* UEFI firmware without Secure Boot, matching `bootMode: UEFI` in `install-config.yaml`
* CPU model `Haswell-v4` with the `vmx` feature (nested virtualization)
* A fixed MAC address on the bridged interface

The PodDisruptionBudget keeps at least two VMs with the label `vcp-cluster: vcp1` running.
The selector matches the worker VMs too.

```shell title="Create VMs and PodDisruptionBudget"
for vm in control-plane-0 control-plane-1 control-plane-2 worker-0 worker-1 ; do
  oc apply -f cluster-vcp1/${vm}.yaml
done
oc apply -f cluster-vcp1/pdb.yaml
```

???+ note "VM and PodDisruptionBudget manifests"

    === "control-plane-0.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/cluster-vcp1/control-plane-0.yaml"
        ```

    === "pdb.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/cluster-vcp1/pdb.yaml"
        ```

### Check the Redfish API

```shell
export PASSWORD=xxxx
export REDFISH_HOST=redfish-rbohne-vcp1.apps.isar.coe.muc.redhat.com
```

Example output with only the control plane VMs deployed:

```shell title="List Redfish systems" hl_lines="9 12 15"
% curl -sk -u "admin:${PASSWORD}" https://${REDFISH_HOST}/redfish/v1/Systems
{
  "@odata.context": "/redfish/v1/$metadata#ComputerSystemCollection.ComputerSystemCollection",
  "@odata.id": "/redfish/v1/Systems",
  "@odata.type": "#ComputerSystemCollection.ComputerSystemCollection",
  "Name": "Computer System Collection",
  "Members": [
    {
      "@odata.id": "/redfish/v1/Systems/rbohne-vcp1.control-plane-0"
    },
    {
      "@odata.id": "/redfish/v1/Systems/rbohne-vcp1.control-plane-1"
    },
    {
      "@odata.id": "/redfish/v1/Systems/rbohne-vcp1.control-plane-2"
    }
  ],
  "Members@odata.count": 3
}
```

## Create the agent ISO

Adjust `cluster-vcp1/install-config.yaml` and `cluster-vcp1/agent-config.yaml`.

Download the installer:

```shell
curl -L -O https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable-5.0/openshift-install-linux-5.0.1.tar.gz
tar xzvf openshift-install-linux-5.0.1.tar.gz openshift-install
```

The installer consumes (deletes) the config files, so work on a copy:

```shell
mkdir install
cp cluster-vcp1/install-config.yaml cluster-vcp1/agent-config.yaml install/
./openshift-install agent create image --dir install
```

Copy `install/agent.x86_64.iso` to a web server that the hosting cluster can reach.

## Boot the VMs from the ISO

All loops run against every VM in the namespace `rbohne-vcp1`.

Insert the ISO as virtual media:

```shell title="Insert the ISO into all VMs"
export ISO_URL=https://sf2.coe.muc.redhat.com/agent.x86_64.iso

for vm in $( oc get vm -n rbohne-vcp1 -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;

  curl -k -X POST -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{"Image": "'"$ISO_URL"'"}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.${vm}/VirtualMedia/cdrom0/Actions/VirtualMedia.InsertMedia

done;
```

Check the virtual media:

```shell
curl -sk -u admin:$PASSWORD \
  https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.control-plane-0/VirtualMedia/cdrom0 | jq '{Inserted, Image}'
```

Power on the VMs:

```shell title="Power on all VMs"
for vm in $( oc get vm -n rbohne-vcp1 -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;

  curl -k -X POST -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{"ResetType": "On"}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.${vm}/Actions/ComputerSystem.Reset

done;
```

## Monitor the installation

```shell
./openshift-install agent wait-for bootstrap-complete --dir install
./openshift-install agent wait-for install-complete --dir install
```

## Power off and eject the ISO

Power off the VMs first, then eject the ISO.

```shell title="Power off all VMs"
for vm in $( oc get vm -n rbohne-vcp1 -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;

  curl -k -X POST -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{"ResetType": "ForceOff"}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.${vm}/Actions/ComputerSystem.Reset

done;
```

`ForceOff` stops the VM immediately. Use `GracefulShutdown` for a clean shutdown of the guest OS.
List the supported reset types of a system:

```shell
curl -sk -u admin:$PASSWORD https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.control-plane-0 \
  | jq '{PowerState, ResetTypes: .Actions["#ComputerSystem.Reset"]["ResetType@Redfish.AllowableValues"]}'
```

```shell title="Eject the ISO from all VMs"
for vm in $( oc get vm -n rbohne-vcp1 -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;

  curl -k -X POST -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.${vm}/VirtualMedia/cdrom0/Actions/VirtualMedia.EjectMedia

done;
```

## Alternative: fakefish

Before KubeVirt Redfish, this setup used the community project
[fakefish](https://github.com/openshift-metal3/fakefish/tree/main/kubevirt_scripts):
one fakefish deployment per VM (see `node-template.yaml` and `single-vm-vbmc.yaml`).
fakefish uses different Redfish paths:

```shell
export HOST="ff-node-oi5cyy-rbohne-fakefish.apps.isar.coe.muc.redhat.com"
export ISO_URL=http://tinycorelinux.net/16.x/x86/release/Core-current.iso
```

Check the system and the virtual media:

```shell
curl -s https://$HOST/redfish/v1/Systems | jq -r
curl -s https://$HOST/redfish/v1/Managers/1/VirtualMedia/Cd | jq '[{iso_connected: .Inserted}]'
```

Insert the ISO and power off:

```shell title="fakefish - insert ISO and power off"
curl -d '{"Image":"'"$ISO_URL"'", "Inserted": true}' \
    -H "Content-Type: application/json" \
    -X POST \
    https://$HOST/redfish/v1/Managers/1/VirtualMedia/Cd/Actions/VirtualMedia.InsertMedia

curl -s -d '{"ResetType":"Off"}' \
    -H "Content-Type: application/json" -X POST \
    https://$HOST/redfish/v1/Systems/1/Actions/ComputerSystem.Reset
```
