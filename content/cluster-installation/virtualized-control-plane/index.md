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
|OpenShift (cluster installed with the agent-based installer)|v5.0.5|
|OpenShift (cluster installed with ZTP, hub: hosting cluster)|v5.0.5|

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

Create the namespace for the cluster and add the Helm repository. All commands on this page use
the variable `NAMESPACE`:

```shell
export NAMESPACE=rbohne-vcp1
oc new-project ${NAMESPACE}
helm repo add openshift-examples https://openshift-examples.github.io/charts/
```

Adjust the values file before you install the chart. Click the (+) annotations in the file
for an explanation of the values to change:

=== "kubevirt-redfish-values.yaml"

    ```yaml title="kubevirt-redfish-values.yaml" hl_lines="4 6-8 13 16"
    --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish-values.yaml"
    ```

    1. The namespace of the VMs.
    2. Only VMs with the label `redfish-enabled: "true"` get a virtual BMC.
    3. Bcrypt hash of the Redfish password (required), for example created with:

        ```shell
        htpasswd -nbBC 12 "" '<password>' | tr -d ':\n'
        ```

    4. Storage class for the PVCs of the virtual media (ISO), shared storage (required).

=== "Download: kubevirt-redfish-values.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}lab-environment/kubevirt-redfish-values.yaml
    ```

Install the chart. The chart supports two ways, depending on your permissions.
Both grant kubevirt-redfish the same permissions:

=== "Cluster admin"

    With cluster-admin permissions, the chart creates its own ClusterRole
    `kubevirt-redfish-<namespace>` (default, `createClusterRole: true`):

    ```shell
    helm upgrade --install kubevirt-redfish openshift-examples/ocp-v-redfish \
      --namespace ${NAMESPACE} \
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

    === "kubevirt-redfish-rbac.yaml"

        ```yaml title="kubevirt-redfish-rbac.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/kubevirt-redfish-rbac.yaml"
        ```

    === "Download: kubevirt-redfish-rbac.yaml"

        ```shell
        curl -L -O {{ page.canonical_url }}lab-environment/kubevirt-redfish-rbac.yaml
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
      --namespace ${NAMESPACE} \
      -f kubevirt-redfish-values.yaml \
      --set createClusterRole=false
    ```

??? note "Without Helm (helm template)"

    Render the chart and apply the resources, add `--set createClusterRole=false`
    without cluster admin:

    ```shell
    helm template kubevirt-redfish openshift-examples/ocp-v-redfish \
      --namespace ${NAMESPACE} \
      -f kubevirt-redfish-values.yaml | oc apply -f -
    ```

    Resources applied with `oc apply` are not part of a Helm release. A later
    `helm upgrade --install` refuses to take them over.

Check the deployment and get the route host:

```shell
oc get deployment,route -n ${NAMESPACE} -l app.kubernetes.io/name=kubevirt-redfish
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

=== "lab-values.yaml"

    ```yaml
    --8<-- "content/cluster-installation/virtualized-control-plane/lab-environment/lab-values.yaml"
    ```

=== "Download: lab-values.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}lab-environment/lab-values.yaml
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
oc create secret generic rh-subscription -n ${NAMESPACE} \
  --from-literal=org=<ORG_ID> \
  --from-literal=activationKey=<ACTIVATION_KEY>
```

Without the Secret, the provisioning VM stays in `Starting` (virt-launcher pod event
`FailedMount ... secret "rh-subscription" not found`). It starts as soon as you create the Secret.

#### Install the chart

```shell title="Create VMs and PodDisruptionBudget"
helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
  --namespace ${NAMESPACE} \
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
oc get vm provisioning -n ${NAMESPACE} \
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

#### Redeploy the VMs

Before a new installation test, the VMs need empty disks. The chart defaults are generic
(network `machine-network`, dummy MAC addresses, placeholder SSH key): always pass
`-f lab-values.yaml` and run `helm repo update` first.

1. **Recreate the node VMs, keep the provisioning VM**: the usual reset. Delete the node VMs
   (label `vcp-cluster=vcp1`, the provisioning VM does not have it), wait until their disks are
   gone and run `helm upgrade` again. Helm recreates the missing VMs with blank disks and
   `runStrategy: Halted`. Eject inserted ISOs first, see [Power off and eject the ISO](#power-off-and-eject-the-iso).

    ??? example "Recreate the node VMs"

        ```shell title="Recreate the node VMs"
        helm repo update
        oc delete vm -n ${NAMESPACE} -l vcp-cluster=vcp1 --wait
        oc get vm,dv,pvc -n ${NAMESPACE}
        helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
          --namespace ${NAMESPACE} -f lab-values.yaml
        ```

2. **Recreate everything, including the provisioning VM**: uninstall the release, wait until all
   VMs, DataVolumes and PVCs are gone and install it again. cloud-init sets up the provisioning
   VM from scratch, copy the pull secret again. Unregister the provisioning VM first, see the
   notes above.

    ??? example "Recreate all VMs"

        ```shell title="Recreate all VMs"
        helm repo update
        helm uninstall vcp1 --namespace ${NAMESPACE}
        oc get vm,dv,pvc -n ${NAMESPACE}
        helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
          --namespace ${NAMESPACE} -f lab-values.yaml
        ```

3. **Keep the disks, apply spec changes only**: for example a new chart version with other CPU,
   memory or labels. Running VMs show `RestartRequired` and need a restart, halted VMs use the
   new spec on their next start via Redfish. `helm upgrade --force` does not reset the disks.

    ??? example "Apply spec changes"

        ```shell title="Apply spec changes"
        helm repo update
        helm upgrade vcp1 openshift-examples/ocp-v-vcp-lab \
          --namespace ${NAMESPACE} -f lab-values.yaml
        oc get vm -n ${NAMESPACE}
        virtctl restart -n ${NAMESPACE} <vm>
        ```

### Check the Redfish API

```shell
export PASSWORD=xxxx
export REDFISH_HOST=redfish-${NAMESPACE}.apps.isar.coe.muc.redhat.com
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
|[Agent-based installer](#agent-based-installer)|You, via Redfish virtual media by hand|Tested (v5.0.5)|
|[Bare metal IPI](#bare-metal-ipi)|The installer (Ironic on the bootstrap VM)|Tested (v5.0.5)|
|[Zero Touch Provisioning (ZTP)](#zero-touch-provisioning-ztp)|The hub cluster (Ironic on the hub, RHACM)|Draft, not tested|

Each method has its own directory with the configuration files:

* `baremetal-ipi/`: `install-config.yaml` including the BMC addresses of the VMs, used by bare metal IPI
  **and** the agent-based installer
* `agent-based/`: `agent-config.yaml` with the rendezvous IP
* `ztp/`: `ClusterInstance` and BMC secrets, hub preparation (`hub/`) and plain central
  infrastructure management resources (`cim/`)

## Agent-based installer

You create an agent ISO, insert it into the VMs via Redfish and power them on yourself. The
rendezvous host (`control-plane-0`) runs the assisted service and bootstraps the cluster, so you
need no bootstrap VM and no libvirt on the installer host. This follows
[Deploying a virtualized control plane with the Agent-based installer](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html-single/virtualized_control_planes/index#vcp-installing-cluster).

All commands run on the provisioning VM as `kni`, except the Redfish `curl` calls and the `oc`
commands against the hosting cluster. Those need `REDFISH_HOST` and `PASSWORD` from
[Check the Redfish API](#check-the-redfish-api) and run wherever you have access to the hosting cluster.

### Prepare the configuration

The agent-based installer uses the **same** `install-config.yaml` as [bare metal IPI](#bare-metal-ipi):
`baremetal-ipi/install-config.yaml`, including the BMC addresses. There is deliberately only one
file, so the two methods install exactly the same cluster and the configurations cannot drift apart.
The installer does not use the BMC data to boot the hosts, but it creates the BareMetalHosts of the
new cluster with it. The settings from the bare metal IPI section apply here as well: `identifier: mac-address` in the
NMState configuration, exactly one key in `sshKey`, no `fips: true`, placeholders for the Redfish password and the pull secret.

The Redfish system ID in `hosts[].bmc.address` is `<namespace>.<vm>`. Adjust it if your VMs run in
another namespace than `rbohne-vcp1`.

`agent-config.yaml` only sets the rendezvous IP:

=== "agent-config.yaml"

    ```yaml
    --8<-- "content/cluster-installation/virtualized-control-plane/agent-based/agent-config.yaml"
    ```

=== "Download: agent-config.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}agent-based/agent-config.yaml
    ```

!!! warning "Keep all host settings in `install-config.yaml`"

    As soon as `agent-config.yaml` contains `hosts`, the installer ignores the hosts of
    `install-config.yaml` (warning `hosts from install-config.yaml are ignored`). The BMC data is
    lost, and the new cluster gets no BareMetalHosts with BMC credentials. Keep name, role,
    MAC address, root device hints, `networkConfig` and `bmc` in `install-config.yaml`
    `platform.baremetal.hosts`.

Without access to the public NTP pool (disconnected lab), add your NTP servers to `agent-config.yaml`,
otherwise the host validation `NTP synchronized` fails:

```yaml
additionalNTPSources:
  - <ntp server>
```

### Create the agent ISO

Use the regular `openshift-install` binary, extracted from the release image as shown in
[Run the installation](#run-the-installation) of the bare metal IPI section. The installer consumes
(deletes) the config files, so work on a copy:

```shell title="Create the agent ISO"
mkdir install-abi
cp install-config.yaml agent-config.yaml install-abi/
./openshift-install agent create image --dir install-abi
```

The warnings `compute[0].platform is ignored`, `controlPlane.platform is ignored` and
`platform.baremetal.provisioningBridge: is ignored` are expected. The installer also writes
`install-abi/auth/` with the kubeconfig and the `kubeadmin` password of the new cluster. If you change
the configuration, recreate the whole directory.

### Serve the ISO

KubeVirt Redfish downloads the ISO from a URL. In the lab, httpd on the provisioning VM serves it
(the cloud-init of the chart already opens the `http` service in firewalld):

```shell title="Serve the ISO with httpd"
sudo dnf -y install httpd
sudo install -m 0644 install-abi/agent.x86_64.iso /var/www/html/
sudo restorecon -R /var/www/html
sudo systemctl enable --now httpd
```

!!! warning "The ISO contains secrets"

    The agent ISO contains the pull secret and the Redfish credentials of all hosts in clear text.
    Remove it from the web server after the installation, see
    [Eject the ISO and restart the VMs](#eject-the-iso-and-restart-the-vms).

### Boot the VMs from the ISO

All loops run against every VM in the namespace `rbohne-vcp1`. The VMs must be powered off.

Insert the ISO as virtual media. KubeVirt Redfish 5.0 lists the virtual media device as `Cd`
(`cdrom0` still answers, but `Cd` is the documented ID):

```shell title="Insert the ISO into all VMs"
export ISO_URL=http://<provisioning-vm-ip>/agent.x86_64.iso

for vm in $( oc get vm -n ${NAMESPACE} -l redfish-enabled=true -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;

  curl -k -X POST -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{"Image": "'"$ISO_URL"'"}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/VirtualMedia/Cd/Actions/VirtualMedia.InsertMedia

done;
```

KubeVirt Redfish downloads the ISO into one PVC per VM (`<vm>-bootiso-*`, storage class
`config.datavolume.storage_class`) with a helper pod. It creates no DataVolume objects. Wait until
the helper pods are done and every VM shows `Inserted: true` before you power on the VMs:

```shell title="Check the virtual media"
oc get pvc,pod -n ${NAMESPACE} | grep bootiso

for vm in $( oc get vm -n ${NAMESPACE} -l redfish-enabled=true -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;
  curl -sk -u admin:$PASSWORD \
    https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/VirtualMedia/Cd | jq -c '{Inserted, Image}'
done;
```

Boot from the CD once. KubeVirt Redfish sets the boot order in the VM spec (CD-ROM first) and
restores it right after the VM has started:

```shell title="Boot override: CD once"
for vm in $( oc get vm -n ${NAMESPACE} -l redfish-enabled=true -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;

  curl -k -X PATCH -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{"Boot": {"BootSourceOverrideTarget": "Cd", "BootSourceOverrideEnabled": "Once"}}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}

done;
```

Power on the VMs, the rendezvous host `control-plane-0` first. The order of the others does not
matter, they only need to reach the rendezvous host on port 8090:

```shell title="Power on all VMs"
for vm in control-plane-0 control-plane-1 control-plane-2 worker-0 worker-1 ; do
  echo $vm;

  curl -k -X POST -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{"ResetType": "On"}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/Actions/ComputerSystem.Reset

done;
```

There is no ISO boot loop, although the CD-ROM stays attached during the installation. KubeVirt
Redfish sets `rebootPolicy: Terminate` on the VMs: when the guest reboots after it has written RHEL
CoreOS to disk, the VMI ends and the VM controller creates a new one with the restored boot order
(disk first).

### Monitor the installation

Run the installer in `tmux`:

```shell
./openshift-install agent wait-for bootstrap-complete --dir install-abi --log-level debug
./openshift-install agent wait-for install-complete --dir install-abi
```

Watch the VMs on the hosting cluster and the services on the rendezvous host:

```shell title="Watch the installation"
# Hosting cluster
oc get vm,vmi -n ${NAMESPACE} -w
# Rendezvous host
ssh core@10.32.98.13 journalctl -f -u assisted-service -u agent
# New cluster, as soon as the API is up
export KUBECONFIG=~/install-abi/auth/kubeconfig
oc get bmh -n openshift-machine-api -w
```

In the test, the installation took 43 minutes from power on: cluster ready for installation after
5 minutes, bootstrap complete after 27 minutes, install complete after 43 minutes. The ISO download
and the boot override took another 6 minutes before that.

???+ note "Notes from the test installation"

    * Right after the boot, the host validations `NTP synchronized` and the connectivity to the majority
      of the hosts failed for about two minutes. They cleared on their own.
    * The BareMetalHosts of the control plane stayed in `registering` for about 16 minutes after
      `install-complete`. The Bare Metal Operator could not reach its webhook during the bootstrap and
      went into back-off. They changed to `externally provisioned` without any intervention.
    * The node disks are on ODF (`odf-replica-two-block`). The assisted installer warns about the disk
      speed (`fdatasync duration`). The virtualized control planes documentation recommends not to use
      ODF for the disks of control plane VMs. That is fine for this lab, but not for production.
    * The ISO PVCs need a storage class with shared storage (not LVM), see the requirements in the
      virtualized control planes documentation.

### Expected result

After `install-complete`, the cluster looks like a bare metal IPI cluster: `infrastructure.status.platform: BareMetal`,
five nodes with the names and IPs from `install-config.yaml`, all cluster operators available, and
the metal3 pods with the `Provisioning` resource (`provisioningNetwork: Disabled`).

The installer creates five BareMetalHosts with the KubeVirt Redfish BMC addresses from
`install-config.yaml`. They are `externally provisioned` (the installer, not Ironic, wrote RHEL CoreOS
to the disks), but Ironic manages their power state via Redfish:

```shell title="BareMetalHosts of the new cluster (shortened)"
% oc get bmh -n openshift-machine-api
NAME              STATE                    CONSUMER                     ONLINE   ERROR
control-plane-0   externally provisioned   <infra-id>-master-0          true
control-plane-1   externally provisioned   <infra-id>-master-1          true
control-plane-2   externally provisioned   <infra-id>-master-2          true
worker-0          externally provisioned   <infra-id>-worker-0-fc99f    true
worker-1          externally provisioned   <infra-id>-worker-0-qgqlr    true
```

The three control plane nodes have Machines, the workers belong to the MachineSet `<infra-id>-worker-0`
(2/2). Every node has a Machine and every Machine a BareMetalHost:

```shell
oc get nodes
oc get machines,machinesets -n openshift-machine-api
```

See the [comparison with bare metal IPI](#comparison-bare-metal-ipi-agent-based-and-ztp) for the differences.

### Eject the ISO and restart the VMs

You do not need to eject the ISO yourself. Ironic in the new cluster ejects the virtual media via
KubeVirt Redfish when it registers the BareMetalHosts (platform `baremetal` with BMC data). The eject
removes the CD-ROM from the VM spec and deletes the ISO PVC. The running VMI keeps the CD-ROM, so the
PVC stays `Terminating` and the VM shows the condition `RestartRequired=True`:

```shell title="Check ISO PVCs and RestartRequired"
oc get pvc -n ${NAMESPACE} | grep bootiso
oc get vm -n ${NAMESPACE} -l redfish-enabled=true \
  -o custom-columns='NAME:.metadata.name,RESTART_REQUIRED:.status.conditions[?(@.type=="RestartRequired")].status'
```

Restart the affected VMs one at a time, the workers first. Wait until the node is `Ready` and etcd and
kube-apiserver are healthy before you restart the next VM:

```shell title="Rolling restart of one VM"
# Hosting cluster
virtctl restart -n ${NAMESPACE} worker-0
# New cluster
oc wait --for=condition=Ready node/worker-0 --timeout=15m
oc get co etcd kube-apiserver
```

In the test, worker-1 had already rebooted after the eject and needed no restart. A manual `EjectMedia`
after Ironic has ejected the media returns HTTP 200 and only logs a warning in KubeVirt Redfish.

Then stop serving the ISO on the provisioning VM:

```shell
sudo systemctl disable --now httpd
sudo rm /var/www/html/agent.x86_64.iso
```

### Power off and eject the ISO

To reset the lab (for example before another installation method), power off the VMs first, then
eject the ISO. The next installation also needs empty disks, see [Prepare the VMs](#prepare-the-vms).

```shell title="Power off all VMs"
for vm in $( oc get vm -n ${NAMESPACE} -l redfish-enabled=true -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;

  curl -k -X POST -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{"ResetType": "ForceOff"}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/Actions/ComputerSystem.Reset

done;
```

`ForceOff` stops the VM immediately. Use `GracefulShutdown` for a clean shutdown of the guest OS.
List the supported reset types of a system:

```shell
curl -sk -u admin:$PASSWORD https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.control-plane-0 \
  | jq '{PowerState, ResetTypes: .Actions["#ComputerSystem.Reset"]["ResetType@Redfish.AllowableValues"]}'
```

```shell title="Eject the ISO from all VMs"
for vm in $( oc get vm -n ${NAMESPACE} -l redfish-enabled=true -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;

  curl -k -X POST -u admin:$PASSWORD \
    -H "Content-Type: application/json" \
    -d '{}' \
    https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/VirtualMedia/Cd/Actions/VirtualMedia.EjectMedia

done;
```

`openshift-install destroy cluster` is not used with the agent-based installer.

## Bare metal IPI

With installer-provisioned infrastructure (IPI), `openshift-install create cluster`
does everything: it starts a bootstrap VM on the installer host, and Ironic on the
bootstrap VM uses the Redfish API of KubeVirt Redfish to insert virtual media,
power on the VMs and write RHEL CoreOS to their disks.

The (+) annotations in `baremetal-ipi/install-config.yaml` explain the
important settings, shown on the first host. The file has no `fips: true`: the regular
(non-FIPS) `openshift-install` binary works.

!!! warning "Only one SSH key in `sshKey`"

    With more than one key in `sshKey` (for example a YAML block scalar with two lines), the
    installation hangs: the BareMetalHosts stay in `uninitialized` and the `ironic` container on
    the bootstrap VM crash-loops with
    `ConfigFileValueError: ... kernel_append_params ... sshkey="ssh-ed25519 ... -- Unexpected end-of-input`.
    The installer copies `sshKey` into the Ironic kernel parameters, and the line break ends the
    value. Tested with OpenShift 5.0.5.

The same file is used by the [agent-based installer](#agent-based-installer).

=== "install-config.yaml"

    ```yaml title="install-config.yaml (placeholders for secrets)" hl_lines="34 42 47 50-51 57 236"
    --8<-- "content/cluster-installation/virtualized-control-plane/baremetal-ipi/install-config.yaml"
    ```

    1. No separate provisioning network, everything runs over the bridged machine network.
    2. Must match the MAC address in the VM manifest.
    3. `redfish-virtualmedia+https://<redfish route>/redfish/v1/Systems/<namespace>.<vm>`
    4. The route uses the default ingress certificate.
    5. NMState configuration with the static IP. Without `identifier: mac-address` the
       interface name must match the name RHEL CoreOS gives the NIC (`enp1s0` in KubeVirt VMs,
       **not** `eth0`), see [Troubleshooting](#troubleshooting-no-ip-address-in-the-initramfs).
    6. With `identifier: mac-address`, NMState identifies the interface by
       its `mac-address`, not by its name anymore. `name` is only the name of the
       connection profile. See the KCS
       [7055875](https://access.redhat.com/kb/7055875).
    7. Exactly **one** public key on one line, see the warning above.

=== "Download: install-config.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}baremetal-ipi/install-config.yaml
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
oc get vm,vmi -n ${NAMESPACE} -w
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
sudo virsh pool-undefine <infra-id>-bootstrap
```

Even after a successful installation, `destroy cluster` leaves the inactive storage pool
`<infra-id>-bootstrap` defined, remove it with `virsh pool-undefine`.

Power off the node VMs and eject the virtual media before you start again.

### Troubleshooting: no IP address in the initramfs

After RHEL CoreOS has been written to disk, the node reboots and fetches its Ignition
config from the machine config server (`https://api-int.<cluster>.<domain>:22623/config/master`)
in the **initramfs**. If the node does not get an IP address there, the boot hangs
with `ignition-fetch.service` retrying the URL (`GET error ... connect: network is unreachable`).

Open the console of the VM:

```shell
virtctl console -n ${NAMESPACE} control-plane-0
```

Or use the graphical console with `virtctl vnc -n ${NAMESPACE} control-plane-0`.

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
`networkConfig` in `install-config.yaml` used `name: eth0` **without**
`identifier: mac-address`. NMState then identifies the interface by its name, the connection
profile never matches a device and the node stays without an IP address.

```shell title="Interface name mismatch" hl_lines="3 5"
% ip -br link
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
enp1s0           UP             0e:c0:ef:20:62:0d <BROADCAST,MULTICAST,UP,LOWER_UP>
% ls /run/NetworkManager/system-connections/
eth0.nmconnection
```

KubeVirt VMs use predictable interface names based on the PCI slot (`enp1s0` = PCI bus 1, slot 0).
Ways to fix it:

* **Recommended**: add `identifier: mac-address` and `mac-address` to the interface in
  `networkConfig`. NMState identifies the interface by its MAC address, `name` is only the
  name of the connection profile, see the KCS [7055875](https://access.redhat.com/kb/7055875).
  The examples in the Red Hat documentation do not set it, see
  [OCPBUGS-161959](https://redhat.atlassian.net/browse/OCPBUGS-161959).
  The example files use this and the real interface name (`enp1s0`) as well.
* Use the real interface name (`enp1s0`) in `networkConfig.interfaces[].name`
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

Tested with:

|Component|Version|
|---|---|
|Hub cluster|isar (the hosting cluster) with RHACM, SiteConfig operator and central infrastructure management|
|OpenShift (cluster installed with ZTP)|v5.0.5 (`ClusterImageSet` `img5.0.5-x86-64-appsub`)|

A hub cluster with Red Hat Advanced Cluster Management (RHACM) installs the cluster from a single
`ClusterInstance` resource. The SiteConfig operator on the hub renders it into the resources of the
Assisted Installer (central infrastructure management): `ClusterDeployment`, `AgentClusterInstall`,
and one `InfraEnv`, `BareMetalHost` and `NMStateConfig` per node, plus `ManagedCluster` and
`KlusterletAddonConfig` to import the new cluster into RHACM.

The Bare Metal Operator (Ironic) on the hub uses the same KubeVirt Redfish endpoints as the
[bare metal IPI](#bare-metal-ipi) installation. The image service builds one minimal discovery ISO
per `InfraEnv`, so five ISOs. Ironic on the hub downloads them and serves its own copy from the
virtual media server of Ironic (`https://<metal3 host IP>:6183/redfish/boot-<node-id>.iso`, the
metal3 pod runs on the host network of the hub), not from the image service route. Ironic inserts
this URL as virtual media and powers on the VMs. KubeVirt Redfish copies the ISO with a helper pod
(`copy-iso-<vm>-...`, no CDI importer) into a PVC, about 10 seconds per ISO, and attaches it as
CD-ROM.

The VMs boot the discovery ISO twice: first for the Ironic inspection (`ironicInspect: ""`), then
again for provisioning. In the second boot the discovery agents download the RHEL CoreOS rootfs
from the image service route of the hub and register with the assisted service. The installation
starts as soon as all five hosts are ready. Ironic ejects the ISO and sets the boot override to the
disk before each host reboots from the disk.

In the lab, the hosting cluster isar is also the hub: RHACM, central infrastructure management and
the SiteConfig operator are already installed there.

The VMs and KubeVirt Redfish can live in any namespace of the hosting cluster. The
`ClusterInstance`, its secrets and all resources the SiteConfig operator renders live in the
namespace named like the cluster: the default templates create the BareMetalHosts, `InfraEnv`s
and so on in the namespace `spec.clusterName`, even if you put the `ClusterInstance` into another
namespace. The lab uses two namespaces on isar:

* `rbohne-agent`: the VMs and KubeVirt Redfish. The lab reused the VMs of the earlier tests, which
  ran in this namespace, created as described in the [lab environment](#lab-environment) with
  `NAMESPACE=rbohne-agent` (and `namespace: rbohne-agent` in `kubevirt-redfish-values.yaml`). The
  Redfish route and the system IDs contain this namespace:
  `redfish-rbohne-agent.apps.isar.coe.muc.redhat.com`, `rbohne-agent.control-plane-0`.
* `rbohne-vcp1`: the namespace named like the cluster, for the `ClusterInstance`, the pull secret,
  the BMC secrets and all rendered resources (BareMetalHosts, `InfraEnv`s, agents, ...).

The commands in this section use two variables:

```shell
export VM_NAMESPACE=rbohne-agent
export NAMESPACE=rbohne-vcp1
export REDFISH_HOST=redfish-${VM_NAMESPACE}.apps.isar.coe.muc.redhat.com
```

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
* Network access from the hub to the KubeVirt Redfish route, from the hosting cluster (KubeVirt
  Redfish helper pod) to the Ironic virtual media server on the hub (host network, port 6183), and
  from the VMs to the routes of the assisted service and the image service on the hub.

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
uses the default ingress certificate. `ClusterInstance` has no field for it. The default template
`ai-node-templates-v1` sets `disableCertificateVerification: true` for every BareMetalHost, check it
on your hub:

```shell
oc get cm ai-node-templates-v1 -n open-cluster-management -o yaml | grep -i disableCertificateVerification
```

??? example "Default installation templates (RHACM, OpenShift 5.0)"

    The SiteConfig operator renders the resources of a `ClusterInstance` with these templates:
    `ai-cluster-templates-v1` for the cluster, `ai-node-templates-v1` once per node.

    === "hub/ai-node-templates-v1.yaml"

        ```yaml title="hub/ai-node-templates-v1.yaml" hl_lines="41"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/ai-node-templates-v1.yaml"
        ```

    === "hub/ai-cluster-templates-v1.yaml"

        ```yaml title="hub/ai-cluster-templates-v1.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/ai-cluster-templates-v1.yaml"
        ```

Enable the SiteConfig operator if the pod is missing:

```shell
oc patch multiclusterhubs.operator.open-cluster-management.io multiclusterhub \
  -n open-cluster-management --type json \
  --patch '[{"op": "add", "path":"/spec/overrides/components/-", "value": {"name":"siteconfig","enabled": true}}]'
```

Check that the Bare Metal Operator watches all namespaces. The cluster-baremetal-operator passes
`watchAllNamespaces` as the environment variable `WATCH_NAMESPACE` to the Bare Metal Operator:
empty means all namespaces, `openshift-machine-api` only its own namespace.

```shell title="Check watchAllNamespaces"
oc get provisioning provisioning-configuration -o jsonpath='{.spec.watchAllNamespaces}{"\n"}'
oc get deployment metal3-baremetal-operator -n openshift-machine-api \
  -o jsonpath='{.spec.template.spec.containers[0].env[?(@.name=="WATCH_NAMESPACE")]}{"\n"}'
```

Expected: the first command prints `true`, the second shows `WATCH_NAMESPACE` with an empty
`value` (no `valueFrom` with `metadata.namespace`). Symptom without it: the BareMetalHosts in
`${NAMESPACE}` stay without status, `oc get bmh -n ${NAMESPACE}` shows an empty `STATE` column,
and the KubeVirt Redfish logs show no requests from the hub.

Let the Bare Metal Operator watch all namespaces if `watchAllNamespaces` is not `true`. The
cluster-baremetal-operator then rolls out the Bare Metal Operator again:

```shell
oc patch provisioning provisioning-configuration --type merge \
  -p '{"spec":{"watchAllNamespaces": true }}'
oc rollout status deployment metal3-baremetal-operator -n openshift-machine-api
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

    === "Download: hub files"

        ```shell
        curl -L -O {{ page.canonical_url }}ztp/hub/rhacm.yaml
        curl -L -O {{ page.canonical_url }}ztp/hub/agentserviceconfig.yaml
        curl -L -O {{ page.canonical_url }}ztp/hub/provisioning.yaml
        ```

    Apply `rhacm.yaml` twice: the `MultiClusterHub` fails until the operator has
    created its CRD.

    ```shell title="Install RHACM and enable central infrastructure management"
    oc apply -f rhacm.yaml
    oc apply -f rhacm.yaml
    oc apply -f agentserviceconfig.yaml
    oc apply -f provisioning.yaml
    ```

#### Permissions in the cluster namespace

The namespace `admin` role of RHACM allows `BareMetalHost`, `InfraEnv`, `AgentClusterInstall`,
`ClusterDeployment` and `Agent`, but not `ClusterInstance` and `NMStateConfig`. Without
cluster-admin, a cluster-admin grants both in the namespace `rbohne-vcp1`. Adjust the subject in
the file.

=== "hub/ztp-namespace-rbac.yaml"

    ```yaml title="hub/ztp-namespace-rbac.yaml"
    --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/ztp-namespace-rbac.yaml"
    ```

=== "Download: hub/ztp-namespace-rbac.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}ztp/hub/ztp-namespace-rbac.yaml
    ```

```shell
oc apply -f ztp-namespace-rbac.yaml
oc auth can-i create clusterinstances.siteconfig.open-cluster-management.io -n ${NAMESPACE}
```

The SiteConfig operator creates the cluster-scoped `ManagedCluster` with its own service account.
To skip the import into RHACM, add `ManagedCluster` and `KlusterletAddonConfig` to
`spec.suppressedManifests` in the `ClusterInstance`.

### Prepare the VMs

The VMs from the [lab environment](#create-the-virtual-machines) must be powered off, without
virtual media and with empty disks. If another installation method already ran on them, remove the
cluster first: power off the VMs and eject the ISO, see [Power off and eject the ISO](#power-off-and-eject-the-iso),
then recreate the VMs and their disks with the chart `ocp-v-vcp-lab`, see also
[Redeploy the VMs](#redeploy-the-vms). The provisioning VM is not needed for ZTP.

```shell title="Recreate the VMs with empty disks"
helm uninstall vcp1 --namespace ${VM_NAMESPACE}
oc get vm,dv,pvc -n ${VM_NAMESPACE}
helm upgrade --install vcp1 openshift-examples/ocp-v-vcp-lab \
  --namespace ${VM_NAMESPACE} \
  -f lab-values.yaml \
  --set provisioning.enabled=false
```

Wait until the VMs and DataVolumes are gone before you install the chart again. KubeVirt Redfish
stays installed. Check that all VMs are powered off and have no ISO inserted:

```shell title="Check power state and virtual media"
for vm in $( oc get vm -n ${VM_NAMESPACE} -l redfish-enabled=true -o custom-columns='NAME:.metadata.name' --no-headers ) ; do
  echo $vm;
  curl -sk -u admin:$PASSWORD https://${REDFISH_HOST}/redfish/v1/Systems/${VM_NAMESPACE}.${vm} | jq '{PowerState}'
  curl -sk -u admin:$PASSWORD https://${REDFISH_HOST}/redfish/v1/Systems/${VM_NAMESPACE}.${vm}/VirtualMedia/Cd | jq '{Inserted, Image}'
done;
```

!!! warning "Exclude the VMs from the descheduler of the hosting cluster"

    The descheduler of the hosting cluster isar runs the profile `KubeVirtRelieveAndMigrate` in mode
    `Automatic`. In the test, it evicted the `virt-launcher` pod of worker-0 during the installation
    (reason `LowNodeUtilization`). The VM is not live migratable (disks
    not live migratable, `evictionStrategy: None`), so KubeVirt stopped and started it. worker-0 had
    already written the disk and booted from it too early. It still joined the cluster, but needed an
    extra reboot, and the installation left it in a broken state on the hub: the BareMetalHost
    `worker-0` stayed in state `provisioning` without the `detached` annotation, and the discovery
    ISO stayed inserted (no eject, no boot override to the disk).

    Exclude the VMs from eviction with the annotation
    `descheduler.alpha.kubernetes.io/prefer-no-eviction` in `spec.template.metadata.annotations`
    of the `VirtualMachine`. Only the presence of the annotation counts, not the value, see
    [Control which VMs the descheduler evicts](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html-single/virtualization/index#virt-enabling-descheduler-evictions).

    ```shell title="Exclude the VMs from the descheduler"
    for vm in control-plane-0 control-plane-1 control-plane-2 worker-0 worker-1 ; do
      oc patch vm ${vm} -n ${VM_NAMESPACE} --type merge \
        -p '{"spec":{"template":{"metadata":{"annotations":{"descheduler.alpha.kubernetes.io/prefer-no-eviction":"true"}}}}}'
    done;
    ```

    On isar, the annotation propagated to the running `virt-launcher` pods immediately. The VMs got
    no `RestartRequired` condition and needed no restart. Check the `virt-launcher` pods:

    ```shell
    oc get pod -n ${VM_NAMESPACE} -l kubevirt.io=virt-launcher \
      -o custom-columns='POD:.metadata.name,NOEVICT:.metadata.annotations.descheduler\.alpha\.kubernetes\.io/prefer-no-eviction'
    ```

    Every running VM shows `true` in the column `NOEVICT`.

    Patch the VMs again after every `helm upgrade` that recreates them. From version 0.1.1 the
    chart `ocp-v-vcp-lab` sets the annotation itself (`descheduler.preferNoEviction: true`, default),
    see [openshift-examples/charts#2](https://github.com/openshift-examples/charts/pull/2).

### Create the secrets

The default templates create all resources in the namespace with the name of the cluster, so the
`ClusterInstance` and its secrets go into the namespace `rbohne-vcp1` (`${NAMESPACE}`), not into
the namespace of the VMs.

Create the pull secret from [console.redhat.com](https://console.redhat.com/openshift/install/pull-secret):

```shell
oc create secret generic pull-secret -n ${NAMESPACE} \
  --type=kubernetes.io/dockerconfigjson \
  --from-file=.dockerconfigjson=pull-secret.txt
```

??? note "Alternative: pull-secret.yaml"

    For example for GitOps with a secret management tool. Insert the pull secret, do not store the
    file with the pull secret in Git.

    === "pull-secret.yaml"

        ```yaml title="pull-secret.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/pull-secret.yaml"
        ```

    === "Download: pull-secret.yaml"

        ```shell
        curl -L -O {{ page.canonical_url }}ztp/pull-secret.yaml
        ```

Create one BMC secret per node with the KubeVirt Redfish credentials. KubeVirt Redfish has only
one user (`admin`), but do not share one secret between the BareMetalHosts: the Bare Metal
Operator does not support a shared credentials secret. Deleting one BareMetalHost can delete the
shared secret, and the remaining BareMetalHosts report `registration error`
(`BMC CredentialsName secret doesn't exist`), see
[OCPBUGS-39027](https://redhat.atlassian.net/browse/OCPBUGS-39027) and the KCS
[7150412](https://access.redhat.com/kb/7150412). `bmcCredentialsName` in
`clusterinstance.yaml` references `bmc-secret-<node>`.

=== "bmc-secrets.yaml"

    ```yaml title="bmc-secrets.yaml"
    --8<-- "content/cluster-installation/virtualized-control-plane/ztp/bmc-secrets.yaml"
    ```

=== "Download: bmc-secrets.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}ztp/bmc-secrets.yaml
    ```

Replace `<redfish password>` with the Redfish password and apply the file:

```shell
oc apply -f bmc-secrets.yaml
```

??? tip "BareMetalHost keeps the error status after you fixed the BMC secret"

    A BareMetalHost with the annotation `baremetalhost.metal3.io/detached` is not refreshed until
    it is touched. The assisted installer detaches the BareMetalHosts after the installation. If the
    BareMetalHost is also paused, the error status does not clear after the fix: watch the error
    count instead, it no longer increases. See the KCS
    [7150412](https://access.redhat.com/kb/7150412).

    ```shell title="Check error status and error count"
    oc get bmh -n ${NAMESPACE} \
      -o custom-columns='NAME:.metadata.name,OPSTATUS:.status.operationalStatus,ERROR:.status.errorType,COUNT:.status.errorCount'
    ```

### Create the ClusterInstance

The (+) annotations in `ztp/clusterinstance.yaml` explain the important
settings, the node settings are shown on the first node.

=== "clusterinstance.yaml"

    ```yaml title="clusterinstance.yaml" hl_lines="9 11 13 17 20 41 47 50 53 59-60 66"
    --8<-- "content/cluster-installation/virtualized-control-plane/ztp/clusterinstance.yaml"
    ```

    1. `metadata.namespace` and `spec.clusterName` must be identical. The default templates
       create all resources in the namespace `spec.clusterName`.
    2. Must be identical to `metadata.namespace`.
    3. A `ClusterImageSet` of the hub, list them with `oc get clusterimagesets`.
    4. With `true`, the hosts boot the discovery ISO and register, but the installation
       does not start. Useful for a first test of the Redfish integration.
    5. Exactly **one** public key on one line, see the warning in [Bare metal IPI](#bare-metal-ipi).
    6. The default templates in the RHACM namespace, the same for `nodes[].templateRefs`.
    7. The Redfish URL of the VM: route of KubeVirt Redfish and system ID `<namespace>.<vm>`, both
       with the namespace of the VMs (`rbohne-agent`), not the namespace of the `ClusterInstance`.
       `bmcCredentialsName` references the BMC secret of the node, `bmc-secret-<node>`.
    8. The MAC address of the VM.
    9. Ironic inspection when the BareMetalHost registers. The default template writes the value
       into the annotation `inspect.metal3.io` of the BareMetalHost: empty (`""`) means inspection
       enabled, `disabled` skips it. The tested installation ran with `""`: the inspection boots
       the discovery ISO an extra time and took about 10 minutes. `disabled` probably saves this
       time, not tested.
    10. The MAC address of the VM, the same as `bootMACAddress`.
    11. The NMState configuration with the static IP, the same as `networkConfig` in the
        bare metal IPI installation. It works with the static network configuration of the
        assisted installer as well.
    12. With `identifier: mac-address`, NMState identifies the interface by
        its `mac-address`, not by its name anymore. `name` is only the name of the
        connection profile. See the KCS
        [7055875](https://access.redhat.com/kb/7055875).

=== "Download: clusterinstance.yaml"

    ```shell
    curl -L -O {{ page.canonical_url }}ztp/clusterinstance.yaml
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

    === "hub/argocd-application.yaml"

        ```yaml title="hub/argocd-application.yaml"
        --8<-- "content/cluster-installation/virtualized-control-plane/ztp/hub/argocd-application.yaml"
        ```

    === "Download: hub/argocd-application.yaml"

        ```shell
        curl -L -O {{ page.canonical_url }}ztp/hub/argocd-application.yaml
        ```

### Monitor the ZTP installation

The SiteConfig operator renders and applies the manifests. The condition `RenderedTemplatesApplied`
must be `True`:

```shell title="Check the rendered manifests"
oc get clusterinstance rbohne-vcp1 -n ${NAMESPACE} \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.message}{"\n"}{end}'
oc get clusterinstance rbohne-vcp1 -n ${NAMESPACE} -o jsonpath='{.status.manifestsRendered}' | jq
```

The image service builds the discovery ISO, Ironic inserts it via Redfish and powers on the VMs:

```shell title="Watch hosts, ISO and agents on the hub"
oc get preprovisioningimage,bmh -n ${NAMESPACE}
oc get vm,vmi,pvc -n ${VM_NAMESPACE} -w
oc get agent -n ${NAMESPACE} \
  -o custom-columns='NAME:.metadata.name,HOST:.spec.hostname,ROLE:.spec.role,APPROVED:.spec.approved,STATE:.status.debugInfo.state'
```

Check the virtual media of a VM via Redfish:

```shell
curl -sk -u admin:$PASSWORD \
  https://${REDFISH_HOST}/redfish/v1/Systems/${VM_NAMESPACE}.control-plane-0/VirtualMedia/Cd | jq '{Inserted, Image}'
```

With `holdInstallation: false`, the installation starts automatically as soon as all five hosts
are ready, that is what the test used. With `holdInstallation: true`, start the installation as soon
as all five agents are approved and ready (not tested yet):

```shell
oc patch clusterinstance rbohne-vcp1 -n ${NAMESPACE} --type merge \
  -p '{"spec":{"holdInstallation":false}}'
```

Follow the installation:

```shell title="Installation progress"
oc get agentclusterinstall rbohne-vcp1 -n ${NAMESPACE} \
  -o jsonpath='{.status.debugInfo.state}{"\t"}{.status.debugInfo.stateInfo}{"\n"}'
oc get agentclusterinstall rbohne-vcp1 -n ${NAMESPACE} \
  -o jsonpath='{.status.debugInfo.eventsURL}{"\n"}'
oc get managedcluster rbohne-vcp1
```

The events URL returns the installation events of the assisted service as JSON, `curl -sk <url> | jq`.

The RHACM console shows the same progress under **Infrastructure** > **Clusters** > `rbohne-vcp1`.
The assisted installer picks one control plane node as bootstrap node (here `control-plane-2`):

![RHACM console: rbohne-vcp1 installing, all five hosts in state Installing](ztp/rhacm-cluster-installing.png){ data-title="Installation in progress: all hosts are installing, control-plane-2 is the bootstrap node" }

The other two control plane nodes finish first, the bootstrap node and the workers follow:

![RHACM console: control-plane-0 and control-plane-1 installed, the rest still installing](ztp/rhacm-cluster-installing-control-planes-installed.png){ data-title="control-plane-0 and control-plane-1 installed, bootstrap node and workers still installing" }

In the test, the installation itself (`installing` to `installed`) took 27 minutes, the bootstrap
on control-plane-2 about 19 minutes. From the `oc apply` of the `ClusterInstance` to the installed
cluster it took 48 minutes, 19 minutes of them for discovery including the Ironic inspection:

![RHACM console: rbohne-vcp1 installed, web console URL and kubeadmin credentials](ztp/rhacm-cluster-installed.png){ data-title="Installation completed: all five hosts installed, web console URL and kubeadmin credentials" }

Get the kubeconfig and the `kubeadmin` password of the new cluster:

```shell title="Access the new cluster"
oc extract secret/rbohne-vcp1-admin-kubeconfig -n ${NAMESPACE} --to=- --keys=kubeconfig > kubeconfig-vcp1
oc extract secret/rbohne-vcp1-admin-password -n ${NAMESPACE} --to=- --keys=password
KUBECONFIG=kubeconfig-vcp1 oc get nodes,bmh -A
```

RHACM imported the new cluster about 30 seconds after the installation: the `ManagedCluster`
`rbohne-vcp1` has the label `vcp-lab=true` from `extraLabels`, the policy and observability addons
are available. After the installation, the `AgentClusterInstall` stays in state `adding-hosts`
("Cluster is installed"), the normal day-2 state.

??? tip "Discovery ISO still inserted after the installation"

    Check on the hub that all BareMetalHosts are `provisioned` and that no VM still has a boot ISO:

    ```shell title="Check BareMetalHosts and boot ISOs"
    oc get bmh -n ${NAMESPACE}
    oc get pvc -n ${VM_NAMESPACE} | grep bootiso
    curl -sk -u admin:$PASSWORD \
      https://${REDFISH_HOST}/redfish/v1/Systems/${VM_NAMESPACE}.worker-0/VirtualMedia/Cd | jq '{Inserted, Image}'
    ```

    If a host was interrupted during the installation (see the descheduler warning in
    [Prepare the VMs](#prepare-the-vms)), its ISO stays inserted. Eject it via Redfish:

    ```shell title="Eject the ISO of worker-0"
    curl -k -X POST -u admin:$PASSWORD \
      -H "Content-Type: application/json" \
      -d '{}' \
      https://${REDFISH_HOST}/redfish/v1/Systems/${VM_NAMESPACE}.worker-0/VirtualMedia/Cd/Actions/VirtualMedia.EjectMedia
    ```

    The running VM keeps the CD-ROM until its next restart, see
    [Eject the ISO and restart the VMs](#eject-the-iso-and-restart-the-vms).

### Day 2: BareMetalHosts are managed on the hub

The hub keeps the BMC credentials. In the new cluster, the BareMetalHosts in
`openshift-machine-api` are `externallyProvisioned`, in state `unmanaged` and have an empty BMC
address, so Ironic in the cluster cannot power the VMs on or off. The Machines and the worker
MachineSet exist as usual. To add a node, add it to the `ClusterInstance` on the hub, the hub
BareMetalHosts are `provisioned` and `detached`.

```shell title="BareMetalHosts in the new cluster"
KUBECONFIG=kubeconfig-vcp1 oc get bmh -n openshift-machine-api \
  -o custom-columns='NAME:.metadata.name,STATE:.status.provisioning.state,BMC:.spec.bmc.address'
```

### Remove the ZTP cluster

Deleting the `ClusterInstance` deletes all rendered resources, including the `ManagedCluster`:

```shell
oc delete clusterinstance rbohne-vcp1 -n ${NAMESPACE}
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

    === "Download: cim files"

        ```shell
        curl -L -O {{ page.canonical_url }}ztp/cim/cluster.yaml
        curl -L -O {{ page.canonical_url }}ztp/cim/nmstateconfigs.yaml
        curl -L -O {{ page.canonical_url }}ztp/cim/baremetalhosts.yaml
        ```

    ```shell title="Apply the CIM resources"
    oc apply -f cluster.yaml
    oc apply -f nmstateconfigs.yaml
    oc apply -f baremetalhosts.yaml
    ```

    Apply the `NMStateConfig`s before the BareMetalHosts. The image service creates a new discovery
    ISO whenever a matching `NMStateConfig` changes, already booted hosts must boot again.

### Open questions

Answered by the test:

* **ISO download and certificates:** KubeVirt Redfish never gets the image service URL. Ironic on
  the hub serves the discovery ISO from its virtual media server (`https://<metal3 host IP>:6183`).
  The KubeVirt Redfish helper pod (no CDI importer) downloaded it with `allowInsecureTLS=false`.
  The question about the certificate of the image service route does not apply.
* **Hub:** isar as hub worked. The cluster was imported into the RHACM of isar.
* **Discovery ISO:** the default minimal ISO works (131.7 MB). The hosts download the rootfs from
  the image service route of the hub.

Still open:

* Is `holdInstallation: false` accepted as a change of an existing `ClusterInstance`, or must the
  `AgentClusterInstall` be patched? The test ran with `holdInstallation: false` from the start.

## Comparison: bare metal IPI, agent-based and ZTP

The same cluster `rbohne-vcp1` was installed with all three methods on the same VMs with the same
network configuration (OpenShift 5.0.5). Afterwards the clusters were compared object by object.
The ZTP installation ran with the default templates of RHACM on the hub isar.

Same in all installations:

* Versions (OpenShift 5.0.5, Kubernetes v1.36.7, RHEL CoreOS 10.2, CRI-O 1.36.9), all cluster
  operators available, machine config pools master 3/3 and worker 2/2
* Node names, IPs, MAC addresses, VIPs, `infrastructure.status.platform: BareMetal`, load balancer and
  DNS records managed by the cluster
* Network: OVN-Kubernetes with MTU 1350 (NIC 1450), static IP from the NMState configuration in
  `enp1s0.nmconnection`, `enp1s0` attached to `br-ex`
* metal3 pods and `Provisioning` resource (`provisioningNetwork: Disabled`), five BareMetalHosts,
  three master Machines and a worker MachineSet (2/2). Every node has a Machine and every Machine a
  BareMetalHost. Only the BareMetalHosts of bare metal IPI and agent-based have the KubeVirt
  Redfish BMC addresses, see "Bare metal node management (day 2)" below.
* No ControlPlaneMachineSet, only the default MachineHealthCheck

Differences:

|Area|Bare metal IPI|Agent-based|ZTP|
|---|---|---|---|
|Duration|59 min, bootstrap about 30 min|43 min from power on (plus 6 min ISO download), bootstrap about 20 min|48 min from `oc apply` of the `ClusterInstance`, 45 min from power on: discovery and inspection 19 min, installation 27 min, bootstrap about 19 min|
|Bootstrap|Bootstrap VM with libvirt on the installer host|No bootstrap VM, the rendezvous host `control-plane-0` bootstraps and joins the cluster last|No bootstrap VM, the assisted service picks a control plane host as bootstrap host (here `control-plane-2`), it joins the cluster last|
|Who boots the hosts|Ironic on the bootstrap VM via Redfish|You via Redfish (insert ISO, boot override, power on)|Ironic on the hub via Redfish, the ISO comes from the virtual media server of Ironic on the hub|
|BareMetalHost state|`provisioned` (Ironic wrote RHEL CoreOS)|`externally provisioned`, the control plane hosts stayed `registering` for about 16 minutes after the installation|`unmanaged` without BMC address in the cluster. On the hub `provisioned` and `detached`.|
|BareMetalHost `rootDeviceHints`|`deviceName: /dev/vda`|none|none in the cluster, `deviceName: /dev/vda` on the hub|
|PreprovisioningImages, HardwareData|one per host|none (no inspection)|none in the cluster, the hardware details come from the agent inventory. Ironic on the hub inspects the hosts with the discovery ISO.|
|Hosts in `kube-system/cluster-config-v1`|BMC, `networkConfig`, `rootDeviceHints`|BMC only|MAC address, boot mode and role, empty BMC|
|Installer metadata|ConfigMap `openshift-config/openshift-install`, invoker `user`|ConfigMap `openshift-install-manifests`, invoker `agent-installer`|ConfigMap `openshift-install-manifests`, invoker `assisted-installer-operator`|
|Additional MachineConfigs|none|`50-masters/workers-chrony-configuration`, `50-masters/workers-iscsi-nic-reapply`, `99-assisted-installer-master-ssh`|the same as agent-based|
|Kernel arguments, NetworkManager|`ip=dhcp` (the static keyfile wins), additional inactive "Wired Connection" profile|no `ip=` argument, no additional profile|no `ip=` argument, no additional profile|
|VMI re-creations|several after the bootstrap (machine config rollout, Ironic power actions)|one per node during the installation (reboot after writing the disk), none afterwards|three per node during the installation (first boot of the ISO, second boot for inspection, reboot after writing the disk), none afterwards. In the test control-plane-2 had one extra power cycle and worker-0 two extra restarts, see the [descheduler warning](#prepare-the-vms)|
|Virtual media after the installation|ejected by Ironic during provisioning|ejected by Ironic when it registers the BareMetalHosts, the running VMs keep the CD-ROM until a restart|ejected by Ironic on the hub before the reboot after writing the disk, boot override to the disk|
|Bare metal node management (day 2)|The BareMetalHosts live in the cluster with the KubeVirt Redfish BMC addresses, Ironic of the cluster controls the power state. Scale with a new BareMetalHost and the MachineSet.|The same as bare metal IPI|The BareMetalHosts with the BMC addresses and credentials live on the hub (namespace `rbohne-vcp1`). In the cluster they are `externallyProvisioned` and `unmanaged` with an empty BMC address, the cluster cannot control the power state of its own VMs. Add nodes through the `ClusterInstance` on the hub, see [Day 2](#day-2-baremetalhosts-are-managed-on-the-hub).|
|Fleet management|none|none|imported into the RHACM of the hub about 30 seconds after the installation, policy and observability addons available|

Bare metal IPI and agent-based give you the same day-2 view: you scale the workers with a new
BareMetalHost and the MachineSet, and Ironic in the cluster controls the power state of its VMs via
KubeVirt Redfish. With ZTP, the hub keeps the BMC addresses and credentials. The BareMetalHosts in
the cluster have no BMC address, so Ironic in the cluster cannot power the VMs on or off. Bare
metal node management happens on the hub.

## ToDo

Open tasks of this lab:

* [x] Bare metal IPI installation tested with OpenShift v5.0.5
* [x] Agent-based installation tested with OpenShift v5.0.5
* [x] [Comparison](#comparison-bare-metal-ipi-agent-based-and-ztp) of the bare metal IPI and the agent-based
      installation (BareMetalHosts, Machines, MachineSets, nodes)
* [ ] File the issue: `virtproxyd` is missing in the provisioner node preparation,
      see [issue draft](issue-drafts/virtproxyd.md) and [Requirements for the installer host](#requirements-for-the-installer-host)
* [ ] File the issue: multiple SSH keys in `sshKey` break Ironic on the bootstrap VM,
      see [issue draft](issue-drafts/sshkey.md)
* [ ] File the issue: the boot steps of the agent-based installation (VCP documentation 4.1 step 5)
      are missing, see [issue draft](issue-drafts/vcp-abi-boot-steps.md)
* [x] File a doc bug: the static network examples in "Installing on bare metal" and
      "Installing an on-premise cluster with the Agent-based Installer" use the interface name
      (`eth0`) without `identifier: mac-address`. Without it the NMState configuration only works if
      the name matches the name RHEL CoreOS gives the NIC, see the KCS
      [7055875](https://access.redhat.com/kb/7055875) and
      [Troubleshooting](#troubleshooting-no-ip-address-in-the-initramfs).
      Filed as [OCPBUGS-161959](https://redhat.atlassian.net/browse/OCPBUGS-161959),
      see [issue draft](issue-drafts/nmstate-identifier.md)
* [ ] Follow up [OCPBUGS-161959](https://redhat.atlassian.net/browse/OCPBUGS-161959)
      (`identifier: mac-address` missing in the static network examples of the documentation)
* [ ] Follow up [OCPBUGS-152238](https://redhat.atlassian.net/browse/OCPBUGS-152238)
      (provisioner node requirement missing in the virtualized control planes documentation)
* [ ] Merge [openshift-examples/charts#1](https://github.com/openshift-examples/charts/pull/1)
      so that the Helm charts `ocp-v-redfish` and `ocp-v-vcp-lab` are published
* [ ] Test `ocp-v-redfish` with `createClusterRole: true` (installation as cluster-admin)
* [x] Write the [Zero Touch Provisioning (ZTP)](#zero-touch-provisioning-ztp) section
* [x] Decide the ZTP hub: isar (the hosting cluster) is the hub
* [ ] Get the ZTP permissions in the namespace (`hub/ztp-namespace-rbac.yaml`) from a cluster-admin of the hub
* [x] Test the ZTP installation with OpenShift v5.0.5 and remove the draft warning
* [ ] Test `holdInstallation: true` and the change to `false`, see [open questions](#open-questions)
* [x] [Comparison](#comparison-bare-metal-ipi-agent-based-and-ztp) extended with the ZTP installation
* [ ] Merge [openshift-examples/charts#2](https://github.com/openshift-examples/charts/pull/2):
      the chart `ocp-v-vcp-lab` 0.1.1 excludes the VMs from the descheduler
      (`descheduler.preferNoEviction: true`, default)
