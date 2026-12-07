---
title: IBM Bob on IBM Fusion HCI
linktitle: IBM Bob
description: Self-hosted IBM Bob with a local Nemotron model on OpenShift AI, GPUs via DRA
tags: ['ai','ibm-bob','rhoai','kserve','vllm','dra','fusion','v4.22']
icon: ibm/bob_head
render_macros: false
---
# IBM Bob on IBM Fusion HCI

Self-hosted [IBM Bob](https://github.com/IBM/ibm-bob) (AI SDLC partner / IDE) with a local LLM:
**NVIDIA Nemotron 3.5 Super VL 120B NVFP4**, served by vLLM on OpenShift AI (KServe). GPUs are allocated through **Dynamic Resource Allocation (DRA)**.

!!! warning "Quick test setup, not a fully working Bob installation"
    This was set up quickly for testing. Bob's model gateway points all three
    model slots (`premium-ide`, `security`, `background`) to the model server,
    but the model server only serves a model for **`premium-ide`**
    (`--served-model-name={{.Name}}`). Requests for `security` and `background`
    have no matching model, so Bob is not fully working with this setup.

!!! danger "Context window limited to 64k tokens"
    The Bob client is designed for a context window of about **270k tokens**.
    This setup limits vLLM to `--max-model-len=65536` (and the gateway to
    `max_input_tokens: 65536`) because 262144 was OOMKilled with a 64Gi memory
    limit on our hardware. This **significantly reduces Bob's experience and
    performance**. For a real setup, size the model server for at least
    262144 tokens and set `max_input_tokens` to match.

Official documentation:

* [IBM Bob – on-premises installation](https://bob.ibm.com/docs/ide/enterprise/on-premises/installation/model-serving)
* [IBM Bob – TLS certificates](https://bob.ibm.com/docs/ide/enterprise/on-premises/installation/tls-certificates)
* [NVIDIA GPU Operator with DRA on OpenShift](https://docs.nvidia.com/datacenter/cloud-native/openshift/26.7/dra-gpu-ocp.html)
* [Fusion HCI – NVIDIA GPU operator upgrades](https://www.ibm.com/docs/en/fusion-hci-systems/2.13.x?topic=racks-upgrading-nvidia-gpu-driver-nvidia-gpu-operator)
* [vLLM recipe – Nemotron 3.5 Super VL NVFP4](https://recipes.vllm.ai/nvidia/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-NVFP4)

Tested with:

|Component|Version|
|---|---|
|IBM Fusion HCI|2.13.x|
|OpenShift|v4.22.9|
|IBM Bob|2.0.1 (`ibm-bob-install-20261110-064941.tgz`)|
|Helm|v3.17.4|
|vLLM (RHAIIS preview)|v0.31.0|
|Storage|ODF (CephFS + Ceph RBD)|

```mermaid
flowchart LR
    IDE[Bob IDE] -->|HTTPS| GW[Bob API / Model Gateway<br/>ns: ibm-bob]
    GW -->|OpenAI API| ISVC[InferenceService premium-ide<br/>vLLM, TP=4<br/>ns: ibm-bob-model-server]
    ISVC -->|ResourceClaim gpu-x4| GPU[(4x NVIDIA GPU<br/>DRA)]
```

## Prerequisites

* cert-manager installed
* OpenShift AI installed (KServe)
* IBM entitlement key ([My IBM](https://myibm.ibm.com/products-services/containerlibrary))
* `oc` and `helm` on the bastion host

```bash
curl -L -o /usr/local/bin/helm \
  https://developers.redhat.com/content-gateway/file/pub/cgw/helm/3.17.4.2-61/helm-linux-amd64
chmod +x /usr/local/bin/helm
```

## GPU: NVIDIA GPU Operator with DRA

Fusion HCI manages the NVIDIA GPU Operator. Stop Fusion from managing it, then reconfigure the operator for DRA:

```bash
oc patch computeinit computeinit -n ibm-spectrum-fusion-ns --type=merge \
  -p '{"spec":{"manageNvidiaGPUOperator":false}}'
```

!!! warning
    From now on Fusion HCI upgrades no longer update the GPU driver or operator. You are responsible for them.

Follow [NVIDIA GPU Operator with DRA on OpenShift](https://docs.nvidia.com/datacenter/cloud-native/openshift/26.7/dra-gpu-ocp.html), then check:

```bash
oc get deviceclass gpu.nvidia.com
oc get resourceslices
```

## Install IBM Bob

```bash
curl -L -O https://github.com/IBM/ibm-bob/releases/download/v2.0.1/ibm-bob-install-20261110-064941.tgz
tar xzf ibm-bob-install-20261110-064941.tgz
cp config-template.yaml config.yaml
```

```yaml title="config.yaml"
--8<-- "content/ai/ibm-bob/config.yaml"
```

Apply the cluster-scoped resources (namespaces, CRDs, RBAC, webhooks), then install:

```bash
./bobctl generate-cluster-resources
oc apply -f work/cluster-resources.yaml --force-conflicts --server-side

export ENTITLEMENT_KEY=...   # don't put the key in your shell history
./bobctl install --accept-license --registry-creds "cp:${ENTITLEMENT_KEY}"

oc get pods -n ibm-bob-operators
oc get bob -n ibm-bob
```

??? note "Upgrade from 2.0.0"

    ```bash
    # extract the new bundle and carry over config.yaml, then:
    ./bobctl generate-cluster-resources
    oc apply -f work/cluster-resources.yaml --force-conflicts --server-side
    oc delete clusterrole ibm-bob-role-ibm-bob-operators --ignore-not-found
    oc delete clusterrolebinding ibm-bob-rolebinding-ibm-bob-operators --ignore-not-found
    ./bobctl upgrade
    ```

## TLS certificate

```yaml title="certificate.yaml"
--8<-- "content/ai/ibm-bob/certificate.yaml"
```

```bash
oc apply -f certificate.yaml
./bobctl setup-route --tls-secret bob-public-cert   # note: no "=" between option and value
```

## Keycloak admin

```bash
oc extract secret/bob-keycloak-initial-admin -n ibm-bob --to=-
```

Open `https://bob-keycloak.ibm-bob.apps.<cluster-domain>` and log in as `temp-admin`. Then set the `bob-admin` password, create users, and create a permanent admin to replace `temp-admin`.

## Model serving (OpenShift AI + DRA)

```bash
oc new-project ibm-bob-model-server
```

A hardware profile without `nvidia.com/gpu`, because with DRA nothing advertises that resource:

```yaml title="hardwareprofile.yaml"
--8<-- "content/ai/ibm-bob/hardwareprofile.yaml"
```

```yaml title="resourceclaimtemplates.yaml"
--8<-- "content/ai/ibm-bob/resourceclaimtemplates.yaml"
```

```yaml title="servingruntime.yaml"
--8<-- "content/ai/ibm-bob/servingruntime.yaml"
```

```yaml title="inferenceservice.yaml"
--8<-- "content/ai/ibm-bob/inferenceservice.yaml"
```

```bash
oc apply -f hardwareprofile.yaml -f resourceclaimtemplates.yaml \
         -f servingruntime.yaml -f inferenceservice.yaml
oc get isvc,resourceclaims -n ibm-bob-model-server
```

!!! tip "Lessons learned"

    * Exit code **137** (OOMKilled) at `--max-model-len=262144` with a 64Gi limit. Increase the memory limit and lower `--max-num-seqs` to reach the context window Bob expects. 64k works, but limits Bob (see the context window warning above).
    * `--tensor-parallel-size` must match the number of GPUs in the claim.
    * Without `/dev/shm` (emptyDir, `medium: Memory`), NCCL fails with TP > 1.

??? example "Optional: GPU for workbenches (gpu-x1)"

    ```bash
    oc patch notebook <name> -n <namespace> --type=json --patch-file notebook-patch.json
    ```

    ```json title="notebook-patch.json"
    --8<-- "content/ai/ibm-bob/notebook-patch.json"
    ```

??? example "Optional: pre-download a model to a PVC"

    Use it with `storageUri: pvc://laguna-s-21-model/laguna-s-21`.

    ```yaml title="model-download-job.yaml"
    --8<-- "content/ai/ibm-bob/model-download-job.yaml"
    ```

## Connect Bob to the model

```yaml title="model-gateway-config.yaml"
--8<-- "content/ai/ibm-bob/model-gateway-config.yaml"
```

```bash
./bobctl update-model-config --model-config model-gateway-config.yaml
```

!!! note

    * The model names `premium-ide`, `security` and `background` are **mandatory**. Without them, bobctl fails with `missing required model entry`. Here all three point to the same model server, but it only serves `premium-ide`. For a fully working Bob, provide models for `security` and `background` too, either as extra served model names or as separate model servers.
    * `openai_compatible.model` must be a name that vLLM serves. The runtime uses `--served-model-name={{.Name}}`, i.e. `premium-ide`. If requests get a 404, check `curl .../v1/models` and align the two names.
    * The ISVC above has `enable-auth: "true"`. If the gateway gets 401/403, either use an `api_key` or set `enable-auth: "false"` for cluster-internal use.

Bob URL:

```bash
oc get ingress bob-gateway -n ibm-bob \
  -o jsonpath='{range .spec.rules[*]}{.host}{"\n"}{end}' | awk '!/^api\./{print "https://" $1; exit}'
```
