
# Implementation Plan: MPIJob v2 Support in OpenShift AI

**Branch**: `001-support-for-mpijob` | **Date**: 2025-10-13 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/workspace/sessions/agentic-session-1760395219/workspace/test-trainer/specs/001-support-for-mpijob/spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from file system structure or context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Fill the Constitution Check section based on the content of the constitution document.
4. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
5. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
6. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, `GEMINI.md` for Gemini CLI, `QWEN.md` for Qwen Code or `AGENTS.md` for opencode).
7. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
8. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
9. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
Enable data scientists to create, monitor, and manage MPI-based distributed training jobs within OpenShift AI using KubeFlow Trainer V2 framework. The feature integrates MPIJob as a first-class training runtime alongside PyTorch and TensorFlow jobs, providing unified Dashboard, CLI, and SDK experiences. This allows users to train large ML models across multiple GPU nodes using frameworks like Horovod without requiring deep Kubernetes or MPI expertise.

## Technical Context
**Language/Version**: Go 1.24.0, Python 3.11+ (for SDK and Dashboard integration)
**Primary Dependencies**:
- KubeFlow Trainer v2.1.0+ (core framework)
- controller-runtime v0.20.2 (Kubernetes controller foundation)
- sigs.k8s.io/jobset v0.8.2 (gang scheduling)
- sigs.k8s.io/scheduler-plugins v0.30.6 (gang scheduling)
- k8s.io/client-go v0.32.2 (Kubernetes API client)
- Ginkgo/Gomega (testing framework)

**Storage**: Kubernetes etcd via Custom Resources (MPIJob CRD v2beta1), Persistent Volume Claims for training data/checkpoints
**Testing**: Ginkgo/Gomega for Go (unit/integration), pytest for Python SDK
**Target Platform**: OpenShift (Kubernetes) clusters, Linux containers
**Project Type**: Single operator project with Kubernetes controllers and CRDs
**Performance Goals**:
- Job submission <2 seconds
- Pod startup <90 seconds (to prevent MPI communication timeouts)
- Dashboard status updates within 5 seconds of state changes
- Support up to 64 worker pods per MPIJob

**Constraints**:
- Must work with restricted SCCs (no privileged access)
- Running MPIJobs must survive operator upgrades
- MPI communication timeout default 300 seconds
- Multi-tenant isolation required (network policies)
- RBAC-based access control

**Scale/Scope**:
- 64 workers maximum tested configuration
- Multi-tenant cluster environments
- Integration with existing PyTorchJob and TensorFlow training flows

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

**Constitution Status**: Template constitution detected - no specific principles to enforce at this time.

**Initial Assessment (Pre-Phase 0)**: PASS
- No constitutional violations anticipated
- Standard Kubernetes operator patterns apply
- Will re-evaluate after Phase 1 design artifacts are complete

**Post-Design Assessment (Post-Phase 1)**: PASS
- Design follows standard Kubernetes operator patterns
- MPIJob controller architecture aligns with existing TrainJob patterns
- Gang scheduling via OpenShift scheduler plugins (standard integration)
- No custom complexity introduced beyond domain requirements
- Test-first approach planned in Phase 1 contracts

**Deviations**: None identified

## Project Structure

### Documentation (this feature)
```
specs/[###-feature]/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

### Source Code (repository root)
```
/workspace/sessions/agentic-session-1760395219/workspace/trainer/
├── api/
│   ├── openapi-spec/          # OpenAPI specifications for APIs
│   └── python_api/             # Python SDK for trainer
│
├── cmd/
│   ├── initializers/           # Job initializer commands
│   ├── runtimes/               # Runtime plugin commands
│   ├── trainer-controller-manager/  # Main controller manager
│   └── trainers/               # Trainer CLI commands
│
├── pkg/
│   ├── apis/                   # API definitions (CRDs)
│   ├── client/                 # Generated Kubernetes clients
│   ├── constants/              # Shared constants
│   ├── controller/             # Kubernetes controllers
│   ├── initializers/           # Initialization logic
│   ├── runtime/                # Runtime framework and plugins
│   │   └── framework/plugins/mpi/  # Existing MPI plugin
│   ├── util/                   # Utility functions
│   └── webhooks/               # Admission webhooks
│
├── test/
│   ├── integration/            # Integration tests
│   └── e2e/                    # End-to-end tests
│
└── manifests/
    └── base/runtimes/          # Runtime configurations
        └── mpi_distributed.yaml  # Existing MPI runtime manifest
```

**Structure Decision**: Single Kubernetes operator project with Go controllers. The codebase follows standard Kubernetes operator patterns with APIs, controllers, and runtime plugins. MPIJob support already exists in early form (`pkg/runtime/framework/plugins/mpi/`) and needs enhancement to meet OpenShift AI integration requirements.

## Phase 0: Outline & Research
1. **Extract unknowns from Technical Context** above:
   - For each NEEDS CLARIFICATION → research task
   - For each dependency → best practices task
   - For each integration → patterns task

2. **Generate and dispatch research agents**:
   ```
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **Consolidate findings** in `research.md` using format:
   - Decision: [what was chosen]
   - Rationale: [why chosen]
   - Alternatives considered: [what else evaluated]

**Output**: research.md with all NEEDS CLARIFICATION resolved

## Phase 1: Design & Contracts
*Prerequisites: research.md complete*

1. **Extract entities from feature spec** → `data-model.md`:
   - Entity name, fields, relationships
   - Validation rules from requirements
   - State transitions if applicable

2. **Generate API contracts** from functional requirements:
   - For each user action → endpoint
   - Use standard REST/GraphQL patterns
   - Output OpenAPI/GraphQL schema to `/contracts/`

3. **Generate contract tests** from contracts:
   - One test file per endpoint
   - Assert request/response schemas
   - Tests must fail (no implementation yet)

4. **Extract test scenarios** from user stories:
   - Each story → integration test scenario
   - Quickstart test = story validation steps

5. **Update agent file incrementally** (O(1) operation):
   - Run `.specify/scripts/bash/update-agent-context.sh cursor`
     **IMPORTANT**: Execute it exactly as specified above. Do not add or remove any arguments.
   - If exists: Add only NEW tech from current plan
   - Preserve manual additions between markers
   - Update recent changes (keep last 3)
   - Keep under 150 lines for token efficiency
   - Output to repository root

**Output**: data-model.md, /contracts/*, failing tests, quickstart.md, agent-specific file

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*

**Task Generation Strategy**:
The /tasks command will generate implementation tasks based on Phase 0 and Phase 1 artifacts:

1. **From research.md**: Technical decisions inform implementation approach
   - MPIJob CRD v2beta1 API implementation
   - Gang scheduling integration with scheduler plugins
   - SSH key management for launcher-worker communication

2. **From data-model.md**: Entity implementations
   - MPIJob API types (Go structs)
   - Status transitions and conditions
   - PodGroup integration for gang scheduling
   - SSH Secret generation and mounting

3. **From contracts/**: API contract test generation
   - MPIJob CRUD operations contract tests [P]
   - Python SDK method contract tests [P]
   - CLI command contract tests [P]
   - OpenAPI specification validation [P]

4. **From quickstart.md**: Integration test scenarios
   - Scenario 1: Dashboard creation → integration test
   - Scenario 2: SDK programmatic creation → integration test
   - Scenario 3: Failure handling → integration test
   - Scenario 4: Quota enforcement → integration test
   - Scenario 5: Runtime inheritance → integration test
   - Scenario 6: Log streaming → integration test
   - Scenario 7: Deletion cleanup → integration test

**Task Categories**:

1. **CRD and API Layer** (6-8 tasks):
   - Define MPIJob v2beta1 API types
   - Generate Kubernetes client code
   - Implement admission webhook for validation
   - Add MPIJob to API scheme registration

2. **Controller Layer** (8-10 tasks):
   - Implement MPIJob controller reconciliation loop
   - Add launcher pod creation logic
   - Add worker pod creation logic
   - Implement SSH secret generation
   - Add PodGroup creation for gang scheduling
   - Implement status update logic
   - Add failure handling (worker crash detection)
   - Implement cleanup on deletion

3. **Runtime Plugin** (4-5 tasks):
   - Extend MPI runtime plugin for v2beta1
   - Add TrainJob→MPIJob conversion
   - Implement ClusterTrainingRuntime inheritance
   - Add MPI-specific validation logic

4. **Python SDK** (6-8 tasks):
   - Add create_mpijob method
   - Add get_mpijob method
   - Add list_mpijobs method
   - Add delete_mpijob method
   - Add wait_for_mpijob_completion method
   - Add get_mpijob_logs method
   - Add MPIJob data classes

5. **CLI Commands** (5-6 tasks):
   - Implement `trainer create mpijob`
   - Implement `trainer get mpijob`
   - Implement `trainer describe mpijob`
   - Implement `trainer logs mpijob`
   - Implement `trainer delete mpijob`

6. **Testing** (10-12 tasks):
   - Unit tests for controller reconciliation [P]
   - Unit tests for admission webhook [P]
   - Contract tests for API operations [P]
   - Contract tests for SDK methods [P]
   - Integration test for Scenario 1 (Dashboard)
   - Integration test for Scenario 2 (SDK)
   - Integration test for Scenario 3 (Failure)
   - Integration test for Scenario 4 (Quota)
   - Integration test for Scenario 5 (Runtime)
   - Integration test for Scenario 6 (Logs)
   - Integration test for Scenario 7 (Cleanup)
   - E2E test with real Horovod workload

7. **Documentation and Manifests** (3-4 tasks):
   - Update CRD YAML manifests
   - Create example MPIJob manifests
   - Update operator RBAC for MPIJob resources
   - Add MPI troubleshooting guide

**Ordering Strategy**:
1. **Phase A - Foundation** (TDD: Write tests first):
   - API types and CRD definition
   - Contract tests for API operations
   - Controller skeleton with tests

2. **Phase B - Core Implementation**:
   - Controller reconciliation logic
   - Admission webhook
   - Gang scheduling integration
   - Make contract tests pass

3. **Phase C - SDK and CLI**:
   - Python SDK implementation
   - CLI command implementation
   - SDK contract tests pass

4. **Phase D - Integration Testing**:
   - Integration tests from quickstart scenarios
   - E2E testing with real workloads

5. **Phase E - Polish**:
   - Documentation
   - Manifests and examples
   - Performance validation

**Parallelization Markers**:
- [P] indicates tasks that can run in parallel
- Typically independent test files
- Independent module implementations

**Estimated Output**: 42-50 numbered, ordered tasks in tasks.md

**IMPORTANT**: This phase is executed by the /tasks command, NOT by /plan

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)  
**Phase 4**: Implementation (execute tasks.md following constitutional principles)  
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*Fill ONLY if Constitution Check has violations that must be justified*

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |


## Progress Tracking
*This checklist is updated during execution flow*

**Phase Status**:
- [x] Phase 0: Research complete (/plan command) - research.md generated
- [x] Phase 1: Design complete (/plan command) - data-model.md, contracts/, quickstart.md generated
- [x] Phase 2: Task planning complete (/plan command - approach described)
- [ ] Phase 3: Tasks generated (/tasks command) - NOT YET EXECUTED
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [x] Initial Constitution Check: PASS (no specific principles, standard patterns)
- [x] Post-Design Constitution Check: PASS (standard Kubernetes operator patterns)
- [x] All NEEDS CLARIFICATION resolved (all addressed in Technical Context)
- [x] Complexity deviations documented (none - no deviations)

**Artifacts Generated**:
- [x] specs/001-support-for-mpijob/plan.md (this file)
- [x] specs/001-support-for-mpijob/research.md
- [x] specs/001-support-for-mpijob/data-model.md
- [x] specs/001-support-for-mpijob/contracts/mpijob-api.yaml
- [x] specs/001-support-for-mpijob/contracts/python-sdk-api.md
- [x] specs/001-support-for-mpijob/quickstart.md
- [x] .cursor/rules/specify-rules.mdc (agent context)

---
*Based on Constitution v2.1.1 - See `/memory/constitution.md`*
