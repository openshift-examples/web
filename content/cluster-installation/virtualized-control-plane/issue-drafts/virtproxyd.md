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

On RHEL 9 and RHEL 10 the systemd preset (`/usr/lib/systemd/system-preset/90-default.preset`,
section "Compatibility with libvirtd sockets for old clients") enables `virtproxyd.socket`,
`virtproxyd-ro.socket` and `virtproxyd-admin.socket` when the packages are installed
(`libvirt-daemon` requires `libvirt-daemon-proxy`), but they are not started until the next
reboot. A provisioner node prepared exactly as documented (no reboot between step 6 and the
installation) has no `/var/run/libvirt/libvirt-sock`, and `openshift-install create cluster`
fails in the "Platform Provisioning Check", before it creates the bootstrap VM.

Reproduced on RHEL 9.9 and RHEL 10.3. The RHEL 9.8 packages have the same preset lines and the
same dependency, see Additional info.

Step 9 also only starts the sockets (`systemctl start`, no `enable`). This works because the
preset already enables them, but `enable --now` would be more robust.

## Version-Release number of selected component (if applicable)

- OpenShift Container Platform 5.0 documentation
- Tested with OpenShift installer 5.0.5 (x86_64, release
  `quay.io/openshift-release-dev/ocp-release@sha256:1951a213bc7f724b2c85f53fdeae6a72e66ff9f2253fc097bae145b37b83d296`)
- Provisioner node RHEL 9: RHEL 9.9 (kernel 5.14.0-741.20.1.el9_9), libvirt 11.10.0-19.el9_9,
  systemd 252-79.el9_9 (`libvirt-daemon-proxy` installed as a dependency of `libvirt-daemon`)
- Provisioner node RHEL 10: RHEL 10.3, libvirt 12.5.0-4.1.el10_3 (`libvirt-daemon-proxy` installed)

## How reproducible

Always, on RHEL 9 and RHEL 10, when the provisioner node is prepared as documented without a
reboot.

## Steps to Reproduce

1. Install RHEL 9 or RHEL 10 on the provisioner node.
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
  The modular sockets from step 9 (for example `/run/libvirt/virtqemud-sock`) exist, and
  `virsh -c qemu:///system` works, because the C client finds the modular sockets. Output on
  RHEL 9.9:

    ```text
    $ ls -l /var/run/libvirt/libvirt-sock
    ls: cannot access '/var/run/libvirt/libvirt-sock': No such file or directory
    $ systemctl status virtproxyd.socket
    ○ virtproxyd.socket - libvirt proxy daemon socket
         Loaded: loaded (/usr/lib/systemd/system/virtproxyd.socket; enabled; preset: enabled)
         Active: inactive (dead)
       Triggers: ● virtproxyd.service
         Listen: /run/libvirt/libvirt-sock (Stream)
    ```

- Step 4: `openshift-install create cluster` fails after it generates the assets, in the
  "Platform Provisioning Check", when it connects to libvirt (`platform.baremetal.libvirtURI`,
  default `qemu:///system`). No bootstrap VM is created. Output on RHEL 9.9 (installer 5.0.5):

    ```text
    level=debug msg=  Generating Platform Provisioning Check...
    level=fatal msg=failed to fetch Cluster Infrastructure Variables: failed to fetch dependency of "Cluster Infrastructure Variables": failed to generate asset "Platform Provisioning Check": platform.baremetal.libvirtURI: Internal error: failed to connect to libvirt: dial unix /var/run/libvirt/libvirt-sock: connect: no such file or directory
    ```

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

    After that `/run/libvirt/libvirt-sock` exists. On RHEL 10.3 the installation succeeded (5
    hosts, OpenShift 5.0.5, 58m44s). On RHEL 9.9 the same `install-config.yaml` test (isolated
    test network, no real hosts) passed the libvirt connection, and the installer created the
    storage pool, the volumes and the running bootstrap domain:

    ```text
    level=debug msg=  Generating Platform Provisioning Check...
    level=debug msg=  Fetching Common Manifests...
    level=debug msg=  Reusing previously-fetched Common Manifests
    level=debug msg=Generating Cluster Infrastructure Variables...
    ...
    level=info msg=Creating infrastructure resources...
    level=debug msg=libvirt: Creating bootstrap
    level=debug msg=  Creating storage pool
    level=debug msg=  Creating live volume
    ...
    level=debug msg=  Creating scratch volume
    level=debug msg=  Creating bootstrap domain
    ```

- RHEL 9.8: the documentation names RHEL 9.8 for the provisioner node in
  [Installations RHEL on the provisioner node](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-installing_rhel_on_the_provisioner_node_install_a_bare_metal_ipi_cluster)
  ("the next step is to install RHEL 9.8 on the provisioner node"; the copy of the page in the
  Red Hat Offline Knowledge Portal says "RHEL 10.x" instead). Step 5 enables the
  `rhel-9-for-<architecture>-*` repositories. The test system was RHEL 9.9, the current RHEL 9
  minor release. The RHEL 9.8 packages behave the same:
    - `redhat-release-9.8-1.0.el9` contains the same preset lines
      `enable virtproxyd.socket`, `enable virtproxyd-ro.socket` and `enable virtproxyd-admin.socket`.
    - `libvirt-daemon-11.10.0-12.7.el9_8` requires `libvirt-daemon-proxy = 11.10.0-12.7.el9_8`,
      so `dnf install libvirt` installs the `virtproxyd` units, and nothing in the documented
      steps starts them.

    The bug applies to every RHEL version the documentation names for the provisioner node.
    Adding `proxy` to the loop does no harm on either version.
- Environment: bare metal IPI with virtualized control planes, the nodes are KubeVirt VMs
  behind KubeVirt Redfish, see
  [Virtualized control planes, Requirements for the installer host](../index.md#requirements-for-the-installer-host).
  The RHEL 9.9 test ran on a KubeVirt VM from the RHEL 9 KVM guest image.
- Side note from the RHEL 9.9 test: step 8 (`sudo systemctl start firewalld`) fails with
  `Unit firewalld.service not found.` on a minimal installation or a KVM guest image, because
  `firewalld` is not in the package list of step 6. A standard RHEL installation includes it.
- Likely the same text in the 4.x releases that switched to the modular libvirt daemons.
- Alternative fix on the product side: let `openshift-install` use the modular socket
  (`virtqemud-sock`) when `libvirt-sock` is missing.
