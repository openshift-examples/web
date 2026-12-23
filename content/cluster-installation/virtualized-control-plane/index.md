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
|OpenShift (hosting cluster)|v5.0.3|
|OpenShift Virt|v5.0.3|
|OpenShift (cluster installed with bare metal IPI)|v5.0.5|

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

KubeVirt Redfish is installed with the Helm chart `ocp-v-redfish` from the
[OpenShift Examples Helm charts](https://github.com/openshift-examples/charts).
The chart is a copy of the StormShift chart
[kubevirt-redfish](https://github.com/stormshift/automation/tree/master/charts/kubevirt-redfish)
and uses the OpenShift Virtualization image `kubevirt-redfish-rhel9`. It deploys a
service account, a ClusterRole (bound to the release namespace with a RoleBinding),
the config secret, the deployment, a service and an edge route into the release
namespace. KubeVirt Redfish can only manage VMs in its own namespace.

Create the namespace for the cluster and add the Helm repository:

```shell
oc new-project rbohne-vcp1
helm repo add openshift-examples https://openshift-examples.github.io/charts/
```

Adjust the values file before you install the chart:

* `config.chassis[].namespace`: the namespace of the VMs
* `config.chassis[].vm_selector`: only VMs with the label `redfish-enabled: "true"` get a virtual BMC
* `config.authentication.users[].password.hash`: bcrypt hash of the Redfish password (required),
  for example created with `htpasswd -nbBC 12 "" '<password>' | tr -d ':\n'`
* `config.datavolume.storage_class`: storage class for the virtual media (ISO) DataVolumes (required)

=== "Download: kubevirt-redfish-values.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}lab-environment/kubevirt-redfish-values.yaml
    ```

=== "kubevirt-redfish-values.yaml"

    ```yaml
    --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish-values.yaml"
    ```

Install the chart. The chart supports two ways, depending on your permissions.
Both grant kubevirt-redfish the same permissions:

=== "Cluster admin"

    With cluster-admin permissions, the chart creates its own ClusterRole
    `kubevirt-redfish-<namespace>` (default, `createClusterRole: true`):

    ```shell
    helm upgrade --install kubevirt-redfish openshift-examples/ocp-v-redfish \
      --namespace rbohne-vcp1 \
      -f kubevirt-redfish-values.yaml
    ```

=== "Without cluster admin"

    As namespace admin, you can't create ClusterRoles. With
    `createClusterRole=false` the chart only creates the RoleBinding to the existing
    ClusterRole `kubevirt-redfish-role` (value `clusterRoleName`).

    Kubernetes RBAC prevents privilege escalation: you can only create a RoleBinding
    to a role if you have all of its permissions, or the `bind` permission for it.
    The namespace `admin` role does not include all permissions of
    `kubevirt-redfish-role`, for example `virtualmachines/start` or
    `virtualmachineinstances/pause`. So a cluster-admin has to prepare:

    * once per cluster: the ClusterRoles `kubevirt-redfish-role` and `bind-kubevirt-redfish-role`
    * per user or service account that installs the chart: a ClusterRoleBinding to
      `bind-kubevirt-redfish-role`. Adjust name and subject in the file.

    === "Download: kubevirt-redfish-rbac.yaml"

        ```shell
        curl -L -O {{ page.canonical_url }}lab-environment/kubevirt-redfish-rbac.yaml
        ```

    === "kubevirt-redfish-rbac.yaml"

        ```yaml title="kubevirt-redfish-rbac.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish-rbac.yaml"
        ```

    The cluster-admin applies the file:

    ```shell
    oc apply -f kubevirt-redfish-rbac.yaml
    ```

    The same files are in the chart directory `rbac/`
    (`helm pull openshift-examples/ocp-v-redfish --untar`).

    Check that you can bind the ClusterRole and install the chart:

    ```shell title="Check and install without cluster admin"
    oc auth can-i bind clusterroles/kubevirt-redfish-role
    helm upgrade --install kubevirt-redfish openshift-examples/ocp-v-redfish \
      --namespace rbohne-vcp1 \
      -f kubevirt-redfish-values.yaml \
      --set createClusterRole=false
    ```

??? note "Without Helm (helm template)"

    Render the chart and apply the resources, add `--set createClusterRole=false`
    without cluster admin:

    ```shell
    helm template kubevirt-redfish openshift-examples/ocp-v-redfish \
      --namespace rbohne-vcp1 \
      -f kubevirt-redfish-values.yaml | oc apply -f -
    ```

    Resources applied with `oc apply` are not part of a Helm release. A later
    `helm upgrade --install` refuses to take them over.

Check the deployment and get the route host:

```shell
oc get deployment,route -n rbohne-vcp1 -l app.kubernetes.io/name=kubevirt-redfish
```

### Create the virtual machines

The Helm chart `ocp-v-vcp-lab` creates the VMs of the example cluster in the release namespace:

* The control plane and worker VMs from `nodes.list`
* A PodDisruptionBudget that keeps at least two control plane VMs running
* The provisioning VM `provisioning`, the installer host for [bare metal IPI](#requirements-for-the-installer-host).
  Set `provisioning.enabled: false` if you do not need it.

Important settings of the control plane and worker VMs:

* Label `redfish-enabled: "true"`: matches the `vm_selector` of KubeVirt Redfish
* Labels `vcp-cluster: vcp1` and `vcp-role: control-plane` or `vcp-role: worker` plus a required
  pod anti-affinity rule: VMs with the same role run on different hypervisor nodes.
  The hosting cluster needs at least three nodes for this example.
* `runStrategy: Halted`: the VMs are powered on later via Redfish. On `helm upgrade`, the chart
  keeps the current `runStrategy` of existing VMs.
* UEFI firmware without Secure Boot, matching `bootMode: UEFI` in `install-config.yaml`
* CPU model `Haswell-v4` with the `vmx` feature (nested virtualization)
* A fixed MAC address on the bridged interface

The namespace needs the network attachment definitions `nodes.network` and `provisioning.network`.
The values file contains only the settings of the example cluster, see
`helm show values openshift-examples/ocp-v-vcp-lab` for all options.

=== "Download: lab-values.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}lab-environment/lab-values.yaml
    ```

=== "lab-values.yaml"

    ```yaml
    --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/lab-values.yaml"
    ```

#### Subscription credentials for the provisioning VM

The provisioning VM registers itself with Red Hat Subscription Management during the first boot.
The organization ID and the activation key are shown on the [Activation Keys](https://console.redhat.com/settings/connector/activation-keys)
page of the Red Hat Hybrid Cloud Console (**Services** > **System Configuration** > **Activation Keys**),
where you can also create a new key.

Store them once in the Secret `rh-subscription` (value `provisioning.subscriptionSecret`), a prerequisite
of the chart. The Secret is attached to the VM as a disk, so the credentials end up neither in the
Helm values nor in the VM spec.

```shell
oc create secret generic rh-subscription -n rbohne-vcp1 \
  --from-literal=org=<ORG_ID> \
  --from-literal=activationKey=<ACTIVATION_KEY>
```

Without the Secret, the provisioning VM stays in `Starting` (virt-launcher pod event
`FailedMount ... secret "rh-subscription" not found`). It starts as soon as you create the Secret.

#### Install the chart

```shell title="Create VMs and PodDisruptionBudget"
helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
  --namespace rbohne-vcp1 \
  -f lab-values.yaml
```

To review the manifests, render them with `helm template` instead of `helm upgrade --install`.

#### Log in to the provisioning VM

SSH to the provisioning VM as `cloud-user` or `kni` with the key `provisioning.sshAuthorizedKey`.
Add more public keys for `kni` (for example for your team) with `provisioning.kniSshAuthorizedKeys`.

The chart generates a random password for `cloud-user` (format `xxxx-xxxx-xxxx`), like the RHEL templates
of OpenShift Virtualization. It works only on the console, SSH password login is disabled.
The OpenShift console shows it under **Guest login credentials** on the overview page of the VirtualMachine,
or read it from the VM spec:

```shell
oc get vm provisioning -n rbohne-vcp1 \
  -o jsonpath='{.spec.template.spec.volumes[?(@.name=="cloudinitdisk")].cloudInitNoCloud.userData}' \
  | grep '^password:'
```

???+ note "Notes on the provisioning VM"

    * On `helm upgrade`, the chart keeps the password of the existing VM (Helm `lookup`). `lookup`
      does not work with `helm template` or Argo CD, there the password changes on every render.
      Set `provisioning.password` in this case.
    * The password and the inline cloud-init userData are readable by everyone with view access to
      the namespace. KubeVirt limits inline userData to 2048 bytes, the setup script is in the
      ConfigMap `provisioning-setup`, attached as an additional disk.
    * cloud-init disables all repositories and enables only `rhel-10-for-x86_64-baseos-rpms` and
      `rhel-10-for-x86_64-appstream-rpms`. An activation key can enable additional repositories
      (in the test `rhocp-4.22-for-rhel-10-*`, the source repository returned 404) and a single
      broken repository breaks every `dnf` command.
    * Before you delete the provisioning VM, run `sudo subscription-manager unregister` on it to
      avoid stale systems in the subscription inventory.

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
|[Bare metal IPI](#bare-metal-ipi)|The installer (Ironic on the bootstrap VM)|Tested (v5.0.5)|
|[Zero Touch Provisioning (ZTP)](#zero-touch-provisioning-ztp)|The hub cluster (Ironic on the hub, RHACM)|Draft, not tested|

Each method has its own directory with the configuration files:

* `agent-based/`: `install-config.yaml` and `agent-config.yaml`
* `baremetal-ipi/`: `install-config.yaml` including the BMC addresses of the VMs
* `ztp/`: `ClusterInstance` and BMC secrets, hub preparation (`hub/`) and plain central
  infrastructure management resources (`cim/`)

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
* `sshKey`: exactly **one** public key on one line, see the warning below.
* No `fips: true`: the regular (non-FIPS) `openshift-install` binary works.

!!! warning "Only one SSH key in `sshKey`"

    With more than one key in `sshKey` (for example a YAML block scalar with two lines), the
    installation hangs: the BareMetalHosts stay in `uninitialized` and the `ironic` container on
    the bootstrap VM crash-loops with
    `ConfigFileValueError: ... kernel_append_params ... sshkey="ssh-ed25519 ... -- Unexpected end-of-input`.
    The installer copies `sshKey` into the Ironic kernel parameters, and the line break ends the
    value. Tested with OpenShift 5.0.5.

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

!!! warning "Missing in the bare metal documentation: `virtproxyd`"

    Step 9 of [Preparing the provisioner node](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-preparing_the_provisioner_node_for_openshift_install_install_a_bare_metal_ipi_cluster)
    starts the sockets of the modular libvirt daemons `qemu interface network nodedev nwfilter secret storage`,
    but not `virtproxyd`. Only `virtproxyd` provides the legacy socket `/var/run/libvirt/libvirt-sock`,
    and `openshift-install` connects to `qemu:///system` through exactly this socket. Without it,
    `openshift-install create cluster` fails immediately with a libvirt connection error.

    RHEL 10 enables `virtproxyd.socket` with the systemd preset when the package is installed, but
    does not start it until the next reboot. Start it:

    ```shell
    sudo systemctl enable --now virtproxyd.socket virtproxyd-ro.socket virtproxyd-admin.socket
    ls -l /var/run/libvirt/libvirt-sock
    ```

In short, the provisioner node needs:

* RHEL 10 with `libvirt`, `qemu-kvm` and `virt-install` installed and the modular libvirt daemon sockets
  running, **including** `virtproxyd.socket`
* A Linux bridge named `baremetal` connected to the machine network
  (or set `platform.baremetal.externalBridge` to the name of your bridge)
* Network access to the Redfish route and to the machine network
* Without DHCP on the machine network: configure a static IP for the bootstrap VM with
  `platform.baremetal.bootstrapExternalStaticIP`, `bootstrapExternalStaticGateway` and
  `bootstrapExternalStaticDNS`
* Enough resources for the bootstrap VM: in OpenShift 5.0 it boots a live ISO with 6 GiB RAM and
  4 vCPUs and uses about 11 GiB in `/var/lib/libvirt/openshift-images`. The provisioning VM with
  16 GiB RAM, 8 vCPUs and a 150 GiB disk was enough.

The VM `provisioning` from the [lab environment](#create-the-virtual-machines) provides all of this
via cloud-init: RHEL 10, user `kni` with sudo, libvirt with the storage pool `default`, firewalld
with the `http` service, the bridge `baremetal` created with `nmstatectl apply`, `oc` and `tmux`.
Check that `/var/run/libvirt/libvirt-sock` exists, otherwise start `virtproxyd.socket` as shown above.

### Run the installation

Log in as `kni` and save the pull secret from
[console.redhat.com](https://console.redhat.com/openshift/install/metal/installer-provisioned)
as `~/pull-secret.txt`.

Extract `openshift-install` from the release image. Get the release image of the latest
version from [release.txt](https://mirror.openshift.com/pub/openshift-v4/clients/ocp/stable-5.0/release.txt)
(`Pull From:` line). The regular (non-FIPS) installer works, `install-config.yaml` does not set `fips: true`.

```shell title="Extract the installer (OpenShift 5.0.5)"
export RELEASE_IMAGE=quay.io/openshift-release-dev/ocp-release@sha256:1951a213bc7f724b2c85f53fdeae6a72e66ff9f2253fc097bae145b37b83d296
oc adm release extract --registry-config ~/pull-secret.txt \
  --command=openshift-install --to . ${RELEASE_IMAGE}
./openshift-install version
```

The VMs must be powered off (`runStrategy: Halted`) and must not have an ISO inserted.
Copy `baremetal-ipi/install-config.yaml`, insert the Redfish password, the pull secret and
**one** SSH public key. The installation takes about one hour, so run it in `tmux`:

```shell title="Start the installation in tmux"
tmux new -s ipi
mkdir install-ipi
cp install-config.yaml install-ipi/
./openshift-install create cluster --dir install-ipi --log-level debug
```

While the installer runs, watch the bootstrap VM and Ironic on the installer host:

```shell
sudo virsh list
ssh core@<bootstrap-ip> journalctl -b -f -u bootkube.service -u ironic.service
```

Watch the VMs and the BareMetalHosts:

```shell title="Watch VMs and BareMetalHosts"
# Hosting cluster
oc get vm,vmi -n rbohne-vcp1 -w
# New cluster, as soon as the API is up
export KUBECONFIG=~/install-ipi/auth/kubeconfig
oc get bmh -n openshift-machine-api -w
```

In the test, the installation took 59 minutes: API up after 7 minutes, control plane
provisioned after 17 minutes, bootstrap complete after 37 minutes, then the workers.

???+ note "Notes from the test installation"

    * `api-int` needs no DNS record on the external DNS server, only `api` (API VIP) and `*.apps`
      (ingress VIP).
    * Right after the start, a BareMetalHost can show a transient `registration error` because the
      network config secret is not found yet. It is harmless and disappears on its own.
    * The DataVolumes of the node VMs stay in `PendingPopulation` (`WaitForFirstConsumer`) until
      Ironic powers on the VMs via Redfish. This is expected.
    * After the installation the node VMs run with `runStrategy: Always`. A later `helm upgrade`
      of the chart `ocp-v-vcp-lab` keeps this `runStrategy`.

### Clean up after a failed installation

`openshift-install destroy cluster` (tested with 5.0.5) did not remove a running bootstrap VM.
Remove it by hand before the next attempt, the infrastructure ID (`<infra-id>`) is in
`install-ipi/metadata.json`:

```shell title="Remove the bootstrap VM"
./openshift-install destroy cluster --dir install-ipi
sudo virsh list --all
sudo virsh destroy <infra-id>-bootstrap
sudo virsh undefine <infra-id>-bootstrap --nvram
sudo rm -rf /var/lib/libvirt/openshift-images/<infra-id>-bootstrap
```

Power off the node VMs and eject the virtual media before you start again.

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

!!! warning "Draft, not tested"

    This section is a draft. It is based on the Red Hat documentation and the findings of the
    other installation methods, but the installation was not tested in the lab yet.

A hub cluster with Red Hat Advanced Cluster Management (RHACM) installs the cluster from a single
`ClusterInstance` resource. The SiteConfig operator on the hub renders it into the resources of the
Assisted Installer (central infrastructure management): `ClusterDeployment`, `AgentClusterInstall`,
`InfraEnv`, one `BareMetalHost` and one `NMStateConfig` per node, plus `ManagedCluster` and
`KlusterletAddonConfig` to import the new cluster into RHACM.

The Bare Metal Operator (Ironic) on the hub uses the same KubeVirt Redfish endpoints as the
[bare metal IPI](#bare-metal-ipi) installation: it inserts the discovery ISO of the image service
as virtual media and powers on the VMs. KubeVirt Redfish imports the ISO into a DataVolume and
attaches it as CD-ROM. The discovery agents register with the assisted service on the hub, and the
installation starts as soon as all five hosts are ready.

In the lab, the hosting cluster isar is also the hub: RHACM, central infrastructure management and
the SiteConfig operator are already installed there. All resources of the cluster, the VMs,
KubeVirt Redfish and the `ClusterInstance`, live in the namespace `rbohne-vcp1`.

The [Virtualized control planes documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html-single/virtualized_control_planes/index#vcp-installing-cluster)
calls this method GitOps ZTP: Argo CD syncs the `ClusterInstance` from Git. The `ClusterInstance`
works the same way with `oc apply`, which is what this section uses. All files are in the directory `ztp/`.

### Prepare the hub cluster

The hub needs:

* RHACM with the SiteConfig operator enabled (component `siteconfig` in the `MultiClusterHub`).
  The default installation templates `ai-cluster-templates-v1` and `ai-node-templates-v1` are
  ConfigMaps in the RHACM namespace (here `open-cluster-management`).
* Central infrastructure management: an `AgentServiceConfig` with storage for the assisted service and
  RHEL CoreOS images for OpenShift 5.0.
* The Bare Metal Operator must watch all namespaces (`Provisioning` with `watchAllNamespaces: true`).
  Otherwise it ignores BareMetalHosts outside of `openshift-machine-api`.
* A `ClusterImageSet` for the OpenShift version.
* Network access from the hub to the KubeVirt Redfish route, and from the VMs and the hosting cluster
  (ISO import) to the routes of the assisted service and the image service on the hub.

Check the hub as cluster-admin:

```shell title="Check the hub"
oc get multiclusterhub -A
oc get pods -n open-cluster-management | grep siteconfig
oc get cm -n open-cluster-management | grep -E 'ai-(cluster|node)-templates'
oc get agentserviceconfig agent -o jsonpath='{.spec.osImages[*].openshiftVersion}{"\n"}'
oc get provisioning provisioning-configuration -o jsonpath='{.spec.watchAllNamespaces}{"\n"}'
oc get clusterimagesets | grep 5.0
```

Without `spec.osImages`, the assisted service uses the default list of RHEL CoreOS images of the
installed MCE version.

The BareMetalHost template must skip the certificate verification of the Redfish route, the route
uses the default ingress certificate. `ClusterInstance` has no field for it, check the template:

```shell
oc get cm ai-node-templates-v1 -n open-cluster-management -o yaml | grep -i disableCertificateVerification
```

Enable the SiteConfig operator if the pod is missing:

```shell
oc patch multiclusterhubs.operator.open-cluster-management.io multiclusterhub \
  -n open-cluster-management --type json \
  --patch '[{"op": "add", "path":"/spec/overrides/components/-", "value": {"name":"siteconfig","enabled": true}}]'
```

Let the Bare Metal Operator watch all namespaces if `watchAllNamespaces` is not `true`:

```shell
oc patch provisioning provisioning-configuration --type merge \
  -p '{"spec":{"watchAllNamespaces": true }}'
```

??? note "New hub cluster"

    Install RHACM, enable the SiteConfig operator and central infrastructure management.
    Check the channel with
    `oc get packagemanifest advanced-cluster-management -o jsonpath='{.status.channels[*].name}'`.
    Without a `Provisioning` resource (`oc get provisioning` returns nothing, for example on a hub
    installed with platform `none`), create it with `hub/provisioning.yaml`.

    === "hub/rhacm.yaml"

        ```yaml title="hub/rhacm.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/rhacm.yaml"
        ```

    === "hub/agentserviceconfig.yaml"

        ```yaml title="hub/agentserviceconfig.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/agentserviceconfig.yaml"
        ```

    === "hub/provisioning.yaml"

        ```yaml title="hub/provisioning.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/provisioning.yaml"
        ```

    Apply `hub/rhacm.yaml` twice: the `MultiClusterHub` fails until the operator has
    created its CRD.

    ```shell title="Install RHACM and enable central infrastructure management"
    oc apply -f hub/rhacm.yaml
    oc apply -f hub/rhacm.yaml
    oc apply -f hub/agentserviceconfig.yaml
    oc apply -f hub/provisioning.yaml
    ```

#### Permissions in the cluster namespace

The namespace `admin` role of RHACM allows `BareMetalHost`, `InfraEnv`, `AgentClusterInstall`,
`ClusterDeployment` and `Agent`, but not `ClusterInstance` and `NMStateConfig`. Without
cluster-admin, a cluster-admin grants both in the namespace `rbohne-vcp1`. Adjust the subject in
the file.

=== "Download: hub/ztp-namespace-rbac.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}ztp/hub/ztp-namespace-rbac.yaml
    ```

=== "hub/ztp-namespace-rbac.yaml"

    ```yaml title="hub/ztp-namespace-rbac.yaml"
    --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/ztp-namespace-rbac.yaml"
    ```

```shell
oc apply -f ztp-namespace-rbac.yaml
oc auth can-i create clusterinstances.siteconfig.open-cluster-management.io -n rbohne-vcp1
```

The SiteConfig operator creates the cluster-scoped `ManagedCluster` with its own service account.
To skip the import into RHACM, add `ManagedCluster` and `KlusterletAddonConfig` to
`spec.suppressedManifests` in the `ClusterInstance`.

### Prepare the VMs

The VMs from the [lab environment](#create-the-virtual-machines) must be powered off, without
virtual media and with empty disks. If another installation method already ran on them, remove the
cluster first: power off the VMs and eject the ISO, see [Power off and eject the ISO](#power-off-and-eject-the-iso),
then recreate the VMs and their disks with the chart `ocp-v-vcp-lab`. The provisioning VM is not
needed for ZTP.

```shell title="Recreate the VMs with empty disks"
helm uninstall vcp1 --namespace rbohne-vcp1
oc get vm,dv,pvc -n rbohne-vcp1
helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
  --namespace rbohne-vcp1 \
  -f lab-values.yaml \
  --set provisioning.enabled=false
```

Wait until the VMs and DataVolumes are gone before you install the chart again. KubeVirt Redfish
stays installed. Check that all VMs are powered off and have no ISO inserted:

```shell title="Check power state and virtual media"
for vm in $( oc get vm -n rbohne-vcp1 -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;
  curl -sk -u admin:$PASSWORD https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.${vm} | jq '{PowerState}'
  curl -sk -u admin:$PASSWORD https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.${vm}/VirtualMedia/cdrom0 | jq '{Inserted, Image}'
done;
```

### Create the secrets

The default templates create all resources in the namespace with the name of the cluster, so the
`ClusterInstance` and its secrets go into the namespace `rbohne-vcp1`.

Create the pull secret from [console.redhat.com](https://console.redhat.com/openshift/install/pull-secret):

```shell
oc create secret generic pull-secret -n rbohne-vcp1 \
  --type=kubernetes.io/dockerconfigjson \
  --from-file=.dockerconfigjson=pull-secret.txt
```

Create one BMC secret per node with the KubeVirt Redfish credentials:

=== "Download: bmc-secrets.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}ztp/bmc-secrets.yaml
    ```

=== "bmc-secrets.yaml"

    ```yaml title="bmc-secrets.yaml"
    --8<-- "content/cluster-installation/virtualized-control-plane/ztp/bmc-secrets.yaml"
    ```

Insert the Redfish password and apply the file:

```shell
oc apply -f bmc-secrets.yaml
```

### Create the ClusterInstance

Important settings in `ztp/clusterinstance.yaml`:

* `metadata.namespace` and `spec.clusterName`: must be identical (`rbohne-vcp1`)
* `clusterImageSetNameRef`: a `ClusterImageSet` of the hub, here `img5.0.5-x86-64-appsub`
* `templateRefs` and `nodes[].templateRefs`: the default templates in the RHACM namespace
* `nodes[].bmcAddress`: the same Redfish URLs as in `baremetal-ipi/install-config.yaml`
* `nodes[].bootMACAddress` and `nodes[].nodeNetwork.interfaces[].macAddress`: the MAC addresses of the VMs
* `nodes[].nodeNetwork.config`: the NMState configuration with the static IP and the interface name
  `enp1s0`, the same as `networkConfig` in the bare metal IPI installation
* `sshPublicKey`: one public key on one line
* `holdInstallation`: with `true`, the hosts boot the discovery ISO and register, but the
  installation does not start. Useful for a first test of the Redfish integration.

=== "Download: clusterinstance.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}ztp/clusterinstance.yaml
    ```

=== "clusterinstance.yaml"

    ```yaml title="clusterinstance.yaml"
    --8<-- "content/cluster-installation/virtualized-control-plane/ztp/clusterinstance.yaml"
    ```

Insert the SSH public key and apply the file:

```shell
oc apply -f clusterinstance.yaml
```

??? note "GitOps: sync the ClusterInstance with Argo CD"

    Store `clusterinstance.yaml` in Git and let OpenShift GitOps sync it. Keep the pull secret and
    the BMC secrets out of Git. The Argo CD application controller needs permissions for
    `ClusterInstance` in the target namespace, see
    [Preparing the hub cluster for GitOps ZTP](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/edge_computing/ztp-preparing-the-hub-cluster).

    ```yaml title="hub/argocd-application.yaml"
    --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/argocd-application.yaml"
    ```

### Monitor the ZTP installation

The SiteConfig operator renders and applies the manifests. The condition `RenderedTemplatesApplied`
must be `True`:

```shell title="Check the rendered manifests"
oc get clusterinstance rbohne-vcp1 -n rbohne-vcp1 \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.message}{"\n"}{end}'
oc get clusterinstance rbohne-vcp1 -n rbohne-vcp1 -o jsonpath='{.status.manifestsRendered}' | jq
```

The image service builds the discovery ISO, Ironic inserts it via Redfish and powers on the VMs:

```shell title="Watch hosts, ISO and agents on the hub"
oc get preprovisioningimage,bmh -n rbohne-vcp1
oc get vm,vmi,dv -n rbohne-vcp1 -w
oc get agent -n rbohne-vcp1 \
  -o custom-columns='NAME:.metadata.name,HOST:.spec.hostname,ROLE:.spec.role,APPROVED:.spec.approved,STATE:.status.debugInfo.state'
```

Check the virtual media of a VM via Redfish:

```shell
curl -sk -u admin:$PASSWORD \
  https://${REDFISH_HOST}/redfish/v1/Systems/rbohne-vcp1.control-plane-0/VirtualMedia/cdrom0 | jq '{Inserted, Image}'
```

With `holdInstallation: true`, start the installation as soon as all five agents are approved and
ready:

```shell
oc patch clusterinstance rbohne-vcp1 -n rbohne-vcp1 --type merge \
  -p '{"spec":{"holdInstallation":false}}'
```

Follow the installation:

```shell title="Installation progress"
oc get agentclusterinstall rbohne-vcp1 -n rbohne-vcp1 \
  -o jsonpath='{.status.debugInfo.state}{"\t"}{.status.debugInfo.stateInfo}{"\n"}'
oc get agentclusterinstall rbohne-vcp1 -n rbohne-vcp1 \
  -o jsonpath='{.status.debugInfo.eventsURL}{"\n"}'
oc get managedcluster rbohne-vcp1
```

The events URL returns the installation events of the assisted service as JSON, `curl -sk <url> | jq`.

Get the kubeconfig and the `kubeadmin` password of the new cluster:

```shell title="Access the new cluster"
oc extract secret/rbohne-vcp1-admin-kubeconfig -n rbohne-vcp1 --to=- --keys=kubeconfig > kubeconfig-vcp1
oc extract secret/rbohne-vcp1-admin-password -n rbohne-vcp1 --to=- --keys=password
KUBECONFIG=kubeconfig-vcp1 oc get nodes,bmh -A
```

### Remove the ZTP cluster

Deleting the `ClusterInstance` deletes all rendered resources, including the `ManagedCluster`:

```shell
oc delete clusterinstance rbohne-vcp1 -n rbohne-vcp1
```

Power off the VMs and eject the virtual media before you use another installation method, see
[Power off and eject the ISO](#power-off-and-eject-the-iso).

??? quote "Without the SiteConfig operator: plain central infrastructure management"

    These are the resources the default templates render, written by hand. Use them with MCE
    without RHACM, or to understand what the SiteConfig operator creates. Create the secrets first.

    === "cim/cluster.yaml"

        ```yaml title="cim/cluster.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/cim/cluster.yaml"
        ```

    === "cim/nmstateconfigs.yaml"

        ```yaml title="cim/nmstateconfigs.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/cim/nmstateconfigs.yaml"
        ```

    === "cim/baremetalhosts.yaml"

        ```yaml title="cim/baremetalhosts.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/cim/baremetalhosts.yaml"
        ```

    ```shell title="Apply the CIM resources"
    oc apply -f cim/cluster.yaml
    oc apply -f cim/nmstateconfigs.yaml
    oc apply -f cim/baremetalhosts.yaml
    ```

    Apply the `NMStateConfig`s before the BareMetalHosts. The image service creates a new discovery
    ISO whenever a matching `NMStateConfig` changes, already booted hosts must boot again.

## ToDo

Open tasks of this lab:

* [x] Bare metal IPI installation tested with OpenShift v5.0.5
* [ ] File the issue: `virtproxyd` is missing in the provisioner node preparation,
      see [issue draft](issue-drafts/virtproxyd.md) and [Requirements for the installer host](#requirements-for-the-installer-host)
* [ ] File the issue: multiple SSH keys in `sshKey` break Ironic on the bootstrap VM,
      see [issue draft](issue-drafts/sshkey.md)
* [ ] Follow up [OCPBUGS-152238](https://redhat.atlassian.net/browse/OCPBUGS-152238)
      (provisioner node requirement missing in the virtualized control planes documentation)
* [ ] Merge [openshift-examples/charts#1](https://github.com/openshift-examples/charts/pull/1)
      so that the Helm charts `ocp-v-redfish` and `ocp-v-vcp-lab` are published
* [ ] Test `ocp-v-redfish` with `createClusterRole: true` (installation as cluster-admin)
* [ ] Install the same cluster with the agent-based installer and compare it with the bare metal IPI
      installation (BareMetalHosts, Machines, MachineSets, nodes)
* [x] Write the [Zero Touch Provisioning (ZTP)](#zero-touch-provisioning-ztp) section (draft)
* [ ] Test the ZTP installation with isar as hub and remove the draft warning
