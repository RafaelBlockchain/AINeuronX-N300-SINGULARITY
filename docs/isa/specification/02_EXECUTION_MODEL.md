
# 2. EXECUTION MODEL

## 2.1 General Model

N300 uses a heterogeneous execution model combining:

- Native instructions.
- Memory-resident work descriptors.
- Hardware-managed execution resources.
- Concurrent agent contexts.

The processor accepts work through architectural instruction execution and defined work-submission mechanisms.

The execution model must allow independent operations to progress concurrently when dependencies and hardware resources permit.

## 2.2 Execution Domains

The architecture defines five conceptual execution domains:

### A. Scalar Domain

Executes scalar arithmetic, address calculations, indexing, control operations, and supporting instructions.

### B. Vector Domain

Executes operations across multiple elements using vector registers.

### C. Tensor Domain

Executes matrix multiplication, tensor arithmetic, reductions, and specialized AI operations.

### D. Memory Domain

Manages architectural memory operations, DMA requests, data movement, and synchronization with execution units.

### E. Agent and Concurrent Domain

Manages independent execution contexts, work submission, synchronization, and resource coordination.

These domains are logical architectural responsibilities. Their physical implementation and degree of parallelism remain implementation-defined within the ISA contract.

## 2.3 Instruction Execution

Every instruction must follow a defined architectural process:

1. Instruction fetch or command retrieval.
2. Instruction decoding.
3. Operand validation.
4. Dependency evaluation.
5. Execution or work submission.
6. Result generation.
7. Architectural state update.
8. Completion or exception reporting.

Implementations may overlap or reorder internal execution stages where permitted by the defined memory model and synchronization rules.

## 2.4 Native Instruction Execution

Native instructions execute through the processor's instruction interface.

The ISA must define:

- Instruction encoding.
- Opcode interpretation.
- Operand fields.
- Register references.
- Immediate values.
- Execution semantics.
- Completion behavior.
- Exception conditions.

The initial base instruction width is 64 bits.

Variable-length or multiword extension mechanisms remain subject to formal encoding design.

## 2.5 Work Descriptor Execution

N300 supports a memory-resident work descriptor model.

A work descriptor represents an operation or group of operations submitted to hardware execution resources.

A descriptor may contain:

- Operation identifier.
- Execution domain.
- Source and destination references.
- Tensor or vector dimensions.
- Numerical format.
- Memory references.
- Dependency information.
- Agent ownership.
- Completion destination.
- Error reporting information.

The exact descriptor layout, alignment, validation rules, and submission instructions must be defined in subsequent ISA sections.

Descriptors must be validated before execution.

## 2.6 Concurrent Execution

N300 must support independent execution of multiple operations.

Concurrency may occur between:

- Scalar operations.
- Vector operations.
- Tensor operations.
- DMA transfers.
- Independent agents.
- Independent work descriptors.

The ISA must define the dependencies and synchronization mechanisms that determine when concurrent execution is architecturally valid.

Concurrency does not imply that every submitted operation executes simultaneously.

Actual parallelism depends on available hardware resources, resource allocation, and dependency constraints.

## 2.7 Agent Execution Context

An agent is an architectural execution entity associated with a protected execution context.

An agent context may contain:

- Agent identifier.
- Execution state.
- General-purpose registers.
- Vector register state.
- Predicate state.
- Memory permissions.
- Work queue ownership.
- Synchronization state.
- Exception state.

The ISA must define the operations that create, configure, activate, suspend, resume, and terminate agent contexts.

The maximum number of resident and simultaneously active agents is implementation-defined and must be discoverable through architectural capability mechanisms.

## 2.8 Execution Ordering

The architecture must define ordering guarantees for:

- Register dependencies.
- Memory operations.
- DMA transfers.
- Work descriptor submission.
- Completion notifications.
- Agent synchronization.
- Shared-memory visibility.

Independent operations may execute out of order when doing so does not violate architectural dependencies or memory-ordering requirements.

Explicit synchronization instructions must provide the required ordering guarantees.

## 2.9 Completion Model

Every asynchronous operation must have a defined completion mechanism.

Possible completion mechanisms include:

- Completion registers.
- Events.
- Queue notifications.
- Interrupts.
- Synchronization objects.

The exact mechanisms and their architectural semantics will be defined in subsequent sections.

An operation must not be considered complete merely because it has been submitted.

## 2.10 Execution Errors

The architecture must distinguish between:

- Invalid instruction.
- Invalid operand.
- Invalid descriptor.
- Memory access violation.
- Unsupported operation.
- Resource exhaustion.
- Execution timeout, where supported.
- Hardware-reported execution failure.

Error reporting must provide sufficient information for software recovery and debugging.

## 2.11 Architectural Compliance

An implementation conforms to the execution model only if it demonstrates:

1. Correct instruction interpretation.
2. Defined execution semantics.
3. Correct architectural state transitions.
4. Correct dependency handling.
5. Defined asynchronous completion.
6. Correct synchronization behavior.
7. Correct exception reporting.
8. Reproducible conformance tests.

The N300 Golden Emulator will serve as the executable architectural reference.
