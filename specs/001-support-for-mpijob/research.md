# Research: MPIJob v2 Support in OpenShift AI

**Feature**: 001-support-for-mpijob
**Date**: 2025-10-13
**Status**: Complete

## Overview

This document captures research findings for implementing MPIJob v2 support in OpenShift AI using KubeFlow Trainer v2. The research focuses on MPI distributed training patterns, gang scheduling requirements, security constraints, and integration with existing Trainer V2 infrastructure.

## Technical Decisions

### 1. MPIJob CRD Version and API Compatibility

**Decision**: Use MPIJob v2beta1 API compatible with KubeFlow MPI Operator patterns

**Rationale**:
- KubeFlow Trainer V2 already has MPI plugin infrastructure (`pkg/runtime/framework/plugins/mpi/`)
- v2beta1 provides mature API surface for launcher/worker patterns
- Backwards compatibility with existing MPI Operator users migrating to Trainer V2
- OpenShift AI customers expect alignment with upstream KubeFlow APIs

**Alternatives Considered**:
- Custom MPIJob v1 API: Rejected - would fragment ecosystem and complicate migrations
- v1alpha1 API: Rejected - insufficient maturity for enterprise GA requirements
- Direct TrainJob-only approach: Rejected - loses MPI-specific semantics and tooling compatibility

**Key API Fields Required**:
```yaml
apiVersion: trainer.kubeflow.org/v2beta1
kind: MPIJob
spec:
  mpiReplicaSpecs:
    Launcher:
      replicas: 1
      template: # Pod template
    Worker:
      replicas: N
      template: # Pod template
  slotsPerWorker: int
  mpiImplementation: enum(OpenMPI, IntelMPI, MPICH)
  runPolicy:
    cleanPodPolicy: enum
    ttlSecondsAfterFinished: int
```

### 2. Gang Scheduling Implementation

**Decision**: Use OpenShift scheduler plugins with coscheduling

**Rationale** (from spec clarification):
- Native integration with OpenShift scheduler
- No additional scheduler deployment required
- Leverages `sigs.k8s.io/scheduler-plugins` v0.30.6 already in dependencies
- PodGroup-based gang scheduling ensures all-or-nothing pod scheduling

**Implementation Approach**:
- Create PodGroup resource for each MPIJob with launcher + workers
- Set `minMember` = 1 (launcher) + N (workers)
- Controller sets `scheduler-plugins.kubernetes.io/pod-group` annotation
- OpenShift scheduler enforces atomic scheduling

**Alternatives Considered**:
- Volcano scheduler: Rejected - requires separate operator deployment
- Kueue: Rejected - adds complexity for job queueing not needed for MVP
- Manual scheduling coordination: Rejected - race conditions and complexity

### 3. MPI Implementation Support

**Decision**: Support OpenMPI (default), Intel MPI, and MPICH via container image selection

**Rationale**:
- Most Horovod users expect OpenMPI
- Intel MPI provides performance benefits on Intel hardware
- MPICH required for some HPC workload migrations
- Implementation choice driven by container image, not operator logic

**Container Requirements**:
- MPI binaries (`mpirun`, workers) in PATH
- SSH server for launcher connectivity (or alternative using Kubernetes exec)
- Compatible with restricted SCCs (runAsUser 1000+, no privilege escalation)

**Alternatives Considered**:
- Single MPI implementation only: Rejected - limits enterprise adoption
- Operator-managed MPI installation: Rejected - violates container immutability

### 4. SSH Key Distribution and Security

**Decision**: Use Kubernetes Secrets with per-job SSH key pairs, mounted as volumes

**Rationale**:
- Standard MPI pattern compatible with existing tools
- Secrets rotation per job for security isolation
- Compatible with restricted Security Context Constraints
- No privileged access required

**Implementation**:
- Controller generates SSH key pair on MPIJob creation
- Store in Secret with job ownership (garbage collected with job)
- Mount secret to `/root/.ssh` (or `/home/mpiuser/.ssh` for nonroot)
- Configure SSH `StrictHostKeyChecking no` for job-internal communication

**Security Considerations**:
- Keys never leave namespace
- Keys deleted with job (via owner reference)
- No persistent SSH access to workers
- Network policies enforce intra-job communication only

**Alternatives Considered**:
- PMIx/PMI2 wire protocol: Rejected - requires custom MPI builds, low adoption
- Kubernetes exec API for coordination: Rejected - performance overhead for tight MPI loops
- Persistent SSH keys: Rejected - security violation for multi-tenancy

### 5. Launcher Pod Coordination Pattern

**Decision**: Single launcher pod orchestrates N worker pods using mpirun

**Rationale**:
- Standard MPI operational model familiar to users
- Launcher pod stays in Running state while coordinating workers
- Clear failure semantics (launcher crash = job failure)
- Logs centralized at launcher for debugging

**Launcher Responsibilities**:
- Wait for all worker pods to become ready
- Generate hostfile with worker pod DNS names
- Execute `mpirun -np <slots> -hostfile /etc/mpi/hostfile <command>`
- Report exit code as job success/failure

**Worker Responsibilities**:
- Run SSH daemon to accept launcher connections
- Execute training workload under mpirun orchestration
- Report status to launcher via MPI communication

**Alternatives Considered**:
- Leaderless all-reduce: Rejected - not compatible with most Horovod usage
- Multiple launcher replicas: Rejected - MPI requires single coordinator
- Workers as Jobs instead of Pods: Rejected - gang scheduling complexity

### 6. Resource Quota and Admission Control

**Decision**: Pre-flight validation of resource quota before pod creation

**Rationale**:
- Fail fast on quota violations (FR-025 requirement)
- Avoid partial pod creation and cleanup complexity
- Clear user feedback before resource allocation

**Implementation**:
- Admission webhook validates total requested resources
- Query namespace ResourceQuota to check available capacity
- Reject MPIJob creation with detailed error if quota insufficient
- Validation covers CPU, memory, GPU, and ephemeral storage

**Error Message Format**:
```
Error: Resource quota exceeded
Requested: 8 GPUs, 128 CPU cores, 512Gi memory
Available: 4 GPUs, 96 CPU cores, 384Gi memory
```

**Alternatives Considered**:
- Let scheduler handle quota: Rejected - leads to confusing pending state
- Partial scheduling with backoff: Rejected - violates gang scheduling semantics

### 7. Failure Handling and Restart Policy

**Decision**: Fail-fast - any worker or launcher failure terminates entire job

**Rationale** (from spec clarification):
- MPI collective operations require all workers
- One worker failure invalidates distributed training state
- Clear failure semantics easier to reason about than retry logic
- Matches user expectations from traditional HPC MPI jobs

**Implementation**:
- RestartPolicy: Never for launcher and workers
- Controller watches for any pod failure
- On failure: set job status to Failed, terminate remaining pods
- Capture failed pod name and reason in job status

**Alternatives Considered**:
- Retry individual workers: Rejected - MPI checkpointing not universal
- Automatic job restart: Rejected - user should control retry with new submission
- Continue with reduced worker count: Rejected - breaks MPI all-reduce semantics

### 8. Monitoring and Observability

**Decision**: Integrate with OpenShift monitoring stack (Prometheus + Grafana)

**Rationale**:
- Reuse existing cluster monitoring infrastructure
- No additional deployment required for users
- Standard metrics format compatible with alerting

**Metrics to Export**:
- `mpijob_created_total` - counter of MPIJob creations
- `mpijob_succeeded_total` - counter of successful completions
- `mpijob_failed_total` - counter with failure_reason label
- `mpijob_duration_seconds` - histogram of job runtime
- `mpijob_workers_count` - gauge of worker replicas per job
- `mpijob_pod_startup_seconds` - histogram for pod startup time

**Dashboard Integration**:
- Fetch job status via Kubernetes API (existing pattern)
- Display launcher + worker pod statuses in UI table
- Real-time log streaming from any pod (launcher or worker)
- Event timeline showing pod transitions

**Alternatives Considered**:
- Custom monitoring solution: Rejected - operational overhead
- Logs-only observability: Rejected - insufficient for SLA monitoring

### 9. Python SDK Interface Design

**Decision**: Extend existing KubeflowTrainerClient with MPIJob methods

**Rationale**:
- Consistent with PyTorchJob and TFJob SDK patterns
- Pythonic interface for data scientists
- Leverages existing authentication and cluster connection logic

**Key SDK Methods**:
```python
from kubeflow_trainer import KubeflowTrainerClient

client = KubeflowTrainerClient()

# Create MPIJob
job = client.create_mpijob(
    name="horovod-training",
    namespace="data-science",
    num_workers=4,
    slots_per_worker=2,
    launcher_resources={"cpu": "2", "memory": "4Gi"},
    worker_resources={"cpu": "8", "memory": "32Gi", "nvidia.com/gpu": "1"},
    image="nvcr.io/nvidia/tensorflow:24.01-tf2-py3",
    command=["python", "train.py"]
)

# Wait for completion
client.wait_for_job_completion(name="horovod-training", namespace="data-science", timeout=3600)

# Get status
status = client.get_job_status(name="horovod-training", namespace="data-science")

# Get logs
logs = client.get_job_logs(name="horovod-training", namespace="data-science", pod_type="launcher")
```

**Alternatives Considered**:
- Separate MPIJob client: Rejected - fragments user experience
- Raw Kubernetes client exposure: Rejected - too low-level for data scientists

### 10. CLI Commands and Syntax

**Decision**: Extend `trainer` CLI with `mpijob` subcommands matching `pytorchjob` patterns

**Rationale**:
- Consistent command structure across job types
- Familiar to existing Trainer V2 users
- Follows Kubernetes kubectl conventions

**Command Structure**:
```bash
trainer create mpijob --name horovod-training \
  --workers 4 \
  --slots-per-worker 2 \
  --image nvcr.io/nvidia/tensorflow:24.01-tf2-py3 \
  --command "python train.py"

trainer get mpijob horovod-training
trainer describe mpijob horovod-training
trainer logs mpijob horovod-training --pod launcher
trainer logs mpijob horovod-training --pod worker-0
trainer delete mpijob horovod-training
```

**Alternatives Considered**:
- Separate `mpijob` CLI binary: Rejected - installation complexity
- Generic `trainer create job --type mpi`: Rejected - verbose and error-prone

## Integration Points

### Dashboard UI Integration

**Requirements**:
- Add "MPI" to framework selector dropdown in job creation form
- Display launcher + worker pods in job detail view (table with pod name, status, age, restarts)
- Enable log viewer for any pod (launcher or workers)
- Show MPI-specific fields (slots per worker, MPI implementation)

**Implementation Notes**:
- Backend API already supports TrainJob listing/filtering
- Add MPIJob-specific status rendering in frontend
- Reuse existing log streaming WebSocket implementation

### ClusterTrainingRuntime Integration

**Pattern**:
```yaml
apiVersion: trainer.kubeflow.org/v1alpha1
kind: ClusterTrainingRuntime
metadata:
  name: mpi-horovod-production
spec:
  framework: mpi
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
```

Users reference runtime in MPIJob:
```yaml
spec:
  runtimeRef:
    name: mpi-horovod-production
```

### RBAC Configuration

**Roles Required**:
- `mpijob-creator`: create/delete MPIJobs in namespace
- `mpijob-viewer`: get/list/watch MPIJobs in namespace
- `mpijob-executor`: create + view + get logs

**ClusterRole for Operator**:
- Full CRUD on MPIJob, PodGroup
- Create/delete/watch Pods, Services, Secrets in namespaces with MPIJobs
- Update MPIJob status subresource

## Performance Considerations

### Pod Startup Time Optimization

**Target**: <90 seconds from job creation to all pods running

**Strategies**:
1. Pre-pull container images to nodes with GPU (ImagePullPolicy: IfNotPresent)
2. Use ephemeral SSH key generation (avoid external CA)
3. Parallel pod creation (launcher + all workers simultaneously)
4. Fast readiness probe (SSH port check)

### Gang Scheduling Latency

**Risk**: All pods must be schedulable simultaneously

**Mitigations**:
- Resource quota pre-validation (admission webhook)
- Clear error messages on insufficient cluster capacity
- PodGroup minAvailable timeout configuration (default 5 minutes)

### MPI Communication Timeout

**Default**: 300 seconds (from spec clarification)

**Configurable via**:
```yaml
spec:
  runPolicy:
    mpiCommunicationTimeout: 600  # seconds
```

**Implementation**: Launcher pod sets `MPI_TIMEOUT` environment variable

## Testing Strategy

### Unit Tests (Ginkgo)
- Controller reconciliation logic
- Status update transitions
- Resource quota validation webhook
- SSH key generation and secret creation

### Integration Tests
- Full MPIJob lifecycle (create → running → completed)
- Failure scenarios (worker crash, OOMKill, image pull failure)
- Gang scheduling with insufficient resources
- Log retrieval from launcher and workers

### E2E Tests
- Real MPI training workload (Horovod MNIST example)
- Multi-GPU training across nodes
- ClusterTrainingRuntime inheritance
- Dashboard UI workflows (manual validation)

### Performance Tests
- Pod startup latency measurement
- Scheduler throughput with multiple concurrent MPIJobs
- Scale testing up to 64 workers

## Migration Path from MPI Operator V1

**Not in scope for MVP** (from spec), but document strategy:

1. Users continue using MPI Operator V1 during transition
2. New MPIJobs use Trainer V2 APIs
3. No automated migration of running V1 jobs
4. Documentation provides comparison and porting guide

## Dependencies and Prerequisites

**Hard Prerequisites**:
- KubeFlow Trainer V2 >= v2.1.0 installed
- OpenShift scheduler plugins configured with coscheduling enabled
- Namespace with appropriate ResourceQuota and LimitRange

**Optional**:
- ClusterTrainingRuntime definitions for organizational defaults
- Pre-pulled MPI container images for fast startup

## Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| SSH key distribution security concerns | High | Per-job keys, namespace isolation, automatic cleanup |
| Gang scheduling deadlock with quota | Medium | Pre-flight quota validation, clear error messages |
| Pod startup timeout exceeding 90s | Medium | Image pre-pulling, fast readiness checks, monitoring |
| MPI implementation incompatibility | Low | Document supported images, provide validation tool |
| Network policy blocking worker communication | Medium | Example network policies in docs, validation tests |

## References

- [KubeFlow MPI Operator V1 Architecture](https://github.com/kubeflow/mpi-operator)
- [Horovod Kubernetes Guide](https://horovod.readthedocs.io/en/stable/kubernetes.html)
- [OpenShift Scheduler Plugins](https://docs.openshift.com/container-platform/latest/nodes/scheduling/nodes-scheduler-plugins.html)
- [Trainer V2 Runtime Framework](https://www.kubeflow.org/docs/components/trainer/)

## Open Questions

None remaining - all clarifications addressed in spec.md Session 2025-10-13.
