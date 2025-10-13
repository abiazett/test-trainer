# Python SDK API Contract

**Feature**: 001-support-for-mpijob
**Date**: 2025-10-13

## Overview

This document defines the Python SDK interface for MPIJob operations in OpenShift AI. The SDK extends the existing `KubeflowTrainerClient` class with MPI-specific methods.

## Class: KubeflowTrainerClient

### Method: create_mpijob

**Purpose**: Create a new MPIJob in the specified namespace.

**Signature**:
```python
def create_mpijob(
    self,
    name: str,
    namespace: str,
    num_workers: int,
    image: str,
    command: List[str],
    args: Optional[List[str]] = None,
    slots_per_worker: Optional[int] = None,
    mpi_implementation: str = "OpenMPI",
    launcher_resources: Optional[Dict[str, str]] = None,
    worker_resources: Optional[Dict[str, str]] = None,
    runtime_ref: Optional[str] = None,
    env: Optional[List[Dict[str, str]]] = None,
    volumes: Optional[List[Any]] = None,
    volume_mounts: Optional[List[Any]] = None,
    ttl_seconds_after_finished: Optional[int] = None,
    mpi_communication_timeout: int = 300,
    active_deadline_seconds: Optional[int] = None,
    labels: Optional[Dict[str, str]] = None,
    annotations: Optional[Dict[str, str]] = None,
) -> MPIJob:
    """
    Create an MPIJob for distributed MPI training.

    Args:
        name: Job name (must be DNS-1123 compliant)
        namespace: Kubernetes namespace
        num_workers: Number of worker replicas (minimum 1)
        image: Container image for launcher and workers
        command: Command to execute (list of strings)
        args: Optional command arguments
        slots_per_worker: Slots per worker (default: GPU count or 1)
        mpi_implementation: MPI implementation (OpenMPI, IntelMPI, MPICH)
        launcher_resources: Resource requests/limits for launcher
                           Format: {"cpu": "2", "memory": "4Gi"}
        worker_resources: Resource requests/limits for workers
                         Format: {"cpu": "8", "memory": "32Gi", "nvidia.com/gpu": "1"}
        runtime_ref: Name of ClusterTrainingRuntime to use
        env: Environment variables (list of {"name": "KEY", "value": "val"})
        volumes: Kubernetes volume definitions
        volume_mounts: Kubernetes volume mount definitions
        ttl_seconds_after_finished: Cleanup TTL after job completes
        mpi_communication_timeout: MPI timeout in seconds (default 300)
        active_deadline_seconds: Maximum job runtime in seconds
        labels: Additional labels for the MPIJob
        annotations: Additional annotations for the MPIJob

    Returns:
        MPIJob: Created MPIJob object with status

    Raises:
        ValueError: If parameters are invalid (e.g., num_workers < 1)
        ApiException: If creation fails (quota exceeded, auth failure, etc.)
        ResourceQuotaExceeded: If namespace quota is insufficient

    Example:
        >>> client = KubeflowTrainerClient()
        >>> job = client.create_mpijob(
        ...     name="horovod-training",
        ...     namespace="data-science",
        ...     num_workers=4,
        ...     slots_per_worker=2,
        ...     image="nvcr.io/nvidia/tensorflow:24.01-tf2-py3",
        ...     command=["python", "train.py"],
        ...     worker_resources={
        ...         "cpu": "8",
        ...         "memory": "32Gi",
        ...         "nvidia.com/gpu": "1"
        ...     }
        ... )
    """
```

**Request Validation**:
- `name` must match `^[a-z0-9]([-a-z0-9]*[a-z0-9])?$`
- `num_workers >= 1`
- `mpi_implementation` in ["OpenMPI", "IntelMPI", "MPICH"]
- `slots_per_worker > 0` if provided
- Resource values must be valid Kubernetes quantities

**Error Responses**:
- `400 Bad Request`: Invalid parameters
- `403 Forbidden`: Quota exceeded or insufficient permissions
- `409 Conflict`: Job with same name already exists

---

### Method: get_mpijob

**Purpose**: Retrieve MPIJob details and current status.

**Signature**:
```python
def get_mpijob(
    self,
    name: str,
    namespace: str,
) -> MPIJob:
    """
    Get MPIJob details including current status.

    Args:
        name: MPIJob name
        namespace: Kubernetes namespace

    Returns:
        MPIJob: Job object with current status

    Raises:
        ApiException: If job not found or access denied

    Example:
        >>> job = client.get_mpijob(
        ...     name="horovod-training",
        ...     namespace="data-science"
        ... )
        >>> print(job.status.phase)  # Pending, Running, Succeeded, Failed
    """
```

**Response Fields**:
- `metadata.name`: Job name
- `metadata.namespace`: Namespace
- `metadata.creationTimestamp`: Creation time
- `spec`: Job specification (as provided at creation)
- `status.phase`: Current phase (Pending, Running, Succeeded, Failed)
- `status.startTime`: Job start time
- `status.completionTime`: Job completion time (if finished)
- `status.replicaStatuses`: Launcher and worker pod statuses
- `status.failureReason`: Failure reason if Phase=Failed
- `status.failureMessage`: Detailed failure message

---

### Method: list_mpijobs

**Purpose**: List all MPIJobs in a namespace.

**Signature**:
```python
def list_mpijobs(
    self,
    namespace: str,
    label_selector: Optional[str] = None,
    field_selector: Optional[str] = None,
) -> List[MPIJob]:
    """
    List MPIJobs in namespace, optionally filtered.

    Args:
        namespace: Kubernetes namespace
        label_selector: Label filter (e.g., "app=myapp")
        field_selector: Field filter (e.g., "status.phase=Running")

    Returns:
        List[MPIJob]: List of MPIJob objects

    Example:
        >>> jobs = client.list_mpijobs(namespace="data-science")
        >>> running_jobs = [j for j in jobs if j.status.phase == "Running"]
    """
```

---

### Method: delete_mpijob

**Purpose**: Delete an MPIJob and clean up associated resources.

**Signature**:
```python
def delete_mpijob(
    self,
    name: str,
    namespace: str,
    grace_period_seconds: int = 30,
) -> None:
    """
    Delete MPIJob and terminate all pods.

    Args:
        name: MPIJob name
        namespace: Kubernetes namespace
        grace_period_seconds: Pod termination grace period (default 30)

    Raises:
        ApiException: If job not found or deletion fails

    Example:
        >>> client.delete_mpijob(
        ...     name="horovod-training",
        ...     namespace="data-science"
        ... )
    """
```

**Behavior**:
- Deletes MPIJob resource
- Cascades deletion to launcher pod, worker pods, SSH secret, PodGroup
- Pods terminate within grace period
- Returns immediately (deletion is asynchronous)

---

### Method: wait_for_mpijob_completion

**Purpose**: Block until MPIJob reaches terminal state (Succeeded or Failed).

**Signature**:
```python
def wait_for_mpijob_completion(
    self,
    name: str,
    namespace: str,
    timeout: Optional[int] = None,
    polling_interval: int = 5,
) -> MPIJob:
    """
    Wait for MPIJob to complete (succeed or fail).

    Args:
        name: MPIJob name
        namespace: Kubernetes namespace
        timeout: Maximum wait time in seconds (None = wait indefinitely)
        polling_interval: Status check interval in seconds (default 5)

    Returns:
        MPIJob: Final job state

    Raises:
        TimeoutError: If timeout exceeded before completion
        ApiException: If job not found

    Example:
        >>> job = client.create_mpijob(...)
        >>> final_job = client.wait_for_mpijob_completion(
        ...     name="horovod-training",
        ...     namespace="data-science",
        ...     timeout=3600  # 1 hour
        ... )
        >>> if final_job.status.phase == "Succeeded":
        ...     print("Training succeeded!")
        >>> else:
        ...     print(f"Training failed: {final_job.status.failureReason}")
    """
```

**Behavior**:
- Polls job status every `polling_interval` seconds
- Returns when `status.phase` in ["Succeeded", "Failed"]
- Raises `TimeoutError` if timeout exceeded
- Uses Kubernetes watch API for efficiency

---

### Method: get_mpijob_logs

**Purpose**: Retrieve logs from launcher or worker pods.

**Signature**:
```python
def get_mpijob_logs(
    self,
    name: str,
    namespace: str,
    pod_type: str = "launcher",
    replica_index: int = 0,
    follow: bool = False,
    tail_lines: Optional[int] = None,
) -> Union[str, Iterator[str]]:
    """
    Get logs from MPIJob pods.

    Args:
        name: MPIJob name
        namespace: Kubernetes namespace
        pod_type: Pod type ("launcher" or "worker")
        replica_index: Worker replica index (0-based, ignored for launcher)
        follow: Stream logs in real-time (returns iterator)
        tail_lines: Return only last N lines

    Returns:
        str: Complete logs if follow=False
        Iterator[str]: Log stream if follow=True

    Raises:
        ApiException: If job or pod not found

    Example:
        >>> # Get all launcher logs
        >>> logs = client.get_mpijob_logs(
        ...     name="horovod-training",
        ...     namespace="data-science",
        ...     pod_type="launcher"
        ... )
        >>> print(logs)

        >>> # Stream worker-0 logs
        >>> for line in client.get_mpijob_logs(
        ...     name="horovod-training",
        ...     namespace="data-science",
        ...     pod_type="worker",
        ...     replica_index=0,
        ...     follow=True
        ... ):
        ...     print(line, end="")
    """
```

---

## Data Classes

### MPIJob

**Purpose**: Python representation of MPIJob Kubernetes resource.

**Definition**:
```python
from dataclasses import dataclass
from typing import Optional, Dict, List
from datetime import datetime

@dataclass
class MPIJobSpec:
    slots_per_worker: Optional[int]
    mpi_implementation: str
    mpi_replica_specs: Dict[str, 'ReplicaSpec']
    runtime_ref: Optional['RuntimeRef']
    run_policy: Optional['RunPolicy']

@dataclass
class ReplicaSpec:
    replicas: int
    template: Dict  # PodTemplateSpec
    restart_policy: str

@dataclass
class RuntimeRef:
    name: str
    kind: str = "ClusterTrainingRuntime"

@dataclass
class RunPolicy:
    clean_pod_policy: Optional[str]
    ttl_seconds_after_finished: Optional[int]
    mpi_communication_timeout: int = 300
    active_deadline_seconds: Optional[int]

@dataclass
class MPIJobStatus:
    phase: str  # Pending, Running, Succeeded, Failed
    conditions: List['JobCondition']
    replica_statuses: Dict[str, 'ReplicaStatus']
    start_time: Optional[datetime]
    completion_time: Optional[datetime]
    failure_reason: Optional[str]
    failure_message: Optional[str]

@dataclass
class JobCondition:
    type: str
    status: str
    last_update_time: datetime
    last_transition_time: datetime
    reason: str
    message: str

@dataclass
class ReplicaStatus:
    active: int
    succeeded: int
    failed: int
    pod_names: List[str]

@dataclass
class MPIJob:
    api_version: str = "trainer.kubeflow.org/v2beta1"
    kind: str = "MPIJob"
    metadata: Dict  # ObjectMeta
    spec: MPIJobSpec
    status: Optional[MPIJobStatus]
```

---

## Exception Classes

### ResourceQuotaExceeded

**Purpose**: Raised when namespace resource quota is insufficient for MPIJob.

**Definition**:
```python
class ResourceQuotaExceeded(Exception):
    def __init__(
        self,
        requested: Dict[str, str],
        available: Dict[str, str],
        message: str
    ):
        self.requested = requested
        self.available = available
        super().__init__(message)

# Example:
# raise ResourceQuotaExceeded(
#     requested={"cpu": "64", "memory": "256Gi", "nvidia.com/gpu": "8"},
#     available={"cpu": "32", "memory": "128Gi", "nvidia.com/gpu": "4"},
#     message="Insufficient GPU quota: requested 8, available 4"
# )
```

---

## CLI Command Contracts

### trainer create mpijob

**Synopsis**:
```bash
trainer create mpijob [NAME] [flags]
```

**Flags**:
- `--namespace, -n`: Namespace (default: current context namespace)
- `--workers`: Number of worker replicas (required)
- `--slots-per-worker`: Slots per worker (default: GPU count or 1)
- `--image`: Container image (required)
- `--command`: Command to execute (comma-separated)
- `--args`: Command arguments (comma-separated)
- `--mpi-implementation`: MPI implementation (default: OpenMPI)
- `--launcher-cpu`: Launcher CPU request
- `--launcher-memory`: Launcher memory request
- `--worker-cpu`: Worker CPU request
- `--worker-memory`: Worker memory request
- `--worker-gpu`: Worker GPU request
- `--runtime-ref`: ClusterTrainingRuntime name
- `--env`: Environment variables (KEY=VALUE, repeatable)
- `--timeout`: MPI communication timeout (default: 300)
- `--ttl`: TTL after finished (seconds)
- `--output, -o`: Output format (json, yaml, name)

**Exit Codes**:
- `0`: Success
- `1`: Invalid arguments
- `2`: API error (quota exceeded, auth failure, etc.)

**Example**:
```bash
trainer create mpijob horovod-training \
  --namespace data-science \
  --workers 4 \
  --slots-per-worker 2 \
  --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 \
  --command "python,train.py" \
  --worker-cpu 8 \
  --worker-memory 32Gi \
  --worker-gpu 1 \
  --env NCCL_DEBUG=INFO
```

---

### trainer get mpijob

**Synopsis**:
```bash
trainer get mpijob [NAME] [flags]
```

**Flags**:
- `--namespace, -n`: Namespace
- `--output, -o`: Output format (json, yaml, wide)

**Output (default)**:
```
NAME               PHASE     LAUNCHER   WORKERS   STARTED   DURATION
horovod-training   Running   1/1        4/4       2m ago    2m15s
```

**Output (wide)**:
```
NAME               PHASE     LAUNCHER   WORKERS   SLOTS   MPI        STARTED   DURATION
horovod-training   Running   1/1        4/4       8       OpenMPI    2m ago    2m15s
```

---

### trainer describe mpijob

**Synopsis**:
```bash
trainer describe mpijob [NAME] [flags]
```

**Flags**:
- `--namespace, -n`: Namespace

**Output Example**:
```
Name:         horovod-training
Namespace:    data-science
Phase:        Running
MPI Implementation: OpenMPI
Slots Per Worker:   2
Start Time:   2025-10-13 14:30:00 UTC
Duration:     2m15s

Launcher:
  Status:  Running
  Pod:     horovod-training-launcher
  Ready:   1/1

Workers:
  Status:  Running
  Pods:
    horovod-training-worker-0: Running (1/1)
    horovod-training-worker-1: Running (1/1)
    horovod-training-worker-2: Running (1/1)
    horovod-training-worker-3: Running (1/1)

Conditions:
  Type      Status  Reason               Message
  ----      ------  ------               -------
  Created   True    JobCreated           MPIJob created successfully
  Running   True    PodsRunning          All pods running

Events:
  Time                Message
  ----                -------
  2m15s ago           Created launcher pod
  2m10s ago           Created 4 worker pods
  2m5s ago            All pods scheduled
  2m ago              All pods running
```

---

### trainer logs mpijob

**Synopsis**:
```bash
trainer logs mpijob [NAME] [flags]
```

**Flags**:
- `--namespace, -n`: Namespace
- `--pod`: Pod type (launcher, worker-N)
- `--follow, -f`: Stream logs in real-time
- `--tail`: Show last N lines

**Example**:
```bash
# Get launcher logs
trainer logs mpijob horovod-training --pod launcher

# Stream worker-0 logs
trainer logs mpijob horovod-training --pod worker-0 --follow

# Last 100 lines of worker-1
trainer logs mpijob horovod-training --pod worker-1 --tail 100
```

---

### trainer delete mpijob

**Synopsis**:
```bash
trainer delete mpijob [NAME] [flags]
```

**Flags**:
- `--namespace, -n`: Namespace
- `--grace-period`: Pod termination grace period (default: 30)

**Output**:
```
mpijob.trainer.kubeflow.org "horovod-training" deleted
```
