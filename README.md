# Kyverno Policy: Strip Velero Hooks from virt-launcher Pods

This repository contains Kyverno policies that automatically remove Velero backup hook annotations from KubeVirt `virt-launcher` pods. This prevents Velero from executing hooks inside virt-launcher pods, which can cause backup failures.

## Prerequisites

- Kubernetes cluster (1.25+)
- Helm 3.x
- kubectl configured to access your cluster

## Installation

### 1. Install Kyverno

Add the Kyverno Helm repository:

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
```

Install Kyverno:

```bash
helm install kyverno kyverno/kyverno \
  --namespace kyverno \
  --create-namespace \
  --set admissionController.replicas=3 \
  --set backgroundController.replicas=2
```

Wait for Kyverno to be ready:

```bash
kubectl wait --for=condition=Ready pods -l app.kubernetes.io/instance=kyverno -n kyverno --timeout=300s
```

### 2. Apply RBAC

The background controller needs permission to update pods:

```bash
kubectl apply -f kyverno-rbac.yaml
```

### 3. Apply the Policies

```bash
kubectl apply -f kyverno-policy.yaml
```

## Verification

### Check policies are installed

```bash
kubectl get clusterpolicies
```

Expected output:
```
NAME                                    ADMISSION   BACKGROUND   READY   AGE   MESSAGE
kubevirt-strip-velero-hooks-admission   true        true         True    1m    Ready
kubevirt-strip-velero-hooks-reconcile   true        true         True    1m    Ready
```

### Test admission policy

Create a test pod with velero hook annotations:

```bash
kubectl run test-virt-launcher \
  --image=busybox \
  --labels="kubevirt.io=virt-launcher" \
  --overrides='{
    "metadata": {
      "annotations": {
        "pre.hook.backup.velero.io/command": "[\"echo\", \"test\"]",
        "post.hook.backup.velero.io/command": "[\"echo\", \"test\"]"
      }
    }
  }' \
  --command -- sleep 3600
```

Verify annotations were stripped:

```bash
kubectl get pod test-virt-launcher -o jsonpath='{.metadata.annotations}' | jq .
```

The velero hook annotations should not be present.

Cleanup:

```bash
kubectl delete pod test-virt-launcher
```

### Test existing pod mutation

Check if existing virt-launcher pods had their annotations stripped:

```bash
kubectl get pods -l kubevirt.io=virt-launcher -A -o json | \
  jq '.items[] | {name: .metadata.name, namespace: .metadata.namespace, annotations: .metadata.annotations | to_entries | map(select(.key | contains("hook.backup.velero.io")))}'
```

An empty `annotations` array means the hooks were successfully removed.

## Debugging

### Check policy status

```bash
kubectl describe clusterpolicy kubevirt-strip-velero-hooks-admission
kubectl describe clusterpolicy kubevirt-strip-velero-hooks-reconcile
```

### View Kyverno logs

Admission controller logs (for new/updated pods):

```bash
kubectl logs -n kyverno -l app.kubernetes.io/component=admission-controller -f
```

Background controller logs (for existing pods):

```bash
kubectl logs -n kyverno -l app.kubernetes.io/component=background-controller -f
```

### Common issues

**Policy shows Ready=False**

Check the policy events:

```bash
kubectl describe clusterpolicy <policy-name>
```

**Background mutations not working**

1. Verify RBAC is applied:
   ```bash
   kubectl get clusterrolebinding kyverno-update-pods
   ```

2. Check background controller has permission:
   ```bash
   kubectl auth can-i update pods --as=system:serviceaccount:kyverno:kyverno-background-controller
   ```

3. Look for errors in background controller logs:
   ```bash
   kubectl logs -n kyverno -l app.kubernetes.io/component=background-controller --tail=100
   ```

**Annotations not being removed**

Verify the pod has the correct label:

```bash
kubectl get pod <pod-name> -o jsonpath='{.metadata.labels.kubevirt\.io}'
```

Should return `virt-launcher`.

## Uninstall

Remove policies:

```bash
kubectl delete -f kyverno-policy.yaml
kubectl delete -f kyverno-rbac.yaml
```

Remove Kyverno (optional):

```bash
helm uninstall kyverno -n kyverno
kubectl delete namespace kyverno
```

## Limiting to Specific Namespaces

To apply policies only to specific namespaces, add a `namespaces` list or `namespaceSelector` to the match block. See comments in `kyverno-policy.yaml` for examples.
