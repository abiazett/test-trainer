# Feature Specification: MPIJob v2 Support in OpenShift AI

**Feature Branch**: `001-support-for-mpijob`
**Created**: 2025-10-13
**Status**: Draft
**Input**: User description: "Support for MPIJob v2 in OpenShift AI using KubeFlow Trainer v2"

## Execution Flow (main)
```
1. Parse user description from Input
   → Feature description provided: MPIJob v2 support with KubeFlow Trainer v2
2. Extract key concepts from description
   → Actors: Data Scientists, MLOps Engineers, Platform Administrators
   → Actions: Create, monitor, debug, manage MPI training jobs
   → Data: Training scripts, datasets, model checkpoints, job specifications
   → Constraints: OpenShift AI ecosystem, Trainer V2 framework, enterprise security
3. For each unclear aspect:
   → [NEEDS CLARIFICATION: Minimum Trainer V2 version required]
   → [NEEDS CLARIFICATION: MPI Operator deployment model - separate or embedded in OpenShift AI operator]
   → [NEEDS CLARIFICATION: Gang scheduling implementation choice]
4. Fill User Scenarios & Testing section
   → User flows identified from RFE document
5. Generate Functional Requirements
   → Each requirement mapped to testable acceptance criteria
6. Identify Key Entities (if data involved)
   → Entities identified: MPIJob, TrainJob, ClusterTrainingRuntime
7. Run Review Checklist
   → Multiple [NEEDS CLARIFICATION] items present - spec has uncertainties
8. Return: SUCCESS (spec ready for planning with clarifications needed)
```

---

## ⚡ Quick Guidelines
- ✅ Focus on WHAT users need and WHY
- ❌ Avoid HOW to implement (no tech stack, APIs, code structure)
- 👥 Written for business stakeholders, not developers

### Section Requirements
- **Mandatory sections**: Must be completed for every feature
- **Optional sections**: Include only when relevant to the feature
- When a section doesn't apply, remove it entirely (don't leave as "N/A")

---

## User Scenarios & Testing *(mandatory)*

### Primary User Story
Data scientists need to train large machine learning models across multiple GPU nodes using MPI-based distributed training frameworks (like Horovod) within OpenShift AI. They want to create, monitor, and manage these training jobs through the same unified interface they use for PyTorch and TensorFlow jobs, without needing deep Kubernetes or MPI expertise.

### Acceptance Scenarios

1. **Given** a data scientist has a training script and container image with Horovod/MPI, **When** they create an MPIJob through the OpenShift AI Dashboard specifying 4 workers with 1 GPU each, **Then** the system creates the job, schedules all pods, and shows real-time status updates with launcher and worker pod details.

2. **Given** an MLOps engineer has the OpenShift AI Python SDK installed, **When** they programmatically create an MPIJob with resource specifications and wait for completion, **Then** the SDK returns the job status (Succeeded/Failed) with clear failure reasons if applicable.

3. **Given** a data scientist's MPIJob failed due to a worker pod crash, **When** they view the job details in the Dashboard, **Then** they can see which specific worker failed, view that worker's logs, and understand the failure reason (e.g., OOMKilled with memory allocation details).

4. **Given** a platform administrator wants to standardize MPI configurations, **When** they create a ClusterTrainingRuntime with organizational defaults for security contexts and resource limits, **Then** data scientists can select this runtime when creating MPIJobs and inherit all configurations automatically.

5. **Given** an MLOps engineer needs to automate weekly training runs, **When** they integrate MPIJob creation into a CI/CD pipeline using the CLI or SDK, **Then** the pipeline can create jobs, monitor progress, and receive appropriate exit codes indicating success or failure.

6. **Given** a data scientist has insufficient GPU quota for their requested 8-worker MPIJob, **When** they attempt to create the job, **Then** they receive a clear error message stating the quota limitation (e.g., "Requested: 8 GPUs, Available: 4 GPUs") before any resources are allocated.

7. **Given** multiple data scientists are running MPIJobs in a shared cluster, **When** network communication occurs between MPI workers, **Then** jobs are properly isolated with workers only able to communicate within their own job, not with other users' jobs.

### Edge Cases

- What happens when an MPIJob is created but some worker pods cannot be scheduled due to insufficient cluster resources? (System should provide clear pending status with unschedulable pod details)

- How does the system handle an MPIJob where one worker pod crashes mid-training while others continue running? (Job should fail gracefully, terminate remaining pods, and report which worker crashed with logs available)

- What happens when a user tries to delete an MPIJob while it is actively running? (All associated pods should terminate gracefully within 30 seconds with proper cleanup of resources)

- How does the system behave when network policies block MPI worker-to-worker communication? (Job should fail with timeout errors and events should indicate network connectivity issues)

- What happens during an OpenShift AI operator upgrade while MPIJobs are running? [NEEDS CLARIFICATION: Should running jobs continue uninterrupted, or should they be drained before upgrade?]

- How does the system handle container image pull failures when creating MPIJob pods? (Job should show ImagePullBackOff status with authentication or repository error details visible in pod events)

---

## Requirements *(mandatory)*

### Functional Requirements

**Job Creation and Management:**

- **FR-001**: System MUST allow users to create MPIJobs through OpenShift AI Dashboard UI by specifying job name, container image, command, number of workers, resources per worker (CPU, memory, GPU), and MPI implementation type.

- **FR-002**: System MUST support MPIJob creation through a Python SDK with programmatic methods for job specification, submission, status querying, and deletion.

- **FR-003**: System MUST provide CLI commands for MPIJob operations (create, list, describe, delete, get logs) with consistent syntax and output format matching PyTorchJob and TFJob commands.

- **FR-004**: System MUST integrate MPIJob as a training runtime option within the unified TrainJob API, allowing users to specify MPI as their framework choice.

- **FR-005**: Users MUST be able to specify MPI implementation (default/OpenMPI, Intel MPI, MPICH) when creating a job.

- **FR-006**: Users MUST be able to configure the number of worker replicas and slots per worker for distributed training.

- **FR-007**: System MUST support standard Kubernetes resource specifications (requests and limits) for CPU, memory, and GPU allocation for both launcher and worker pods.

**Observability and Monitoring:**

- **FR-008**: System MUST display MPIJobs in the Dashboard training jobs list alongside other job types, showing status (Pending, Running, Succeeded, Failed), creation time, and runtime duration.

- **FR-009**: System MUST provide a detailed job view showing individual launcher and worker pod status, including which pods are ready, running, completed, or failed.

- **FR-010**: Users MUST be able to access logs from any launcher or worker pod through both Dashboard UI and CLI commands.

- **FR-011**: System MUST collect and display job lifecycle events including creation, pod scheduling, pod startup, job completion, and failure events.

- **FR-012**: When an MPIJob fails, system MUST provide clear failure reason (e.g., "Worker pod crashed - OOMKilled", "Image pull failed", "MPI communication timeout") visible in the Dashboard and queryable via SDK.

- **FR-013**: System MUST update job status in Dashboard within 5 seconds of actual state changes in the cluster.

**Resource Management and Security:**

- **FR-014**: System MUST enforce role-based access control (RBAC) for MPIJob operations, allowing administrators to grant or restrict MPIJob creation, viewing, and deletion permissions per user or group.

- **FR-015**: System MUST respect namespace-level resource quotas for MPIJobs, preventing job creation when requested resources exceed available quota.

- **FR-016**: System MUST properly isolate MPI worker communication, ensuring workers from one MPIJob cannot communicate with workers from another user's MPIJob in multi-tenant environments.

- **FR-017**: When an MPIJob is deleted, system MUST clean up all associated resources (pods, services, configmaps) within 30 seconds.

- **FR-018**: System MUST support attaching persistent volume claims (PVCs) to MPIJob pods for shared dataset access and checkpoint storage.

**Integration and Configuration:**

- **FR-019**: Platform administrators MUST be able to create ClusterTrainingRuntime resources that define organization-wide MPI runtime configurations with security contexts, resource defaults, and tolerations.

- **FR-020**: Users MUST be able to select predefined ClusterTrainingRuntimes when creating MPIJobs, automatically inheriting all configuration from the runtime.

- **FR-021**: System MUST support environment variable configuration for MPIJob pods to pass training parameters and dataset paths.

- **FR-022**: System MUST validate MPIJob specifications before creation, providing clear error messages for invalid configurations (e.g., requesting more slots than available, invalid resource formats, missing required fields).

**Prerequisites:**

- **FR-023**: KubeFlow Trainer V2 MUST be fully integrated and operational in OpenShift AI as a prerequisite for MPIJob support. [NEEDS CLARIFICATION: What is the minimum Trainer V2 version required?]

- **FR-024**: System MUST implement MPIJob Custom Resource Definition compatible with KubeFlow MPI Operator v2beta1 API.

**Error Handling:**

- **FR-025**: When resource quota is exceeded, system MUST prevent job creation and display error message specifying requested vs. available resources before allocating any pods.

- **FR-026**: When container image pull fails, system MUST display image pull status and error details (authentication failure, repository not found) in pod events accessible through Dashboard and CLI.

- **FR-027**: When MPI worker communication fails, system MUST capture timeout or connection errors in job events and logs. [NEEDS CLARIFICATION: What is the default MPI communication timeout, and can users configure it?]

### Key Entities *(include if feature involves data)*

- **MPIJob**: Represents a distributed MPI training job with a launcher pod and multiple worker pods. Key attributes include job name, status (Pending/Running/Succeeded/Failed), number of workers, slots per worker, MPI implementation type, resource specifications, and associated pod details.

- **TrainJob**: Unified training job abstraction in Trainer V2 that encompasses different training frameworks including MPI. Attributes include framework type (MPI, PyTorch, TensorFlow), runtime configuration reference, and framework-specific specifications.

- **ClusterTrainingRuntime**: Cluster-scoped configuration template for MPI training jobs that administrators create to define organizational standards. Attributes include MPI implementation defaults, security contexts, resource limits, tolerations, and container image specifications.

- **Launcher Pod**: The controller pod in an MPIJob that orchestrates the training process by coordinating worker pods and executing the MPI launcher command (mpirun). Attributes include pod status, logs, resource allocation, and associated job reference.

- **Worker Pod**: Individual compute pods in an MPIJob that execute the actual training workload under MPI orchestration. Attributes include worker rank/index, pod status, logs, resource allocation (CPU, memory, GPU), and network configuration for MPI communication.

- **Training Runtime**: [NEEDS CLARIFICATION: How does TrainingRuntime differ from ClusterTrainingRuntime? Are both needed, or is one namespace-scoped and one cluster-scoped?]

---

## Review & Acceptance Checklist
*GATE: Automated checks run during main() execution*

### Content Quality
- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

### Requirement Completeness
- [ ] No [NEEDS CLARIFICATION] markers remain
- [x] Requirements are testable and unambiguous
- [x] Success criteria are measurable
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

---

## Execution Status
*Updated by main() during processing*

- [x] User description parsed
- [x] Key concepts extracted
- [x] Ambiguities marked
- [x] User scenarios defined
- [x] Requirements generated
- [x] Entities identified
- [ ] Review checklist passed (clarifications needed)

---

## Additional Notes

### Scope Boundaries (from RFE)

**In Scope:**
- MPI training workloads for machine learning within OpenShift AI
- Integration with Trainer V2 framework
- Unified Dashboard, CLI, and SDK experience
- Enterprise security, RBAC, and multi-tenancy support
- Observability through OpenShift AI monitoring stack

**Out of Scope:**
- MPI application development (frameworks and algorithms)
- Non-training MPI workloads (HPC simulations, scientific computing)
- Custom MPI implementations beyond officially supported versions
- Legacy KubeFlow Training Operator V1 compatibility
- Non-OpenShift Kubernetes distributions
- Multi-cluster job federation
- Real-time migration of running jobs from standalone MPI Operator

### Key Questions Requiring Clarification

**Architecture Decisions:**
1. [NEEDS CLARIFICATION: Minimum Trainer V2 version required for MPIJob support]
2. [NEEDS CLARIFICATION: Should MPI Operator be deployed as separate operator or embedded in OpenShift AI operator?]
3. [NEEDS CLARIFICATION: Gang scheduling implementation - use Kube-batch, Volcano, or OpenShift scheduler plugins?]
4. [NEEDS CLARIFICATION: Upgrade behavior - should running MPIJobs continue during OpenShift AI operator upgrade or be drained?]

**Configuration and Defaults:**
5. [NEEDS CLARIFICATION: What are the default MPI communication timeouts, and can users configure them?]
6. [NEEDS CLARIFICATION: What sensible defaults for slots per worker and MPI implementation should be provided?]
7. [NEEDS CLARIFICATION: How do TrainingRuntime and ClusterTrainingRuntime differ in scope and usage?]

**Security:**
8. [NEEDS CLARIFICATION: What pod security context is required for MPI launcher SSH access to workers?]
9. [NEEDS CLARIFICATION: Can the system support restricted Security Context Constraints (SCCs) or does it require privileged access?]
10. [NEEDS CLARIFICATION: How is SSH key distribution for MPI communication handled securely?]

**Failure Handling:**
11. [NEEDS CLARIFICATION: What is the restart policy for failed MPI workers - restart entire job, restart individual worker, or fail fast?]
12. [NEEDS CLARIFICATION: How should partial failures be handled (e.g., 2 out of 8 workers crash)?]

**Performance:**
13. [NEEDS CLARIFICATION: What is the maximum tested and supported worker count for MPIJobs on OpenShift?]
14. [NEEDS CLARIFICATION: What is the acceptable pod startup time SLA to prevent MPI communication timeouts?]

### Success Metrics (from RFE)

The feature will be considered successful when:
- Data scientists can create and run MPIJobs without Kubernetes expertise
- MPIJob operations (create, monitor, debug) have consistent UX with PyTorchJob/TFJob
- Training time improves by 25-50% vs. parameter server approaches for large models
- All MPIJob operations complete within performance SLAs (job submission <2s, pod startup <30s)
- Enterprise customers achieve 30% adoption rate within 12 months of GA

### Dependencies

**Hard Prerequisites:**
- KubeFlow Trainer V2 must be fully integrated in OpenShift AI
- MPIJob CRD v2beta1 support
- OpenShift AI Dashboard, CLI, and Python SDK infrastructure

**Integration Points:**
- OpenShift RBAC system
- Resource quota enforcement
- OpenShift monitoring and logging stack
- Persistent storage (PVC with RWX mode for shared datasets)
- Network policies for multi-tenant isolation
