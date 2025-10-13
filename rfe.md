# MPIJobs Support for RedHat OpenShift AI using KubeFlow Trainer V2

**Feature Overview:**

Enable RedHat OpenShift AI users to run distributed MPI (Message Passing Interface) training workloads through the KubeFlow Trainer V2 framework. This feature brings enterprise-grade support for allreduce-style distributed training to OpenShift AI, allowing data scientists to leverage MPI-based frameworks (Horovod, Intel MPI, MPICH) for large-scale model training across multiple nodes and GPUs. By integrating MPIJobs into the existing OpenShift AI ecosystem, users gain a unified interface for managing all training job types—PyTorch, TensorFlow, JAX, and MPI—through a consistent CLI, SDK, and Dashboard UI experience with full observability.

This matters because modern distributed training at scale requires efficient inter-process communication patterns that MPI provides, enabling faster convergence times and better resource utilization for training large language models (LLMs) and other complex neural networks.

**Goals:**

- **Unified Training Experience:** Provide data scientists, MLOps engineers, and OpenShift AI administrators with seamless access to MPI-based distributed training alongside existing PyTorchJob, TFJob, and other training job types through a single, consistent interface.

- **Enhanced Training Performance:** Enable users to leverage MPI's efficient collective communication primitives (allreduce, broadcast, gather) for distributed training, reducing training time for large models by 30-50% compared to parameter server approaches.

- **Complete Observability:** Deliver full lifecycle visibility for MPIJobs through OpenShift AI Dashboard, including job creation, monitoring, logging, and debugging capabilities equivalent to other Trainer V2 job types.

- **Enterprise-Ready Integration:** Ensure MPIJobs work seamlessly within OpenShift AI's security model, resource quotas, multi-tenancy, and governance frameworks.

**Who Benefits:**
- **Data Scientists:** Can train larger models faster using MPI-optimized frameworks without needing deep Kubernetes expertise
- **MLOps Engineers:** Gain operational consistency managing all training job types through unified tooling
- **Platform Administrators:** Benefit from centralized governance, security, and resource management for MPI workloads

**Current State vs. Future State:**

| Current State | Future State with MPIJobs |
|--------------|---------------------------|
| Users must deploy MPI Operator separately or use unsupported configurations | Native MPIJob support integrated into OpenShift AI platform |
| No unified interface for MPI workloads alongside other training jobs | Single Dashboard, CLI, and SDK for all training job types including MPI |
| Limited observability for MPI training runs | Full job monitoring, logging, and metrics collection for MPIJobs |
| Manual configuration of MPI infrastructure | Automated MPI job orchestration with platform-managed resources |
| Fragmented user experience across training frameworks | Consistent UX regardless of training framework choice |

**Out of Scope:**

- **MPI Application Development:** This feature provides infrastructure for running MPI jobs, not MPI programming frameworks or training algorithms themselves
- **Non-Training MPI Workloads:** Support is limited to machine learning training workloads; general-purpose HPC simulations or scientific computing MPI jobs are out of scope
- **Custom MPI Implementations:** Only officially supported MPI implementations (default MPI, Intel MPI, MPICH) included with KubeFlow MPI Operator are supported
- **Legacy KubeFlow Training Operator V1:** This feature requires Trainer V2; no backward compatibility with V1 MPIJob CRDs
- **Non-OpenShift Kubernetes Distributions:** Feature is scoped specifically for RedHat OpenShift AI; generic Kubernetes support is not guaranteed
- **External Cluster Federation:** Multi-cluster MPI job spanning across OpenShift clusters is not supported in the initial release
- **Real-time Migration of Running Jobs:** Migrating in-flight training jobs from standalone MPI Operator to Trainer V2 is not supported

**Requirements:**

**MVP Requirements** (marked with **[MVP]**)

1. **[MVP] Trainer V2 Foundation:** KubeFlow Trainer V2 must be fully integrated and operational in RedHat OpenShift AI as a prerequisite
2. **[MVP] MPIJob CRD Support:** Implement `MPIJob` Custom Resource Definition compatible with KubeFlow MPI Operator v2beta1 API within Trainer V2 framework
3. **[MVP] TrainJob API Integration:** Support MPI training jobs through the unified `TrainJob` API, allowing users to specify MPI as a training runtime
4. **[MVP] CLI Support:** Extend OpenShift AI CLI to create, list, describe, delete, and monitor MPIJobs with identical UX to PyTorchJob and TFJob commands
5. **[MVP] Python SDK Support:** Provide Python SDK bindings for programmatic MPIJob creation and management, consistent with Trainer V2 SDK patterns
6. **[MVP] Dashboard UI - Job Creation:** Enable MPIJob creation through OpenShift AI Dashboard UI with forms for launcher/worker configuration, resource requests, and MPI-specific parameters
7. **[MVP] Dashboard UI - Job Listing:** Display MPIJobs in the training jobs list view alongside other job types with status, runtime, and resource information
8. **[MVP] Dashboard UI - Job Details:** Provide detailed MPIJob view showing launcher/worker pod status, logs access, and job events
9. **[MVP] Basic Observability:** Collect and display job-level metrics including creation time, running duration, completion status, and failure reasons
10. **[MVP] Pod Log Access:** Enable users to view launcher and worker pod logs through Dashboard and CLI
11. **[MVP] Resource Specification:** Support standard Kubernetes resource requests/limits for CPU, memory, and GPU allocation per worker and launcher pods
12. **[MVP] MPI Implementation Selection:** Allow users to specify MPI implementation (default, Intel MPI, MPICH) at job creation time
13. **[MVP] Multi-Worker Configuration:** Support configurable number of worker replicas and slots per worker for distributed training
14. **[MVP] RBAC Integration:** Implement role-based access control for MPIJob operations consistent with OpenShift AI security model

**Post-MVP Requirements**

15. Advanced Metrics Collection: Integrate with OpenShift AI's observability stack to collect training-specific metrics (throughput, GPU utilization, communication overhead)
16. Job Templates: Provide pre-configured MPIJob templates for common frameworks (Horovod + TensorFlow, Horovod + PyTorch)
17. Autoscaling Support: Enable horizontal pod autoscaling for MPI workers based on resource utilization
18. Gang Scheduling: Implement gang scheduling to ensure all worker pods start simultaneously, preventing resource deadlocks
19. Checkpoint Management: Integrate with storage backends for automated checkpoint saving and recovery
20. Job Queueing: Support job queue management for resource-constrained environments
21. Advanced Networking: Enable RDMA (Remote Direct Memory Access) support for high-performance interconnects
22. Training Runtime Library: Provide curated ClusterTrainingRuntime configurations for popular MPI training frameworks
23. Cost Attribution: Track and report resource consumption costs per MPIJob for chargeback/showback
24. Integration with Data Science Projects: Enable MPIJobs to inherit project-level configurations, secrets, and resource quotas
25. Notification System: Alert users on job completion, failure, or resource threshold violations

**Done - Acceptance Criteria:**

The MPIJobs feature is considered complete and ready for release when the following criteria are met from a user's perspective:

**For Data Scientists:**
1. I can create an MPIJob using a simple Python SDK call, specifying my training script, number of workers, and resource requirements without needing to write Kubernetes YAML
2. I can view all my training jobs (PyTorch, TensorFlow, MPI) in a single Dashboard view and easily distinguish job types
3. I can access real-time logs from any MPI worker or launcher pod through the Dashboard by clicking on the pod
4. I can see the current status of my MPIJob (Pending, Running, Succeeded, Failed) and understand why a job failed if it does
5. I receive clear error messages when MPIJob creation fails due to resource constraints or misconfiguration
6. I can delete a running MPIJob and observe all associated pods terminating gracefully
7. I can specify GPU requirements and see my job scheduled only on GPU-enabled nodes

**For MLOps Engineers:**
8. I can use the OpenShift AI CLI to script MPIJob creation and monitoring in CI/CD pipelines with exit codes that indicate success/failure
9. I can query MPIJob status programmatically via Python SDK and integrate with orchestration tools (Airflow, Argo Workflows)
10. I can set resource quotas at the namespace level that apply to MPIJobs consistently with other job types
11. I can export MPIJob specifications as YAML and check them into version control
12. I can observe network communication patterns between MPI workers through standard OpenShift monitoring tools
13. I can identify resource bottlenecks (CPU, memory, GPU, network) for running MPIJobs through metrics dashboards

**For Platform Administrators:**
14. I can install/upgrade OpenShift AI with MPIJob support enabled through standard operator channels
15. I can configure cluster-wide TrainingRuntime policies for MPI that enforce organizational standards (resource limits, security contexts, tolerations)
16. I can audit all MPIJob operations (create, delete, modify) through OpenShift audit logs
17. I can enforce RBAC policies that allow certain users to create MPIJobs while restricting others
18. I can observe aggregate resource consumption across all MPIJobs in the cluster
19. I can configure custom MPI implementations or container images as cluster-level defaults

**Technical Validation:**
20. MPIJobs successfully complete multi-node training runs with 2, 4, and 8 worker pods
21. Communication between MPI workers occurs without network errors or timeouts
22. Failed MPIJobs report accurate error messages identifying root cause (OOM, communication failure, user code error)
23. Dashboard UI updates reflect MPIJob state changes within 5 seconds
24. All MPIJob operations complete within performance SLAs (job submission < 2s, pod startup < 30s for cached images)
25. MPIJobs can access shared storage (PVC with RWX mode) for dataset and checkpoint sharing
26. GPU allocation works correctly with proper device isolation between workers
27. Deleted MPIJobs release all associated resources (pods, services, configmaps) within 30 seconds

**Use Cases - User Experience & Workflow:**

### Use Case 1: Data Scientist Creating First MPI Training Job

**Actors:** Maria (Data Scientist)
**Goal:** Train a ResNet model using Horovod with MPI across 4 GPUs
**Preconditions:**
- Maria has access to an OpenShift AI Data Science Project
- Training script and dataset are prepared
- Container image with Horovod and MPI is available

**Main Success Scenario:**

1. Maria logs into OpenShift AI Dashboard
2. Navigates to "Training Jobs" section in her Data Science Project
3. Clicks "Create Training Job" button
4. Selects "MPI Job" from the job type dropdown
5. Fills out the job creation form:
   - Job name: `resnet-horovod-training`
   - Container image: `quay.io/myorg/horovod-pytorch:latest`
   - Command: `["mpirun", "python", "train.py", "--epochs=100"]`
   - Workers: 4
   - Slots per worker: 1
   - GPU per worker: 1
   - Memory per worker: 16Gi
   - Shared storage: selects existing PVC `training-data`
6. Clicks "Create Job"
7. Dashboard redirects to job details page showing:
   - Job status: "Creating"
   - Launcher pod: initializing
   - Worker pods: 0/4 ready
8. After 30 seconds, status updates:
   - Job status: "Running"
   - Worker pods: 4/4 ready
   - Launcher pod: running training script
9. Maria clicks on "View Logs" for launcher pod
10. Training logs stream in real-time showing Horovod initialization and training progress
11. After 2 hours, job status changes to "Succeeded"
12. Maria downloads trained model from shared storage

**Alternative Flow 1 - Resource Quota Exceeded:**
- At step 6, job creation fails with message: "Insufficient GPU quota. Requested: 4, Available: 2"
- Maria reduces workers to 2 and successfully creates job

**Alternative Flow 2 - Image Pull Failure:**
- At step 8, launcher pod shows "ImagePullBackOff"
- Maria clicks on pod events and sees "Authentication required for quay.io"
- Maria adds image pull secret to her project and recreates job

**Alternative Flow 3 - Training Code Error:**
- At step 11, after 10 minutes, job status changes to "Failed"
- Maria views launcher logs and sees Python stack trace: `FileNotFoundError: dataset.csv`
- Maria fixes storage mount path and resubmits job

### Use Case 2: MLOps Engineer Automating MPI Training Pipeline

**Actors:** James (MLOps Engineer)
**Goal:** Create automated pipeline that trains models weekly using MPI
**Preconditions:**
- James has OpenShift AI Python SDK installed
- CI/CD pipeline environment configured

**Main Success Scenario:**

1. James writes Python script for automated training:
```python
from openshift_ai import TrainJobClient
from kubernetes import client as k8s_client

train_client = TrainJobClient()

# Create MPIJob specification
mpi_job = train_client.create_mpi_job(
    name="weekly-llm-training",
    namespace="ml-production",
    image="quay.io/myorg/llm-trainer:v2.1",
    command=["mpirun", "-np", "8", "python", "train_llm.py"],
    num_workers=8,
    slots_per_worker=1,
    resources={
        "gpu": 1,
        "memory": "32Gi",
        "cpu": "8"
    },
    env_vars={
        "DATASET_PATH": "/data/training-corpus",
        "OUTPUT_PATH": "/models/weekly-run"
    },
    volumes=[{
        "name": "data",
        "pvc": "training-datasets"
    }]
)

# Wait for job completion
status = train_client.wait_for_completion(
    name="weekly-llm-training",
    namespace="ml-production",
    timeout=14400  # 4 hours
)

if status == "Succeeded":
    print("Training completed successfully")
    # Trigger model validation pipeline
else:
    print(f"Training failed: {train_client.get_failure_reason()}")
    # Send alert to Slack
    exit(1)
```

2. James integrates script into Jenkins pipeline
3. Pipeline runs on schedule every Sunday at 2 AM
4. Jenkins job executes Python script
5. MPIJob creates successfully and begins training
6. Script polls job status every 60 seconds
7. After 3.5 hours, training completes
8. Script exits with code 0 (success)
9. Jenkins triggers downstream model validation job

**Alternative Flow - Job Timeout:**
- At step 6, after 4 hours, `wait_for_completion` raises `TimeoutError`
- Script logs error details and cancels running job
- Alert sent to on-call engineer
- Pipeline marked as failed

### Use Case 3: Administrator Configuring MPI Training Runtimes

**Actors:** Sarah (Platform Administrator)
**Goal:** Create organization-wide MPI training runtime configurations
**Preconditions:**
- Sarah has cluster-admin privileges
- OpenShift AI operator is deployed

**Main Success Scenario:**

1. Sarah creates ClusterTrainingRuntime YAML for Intel MPI:
```yaml
apiVersion: kubeflow.org/v2
kind: ClusterTrainingRuntime
metadata:
  name: intel-mpi-runtime
spec:
  template:
    spec:
      mpiImplementation: Intel
      slotsPerWorker: 2
      runPolicy:
        cleanPodPolicy: Running
      mpiReplicaSpecs:
        Launcher:
          template:
            spec:
              containers:
              - name: mpi-launcher
                image: intel/oneapi-hpckit:latest
                securityContext:
                  runAsNonRoot: true
                  allowPrivilegeEscalation: false
                resources:
                  limits:
                    cpu: "2"
                    memory: 4Gi
        Worker:
          template:
            spec:
              containers:
              - name: mpi-worker
                image: intel/oneapi-hpckit:latest
                securityContext:
                  runAsNonRoot: true
                  allowPrivilegeEscalation: false
                resources:
                  limits:
                    nvidia.com/gpu: "1"
                    cpu: "16"
                    memory: 32Gi
```

2. Sarah applies configuration: `oc apply -f intel-mpi-runtime.yaml`
3. Sarah verifies runtime is available: `oc get clustertrainingruntime`
4. Sarah communicates to data science teams that `intel-mpi-runtime` is available
5. Data scientists select this runtime when creating MPIJobs through Dashboard dropdown
6. All MPIJobs using this runtime inherit security contexts and resource limits automatically

**Alternative Flow - Runtime Validation Error:**
- At step 2, `oc apply` fails with validation error: "Invalid MPI implementation"
- Sarah checks documentation for supported implementations
- Sarah corrects YAML and reapplies successfully

### Use Case 4: Debugging Failed MPI Job

**Actors:** Alex (Data Scientist)
**Goal:** Identify why MPI training job failed and fix the issue
**Preconditions:**
- Alex's MPIJob `bert-finetuning` failed after 30 minutes of running

**Main Success Scenario:**

1. Alex opens OpenShift AI Dashboard
2. Navigates to Training Jobs and sees `bert-finetuning` with status "Failed"
3. Clicks on job name to open details page
4. Details page shows:
   - Failure reason: "Worker pod bert-finetuning-worker-2 crashed"
   - Launcher status: Completed (exit code 1)
   - Worker 0: Completed successfully
   - Worker 1: Completed successfully
   - Worker 2: Failed (exit code 137 - OOMKilled)
   - Worker 3: Completed successfully
5. Alex clicks "View Logs" for Worker 2
6. Logs show memory allocation errors before crash
7. Alex identifies issue: batch size too large for available memory
8. Alex clicks "Clone Job" button to create new job from existing configuration
9. In cloned job form, Alex modifies:
   - Increases memory from 16Gi to 32Gi per worker
   - Reduces batch size in training command arguments
10. Alex submits cloned job
11. New job runs successfully to completion

**Alternative Flow - Communication Timeout:**
- At step 4, failure reason shows: "MPI communication timeout between workers"
- Alex checks pod events and sees network policy blocking inter-pod communication
- Alex contacts platform admin to adjust network policy
- Admin creates NetworkPolicy allowing MPI worker communication
- Alex resubmits job and it succeeds

**Documentation Considerations:**

The following documentation deliverables are required to support this feature:

### New Documentation Required:

1. **MPIJobs User Guide**
   - Overview of MPI distributed training and when to use it vs. other training methods
   - Step-by-step tutorial: "Your First MPI Training Job"
   - Configuring launcher and worker specifications
   - Resource requirements and sizing guidance
   - MPI implementation selection (default, Intel, MPICH)
   - Storage configuration for shared datasets and model checkpoints
   - Troubleshooting common MPI job failures

2. **API Reference Documentation**
   - MPIJob CRD specification with all fields documented
   - Python SDK API reference for MPIJob operations
   - CLI command reference for MPIJob management
   - Examples for common use cases

3. **Administrator Guide**
   - Installing and configuring MPI Operator within OpenShift AI
   - Creating ClusterTrainingRuntime for MPI workloads
   - Network configuration requirements for MPI communication
   - Security considerations and RBAC setup
   - Resource quota management for MPI workloads
   - Monitoring and observability setup

4. **Migration Guide**
   - Migrating from standalone MPI Operator to Trainer V2
   - Converting MPIJob v1 specifications to Trainer V2 TrainJob API
   - Comparison chart: standalone MPI Operator vs. integrated experience

5. **Architecture Documentation**
   - System architecture diagrams showing MPI Operator integration
   - Component interaction flows
   - Networking architecture for MPI jobs
   - Security architecture and pod security contexts

### Documentation Updates Required:

6. **Existing "Training Jobs" Documentation**
   - Add MPI to list of supported job types alongside PyTorch, TensorFlow, JAX
   - Update comparison table showing when to use each job type
   - Link to new MPIJobs User Guide

7. **OpenShift AI Dashboard User Guide**
   - Update screenshots showing MPIJob in training jobs list
   - Document MPIJob creation form and all fields
   - Update job monitoring section with MPI-specific details

8. **Python SDK Guide**
   - Add MPIJob code examples to existing training job examples
   - Update SDK installation and import statements if new modules added

9. **CLI Reference**
   - Add MPI-specific command examples
   - Update command output examples showing MPIJob listings

10. **Release Notes**
    - Feature announcement with key capabilities
    - Known limitations and considerations
    - Breaking changes (if any) from standalone MPI Operator

### Documentation Success Criteria:

- A new user can complete their first MPI training job within 30 minutes using only documentation
- Administrators can deploy and configure MPI support without consulting support
- Documentation includes at least 3 end-to-end examples for common frameworks (Horovod+PyTorch, Horovod+TensorFlow, Intel MPI)
- All CLI commands, SDK methods, and UI operations are documented with screenshots/examples
- Troubleshooting guide covers 90% of common failure scenarios based on beta testing feedback

**Questions to Answer:**

### Technical Architecture Questions:

1. **Trainer V2 Integration Model:**
   - Should MPIJob be implemented as a native TrainingRuntime in Trainer V2, or as a separate operator that Trainer V2 orchestrates?
   - What modifications to the Trainer V2 controller are required to support MPI-specific lifecycle management?
   - How do we handle the launcher-worker pattern within the TrainJob abstraction?

2. **CRD Strategy:**
   - Do we maintain backward compatibility with existing MPIJob CRD from standalone MPI Operator?
   - Should users interact directly with MPIJob CRD or only through TrainJob API?
   - What is the upgrade path for users currently running standalone MPI Operator?

3. **Networking Architecture:**
   - What NetworkPolicy configurations are required to allow MPI worker-to-worker communication in multitenant environments?
   - How do we support RDMA for high-performance networking without compromising OpenShift security model?
   - Are there pod network attachment requirements (Multus, SR-IOV) for optimal MPI performance?
   - What service mesh (Istio) compatibility considerations exist?

4. **Storage Integration:**
   - What storage classes are recommended/required for MPI workloads (RWX access mode needed)?
   - How do we handle checkpoint coordination across multiple workers?
   - Should we implement shared memory (emptyDir with medium: Memory) for inter-worker communication?
   - Integration approach with OpenShift Data Foundation (ODF) for production deployments?

5. **Resource Orchestration:**
   - Gang scheduling implementation: use native Kube-batch, Volcano, or OpenShift's scheduler plugins?
   - How do we prevent resource fragmentation when MPIJob requires multiple GPU nodes simultaneously?
   - What happens when some worker pods fail to schedule due to resource constraints?
   - Should we support pod priority and preemption for MPI workloads?

6. **Security and Isolation:**
   - What pod security context is required for MPI launcher to SSH into worker pods?
   - How do we handle SSH key distribution for MPI communication in a secure manner?
   - Can we support restricted SCCs (Security Context Constraints) or do we require privileged access?
   - What service account permissions are minimally required?
   - How do we prevent lateral movement between MPIJobs in multitenant clusters?

### Implementation Questions:

7. **Dependency Management:**
   - What is the minimum Trainer V2 version required for MPI support?
   - Does MPI Operator need to be deployed as separate operator or embedded in OpenShift AI operator?
   - What MPI library versions (OpenMPI, Intel MPI, MPICH) should be supported out of the box?
   - Container image strategy: provide curated MPI-enabled base images or document user-built images?

8. **Dashboard UI Integration:**
   - Should MPIJob creation use a dedicated form or reuse/extend existing TrainJob creation flow?
   - How do we visualize launcher vs. worker pod status distinctly in the UI?
   - What MPI-specific metrics should be displayed in job detail view (communication overhead, rank failures)?
   - Should we provide graphical topology view of MPI worker communication patterns?

9. **SDK Design:**
   - Should Python SDK mirror kubectl/CRD structure or provide higher-level abstractions?
   - Do we expose separate `MPIJobClient` or extend `TrainJobClient` with MPI methods?
   - What level of abstraction for MPI configuration (slots, implementation selection)?
   - Should SDK provide utilities for common patterns (Horovod configuration, hostfile generation)?

10. **Observability and Monitoring:**
    - What Prometheus metrics should MPI Operator expose (beyond standard job metrics)?
    - How do we collect and aggregate training metrics from distributed workers?
    - Integration approach with OpenShift monitoring stack?
    - Should we implement custom Grafana dashboards for MPI jobs?
    - How do we handle distributed logging from multiple workers (Fluentd aggregation, CloudWatch)?

### Operational Questions:

11. **Failure Handling:**
    - What is the restart policy for failed MPI workers (restart job, restart individual worker, fail fast)?
    - How do we handle partial failures (2 out of 8 workers crash)?
    - Should we support checkpoint-based restart for long-running jobs?
    - Timeout configuration: separate timeouts for launcher vs. workers?

12. **Performance and Scalability:**
    - What is the maximum tested worker count for MPIJobs on OpenShift?
    - Performance benchmarking: what throughput degradation is acceptable vs. standalone MPI?
    - Does scheduler need tuning for large-scale MPI jobs (100+ workers)?
    - What's the pod startup time SLA to prevent MPI communication timeouts?

13. **Upgrade and Migration:**
    - How do existing MPIJobs behave during OpenShift AI operator upgrade?
    - Do running jobs need to be drained before upgrade?
    - Compatibility matrix: which MPI Operator versions work with which OpenShift AI versions?
    - Migration tooling needed to convert standalone MPIJob manifests to Trainer V2?

14. **Multi-tenancy:**
    - How do we enforce fair resource sharing between multiple MPIJobs in same namespace?
    - Do we support priority classes for MPIJobs?
    - Can administrators set per-namespace limits on worker count or GPU allocation?
    - How do we prevent noisy neighbor problems (one MPIJob saturating network)?

### User Experience Questions:

15. **Defaults and Configuration:**
    - What sensible defaults should be provided for new users (slots per worker, MPI implementation)?
    - Should we provide job templates/wizards for common frameworks?
    - Configuration validation: what validations prevent common user errors?
    - How do we guide users on resource sizing (GPU memory, batch size, workers)?

16. **Error Messaging:**
    - What user-friendly error messages replace Kubernetes-level failures?
    - Should we implement pre-flight validation that catches common issues before job submission?
    - Error categorization: how do we distinguish user errors vs. platform issues vs. bugs?

17. **Compatibility:**
    - Which versions of Horovod, PyTorch, TensorFlow are tested and certified?
    - Do we maintain a compatibility matrix for MPI libraries + ML frameworks?
    - What CUDA/GPU driver versions are required?
    - Container image size optimization: how do we keep MPI-enabled images reasonably sized?

**Background & Strategic Fit:**

### Market Context and Industry Trends

Distributed training has become essential for modern machine learning, particularly for large language models (LLMs) and foundation models that require training across hundreds or thousands of GPUs. MPI (Message Passing Interface) has emerged as a critical enabler for allreduce-style distributed training, with frameworks like Horovod demonstrating 30-50% faster training times compared to traditional parameter server architectures.

The ML infrastructure landscape has converged on Kubernetes as the standard orchestration platform, with Kubeflow establishing itself as the leading ML toolkit for Kubernetes. Kubeflow's MPI Operator has seen significant industry adoption by organizations like Alibaba, Bloomberg, ByteDance, and Cisco for production distributed training workloads.

### RedHat OpenShift AI Strategic Positioning

RedHat OpenShift AI aims to be the premier enterprise AI/ML platform for hybrid cloud environments. To maintain competitive positioning against hyperscaler offerings (AWS SageMaker, Google Vertex AI, Azure ML), OpenShift AI must provide feature parity for distributed training capabilities.

Key strategic imperatives driving this feature:

1. **Enterprise AI Workload Support:** Fortune 500 customers are increasingly training custom LLMs and large models that require distributed training infrastructure. Without native MPI support, OpenShift AI risks losing enterprise deals to competitors.

2. **Kubeflow Trainer V2 Alignment:** The Kubeflow community has consolidated around Trainer V2 as the future direction for training orchestration. By adopting Trainer V2 with comprehensive MPI support, OpenShift AI benefits from community innovation and maintains upstream compatibility.

3. **Training Performance Leadership:** MPI-based distributed training offers superior performance for certain workload patterns. Providing this capability positions OpenShift AI as a performance-optimized platform for demanding ML workloads.

4. **Developer Experience Consistency:** Data scientists expect unified tooling regardless of training framework. Fragmented experiences where PyTorch and TensorFlow jobs are first-class but MPI requires manual operator deployment creates friction and reduces platform adoption.

### Competitive Landscape

**AWS SageMaker:** Provides native distributed training support with optimized MPI implementations and Horovod integration. Offers automatic configuration and managed infrastructure.

**Google Vertex AI:** Supports distributed training with custom container flexibility. Less MPI-specific but provides similar multi-node training capabilities.

**Azure ML:** Includes MPI-based distributed training with InfiniBand support for HPC-class performance.

**Databricks:** Expanding distributed training capabilities with MLflow and Horovod integration.

OpenShift AI must provide equivalent or superior MPI training capabilities to remain competitive for enterprise AI platform selection.

### Technical Context

**KubeFlow Trainer V2 Evolution:** The Kubeflow community developed Trainer V2 to address fragmentation in training operator implementations. Prior to V2, each ML framework had separate operators (PyTorchJob, TFJob, MPIJob, etc.) with inconsistent APIs and feature sets. Trainer V2 introduces:

- Unified `TrainJob` API for all frameworks
- `TrainingRuntime` and `ClusterTrainingRuntime` for reusable configurations
- Enhanced Python SDK for programmatic job management
- Simplified migration path from V1 operators

The MPI Operator community contributed significantly to Trainer V2 design, ensuring MPI workloads would be first-class citizens.

**OpenShift AI Current State:** OpenShift AI has begun adopting Kubeflow components but has not yet integrated the full Trainer V2 stack. MPI support is currently available only through manual MPI Operator deployment, which is not officially supported or documented.

**MPI Technology Background:** MPI has been the standard for high-performance computing (HPC) communication since the 1990s. In ML contexts, MPI enables:
- Efficient collective operations (allreduce, broadcast, gather) essential for synchronous SGD
- Minimal communication overhead for gradient synchronization
- Support for high-performance networking (RDMA, InfiniBand)
- Mature tooling and debugging capabilities from HPC ecosystem

Horovod, developed by Uber, popularized MPI for deep learning by providing simple APIs that work across TensorFlow, PyTorch, and MXNet.

### Customer Context and Feedback

**Early Adopter Requests:** Multiple OpenShift AI enterprise customers have requested native MPI training support:

- **Financial Services Customer:** Needs to train large risk models across 64 GPUs with low-latency communication for regulatory compliance timelines
- **Pharmaceutical Research Customer:** Requires distributed molecular dynamics simulations coupled with ML models, necessitating MPI infrastructure
- **Autonomous Vehicle Customer:** Training perception models on petabyte-scale datasets requires multi-node distributed training with optimal performance

**Community Feedback:** The Open Data Hub (upstream of OpenShift AI) community has identified distributed training as a top priority based on user surveys and GitHub issue engagement.

**Support Burden:** RedHat support teams report recurring tickets from customers attempting to manually deploy MPI Operator, indicating latent demand that would be better served through official feature support.

### Organizational Alignment

This feature aligns with multiple RedHat strategic initiatives:

- **AI Excellence Pillar:** Demonstrates OpenShift AI's capabilities for advanced ML workloads
- **Hybrid Cloud Strategy:** Enables training workloads to run consistently across on-premise GPU clusters and cloud environments
- **ISV Partnership Ecosystem:** Supports ISV partners building AI solutions on OpenShift AI platform
- **Open Source Leadership:** Contributes back to Kubeflow community while consuming upstream innovations

### Risk Mitigation

**Technical Risk:** Trainer V2 is relatively new (released 2024). Mitigation: Close collaboration with Kubeflow community, early testing with alpha releases, phased rollout.

**Performance Risk:** MPI on Kubernetes may have overhead vs. bare-metal HPC. Mitigation: Performance benchmarking during development, optimization guide for users, future RDMA support.

**Complexity Risk:** MPI configuration can be complex for users unfamiliar with distributed computing. Mitigation: Opinionated defaults, templates for common use cases, comprehensive documentation.

**Support Risk:** MPI workload debugging requires specialized knowledge. Mitigation: Support team training, troubleshooting runbooks, community engagement for complex issues.

### Success Metrics

This feature will be considered strategically successful if:

- 30% of OpenShift AI enterprise customers adopt MPIJobs within 12 months of GA
- Average training time for distributed workloads improves by 25% vs. parameter server approaches
- Customer satisfaction scores for distributed training capabilities increase from current baseline
- Zero P1 escalations related to MPI functionality within first 6 months of GA
- At least 3 customer case studies published showcasing MPI training success stories

**Customer Considerations**

### Enterprise Customer Segments

**Segment 1: Large-Scale AI Research Organizations**
- **Profile:** Universities, research labs, and enterprise R&D teams training cutting-edge models
- **Needs:** Maximum performance, support for latest frameworks, flexibility for experimentation
- **Considerations:**
  - Require latest MPI implementations with performance optimizations
  - Need ability to customize runtime environments extensively
  - Expect minimal performance overhead vs. bare-metal HPC clusters
  - May require exotic hardware support (InfiniBand, custom accelerators)
- **Design Implications:**
  - Provide advanced configuration options and runtime customization
  - Document performance tuning best practices
  - Support custom container images with user-compiled MPI libraries
  - Consider future RDMA/InfiniBand support on roadmap

**Segment 2: Production ML Teams at Scale**
- **Profile:** Tech companies and digital-native enterprises with mature MLOps practices
- **Needs:** Reliability, automation, observability, cost optimization
- **Considerations:**
  - Require 99.9% success rate for training jobs with proper failure handling
  - Need integration with existing CI/CD and orchestration tools
  - Expect comprehensive monitoring and alerting capabilities
  - Cost attribution and optimization are critical concerns
- **Design Implications:**
  - Robust error handling and automatic retry logic
  - Strong Python SDK for programmatic job management
  - Integration with OpenShift monitoring stack
  - Resource usage tracking and reporting features

**Segment 3: Traditional Enterprises Adopting AI**
- **Profile:** Financial services, healthcare, manufacturing companies new to large-scale ML
- **Needs:** Simplicity, guided workflows, strong governance, security compliance
- **Considerations:**
  - Limited Kubernetes and MPI expertise on teams
  - Require intuitive UI-driven workflows with validation
  - Strong emphasis on security, audit trails, compliance
  - Conservative change management and upgrade practices
- **Design Implications:**
  - Simplified Dashboard UI with form validation and helpful guidance
  - Pre-built job templates for common use cases
  - Comprehensive security documentation and compliance certifications
  - Conservative defaults that prioritize safety over performance

### Industry-Specific Considerations

**Financial Services:**
- **Regulatory Requirements:** Model training provenance and audit trails for compliance (MiFID II, SR 11-7)
- **Data Residency:** Training data must remain in specific geographic regions
- **Security:** Strict network isolation between tenants, encryption in transit/at rest
- **Considerations:**
  - Ensure all MPIJob operations are logged in audit trail
  - Support network policies for strict pod-to-pod communication control
  - Document data residency implications of multi-node training
  - Provide encryption options for MPI communication channels

**Healthcare and Life Sciences:**
- **HIPAA Compliance:** Protected health information (PHI) handling in training workloads
- **Validation Requirements:** Reproducible training runs with version-locked dependencies
- **Long-Running Jobs:** Drug discovery models may train for weeks continuously
- **Considerations:**
  - Document HIPAA compliance configuration for MPIJobs
  - Support checkpoint-based restart for fault tolerance
  - Container image immutability and versioning best practices
  - Resource reservation for guaranteed completion of long-running jobs

**Autonomous Vehicles and Robotics:**
- **Massive Scale:** Training datasets in petabytes, models with billions of parameters
- **Latency Sensitivity:** Real-time simulation requires high-throughput training
- **Hardware Diversity:** Mix of GPU types (NVIDIA, AMD) and accelerators
- **Considerations:**
  - Test at scale (50+ workers) during development
  - Performance optimization for data loading from distributed storage
  - Support for heterogeneous GPU clusters
  - Integration with data versioning systems (DVC, Pachyderm)

### Multi-tenancy and Organizational Models

**Shared Infrastructure Model:**
- Multiple teams/projects share OpenShift AI cluster
- Resource quotas and limits enforced per namespace/project
- **Considerations:**
  - Fair scheduler to prevent one large MPIJob starving other users
  - Network policies to isolate MPI communication between jobs
  - Clear documentation on resource quota calculations for MPIJobs
  - Monitoring dashboards showing per-team resource consumption

**Dedicated Cluster Model:**
- Each major customer workload gets dedicated OpenShift cluster
- Single tenant per cluster with full resource access
- **Considerations:**
  - Simplified security model with reduced isolation requirements
  - Optimization for homogeneous workloads
  - Cluster-level resource management and capacity planning guidance
  - Cost efficiency through higher utilization rates

**Hybrid Model:**
- Development/experimentation on shared clusters
- Production training on dedicated infrastructure
- **Considerations:**
  - Consistent MPIJob API across both environments
  - Migration tooling to promote jobs from dev to prod
  - Different performance characteristics and SLAs per environment
  - Cost tracking across environments

### Customer Journey Considerations

**Evaluation Phase:**
- Customers need proof-of-concept capabilities quickly
- **Needs:** Simple getting-started tutorial, pre-built examples, free trial environment
- **Considerations:**
  - Provide quick-start guide that gets first MPIJob running in <1 hour
  - Include sample datasets and training scripts
  - Demo environment with pre-configured MPI runtimes

**Pilot Phase:**
- Integrating OpenShift AI into existing ML workflows
- **Needs:** Integration documentation, SDK examples, architecture guidance
- **Considerations:**
  - Document integration with common ML tools (MLflow, Weights & Biases, DVC)
  - Provide reference architectures for typical deployment patterns
  - Support team enablement and office hours

**Production Adoption:**
- Running business-critical training workloads
- **Needs:** SLA guarantees, enterprise support, upgrade stability
- **Considerations:**
  - Clear SLA definitions for MPIJob operations
  - Backward compatibility guarantees for APIs
  - Phased upgrade process that doesn't disrupt running jobs
  - Escalation paths for critical issues

### Support and Enablement Needs

**Customer-Facing Documentation:**
- Assume users have ML expertise but limited Kubernetes/MPI knowledge
- Provide conceptual explanations alongside procedural steps
- Include troubleshooting decision trees for common issues

**Professional Services:**
- Training curriculum for customer ML teams
- Assessment and architecture design services for distributed training infrastructure
- Custom integration services for complex enterprise environments

**Community and Ecosystem:**
- Partner with ML framework communities (PyTorch, TensorFlow) for co-marketing
- Engage with Horovod community for optimization guidance
- Build ecosystem of certified container images and training runtimes

### Feedback and Iteration

**Beta Program:**
- Recruit 5-10 design partner customers across different segments
- Gather feedback on API design, documentation, and UX
- Iterate based on real-world usage patterns

**Post-GA Monitoring:**
- Track feature adoption metrics (MPIJob creation rates, success rates)
- Conduct quarterly customer surveys on satisfaction and pain points
- Monitor support ticket trends to identify documentation gaps

**Continuous Improvement:**
- Quarterly release cadence for enhancements based on feedback
- Public roadmap with customer-requested features
- Customer advisory board for strategic direction input
