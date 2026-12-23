---
title: "Issue draft: virtproxyd missing in the provisioner node preparation"
description: "docs bug, OCPBUGS, component: Documentation / Installer - bare metal IPI"
tags: ['ocp-v','v5.0','ipi','issue-draft']
---
# Issue draft: virtproxyd missing in the provisioner node preparation

Type: docs bug, OCPBUGS, component: Documentation / Installer - bare metal IPI

!!! info "Status"

    Draft, not filed yet. See the ToDo list of [Virtualized control planes](../index.md#todo).

## Title

[docs] Bare metal IPI "Preparing the provisioner node": virtproxyd.socket missing, openshift-install fails without /var/run/libvirt/libvirt-sock

## Affected documentation

- OpenShift Container Platform 5.0, Installing on bare metal, 3.3.2 "Preparing the provisioner node for OpenShift Container Platform installation", step 9
  https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-preparing_the_provisioner_node_for_openshift_install_install_a_bare_metal_ipi_cluster
  (html-single: https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html-single/installing_on_bare_metal/index)
- Likely the same text in the 4.x releases that switched to modular libvirt daemons.

Current text (step 9):

> Start the modular `libvirt` daemon sockets:
> `$ for drv in qemu interface network nodedev nwfilter secret storage; do sudo systemctl start virt${drv}d{,-ro,-admin}.socket; done`

## Description

The loop starts the sockets of all modular libvirt drivers except `virtproxyd`. `virtproxyd` is the
daemon that listens on the legacy libvirtd socket `/var/run/libvirt/libvirt-sock` (systemd unit
`virtproxyd.socket`, `Listen: /run/libvirt/libvirt-sock`) and forwards to the modular daemons.
`openshift-install` connects to `qemu:///system` through exactly this socket: the 5.0.5 binary
contains the hardcoded path `/var/run/libvirt/libvirt-sock` and no reference to
`/run/libvirt/virtqemud-sock`. It does not use the modular socket discovery of the C libvirt client.

On RHEL 10 the systemd preset (`/usr/lib/systemd/system-preset/90-default.preset`, section
"Compatibility with libvirtd sockets for old clients") enables `virtproxyd.socket`,
`virtproxyd-ro.socket` and `virtproxyd-admin.socket` when the packages are installed, but they are
not started until the next reboot. A provisioner node prepared exactly as documented (no reboot
between step 6 and the installation) has no `/var/run/libvirt/libvirt-sock`.

Step 9 also only `start`s the sockets (no `enable`). This works because the preset already enables
them, but `enable --now` would be more robust.

Side note in the same procedure, step 5: the repositories are `rhel-9-for-<architecture>-*` while
3.3.1 requires RHEL 10.x on the provisioner node.

## Version

- OpenShift installer 5.0.5 (x86_64, release quay.io/openshift-release-dev/ocp-release@sha256:1951a213bc7f724b2c85f53fdeae6a72e66ff9f2253fc097bae145b37b83d296)
- Provisioner node: RHEL 10.3, libvirt 12.5.0-4.1.el10_3 (libvirt-daemon-proxy installed)

## Steps to reproduce

1. Install RHEL 10 on the provisioner node.
2. Follow 3.3.2 steps 1-11 exactly, without a reboot.
3. `ls -l /var/run/libvirt/libvirt-sock` -> No such file or directory
   (`systemctl status virtproxyd.socket` -> enabled, inactive).
4. `openshift-install create cluster --dir <dir>` with a valid bare metal `install-config.yaml`.

## Actual result

`openshift-install create cluster` fails right at the start when it connects to libvirt
(`qemu:///system`), because `/var/run/libvirt/libvirt-sock` does not exist. No bootstrap VM is created.

## Expected result

The documented preparation is sufficient and the installer creates the bootstrap VM.

## Workaround

```shell
sudo systemctl enable --now virtproxyd.socket virtproxyd-ro.socket virtproxyd-admin.socket
```

After that `/run/libvirt/libvirt-sock` exists and the installation succeeded (5 hosts, OpenShift
5.0.5, 58m44s; nodes are KubeVirt VMs behind KubeVirt Redfish, virtualized control planes).

## Proposed fix

Add `proxy` to the loop and enable the sockets:

```shell
for drv in qemu interface network nodedev nwfilter secret storage proxy; do sudo systemctl enable --now virt${drv}d{,-ro,-admin}.socket; done
```

Optionally add a verification step: `ls -l /var/run/libvirt/libvirt-sock`.
Alternative (product side): let the installer use the modular socket (`virtqemud-sock`) when
`libvirt-sock` is missing.
