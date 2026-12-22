---
title: Virtualized control planes
linktitle: Virtualized control planes
description: Run OpenShift control plane nodes as VMs on OpenShift Virtualization with a virtual BMC
tags: ['cnv', 'kubevirt','ocp-v','v5.0','bmc','redfish','kubevirt-redfish','agent-based','ipi','ztp']
---
# Virtualized control planes

This page shows how to run the nodes of an OpenShift cluster as virtual machines
on another OpenShift cluster with OpenShift Virtualization (the hosting cluster).
[KubeVirt Redfish](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/virtualized_control_planes/vcp-preparing-environment#proc_virt-installing-kubevirt-redfish_vcp-preparing-environment)
runs on the hosting cluster and exposes a Redfish API for the VMs. You can then
manage the VMs like bare metal hosts (attach virtual media, power them on and off)
and install the cluster with the agent-based installer, bare metal IPI or
Zero Touch Provisioning.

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

## Lab environment

This chapter prepares the hosting cluster: it installs KubeVirt Redfish and creates
the VMs for the example cluster. All files are in the directory `lab-environment/`.
After this chapter, the VMs behave like bare metal hosts with a Redfish BMC and you
can continue with one of the [installation methods](#installation-methods).

### Example cluster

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

### Install KubeVirt Redfish

Create the namespace for the cluster:

```shell
oc new-project rbohne-vcp1
```

Adjust `lab-environment/kubevirt-redfish/secret.yaml` before you apply it:

* `chassis[].namespace`: the namespace of the VMs
* `authentication.users[].password.hash`: bcrypt hash of the Redfish password,
  for example created with `htpasswd -bnBC 5 "" '<password>' | tr -d ':\n'`
* `datavolume.storage_class`: storage class for the virtual media (ISO) DataVolumes

The `kustomization.yaml` deploys everything into the namespace `rbohne-vcp1`.
This is required because `clusterrole.yaml` contains a namespaced `Role`:
KubeVirt Redfish can only manage VMs in its own namespace.

=== "Local copy"

    ```shell
    oc apply -k lab-environment/kubevirt-redfish/
    ```

=== "oc apply -k URL"

    ```shell
    oc apply -k "https://github.com/openshift-examples/web/content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish?ref=main"
    ```

    This applies the manifests unchanged, including the example `secret.yaml`
    (namespace `rbohne-vcp1`, example password hash and storage class).
    Use a local copy if you need different values.

??? note "KubeVirt Redfish manifests"

    === "kustomization.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/kustomization.yaml"
        ```

    === "namespace.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/namespace.yaml"
        ```

    === "serviceaccount.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/serviceaccount.yaml"
        ```

    === "clusterrole.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/clusterrole.yaml"
        ```

    === "clusterrolebinding.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/clusterrolebinding.yaml"
        ```

    === "secret.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/secret.yaml"
        ```

    === "deployment.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/deployment.yaml"
        ```

    === "service.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/service.yaml"
        ```

    === "route.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish/route.yaml"
        ```

### Create the virtual machines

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
  oc apply -f lab-environment/virtual-machines/${vm}.yaml
done
oc apply -f lab-environment/virtual-machines/pdb.yaml
```

??? note "VM and PodDisruptionBudget manifests"

    === "control-plane-0.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/virtual-machines/control-plane-0.yaml"
        ```

    === "control-plane-1.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/virtual-machines/control-plane-1.yaml"
        ```

    === "control-plane-2.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/virtual-machines/control-plane-2.yaml"
        ```

    === "worker-0.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/virtual-machines/worker-0.yaml"
        ```

    === "worker-1.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/virtual-machines/worker-1.yaml"
        ```

    === "pdb.yaml"

        ```yaml
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/virtual-machines/pdb.yaml"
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

## Installation methods

After you prepared the [lab environment](#lab-environment), install the cluster
with one of these methods:

|Method|Who boots the hosts|Status|
|---|---|---|
|[Agent-based installer](#agent-based-installer)|You, via Redfish virtual media by hand|Tested|
|[Bare metal IPI](#bare-metal-ipi)|The installer (Ironic on the bootstrap VM)|Draft|
|[Zero Touch Provisioning (ZTP)](#zero-touch-provisioning-ztp)|A hub cluster with RHACM / MCE|tbd|

Each method has its own directory with the configuration files:

* `agent-based/`: `install-config.yaml` and `agent-config.yaml`
* `baremetal-ipi/`: `install-config.yaml` including the BMC addresses of the VMs
* `ztp/`: tbd

## Agent-based installer

You create an agent ISO, insert it into the VMs via Redfish and power them on by hand.

### Create the agent ISO

Adjust `agent-based/install-config.yaml` and `agent-based/agent-config.yaml`.

Download the installer:

```shell
curl -L -O https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable-5.0/openshift-install-rhel9-amd64.tar.gz
tar xzvf openshift-install-rhel9-amd64.tar.gz openshift-install-fips
```

The installer consumes (deletes) the config files, so work on a copy:

```shell
mkdir install
cp agent-based/install-config.yaml agent-based/agent-config.yaml install/
./openshift-install-fips agent create image --dir install
```

Copy `install/agent.x86_64.iso` to a web server that the hosting cluster can reach.

### Boot the VMs from the ISO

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

### Monitor the installation

```shell
./openshift-install-fips agent wait-for bootstrap-complete --dir install
./openshift-install-fips agent wait-for install-complete --dir install
```

### Power off and eject the ISO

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

## Bare metal IPI

With installer-provisioned infrastructure (IPI), `openshift-install create cluster`
does everything: it starts a bootstrap VM on the installer host, and Ironic on the
bootstrap VM uses the Redfish API of KubeVirt Redfish to insert virtual media,
power on the VMs and write RHEL CoreOS to their disks.

Important settings in `baremetal-ipi/install-config.yaml`:

* `platform.baremetal.provisioningNetwork: Disabled`: no separate provisioning network,
  everything runs over the bridged machine network
* `hosts[].bmc.address`: `redfish-virtualmedia+https://<redfish route>/redfish/v1/Systems/<namespace>.<vm>`
* `hosts[].bmc.disableCertificateVerification: true`: the route uses the default ingress certificate
* `hosts[].bootMACAddress`: must match the MAC address in the VM manifest
* `hosts[].networkConfig`: NMState configuration with the static IP. The interface name
  must match the name RHEL CoreOS gives the NIC (`enp1s0` in KubeVirt VMs, **not** `eth0`),
  see [Troubleshooting](#troubleshooting-no-ip-address-in-the-initramfs) below.

???+ note "install-config.yaml (pull secret removed)"

    ```yaml
    --8<-- "content/cluster-installation/virtualized-control-plane/baremetal-ipi/install-config.yaml"
    ```

### Requirements for the installer host

The installer host (provisioner node) runs the bootstrap VM with libvirt.
Prepare it as described in
[Preparing the provisioner node for OpenShift Container Platform installation](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-preparing_the_provisioner_node_for_openshift_install_install_a_bare_metal_ipi_cluster).

!!! warning "Missing in the virtualized control planes documentation"

    The [Virtualized control planes](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/virtualized_control_planes/index)
    documentation does not mention the provisioner node requirement for bare metal IPI,
    see [OCPBUGS-152238](https://redhat.atlassian.net/browse/OCPBUGS-152238).

In short, the provisioner node needs:

* RHEL 9 with `libvirt`, `qemu-kvm` and `virt-install` installed and `libvirtd` running
* A Linux bridge named `baremetal` connected to the machine network
  (or set `platform.baremetal.externalBridge` to the name of your bridge)
* Network access to the Redfish route and to the machine network
* Without DHCP on the machine network: configure a static IP for the bootstrap VM with
  `platform.baremetal.bootstrapExternalStaticIP`, `bootstrapExternalStaticGateway` and
  `bootstrapExternalStaticDNS`

### Run the installation

The VMs must be powered off (`runStrategy: Halted`) and must not have an ISO inserted.

```shell
mkdir install-ipi
cp baremetal-ipi/install-config.yaml install-ipi/
./openshift-install-fips create cluster --dir install-ipi --log-level debug
```

While the installer runs, watch the bootstrap VM and Ironic on the installer host:

```shell
sudo virsh list
ssh core@<bootstrap-ip> journalctl -b -f -u bootkube.service -u ironic.service
```

Watch the VMs on the hosting cluster:

```shell
oc get vm,vmi -n rbohne-vcp1 -w
```

### Troubleshooting: no IP address in the initramfs

After RHEL CoreOS has been written to disk, the node reboots and fetches its Ignition
config from the machine config server (`https://api-int.<cluster>.<domain>:22623/config/master`)
in the **initramfs**. If the node does not get an IP address there, the boot hangs
with `ignition-fetch.service` retrying the URL (`GET error ... connect: network is unreachable`).

Open the console of the VM:

```shell
virtctl console -n rbohne-vcp1 control-plane-0
```

Or use the graphical console with `virtctl vnc -n rbohne-vcp1 control-plane-0`.

Interrupt the boot in GRUB: press `e` and append these options to the line starting with `linux`,
then boot with `Ctrl+X`:

```shell
rd.break=initqueue rd.shell
```

The boot stops in the dracut initqueue, around the point where the network
is configured. Continue the boot with `exit`. Other breakpoints:
`cmdline`, `pre-udev`, `pre-trigger`, `pre-mount`, `pre-pivot`.

Add `rd.debug` for verbose dracut logging in the journal. It does not stop the boot by itself.

Check the network configuration in the shell:

```shell title="Debug the network in the initramfs"
cat /proc/cmdline
ip -br link
ip -br addr
ip route
ls -l /run/NetworkManager/system-connections/
cat /run/NetworkManager/system-connections/*
nmcli device; nmcli connection
journalctl -b -u NetworkManager
journalctl -b -u ignition-fetch.service
```

Example: `ip -br link` shows the NIC as `enp1s0`, but the files in
`/run/NetworkManager/system-connections/` were generated for `eth0`, because the
`networkConfig` in `install-config.yaml` used `name: eth0`. The connection profile never
matches a device and the node stays without an IP address.

```shell title="Interface name mismatch" hl_lines="3 5"
% ip -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
enp1s0           UP             0e:c0:ef:20:62:0d <BROADCAST,MULTICAST,UP,LOWER_UP>
% ls /run/NetworkManager/system-connections/
eth0.nmconnection
```

KubeVirt VMs use predictable interface names based on the PCI slot (`enp1s0` = PCI bus 1, slot 0).
Ways to fix it:

* **Recommended**: use the real interface name (`enp1s0`) in `networkConfig.interfaces[].name`
  and `routes.config[].next-hop-interface`.
* Pin the name to the MAC address with the kernel argument `ifname=eth0:0e:c0:ef:20:62:0d`
  (lowercase MAC, also needed on the installed system).
* Disable predictable names with `net.ifnames=0`. Not recommended: with more than
  one NIC, the order is not guaranteed.

Check which name udev assigns to a NIC:

```shell
udevadm test-builtin net_id /sys/class/net/enp1s0 2>/dev/null | grep ID_NET_NAME
```

Other kernel arguments that help with initramfs network problems:

|Problem|Kernel argument|
|---|---|
|Network is not started in the initramfs|`rd.neednet=1 ip=dhcp`|
|Link comes up too slowly (STP on the switch port)|`rd.net.timeout.carrier=30`|
|DHCP on the wrong NIC|`ip=enp1s0:dhcp`|
|Static IP|`ip=10.32.98.13::10.32.111.254:255.255.255.0:control-plane-0:enp1s0:none nameserver=10.32.96.1`|

## Zero Touch Provisioning (ZTP)

!!! info "tbd"

    This section is not written yet. The idea: a hub cluster with Red Hat Advanced Cluster
    Management (RHACM) or the multicluster engine (MCE) installs the cluster from
    `ClusterInstance` / `BareMetalHost` resources and uses the same KubeVirt Redfish
    endpoints as BMC addresses.
