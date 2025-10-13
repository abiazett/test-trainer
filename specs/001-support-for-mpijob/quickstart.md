# Quickstart: MPIJob v2 Support

**Feature**: 001-support-for-mpijob
**Date**: 2025-10-13
**Purpose**: Quick validation guide for MPIJob functionality

## Prerequisites

Before running this quickstart:

1. **OpenShift AI installed** with KubeFlow Trainer V2 >= v2.1.0
2. **Namespace with quota** for GPU resources:
   ```bash
   kubectl create namespace data-science-test
   ```
3. **MPI container image** available:
   - Recommended: `nvcr.io/nvidia/tensorflow:24.01-tf2-py3` (includes Horovod + OpenMPI)
4. **kubectl and trainer CLI** installed and configured
5. **RBAC permissions** to create MPIJobs in test namespace

## Test Scenarios

### Scenario 1: Basic MPIJob Creation (Dashboard)

**User Story**: Data scientist creates 4-worker MPIJob through Dashboard

**Steps**:
1. Navigate to OpenShift AI Dashboard → Training Jobs
2. Click "Create Training Job"
3. Select framework: "MPI"
4. Fill in form:
   - Name: `quickstart-horovod-mnist`
   - Namespace: `data-science-test`
   - Image: `nvcr.io/nvidia/tensorflow:24.01-tf2-py3`
   - Command: `python /examples/horovod_mnist.py`
   - Workers: `4`
   - Slots per worker: `1`
   - Worker resources: CPU=4, Memory=8Gi, GPU=1
5. Click "Create"

**Expected Results**:
- Job appears in job list with Status="Pending"
- Within 90 seconds, Status changes to "Running"
- Job detail shows:
  - Launcher pod: 1/1 Running
  - Worker pods: 4/4 Running
  - Real-time status updates (<=5 second latency)
- After ~5 minutes (MNIST training), Status="Succeeded"

**Validation**:
```bash
kubectl get mpijob quickstart-horovod-mnist -n data-science-test -o yaml
# Check status.phase = Succeeded
# Check status.replicaStatuses.Launcher.succeeded = 1
# Check status.replicaStatuses.Worker.succeeded = 4
```

---

### Scenario 2: MPIJob Creation via Python SDK

**User Story**: MLOps engineer creates MPIJob programmatically

**Steps**:
1. Install SDK: `pip install kubeflow-trainer-sdk`
2. Create Python script `create_mpi_job.py`:
```python
from kubeflow_trainer import KubeflowTrainerClient

client = KubeflowTrainerClient()

job = client.create_mpijob(
    name="sdk-test-horovod",
    namespace="data-science-test",
    num_workers=2,
    slots_per_worker=1,
    image="nvcr.io/nvidia/tensorflow:24.01-tf2-py3",
    command=["python", "/examples/horovod_mnist.py"],
    worker_resources={
        "cpu": "4",
        "memory": "8Gi",
        "nvidia.com/gpu": "1"
    },
    mpi_communication_timeout=600
)

print(f"Created MPIJob: {job.metadata.name}")
print(f"Initial status: {job.status.phase}")

# Wait for completion
final_job = client.wait_for_mpijob_completion(
    name="sdk-test-horovod",
    namespace="data-science-test",
    timeout=600
)

print(f"Final status: {final_job.status.phase}")

if final_job.status.phase == "Succeeded":
    print("Training succeeded!")
else:
    print(f"Training failed: {final_job.status.failure_reason}")
```

3. Run script: `python create_mpi_job.py`

**Expected Results**:
- Output shows job created with status "Pending"
- Script blocks, polling status every 5 seconds
- After ~5 minutes, output shows "Final status: Succeeded"
- Exit code 0

**Validation**:
```bash
kubectl get mpijob sdk-test-horovod -n data-science-test
# Status should be Succeeded
```

---

### Scenario 3: MPIJob Failure Handling (Worker Crash)

**User Story**: Data scientist debugs MPIJob where worker crashes

**Steps**:
1. Create job with intentional failure:
```bash
trainer create mpijob failing-job \
  --namespace data-science-test \
  --workers 4 \
  --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 \
  --command "python,-c,import sys; sys.exit(1)" \
  --worker-cpu 2 \
  --worker-memory 4Gi
```

2. Monitor status:
```bash
trainer get mpijob failing-job -n data-science-test --watch
```

3. View failure details:
```bash
trainer describe mpijob failing-job -n data-science-test
```

4. Check logs:
```bash
trainer logs mpijob failing-job --pod launcher -n data-science-test
```

**Expected Results**:
- Job reaches "Running" phase
- Launcher executes mpirun
- Worker exits with code 1
- Job transitions to "Failed" within 30 seconds
- `failureReason`: "WorkerFailed"
- `failureMessage`: "Worker pod failing-job-worker-0 exited with code 1"
- All remaining pods terminate within 30 seconds
- Dashboard shows clear failure reason
- Logs accessible for debugging

**Validation**:
```bash
kubectl get mpijob failing-job -n data-science-test -o jsonpath='{.status.phase}'
# Output: Failed

kubectl get mpijob failing-job -n data-science-test -o jsonpath='{.status.failureReason}'
# Output: WorkerFailed
```

---

### Scenario 4: Resource Quota Enforcement

**User Story**: Data scientist receives clear error when exceeding quota

**Steps**:
1. Set restrictive quota:
```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: test-quota
  namespace: data-science-test
spec:
  hard:
    requests.nvidia.com/gpu: "2"
    limits.nvidia.com/gpu: "2"
EOF
```

2. Attempt to create job exceeding quota:
```bash
trainer create mpijob quota-test \
  --namespace data-science-test \
  --workers 4 \
  --worker-gpu 1 \
  --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 \
  --command "sleep,3600"
```

**Expected Results**:
- Job creation fails immediately (no pods created)
- Error message:
  ```
  Error: Resource quota exceeded
  Requested: 4 GPUs (nvidia.com/gpu)
  Available: 2 GPUs (nvidia.com/gpu)
  ```
- Exit code 2
- No partial resource allocation

**Validation**:
```bash
kubectl get mpijob quota-test -n data-science-test
# Should not exist or show admission error
```

---

### Scenario 5: ClusterTrainingRuntime Integration

**User Story**: Platform admin creates runtime, data scientist uses it

**Steps**:
1. Admin creates runtime:
```bash
kubectl apply -f - <<EOF
apiVersion: trainer.kubeflow.org/v1alpha1
kind: ClusterTrainingRuntime
metadata:
  name: mpi-production
spec:
  framework: mpi
  mpiSettings:
    implementation: OpenMPI
    slotsPerWorker: 2
    communicationTimeout: 600
  securityContext:
    runAsUser: 1000
    runAsNonRoot: true
    allowPrivilegeEscalation: false
  resources:
    limits:
      cpu: "16"
      memory: "64Gi"
      nvidia.com/gpu: "2"
  tolerations:
    - key: gpu-workload
      operator: Equal
      value: "true"
      effect: NoSchedule
EOF
```

2. Data scientist creates job referencing runtime:
```bash
trainer create mpijob runtime-test \
  --namespace data-science-test \
  --workers 2 \
  --runtime-ref mpi-production \
  --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 \
  --command "python,/examples/horovod_mnist.py"
```

**Expected Results**:
- Job inherits all settings from `mpi-production` runtime
- Worker pods have:
  - Security context: runAsUser=1000, nonroot
  - Resources: 16 CPU, 64Gi memory, 2 GPUs per worker
  - Tolerations for gpu-workload nodes
  - Slots per worker: 2
- Job runs successfully

**Validation**:
```bash
kubectl get pod -n data-science-test -l trainer.kubeflow.org/job-name=runtime-test -o yaml | grep -A5 securityContext
# Should show runAsUser: 1000, runAsNonRoot: true

kubectl get mpijob runtime-test -n data-science-test -o jsonpath='{.spec.slotsPerWorker}'
# Output: 2
```

---

### Scenario 6: Log Streaming from Workers

**User Story**: Data scientist monitors training progress via worker logs

**Steps**:
1. Create long-running job:
```bash
trainer create mpijob log-test \
  --namespace data-science-test \
  --workers 4 \
  --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 \
  --command "python,/examples/horovod_mnist.py" \
  --worker-cpu 4 \
  --worker-memory 8Gi \
  --worker-gpu 1
```

2. Stream launcher logs:
```bash
trainer logs mpijob log-test --pod launcher -n data-science-test --follow
```

3. In separate terminal, stream worker-0 logs:
```bash
trainer logs mpijob log-test --pod worker-0 -n data-science-test --follow
```

4. Via Dashboard: Navigate to job → Logs tab → Select worker-2 from dropdown

**Expected Results**:
- Launcher logs show mpirun output and coordination messages
- Worker logs show training script output (loss, accuracy, etc.)
- Logs stream in real-time with <1 second latency
- Dashboard log viewer shows live updates
- Can switch between launcher and different worker pods
- Logs persist after job completion

**Validation**:
```bash
# Verify logs contain training output
trainer logs mpijob log-test --pod worker-0 -n data-science-test | grep -i "epoch"
# Should show training epoch progress
```

---

### Scenario 7: Job Deletion and Cleanup

**User Story**: Data scientist cancels running job

**Steps**:
1. Create job:
```bash
trainer create mpijob cleanup-test \
  --namespace data-science-test \
  --workers 4 \
  --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 \
  --command "sleep,3600" \
  --worker-cpu 2
```

2. Wait for Running status:
```bash
trainer get mpijob cleanup-test -n data-science-test
# Wait until PHASE=Running
```

3. Delete job:
```bash
trainer delete mpijob cleanup-test -n data-science-test
```

4. Monitor pod termination:
```bash
kubectl get pods -n data-science-test -l trainer.kubeflow.org/job-name=cleanup-test --watch
```

**Expected Results**:
- Job deletion command succeeds immediately
- All pods (launcher + 4 workers) show "Terminating" status
- Pods terminate within 30 seconds
- SSH Secret deleted automatically
- PodGroup deleted automatically
- MPIJob resource removed from Kubernetes

**Validation**:
```bash
kubectl get mpijob cleanup-test -n data-science-test
# Error: mpijobs.trainer.kubeflow.org "cleanup-test" not found

kubectl get pods -n data-science-test -l trainer.kubeflow.org/job-name=cleanup-test
# No resources found
```

---

## Performance Validation

### Pod Startup Time

**Measurement**:
```bash
# Create job and measure time to Running
START=$(date +%s)
trainer create mpijob perf-test --namespace data-science-test --workers 8 --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 --command "sleep,60"

# Wait for Running
kubectl wait --for=condition=Ready pod -l trainer.kubeflow.org/job-name=perf-test -n data-science-test --timeout=120s
END=$(date +%s)
DURATION=$((END - START))
echo "Pod startup time: ${DURATION} seconds"
```

**Target**: <90 seconds for 8 workers

---

### Dashboard Update Latency

**Measurement**:
1. Create job via CLI
2. Note timestamp: `T1`
3. Refresh Dashboard training jobs page
4. Note timestamp when job appears: `T2`
5. Latency = `T2 - T1`

**Target**: <5 seconds

---

### MPI Communication Timeout

**Measurement**:
```bash
# Create job with network policy blocking worker communication
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: block-mpi
  namespace: data-science-test
spec:
  podSelector:
    matchLabels:
      trainer.kubeflow.org/replica-type: worker
  policyTypes:
  - Ingress
  ingress: []  # Block all ingress
EOF

# Create MPIJob (should fail due to MPI timeout)
trainer create mpijob timeout-test --namespace data-science-test --workers 2 --timeout 60 --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 --command "sleep,600"

# Measure time to failure
```

**Expected**: Job fails within 60 seconds (configured timeout) with clear error message about MPI communication failure

---

## Cleanup

After completing quickstart:

```bash
# Delete test namespace
kubectl delete namespace data-science-test

# Remove ClusterTrainingRuntime
kubectl delete clustertrainingruntime mpi-production
```

---

## Success Criteria

All scenarios MUST pass with expected results:

- [x] Scenario 1: Dashboard job creation succeeds
- [x] Scenario 2: SDK job creation and wait succeeds
- [x] Scenario 3: Failure handling provides clear diagnostics
- [x] Scenario 4: Quota enforcement prevents overallocation
- [x] Scenario 5: Runtime inheritance works correctly
- [x] Scenario 6: Log streaming accessible for all pods
- [x] Scenario 7: Job deletion cleans up all resources

Performance targets met:

- [x] Pod startup <90 seconds (Scenario 1, measured)
- [x] Dashboard updates <5 seconds (Scenario 1, measured)
- [x] MPI timeout enforced correctly (Performance Validation)

---

## Troubleshooting

### Jobs Stuck in Pending

**Symptom**: MPIJob phase remains "Pending" for >2 minutes

**Diagnosis**:
```bash
kubectl describe mpijob <name> -n <namespace>
# Check Events for scheduling errors

kubectl get podgroup <name>-podgroup -n <namespace> -o yaml
# Check minMember vs actual scheduled pods
```

**Common Causes**:
- Insufficient cluster resources
- PodGroup not created (controller issue)
- ImagePullBackOff (check pod events)

---

### Worker Pods Not Communicating

**Symptom**: MPI communication timeout errors in launcher logs

**Diagnosis**:
```bash
# Check network policies
kubectl get networkpolicy -n <namespace>

# Test SSH from launcher to worker
kubectl exec <launcher-pod> -n <namespace> -- ssh <worker-0-hostname> echo "test"
```

**Common Causes**:
- NetworkPolicy blocking port 22
- SSH keys not mounted correctly
- Worker SSH daemon not running

---

### OOMKilled Workers

**Symptom**: Workers crash with OOMKilled status

**Diagnosis**:
```bash
kubectl get pod <worker-pod> -n <namespace> -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'
# Output: OOMKilled
```

**Solution**: Increase worker memory in job spec:
```bash
--worker-memory 32Gi  # Adjust based on model size
```
