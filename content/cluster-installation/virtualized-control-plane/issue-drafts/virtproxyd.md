---
title: "Issue draft: virtproxyd missing in the provisioner node preparation"
description: "documentation bug, OCPBUGS, component: Documentation (Installing on bare metal)"
tags: ['ocp-v','v5.0','ipi','issue-draft']
---
# Issue draft: virtproxyd missing in the provisioner node preparation

!!! info "Status"

    Draft, not filed yet. See the ToDo list of [Virtualized control planes](../index.md#todo).

**Summary:** Docs: "Preparing the provisioner node" does not start `virtproxyd.socket`, `openshift-install` needs `/var/run/libvirt/libvirt-sock`

## Description of problem

OpenShift Container Platform 5.0 documentation, Install on bare metal, Install a bare metal IPI
cluster,
[Preparing the provisioner node for OpenShift Container Platform installation](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-preparing_the_provisioner_node_for_openshift_install_install_a_bare_metal_ipi_cluster),
step 9:

> Start the modular `libvirt` daemon sockets:
>
> `$ for drv in qemu interface network nodedev nwfilter secret storage; do sudo systemctl start virt${drv}d{,-ro,-admin}.socket; done`

The loop starts the sockets of all modular libvirt drivers except `virtproxyd`. `virtproxyd` is
the daemon that listens on the legacy libvirtd socket `/var/run/libvirt/libvirt-sock` (systemd
unit `virtproxyd.socket`, `Listen: /run/libvirt/libvirt-sock`) and forwards to the modular
daemons. `openshift-install` connects to `qemu:///system` through exactly this socket: the 5.0.5
binary contains the hardcoded path `/var/run/libvirt/libvirt-sock` and no reference to
`/run/libvirt/virtqemud-sock`. It does not use the modular socket discovery of the C libvirt
client.

On RHEL 10 the systemd preset (`/usr/lib/systemd/system-preset/90-default.preset`, section
"Compatibility with libvirtd sockets for old clients") enables `virtproxyd.socket`,
`virtproxyd-ro.socket` and `virtproxyd-admin.socket` when the packages are installed, but they
are not started until the next reboot. A provisioner node prepared exactly as documented (no
reboot between step 6 and the installation) has no `/var/run/libvirt/libvirt-sock`, and
`openshift-install create cluster` fails.

Step 9 also only starts the sockets (`systemctl start`, no `enable`). This works because the
preset already enables them, but `enable --now` would be more robust.

## Version-Release number of selected component (if applicable)

- OpenShift Container Platform 5.0 documentation
- Tested with OpenShift installer 5.0.5 (x86_64, release
  `quay.io/openshift-release-dev/ocp-release@sha256:1951a213bc7f724b2c85f53fdeae6a72e66ff9f2253fc097bae145b37b83d296`)
- Provisioner node: RHEL 10.3, libvirt 12.5.0-4.1.el10_3 (`libvirt-daemon-proxy` installed)

## How reproducible

Always, when the provisioner node is prepared as documented without a reboot.

## Steps to Reproduce

1. Install RHEL 10 on the provisioner node.
2. Follow steps 1-11 of "Preparing the provisioner node for OpenShift Container Platform
   installation" exactly, without a reboot.
3. Check the legacy libvirt socket:

    ```shell
    ls -l /var/run/libvirt/libvirt-sock
    systemctl status virtproxyd.socket
    ```

4. Run the installation with a valid bare metal `install-config.yaml`:

    ```shell
    openshift-install create cluster --dir <dir>
    ```

## Actual results

- Step 3: `ls` reports `No such file or directory`, `virtproxyd.socket` is enabled but inactive.
- Step 4: `openshift-install create cluster` fails right at the start when it connects to
  libvirt (`qemu:///system`), because `/var/run/libvirt/libvirt-sock` does not exist. No
  bootstrap VM is created.

## Expected results

The documented preparation is sufficient and the installer creates the bootstrap VM. Step 9
should add `proxy` to the loop and enable the sockets:

```shell
for drv in qemu interface network nodedev nwfilter secret storage proxy; do sudo systemctl enable --now virt${drv}d{,-ro,-admin}.socket; done
```

Optionally add a verification step:

```shell
ls -l /var/run/libvirt/libvirt-sock
```

## Additional info

- Workaround: start the `virtproxyd` sockets before the installation:

    ```shell
    sudo systemctl enable --now virtproxyd.socket virtproxyd-ro.socket virtproxyd-admin.socket
    ```

    After that `/run/libvirt/libvirt-sock` exists and the installation succeeded (5 hosts,
    OpenShift 5.0.5, 58m44s).
- Environment: bare metal IPI with virtualized control planes, the nodes are KubeVirt VMs
  behind KubeVirt Redfish, see
  [Virtualized control planes, Requirements for the installer host](../index.md#requirements-for-the-installer-host).
- The current 5.0 documentation names RHEL 9.8 for the provisioner node
  ([Installations RHEL on the provisioner node](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-installing_rhel_on_the_provisioner_node_install_a_bare_metal_ipi_cluster):
  "the next step is to install RHEL 9.8 on the provisioner node"). The finding comes from a
  RHEL 10.3 provisioner node, the behavior on RHEL 9.8 was not tested. Adding `proxy` to the
  loop does no harm on either version.
- Likely the same text in the 4.x releases that switched to the modular libvirt daemons.
- Alternative fix on the product side: let `openshift-install` use the modular socket
  (`virtqemud-sock`) when `libvirt-sock` is missing.
