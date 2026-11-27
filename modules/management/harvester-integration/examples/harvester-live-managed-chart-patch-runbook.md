# Harvester Live Managed Chart Patch Runbook

Use this procedure to deploy a locally built Harvester Load Balancer image by overriding the Harvester `ManagedChart` values in a running cluster. This changes a live cluster; it does not rebuild or modify the Harvester ISO.

> **Before you start:** The image must be available to every node that may run the workload. Push it to a registry reachable by the cluster, or use an approved image-preloading process. A Docker image present only on your workstation is not available to the cluster.

## 1. Inspect the Managed Chart

Connect to the cluster with an administrative kubeconfig and inspect the existing resource before editing it:

```bash
kubectl -n fleet-local get managedcharts.management.cattle.io harvester -o yaml
```

Confirm that this is the intended release's `harvester` ManagedChart and review its existing `spec.values`. Keep a copy of the current values so you can restore them if needed.

## 2. Set the Chart Values

The baseline values retain Harvester's API server mode and image pull policy, and enable the Load Balancer add-on:

```yaml
  harvester-load-balancer:
    enabled: true
```

To use the locally built image, add its registry repository and tag under the add-on's `image` settings. Replace the example registry and tag with the image you built and pushed:

```yaml
  harvester-load-balancer:
    enabled: true
    image:
      repository: registry.example.com/harvester/harvester-load-balancer
      tag: v0.x.x-patched
      pullPolicy: IfNotPresent
```

For `repository`, provide the image name without a tag; `tag` specifies the version. Ensure the chart version supports these value keys by checking its values/schema for the target Harvester release.

## 3. Apply the Override

Apply the merge patch:

```bash
kubectl -n fleet-local patch managedcharts.management.cattle.io harvester \
  --type=merge \
  --patch-file managedchart-patch.yaml
```

Fleet reconciles the ManagedChart and deploys the chart with the overridden values. Watch the resource and relevant workloads; allow reconciliation to finish before proceeding:

```bash
kubectl -n fleet-local get managedcharts.management.cattle.io harvester -w
kubectl get pods -A -o wide | grep -i load-balancer
```

## 4. Verify the Running Image

Find the Load Balancer controller pod and verify both its declared image and the image ID reported by the runtime. Adjust the namespace and selector for the release's chart if needed:

```bash
kubectl -n harvester-system get pods -l app=harvester-load-balancer \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .status.containerStatuses[*]}{.name}{"="}{.image}{" imageID="}{.imageID}{"\n"}{end}{end}'
```

Also inspect the reconciled values and workload health:

```bash
kubectl -n fleet-local get managedcharts.management.cattle.io harvester -o yaml
kubectl get pods -A | grep -i load-balancer
```

If the pod reports `ImagePullBackOff`, check registry reachability, image path and tag, registry credentials, and whether the image architecture matches the cluster nodes.

## Rollback and Persistence

To roll back, restore the saved `spec.values` for the ManagedChart (or remove only the custom `harvester-load-balancer.image` override if that is the desired state), then let Fleet reconcile. Verify the resulting pod image and chart health afterward.

This is a live cluster override, not a source-controlled release change. A later Harvester upgrade or reconciliation may replace it. For a durable custom release, update the relevant chart values in the release build inputs and package the matching custom image as part of the custom ISO workflow. See the [custom patch ISO runbook](harvester-custom-patch-runbook.md).
