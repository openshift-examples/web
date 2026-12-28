---
title: "Issue draft: bare metal IPI supports only one SSH key in sshKey"
description: "documentation bug, OCPBUGS, component: Documentation (bare metal IPI, virtualized control planes)"
tags: ['ocp-v','v5.0','ipi','issue-draft']
---
# Issue draft: bare metal IPI supports only one SSH key in sshKey

Type: documentation bug, OCPBUGS, component: Documentation (Installing on bare metal, Virtualization: virtualized control planes)

!!! info "Status"

    Draft, not filed yet. See the ToDo list of [Virtualized control planes](../index.md#todo).

    Known issue: [METAL-250](https://redhat.atlassian.net/browse/METAL-250) and
    [Bugzilla 2083765](https://bugzilla.redhat.com/show_bug.cgi?id=2083765)
    (closed as NOTABUG). The behavior is not fixed in the product, so the documentation must
    describe the limitation.

## DocBug

```text title="DocBug: sshKey in bare metal IPI"
Summary: Docs: bare metal IPI install-config "sshKey" must contain exactly one SSH public key on one line (multiple keys break Ironic on the bootstrap VM)

Description of problem:

The install-config.yaml examples for installer-provisioned bare metal show the field only as

  sshKey: '<ssh_pub_key>'
  sshKey: '<ssh_public_key>'

and do not explain the field. Neither page says that bare metal IPI
(openshift-baremetal-install create cluster) supports exactly one SSH public key as a single-line
string. On other platforms, several keys separated by newlines work, and the installer
validation accepts them for platform baremetal as well.

With more than one key (YAML block scalar, one key per line), the installer passes the value
unchanged into the Ironic configuration of the bootstrap VM as sshkey="..." inside
kernel_append_params. The newline ends the value, oslo.config cannot parse ironic.conf, and the
ironic container on the bootstrap VM crash-loops. The BareMetalHosts stay in "uninitialized"
and the installation times out. The installer neither rejects the value nor warns about it.

This is the known behavior from METAL-250 and Bugzilla 2083765 (closed as NOTABUG), so the
documentation has to describe the limitation.

Affected documentation:

1. Deploying a virtualized control plane with installer-provisioned infrastructure,
   install-config.yaml example ("sshKey: '<ssh_public_key>'"):
   https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-proc_virt_installing_vcp_ipi_vcp_deploy
2. Installing on bare metal (installer-provisioned), Configuring the install-config.yaml file
   ("Change the appropriate variables to match the environment, including pullSecret and
   sshKey", example "sshKey: '<ssh_pub_key>'"):
   https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/install-configuring_the_install_config_file_install_a_bare_metal_ipi_cluster

Version-Release number of selected component (if applicable):

OpenShift Container Platform 5.0 documentation.
Tested with openshift-baremetal-install 5.0.5, platform baremetal, provisioningNetwork: Disabled,
BMC redfish-virtualmedia (KubeVirt Redfish, virtualized control plane).

How reproducible:

Always

Steps to Reproduce:

1. Create a bare metal IPI install-config.yaml as documented, with two SSH public keys in sshKey:

     sshKey: |
       ssh-ed25519 AAAA... user1@host
       ssh-ed25519 AAAA... user2@host

2. Run "openshift-baremetal-install create cluster".
3. On the bootstrap VM, check the ironic container: "sudo podman ps -a" and
   "sudo podman logs ironic".

Actual results:

The installer accepts the install-config.yaml without a warning. The ironic container on the
bootstrap VM crash-loops with:

  ConfigFileValueError: ... kernel_append_params ... sshkey="ssh-ed25519 ... user1@host -- Unexpected end-of-input

The bootstrap API is up after about 7 minutes, but the BareMetalHosts stay in "uninitialized",
no host is inspected or provisioned, and the installation times out.

With the same install-config.yaml and a single key on one line, the installation succeeds
(OpenShift 5.0.5, 3 control plane and 2 compute nodes, 58m44s).

Expected results:

Both pages document the limitation in the "where:" list of the install-config.yaml example and
next to "sshKey", for example:

  sshKey: Specifies the SSH public key for the user "core". For installer-provisioned bare metal
  clusters, sshKey must contain exactly one public key as a single-line string. Multiple keys
  or a multi-line value break the Ironic configuration on the bootstrap VM, and the installation
  fails (METAL-250). To add more SSH keys, create a MachineConfig after the installation, see
  "Updating SSH keys" / passwd.users[core].sshAuthorizedKeys.

Optionally as an IMPORTANT admonition in "Configuring the install-config.yaml file".

Additional info:

- Known issue: METAL-250 (https://redhat.atlassian.net/browse/METAL-250)
- Bugzilla 2083765 "Baremetal deployment fails when multiple SSH keys are provided because of
  broken ironic.conf", OpenShift 4.11, Bare Metal Hardware Provisioning, CLOSED NOTABUG
  (https://bugzilla.redhat.com/show_bug.cgi?id=2083765)
- Workaround: exactly one public key on one line in sshKey, add further keys after the
  installation with a MachineConfig (passwd.users[core].sshAuthorizedKeys).
- Lab notes: https://examples.openshift.pub/cluster-installation/virtualized-control-plane/
```

## Background

Found during the [bare metal IPI installation](../index.md#bare-metal-ipi) of the virtualized
control plane lab with more than one key in `sshKey` (YAML block scalar with two lines). The
documentation only shows `sshKey: '<ssh_pub_key>'`, so nothing warns about the limitation.
