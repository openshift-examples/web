---
title: "Issue draft: multiple SSH keys break Ironic on the bootstrap VM"
description: "product bug, OCPBUGS, component: Bare Metal Hardware Provisioning / Installer"
tags: ['ocp-v','v5.0','ipi','issue-draft']
---
# Issue draft: multiple SSH keys break Ironic on the bootstrap VM

Type: product bug, OCPBUGS, component: Bare Metal Hardware Provisioning / Installer

!!! info "Status"

    Draft, not filed yet. See the ToDo list of [Virtualized control planes](../index.md#todo).

## Title

Bare metal IPI: multiple SSH keys in install-config `sshKey` break Ironic `kernel_append_params` on the bootstrap VM, ironic crash-loops

## Affected

- openshift-install 5.0.5, platform baremetal, `provisioningNetwork: Disabled`, `redfish-virtualmedia`
- `install-config.yaml` field `sshKey`, documented as "The SSH key to authenticate access to your
  cluster machines" (multiple keys separated by newlines are accepted by validation and work on other platforms)

## Description

When `sshKey` contains more than one public key (YAML block scalar, one key per line), the
installer passes the value unchanged into the Ironic configuration on the bootstrap VM as
`sshkey="..."` inside `kernel_append_params`. The embedded newline terminates the value and
oslo.config fails to parse the option. The `ironic` container on the bootstrap VM crash-loops,
BareMetalHosts stay in `uninitialized`, the installation never provisions the hosts.

`openshift-install create cluster` does not reject or warn about the value.

## Evidence

Error in the `ironic` container on the bootstrap VM (keys shortened):

```text
ConfigFileValueError: ... kernel_append_params ... sshkey="ssh-ed25519 ... kni@provisioning" -- Unexpected end-of-input
```

- Same install-config with a single key on one line: installation succeeded (OpenShift 5.0.5,
  3 control plane + 2 workers, 58m44s).
- The bootstrap API was up after ~7 minutes, BMH stuck in `uninitialized` until the installer was stopped.

## Steps to reproduce

1. Bare metal IPI install-config with

    ```yaml
    sshKey: |
      ssh-ed25519 AAAA... user1@host
      ssh-ed25519 AAAA... user2@host
    ```

2. `openshift-install create cluster`.
3. On the bootstrap VM: `sudo podman ps -a`, `journalctl -u ironic` / `podman logs ironic`.

## Actual result

ironic crash-loops with `ConfigFileValueError ... kernel_append_params ... Unexpected end-of-input`,
hosts are never registered/inspected, installation times out.

## Expected result

Either all keys are passed correctly to the IPA ramdisk (e.g. join with a separator / escape the
newline, or only pass the first key to the ramdisk), or `openshift-install` validates `sshKey` for
platform baremetal and fails early with a clear message.

## Workaround

Use exactly one public key on one line in `sshKey`. Add further keys after the installation via a
MachineConfig (`passwd.users[core].sshAuthorizedKeys`).
