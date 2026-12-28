---
title: "Issue draft: VCP agent-based installation, boot steps missing"
description: "documentation bug, OCPBUGS, component: Documentation (Installing, Virtualized control planes)"
tags: ['ocp-v','v5.0','agent-based','issue-draft']
---
# Issue draft: VCP agent-based installation, boot steps missing

Type: documentation bug, OCPBUGS, component: Documentation (Installing, Virtualized control planes)

!!! info "Status"

    Draft, not filed yet. See the ToDo list of [Virtualized control planes](../index.md#todo).

**Summary:** Docs: VCP "Deploying a virtualized control plane with the Agent-based installer" step 5
"Boot each node from the agent ISO" does not explain how to mount the ISO, boot and eject it via KubeVirt Redfish

## Description of problem

Affected section: OpenShift Container Platform 5.0 documentation, Install a virtualized control plane
cluster > Deploy a virtualized control plane >
[Deploying a virtualized control plane with the Agent-based installer](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-proc_virt_installing_vcp_abi_vcp_deploy),
Procedure, step 5.

The section says under "About this task":

> You must mount the ISO to both the virtualized control plane nodes, by using KubeVirt Redfish, and
> the baremetal worker nodes, by using the Redfish API.

Steps 4 and 5 of the procedure read:

> Host the generated agent.x86_64.iso on an HTTP server accessible from your hosting cluster.
>
> Boot each node from the agent ISO:
>
> - For virtualized control plane nodes, use KubeVirt Redfish to mount the ISO and power on the VMs.
> - For baremetal worker nodes, use the server’s BMC interface to mount the ISO and boot.

Step 6 then runs `openshift-install agent wait-for install-complete`.

For the virtualized control plane nodes, step 5 only names the tool. A reader does not learn:

- which KubeVirt Redfish calls insert the ISO as virtual media, and how to check that the download
  into the data volume has finished before the VMs are powered on,
- how to boot from the virtual media once (boot source override), and that the rendezvous host
  should be powered on first,
- what happens to the virtual media after the installation: Ironic in the new cluster ejects it,
  but the running VMs keep the CD-ROM until they are restarted,
- that the agent ISO contains the pull secret and the BMC credentials and must be removed from the
  HTTP server after the installation.

The procedure also does not say where the host settings belong. The `agent-config.yaml` example in
step 2 only sets `rendezvousIP`, but there is no note that `hosts` in `agent-config.yaml` replace
the hosts of `install-config.yaml`. If a reader adds `hosts` to `agent-config.yaml`, the installer ignores `platform.baremetal.hosts` of
`install-config.yaml`, including the `bmc` data, and the new cluster gets no BareMetalHosts with BMC
credentials.

## Version-Release number of selected component (if applicable)

- OpenShift Container Platform 5.0 documentation (checked on docs.redhat.com on 2026-12-28)
- Tested with OpenShift 5.0.5 and KubeVirt Redfish 5.0

## How reproducible

Always, when following the documentation as written.

## Steps to Reproduce

1. Prepare the hosting cluster, KubeVirt Redfish and the powered-off control plane VMs as described in
   "Prepare the environment for virtualized control planes".
2. Follow "Deploying a virtualized control plane with the Agent-based installer", steps 1 to 4:
   create `install-config.yaml` and `agent-config.yaml`, run
   `openshift-install agent create image`, and host `agent.x86_64.iso` on an HTTP server.
3. Try to perform step 5 "Boot each node from the agent ISO" for the virtualized control plane nodes.

## Actual results

Step 5 gives no commands or API calls for KubeVirt Redfish. The reader has to find out the Redfish
virtual media, boot override and power actions, the system ID format and the cleanup after the
installation on their own. The documentation does not describe the state after the installation:
Ironic in the new cluster ejects the virtual media when it registers the BareMetalHosts, the VM
shows `RestartRequired=True` and the ISO PVC stays `Terminating` until the VM is restarted.

If `hosts` are added to `agent-config.yaml`, the installer prints:

```text
hosts from install-config.yaml are ignored
```

and the BMC data from `install-config.yaml` is lost.

## Expected results

Add sub-steps to step 5 for the virtualized control plane nodes. Tested with OpenShift 5.0.5 and
KubeVirt Redfish 5.0. The examples use these variables:

```shell
REDFISH_HOST=<kubevirt_redfish_route_host>   # host of the KubeVirt Redfish route
PASSWORD=<redfish_password>                  # user admin of the KubeVirt Redfish configuration
NAMESPACE=<vm_namespace>                     # namespace of the control plane VMs
ISO_URL=http://<http_server>/agent.x86_64.iso
```

The system ID is `<namespace>.<vm>`, the same as in `bmc.address` of `install-config.yaml`.

1. Host `agent.x86_64.iso` on an HTTP server that the hosting cluster can reach (step 4). The ISO
   contains the pull secret and the BMC credentials, remove it after the installation.
2. Insert the ISO into each control plane VM:

    ```shell
    for vm in control-plane-0 control-plane-1 control-plane-2 ; do
      curl -k -X POST -u admin:$PASSWORD \
        -H "Content-Type: application/json" \
        -d '{"Image": "'"$ISO_URL"'"}' \
        https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/VirtualMedia/Cd/Actions/VirtualMedia.InsertMedia
    done
    ```

    KubeVirt Redfish downloads the ISO into a PVC per VM (storage class `datavolume.storage_class`
    of the KubeVirt Redfish configuration, shared storage).

3. Wait until every VM shows `"Inserted": true`:

    ```shell
    for vm in control-plane-0 control-plane-1 control-plane-2 ; do
      curl -sk -u admin:$PASSWORD \
        https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/VirtualMedia/Cd | jq -c '{Inserted, Image}'
    done
    ```

4. Set a one-time boot override to the CD:

    ```shell
    for vm in control-plane-0 control-plane-1 control-plane-2 ; do
      curl -k -X PATCH -u admin:$PASSWORD \
        -H "Content-Type: application/json" \
        -d '{"Boot": {"BootSourceOverrideTarget": "Cd", "BootSourceOverrideEnabled": "Once"}}' \
        https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}
    done
    ```

5. Power on the VMs, the rendezvous host first (here `control-plane-0`):

    ```shell
    for vm in control-plane-0 control-plane-1 control-plane-2 ; do
      curl -k -X POST -u admin:$PASSWORD \
        -H "Content-Type: application/json" \
        -d '{"ResetType": "On"}' \
        https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/Actions/ComputerSystem.Reset
    done
    ```

6. After `agent wait-for install-complete`: Ironic in the new cluster ejects the virtual media when
   it registers the BareMetalHosts (platform `baremetal` with BMC data). The running VMs keep the
   CD-ROM until they restart (`RestartRequired=True` on the VM, the ISO PVC stays `Terminating`).
   Restart the VMs one at a time and wait for the node to be `Ready` before the next one. Then remove
   the ISO from the HTTP server. Without BMC data in `install-config.yaml`, eject the ISO yourself:

    ```shell
    for vm in control-plane-0 control-plane-1 control-plane-2 ; do
      curl -k -X POST -u admin:$PASSWORD \
        -H "Content-Type: application/json" \
        -d '{}' \
        https://${REDFISH_HOST}/redfish/v1/Systems/${NAMESPACE}.${vm}/VirtualMedia/Cd/Actions/VirtualMedia.EjectMedia
    done
    ```

Add a note to step 2 or to the `agent-config.yaml` example: keep all host settings (including `bmc`)
in `install-config.yaml` `platform.baremetal.hosts` and do not add `hosts` to `agent-config.yaml`,
otherwise the installer ignores the hosts of `install-config.yaml` and the BMC data is lost.

## Additional info

- Environment: lab installation with 3 control plane and 2 worker VMs on OpenShift Virtualization,
  OpenShift 5.0.5, KubeVirt Redfish 5.0. Install complete 42m46s after power on, 5 BareMetalHosts
  `externally provisioned` with the KubeVirt Redfish BMC addresses.
- Write-up with the tested commands:
  [Virtualized control planes, Agent-based installer](../index.md#agent-based-installer), in particular
  [Boot the VMs from the ISO](../index.md#boot-the-vms-from-the-iso) and
  [Eject the ISO and restart the VMs](../index.md#eject-the-iso-and-restart-the-vms).
- The data volume for the ISO is described in
  [KubeVirt Redfish requirements](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-con_virt_vcp_kubevirt_redfish_requirements_vcp_review_requirements):
  "KubeVirt Redfish uses this location to create a data volume, download the installation ISO into
  that volume, and attach the volume to the VM as virtual media."
- The former single-page URL of the guide
  (`html-single/virtualized_control_planes/index#vcp-installing-cluster`) now redirects to the
  OpenShift Container Platform 5.0 landing page.
