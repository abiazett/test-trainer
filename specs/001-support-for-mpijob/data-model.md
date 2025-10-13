# Data Model: MPIJob v2 Support

**Feature**: 001-support-for-mpijob
**Date**: 2025-10-13
**Status**: Complete

## Overview

This document defines the data structures and entities for MPIJob v2 support in OpenShift AI. The data model follows KubeFlow Trainer V2 patterns and integrates with existing TrainJob abstractions.

## Core Entities

### 1. MPIJob (Custom Resource)

**API Version**: `trainer.kubeflow.org/v2beta1`
**Kind**: `MPIJob`
**Scope**: Namespaced

**Purpose**: Represents a distributed MPI training job with launcher and worker pods.

**Fields**:

```go
type MPIJob struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   MPIJobSpec   `json:"spec"`
    Status MPIJobStatus `json:"status,omitempty"`
}

type MPIJobSpec struct {
    // Number of slots (processes) per worker pod
    // Default: number of GPUs if GPUs requested, else 1
    SlotsPerWorker *int32 `json:"slotsPerWorker,omitempty"`

    // MPI implementation: OpenMPI (default), IntelMPI, MPICH
    MPIImplementation string `json:"mpiImplementation,omitempty"`

    // Replica specifications for launcher and workers
    MPIReplicaSpecs map[MPIReplicaType]*ReplicaSpec `json:"mpiReplicaSpecs"`

    // Optional: Reference to ClusterTrainingRuntime or TrainingRuntime
    RuntimeRef *RuntimeRef `json:"runtimeRef,omitempty"`

    // Run policy (cleanup, TTL, timeouts)
    RunPolicy RunPolicy `json:"runPolicy,omitempty"`
}

type MPIReplicaType string

const (
    MPIReplicaTypeLauncher MPIReplicaType = "Launcher"
    MPIReplicaTypeWorker   MPIReplicaType = "Worker"
)

type ReplicaSpec struct {
    // Number of replicas (must be 1 for Launcher)
    Replicas *int32 `json:"replicas,omitempty"`

    // Pod template
    Template v1.PodTemplateSpec `json:"template"`

    // Restart policy (typically Never for MPI jobs)
    RestartPolicy RestartPolicy `json:"restartPolicy,omitempty"`
}

type RunPolicy struct {
    // When to clean up pods: None, Running, All
    CleanPodPolicy *CleanPodPolicy `json:"cleanPodPolicy,omitempty"`

    // TTL after job finishes (seconds)
    TTLSecondsAfterFinished *int32 `json:"ttlSecondsAfterFinished,omitempty"`

    // MPI communication timeout (seconds, default 300)
    MPICommunicationTimeout *int32 `json:"mpiCommunicationTimeout,omitempty"`

    // Active deadline (max job runtime in seconds)
    ActiveDeadlineSeconds *int64 `json:"activeDeadlineSeconds,omitempty"`
}

type CleanPodPolicy string

const (
    CleanPodPolicyNone    CleanPodPolicy = "None"
    CleanPodPolicyRunning CleanPodPolicy = "Running"
    CleanPodPolicyAll     CleanPodPolicy = "All"
)

type MPIJobStatus struct {
    // Current phase: Pending, Running, Succeeded, Failed
    Phase JobPhase `json:"phase,omitempty"`

    // Conditions for job lifecycle
    Conditions []JobCondition `json:"conditions,omitempty"`

    // Replica statuses (launcher, workers)
    ReplicaStatuses map[MPIReplicaType]*ReplicaStatus `json:"replicaStatuses,omitempty"`

    // Start time
    StartTime *metav1.Time `json:"startTime,omitempty"`

    // Completion time
    CompletionTime *metav1.Time `json:"completionTime,omitempty"`

    // Last reconcile time
    LastReconcileTime *metav1.Time `json:"lastReconcileTime,omitempty"`

    // Failure reason if Phase=Failed
    FailureReason string `json:"failureReason,omitempty"`

    // Failure message with details
    FailureMessage string `json:"failureMessage,omitempty"`
}

type JobPhase string

const (
    JobPhasePending   JobPhase = "Pending"
    JobPhaseRunning   JobPhase = "Running"
    JobPhaseSucceeded JobPhase = "Succeeded"
    JobPhaseFailed    JobPhase = "Failed"
)

type JobCondition struct {
    Type               JobConditionType       `json:"type"`
    Status             v1.ConditionStatus     `json:"status"`
    LastUpdateTime     metav1.Time            `json:"lastUpdateTime,omitempty"`
    LastTransitionTime metav1.Time            `json:"lastTransitionTime,omitempty"`
    Reason             string                 `json:"reason,omitempty"`
    Message            string                 `json:"message,omitempty"`
}

type JobConditionType string

const (
    JobConditionCreated   JobConditionType = "Created"
    JobConditionRunning   JobConditionType = "Running"
    JobConditionSucceeded JobConditionType = "Succeeded"
    JobConditionFailed    JobConditionType = "Failed"
)

type ReplicaStatus struct {
    // Active replicas (running)
    Active int32 `json:"active,omitempty"`

    // Succeeded replicas
    Succeeded int32 `json:"succeeded,omitempty"`

    // Failed replicas
    Failed int32 `json:"failed,omitempty"`

    // Pod names for this replica type
    PodNames []string `json:"podNames,omitempty"`
}
```

**Validation Rules**:
- `MPIReplicaSpecs` MUST contain exactly one Launcher with replicas=1
- `MPIReplicaSpecs` MUST contain exactly one Worker with replicas>=1
- `slotsPerWorker` MUST be positive integer if specified
- `mpiImplementation` MUST be one of: "OpenMPI", "IntelMPI", "MPICH" (empty defaults to OpenMPI)
- Launcher `RestartPolicy` SHOULD be Never or OnFailure
- Worker `RestartPolicy` SHOULD be Never

**State Transitions**:
```
Created → Pending → Running → Succeeded
                   ↓
                 Failed
```

**Relationships**:
- MPIJob owns Launcher Pod (1:1)
- MPIJob owns Worker Pods (1:N)
- MPIJob owns SSH Secret (1:1)
- MPIJob owns PodGroup for gang scheduling (1:1)
- MPIJob optionally references ClusterTrainingRuntime (N:1)

---

### 2. TrainJob (Existing - Extended for MPI)

**API Version**: `trainer.kubeflow.org/v1alpha1`
**Kind**: `TrainJob`
**Scope**: Namespaced

**Purpose**: Unified abstraction for all training frameworks including MPI.

**MPI-Specific Extension**:

```go
type TrainJobSpec struct {
    // ... existing fields ...

    // Framework-specific configuration
    Framework Framework `json:"framework"`
}

type Framework struct {
    // Framework name: "pytorch", "tensorflow", "mpi"
    Name string `json:"name"`

    // MPI-specific config (populated when Name="mpi")
    MPIConfig *MPIConfig `json:"mpiConfig,omitempty"`
}

type MPIConfig struct {
    SlotsPerWorker        *int32  `json:"slotsPerWorker,omitempty"`
    MPIImplementation     string  `json:"mpiImplementation,omitempty"`
    MPICommunicationTimeout *int32 `json:"mpiCommunicationTimeout,omitempty"`
}
```

**Validation Rules**:
- When `Framework.Name="mpi"`, `MPIConfig` MUST be provided
- TrainJob controller creates corresponding MPIJob resource
- TrainJob status reflects MPIJob status

---

### 3. ClusterTrainingRuntime (Existing - Extended for MPI)

**API Version**: `trainer.kubeflow.org/v1alpha1`
**Kind**: `ClusterTrainingRuntime`
**Scope**: Cluster

**Purpose**: Cluster-wide runtime configuration template for MPI jobs.

**MPI Runtime Example**:

```yaml
apiVersion: trainer.kubeflow.org/v1alpha1
kind: ClusterTrainingRuntime
metadata:
  name: mpi-horovod-gpu
spec:
  framework: mpi

  # Default MPI settings
  mpiSettings:
    implementation: OpenMPI
    slotsPerWorker: 2
    communicationTimeout: 300

  # Security context
  securityContext:
    runAsUser: 1000
    runAsNonRoot: true
    allowPrivilegeEscalation: false
    capabilities:
      drop: ["ALL"]

  # Resource defaults
  resources:
    limits:
      cpu: "16"
      memory: "64Gi"
      nvidia.com/gpu: "2"
    requests:
      cpu: "8"
      memory: "32Gi"
      nvidia.com/gpu: "2"

  # Node affinity for GPU nodes
  tolerations:
    - key: gpu-workload
      operator: Equal
      value: "true"
      effect: NoSchedule

  # Environment variables
  env:
    - name: NCCL_DEBUG
      value: INFO
    - name: HOROVOD_TIMELINE
      value: /tmp/horovod_timeline.json
```

**Fields Added for MPI**:
- `mpiSettings.implementation`: string
- `mpiSettings.slotsPerWorker`: int32
- `mpiSettings.communicationTimeout`: int32

---

### 4. Launcher Pod (Kubernetes Pod - Managed)

**Purpose**: Orchestrates MPI training by running `mpirun` to coordinate worker pods.

**Key Attributes**:
- **Name**: `{mpijob-name}-launcher`
- **Labels**:
  - `trainer.kubeflow.org/job-name: {mpijob-name}`
  - `trainer.kubeflow.org/replica-type: launcher`
  - `trainer.kubeflow.org/framework: mpi`
- **Annotations**:
  - `scheduler-plugins.kubernetes.io/pod-group: {mpijob-name}-podgroup`
- **Owner Reference**: MPIJob (for garbage collection)

**Container Spec**:
```yaml
command: ["/bin/sh", "-c"]
args:
  - |
    # Wait for workers to be ready
    /scripts/wait-for-workers.sh

    # Generate hostfile
    /scripts/generate-hostfile.sh > /etc/mpi/hostfile

    # Run MPI job
    mpirun \
      --allow-run-as-root \
      -np {{ .TotalSlots }} \
      -hostfile /etc/mpi/hostfile \
      --mca btl_tcp_if_exclude lo,docker0 \
      {{ .Command }}
volumeMounts:
  - name: ssh-key
    mountPath: /root/.ssh
    readOnly: true
  - name: hostfile
    mountPath: /etc/mpi
volumes:
  - name: ssh-key
    secret:
      secretName: {mpijob-name}-ssh
      defaultMode: 0600
  - name: hostfile
    emptyDir: {}
```

**Environment Variables**:
- `MPI_IMPLEMENTATION`: OpenMPI | IntelMPI | MPICH
- `MPI_TIMEOUT`: Communication timeout in seconds
- `WORKER_COUNT`: Number of worker replicas
- `SLOTS_PER_WORKER`: Slots per worker

---

### 5. Worker Pod (Kubernetes Pod - Managed)

**Purpose**: Executes training workload under MPI launcher coordination.

**Key Attributes**:
- **Name**: `{mpijob-name}-worker-{index}` (index 0 to N-1)
- **Labels**:
  - `trainer.kubeflow.org/job-name: {mpijob-name}`
  - `trainer.kubeflow.org/replica-type: worker`
  - `trainer.kubeflow.org/replica-index: {index}`
  - `trainer.kubeflow.org/framework: mpi`
- **Annotations**:
  - `scheduler-plugins.kubernetes.io/pod-group: {mpijob-name}-podgroup`
- **Owner Reference**: MPIJob

**Container Spec**:
```yaml
command: ["/usr/sbin/sshd", "-D", "-e"]
ports:
  - containerPort: 22
    name: ssh
    protocol: TCP
volumeMounts:
  - name: ssh-key
    mountPath: /root/.ssh
    readOnly: true
volumes:
  - name: ssh-key
    secret:
      secretName: {mpijob-name}-ssh
      defaultMode: 0600
```

**Readiness Probe**:
```yaml
readinessProbe:
  tcpSocket:
    port: 22
  initialDelaySeconds: 5
  periodSeconds: 2
```

---

### 6. SSH Secret (Kubernetes Secret - Managed)

**Purpose**: Store per-job SSH key pair for launcher-worker communication.

**Key Attributes**:
- **Name**: `{mpijob-name}-ssh`
- **Type**: `Opaque`
- **Owner Reference**: MPIJob (auto-deleted with job)

**Data Fields**:
```yaml
data:
  id_rsa: <base64-encoded private key>
  id_rsa.pub: <base64-encoded public key>
  authorized_keys: <base64-encoded public key>
  config: <base64-encoded SSH config>
```

**SSH Config Content**:
```
Host *
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null
  LogLevel ERROR
```

---

### 7. PodGroup (Custom Resource - gang-scheduling.scheduling.x-k8s.io/v1alpha1)

**Purpose**: Coordinate gang scheduling for launcher + all workers.

**Key Attributes**:
- **Name**: `{mpijob-name}-podgroup`
- **Spec**:
  - `minMember`: 1 (launcher) + N (workers)
  - `scheduleTimeoutSeconds`: 300 (5 minutes)
- **Owner Reference**: MPIJob

**Example**:
```yaml
apiVersion: gang-scheduling.scheduling.x-k8s.io/v1alpha1
kind: PodGroup
metadata:
  name: horovod-training-podgroup
  namespace: data-science
spec:
  minMember: 5  # 1 launcher + 4 workers
  scheduleTimeoutSeconds: 300
```

---

## Data Flow

### Job Creation Flow

1. User creates MPIJob via Dashboard/CLI/SDK
2. Admission webhook validates:
   - Resource quota availability
   - Spec correctness (launcher replicas=1, worker replicas>=1)
   - Runtime reference validity
3. MPIJob controller reconciles:
   - Create SSH Secret with generated key pair
   - Create PodGroup with minMember = 1 + workerCount
   - Create Launcher Pod with PodGroup annotation
   - Create Worker Pods (0 to N-1) with PodGroup annotations
4. Scheduler schedules all pods atomically (gang scheduling)
5. Launcher waits for workers to become Ready
6. Launcher generates hostfile and executes mpirun
7. Workers receive SSH connections from launcher and execute training

### Job Status Updates

1. Controller watches Launcher + Worker Pods
2. On Pod phase change:
   - Update `MPIJobStatus.ReplicaStatuses`
   - Update `MPIJobStatus.Phase` based on aggregate state
   - Add `JobCondition` with timestamp and reason
3. On any Pod failure:
   - Set `Phase=Failed`
   - Capture `FailureReason` (e.g., "Worker-2 OOMKilled")
   - Terminate remaining pods
4. On Launcher success (exit code 0):
   - Set `Phase=Succeeded`
   - Set `CompletionTime`
5. Dashboard polls MPIJob status every 5 seconds
6. SDK `wait_for_completion()` watches MPIJob until terminal phase

### Job Deletion Flow

1. User deletes MPIJob
2. Controller receives deletion event
3. Kubernetes cascades deletion to owned resources:
   - Launcher Pod
   - Worker Pods (all)
   - SSH Secret
   - PodGroup
4. Pods terminate within grace period (30 seconds default)
5. MPIJob removed from etcd

---

## Indexing and Queries

**Controller Watches**:
- Watch MPIJob resources
- Watch Pods with label `trainer.kubeflow.org/framework=mpi`
- Watch PodGroups owned by MPIJobs

**Dashboard Queries**:
- List MPIJobs in namespace: `GET /apis/trainer.kubeflow.org/v2beta1/namespaces/{ns}/mpijobs`
- Get MPIJob details: `GET /apis/trainer.kubeflow.org/v2beta1/namespaces/{ns}/mpijobs/{name}`
- Get Pod logs: `GET /api/v1/namespaces/{ns}/pods/{pod-name}/log`

**SDK Queries**:
- `list_mpijobs(namespace)` - List all MPIJobs
- `get_mpijob(name, namespace)` - Get specific MPIJob with status
- `get_mpijob_logs(name, namespace, pod_type, replica_index)` - Stream logs

---

## Migration Considerations

**From MPI Operator V1**:
- V1 uses `kubeflow.org/v2beta1` API group
- V2 uses `trainer.kubeflow.org/v2beta1` API group
- Field mappings are 1:1 for most specs
- No automated migration - users submit new MPIJobs

**Backwards Compatibility**:
- Support both API groups during transition period (future enhancement)
- V1 and V2 controllers can coexist in same cluster
- Different CRD names prevent conflicts

---

## Storage and Persistence

**Training Data**:
- Users mount PersistentVolumeClaims to worker pods
- Access mode: ReadWriteMany (shared across workers)
- Mounted at user-specified path (e.g., `/data`, `/datasets`)

**Checkpoints**:
- Workers write to shared PVC
- Typical pattern: `/checkpoints/{epoch}`
- Launcher does not write checkpoints (workers handle it)

**Logs**:
- Pod logs stored by Kubernetes (default retention)
- Users can configure external log aggregation (Fluentd, Loki)
- Launcher logs contain mpirun output
- Worker logs contain training script output

---

## Validation Examples

### Valid MPIJob
```yaml
apiVersion: trainer.kubeflow.org/v2beta1
kind: MPIJob
metadata:
  name: horovod-mnist
  namespace: data-science
spec:
  slotsPerWorker: 2
  mpiImplementation: OpenMPI
  mpiReplicaSpecs:
    Launcher:
      replicas: 1
      template:
        spec:
          containers:
          - name: mpi-launcher
            image: nvcr.io/nvidia/tensorflow:24.01-tf2-py3
            command: ["python", "train.py"]
    Worker:
      replicas: 4
      template:
        spec:
          containers:
          - name: mpi-worker
            image: nvcr.io/nvidia/tensorflow:24.01-tf2-py3
            resources:
              limits:
                nvidia.com/gpu: 1
  runPolicy:
    cleanPodPolicy: None
    ttlSecondsAfterFinished: 3600
```

### Invalid MPIJob Examples

**Missing Launcher**:
```yaml
spec:
  mpiReplicaSpecs:
    Worker:
      replicas: 4
# ERROR: Must have exactly 1 Launcher replica spec
```

**Multiple Launchers**:
```yaml
spec:
  mpiReplicaSpecs:
    Launcher:
      replicas: 2  # ERROR: Launcher replicas must be 1
    Worker:
      replicas: 4
```

**Invalid MPI Implementation**:
```yaml
spec:
  mpiImplementation: CustomMPI  # ERROR: Must be OpenMPI, IntelMPI, or MPICH
```
