---
title: Virtual BMC
linktitle: Virtual BMC
description: Virtual BMC with VM's on KubeVirt / OCP-V
tags: ['cnv', 'kubevirt','ocp-v','v5.0','bmc','fakefish']
---
# Virtualized control planes

[Official documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/5.0/html/virtualized_control_planes/index)

Tested with:

|Component|Version|
|---|---|
|OpenShift|v5.0.3|
|OpenShift Virt|v5.0.3|

## Simple single VM example

```shell
export HOST="ff-node-oi5cyy-rbohne-fakefish.apps.isar.coe.muc.redhat.com"
export ISO_URL=http://tinycorelinux.net/16.x/x86/release/Core-current.iso

curl -s https://$HOST/redfish/v1/Systems | jq -r

curl -s https://$HOST/redfish/v1/Managers/1/VirtualMedia/Cd | jq  '[{iso_connected: .Inserted}]'


curl -d \
    '{"Image":"'"$ISO_URL"'", "Inserted": true}' \
     -H "Content-Type: application/json" \
     -X POST \
     https://$HOST/redfish/v1/Managers/1/VirtualMedia/Cd/Actions/VirtualMedia.InsertMedia


curl -s -d '{"ResetType":"Off"}' \
    -H "Content-Type: application/json" -X POST \
    https://$HOST/redfish/v1/Systems/1/Actions/ComputerSystem.Reset


```

