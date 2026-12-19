
# AINeuronX N300 — SINGULARITY
# N300 INSTRUCTION SET ARCHITECTURE (N300-ISA)

- Document ID: N300-ISA-001
- Version: 0.2
- Status: DRAFT
- Architecture: AI-Native / AI-Concurrent
- Base Instruction Width: 64 bits (provisional)
- Target Process: 16 nm (provisional)
- Parent Document: docs/architecture/N300_MASTER_ARCHITECTURE.md

---

# 1. PURPOSE AND ARCHITECTURAL PRINCIPLES

## 1.1 Purpose

This document defines the Instruction Set Architecture (ISA) of the AINeuronX N300 SINGULARITY processor.

The N300-ISA establishes the software-visible contract between:

- Hardware execution units.
- N300 Compiler.
- Golden Emulator.
- N300 Runtime.
- NeuronOS.
- AI workload execution environments.

The ISA defines instruction behavior, register semantics, numerical operations, memory access, synchronization, agent execution, and architectural exceptions.

The ISA is the authoritative specification for architectural behavior.

Hardware and software implementations must conform to this specification.

## 1.2 Architectural Identity

N300 is designed as an AI-Native and AI-Concurrent processor architecture.

Its fundamental architectural principle is:

**Concurrency must be a native property of the processor architecture.**

The ISA must support:

- Scalar computation.
- Vector computation.
- Tensor computation.
- Parallel execution.
- Independent AI agent contexts.
- Explicit synchronization.
- Efficient data movement.
- Controlled memory access.
- Multiple numerical representations.
- Extensible execution capabilities.

## 1.3 Design Principles

The N300-ISA follows these principles:

1. Deterministic architectural behavior.
2. Explicit numerical semantics.
3. Native tensor and vector operations.
4. Hardware-supported concurrent execution.
5. Agent-aware execution contexts.
6. Explicit memory ordering and synchronization.
7. Protected execution and resource ownership.
8. Efficient instruction decoding.
9. Compiler-friendly instruction semantics.
10. Extensible instruction encoding.

## 1.4 Instruction Families

The architecture defines seven primary instruction families:

| Family | Identifier | Responsibility |
|---|---|---|
| SCALAR | SCALAR | Scalar arithmetic and control |
| VECTOR | VECTOR | Vector operations |
| TENSOR | TENSOR | Matrix and tensor computation |
| MEMORY | MEMORY | Memory access and data movement |
| AGENT | AGENT | Agent context management |
| CONCURRENT | CONCURRENT | Parallel execution and synchronization |
| CONTROL | CONTROL | System control and execution flow |

Each family must have formally defined operations, operand types, encoding, execution semantics, and exception behavior.

## 1.5 Architectural Compatibility

The ISA must support future architectural extensions without unnecessarily breaking existing software.

New instructions must use explicitly allocated encoding space or formally defined extension mechanisms.

An implementation must identify the ISA version and supported extensions.

Unsupported instructions must produce a defined architectural exception.

## 1.6 Numerical Integrity

All arithmetic instructions must have explicitly defined:

- Operand formats.
- Result formats.
- Accumulator formats.
- Rounding modes.
- Overflow behavior.
- Underflow behavior.
- Exceptional values.
- Saturation behavior, where applicable.

No numerical operation may depend on undocumented implementation behavior.

## 1.7 Implementation Independence

The ISA defines observable behavior, not a mandatory physical microarchitecture.

Implementations may use different internal pipelines, execution units, scheduling strategies, and physical register organizations provided that architectural behavior remains compliant.

---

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

---


# 3. INSTRUCTION ENCODING FORMAT

## 3.1 Encoding Objectives

The N300 instruction encoding system must provide:

- Efficient instruction decoding.
- Consistent instruction classification.
- Support for scalar, vector, and tensor operations.
- Explicit operand identification.
- Support for immediate values.
- Future architectural extensibility.
- Compatibility with compiler-generated instructions.
- Support for agent and concurrent execution operations.

The encoding system must balance decoding simplicity, instruction density, and architectural flexibility.

## 3.2 Base Instruction Width

The proposed base instruction width is 64 bits.

A base instruction is represented as one 64-bit architectural instruction word.

The 64-bit format is the initial encoding foundation, not a restriction on all future instructions.

Instructions requiring additional information may use formally defined extension words.

The exact extension mechanism remains OPEN until encoding analysis and decoder verification are completed.

## 3.3 Proposed Base Encoding Structure

The initial encoding model contains the following logical fields:

| Field | Purpose |
|---|---|
| Opcode | Primary operation classification |
| Subopcode | Operation identification |
| Destination | Destination register or resource |
| Source A | First source operand |
| Source B | Second source operand |
| Modifier | Operation modifiers |
| Immediate | Embedded constant or offset |
| Extension | Extension identification or reserved encoding space |

These fields represent logical encoding responsibilities.

Their final bit positions and widths have NOT been frozen.

The encoding must be designed to avoid unnecessary decoder complexity and preserve sufficient space for future instruction families.

## 3.4 Instruction Classification

Every instruction must be identifiable by its architectural family.

The proposed primary families are:

- SCALAR
- VECTOR
- TENSOR
- MEMORY
- AGENT
- CONCURRENT
- CONTROL

The decoder must determine the instruction family before applying family-specific operand interpretation.

Reserved encodings must never silently acquire a different meaning in an existing ISA version.

## 3.5 Operand Model

Instructions may reference:

- General-purpose registers.
- Vector registers.
- Predicate registers.
- Immediate values.
- Memory addresses.
- Work descriptors.
- Agent contexts.
- Architectural control registers.

Operand interpretation depends on the instruction family.

An instruction must define the number, type, width, and access permissions of all its operands.

## 3.6 Register Operand Encoding

Register references must identify the architectural register class and register index.

The encoding design must support the proposed vector register set:

V0 through V31.

The physical implementation of the register file is not prescribed by the encoding specification.

The number and encoding of general-purpose and predicate registers remain OPEN.

## 3.7 Immediate Values

Immediate operands may be used for:

- Constants.
- Memory offsets.
- Vector lengths.
- Tensor dimensions.
- Control modifiers.
- Branch displacements.
- Synchronization parameters.

Immediate width and signedness must be explicitly defined for each instruction format.

Larger constants and complex parameters may require extension words or memory-resident descriptors.

## 3.8 Instruction Formats

The ISA will use family-specific instruction formats.

The proposed logical formats are:

### A. Scalar Format

For scalar arithmetic, logical operations, comparisons, and address calculations.

### B. Vector Format

For vector arithmetic, comparisons, masking, and data transformations.

### C. Tensor Format

For matrix and tensor operations, including references to tensor dimensions and numerical formats.

### D. Memory Format

For loads, stores, prefetch, memory synchronization, and DMA-related operations.

### E. Agent Format

For agent context management and execution control.

### F. Concurrent Format

For asynchronous submission, dependencies, events, barriers, and completion operations.

### G. Control Format

For branches, system control, exceptions, and architectural state management.

These are architectural format categories. Their binary layouts remain OPEN.

## 3.9 Extended Instructions

The architecture may define extended instruction sequences.

An extended instruction may contain:

- A base instruction word.
- One or more extension words.
- Additional immediate data.
- Extended operation parameters.

The extension mechanism must define:

1. How the decoder recognizes an extended instruction.
2. How many extension words are consumed.
3. How instruction boundaries are determined.
4. How invalid or incomplete sequences are handled.
5. How extensions interact with instruction fetching and control flow.

No extension encoding is considered final in this version.

## 3.10 Descriptor-Based Operations

Complex operations should not require every parameter to be encoded directly in an instruction word.

Tensor operations, DMA transfers, and multi-agent workloads may reference validated memory-resident descriptors.

The base instruction identifies the operation and the descriptor or submission resource.

Descriptor formats must be specified separately and must include validation, ownership, and error-reporting semantics.

## 3.11 Reserved Encodings

Reserved encoding values must be handled deterministically.

Unless an extension explicitly defines otherwise:

- Unsupported encodings must produce a defined illegal-instruction exception.
- Reserved fields must have defined required values.
- Implementations must not reinterpret reserved encodings as unrelated operations.
- Future extensions must preserve existing instruction meanings.

## 3.12 Decoder Requirements

A conforming decoder must:

- Identify instruction boundaries.
- Classify instruction families.
- Decode valid operands.
- Validate required fields.
- Detect unsupported instructions.
- Identify extension sequences.
- Report invalid encodings.
- Preserve architectural execution semantics.

Decoder implementations may differ internally.

Their externally observable behavior must remain compliant.

## 3.13 Encoding Compatibility

Every published ISA version must identify:

- Base encoding version.
- Supported instruction families.
- Supported extensions.
- Required architectural features.
- Optional architectural features.
- Reserved encoding ranges.

Future extensions must not break the interpretation of valid instructions in previously published versions.

## 3.14 Encoding Validation

Before encoding freeze, the N300 project must demonstrate:

1. A complete encoding map.
2. No unintended opcode collisions.
3. Unambiguous instruction boundaries.
4. Successful decoder implementation.
5. Golden Emulator compatibility.
6. Positive and negative decoding tests.
7. Extension compatibility tests.
8. Compiler integration tests.

## 3.15 Open Encoding Decisions

The following decisions remain OPEN:

- Exact opcode width.
- Exact subopcode width.
- Register field widths.
- Immediate field widths.
- Instruction extension mechanism.
- Variable-length versus fixed-length extended sequences.
- Branch encoding.
- Predicate encoding.
- Tensor descriptor references.
- Agent identifier representation.
- Reserved encoding allocation.
- Decoder complexity and implementation cost.

No binary encoding is frozen by this document.

---


# 4. ARCHITECTURAL STATE AND REGISTER MODEL

## 4.1 Architectural State

The N300 architectural state defines the processor-visible information required to execute instructions and maintain execution contexts.

The architectural state includes:

- Program Counter.
- General-Purpose Registers.
- Vector Registers.
- Predicate Registers.
- Architectural Status Registers.
- Control and Configuration Registers.
- Agent Context State.
- Exception State.

The architectural state must be independently maintained wherever execution isolation requires it.

## 4.2 Program Counter (PC)

The Program Counter identifies the architectural instruction address associated with an execution context.

The PC must support:

- Sequential instruction execution.
- Conditional control flow.
- Unconditional branches.
- Function and procedure calls, where supported.
- Exception entry and return.
- Defined instruction-extension boundaries.

The PC address width, alignment requirements, privilege behavior, and address translation rules remain OPEN.

## 4.3 General-Purpose Registers (GPR)

N300 defines a General-Purpose Register class for scalar computation and architectural control operations.

GPRs are intended to support:

- Integer arithmetic.
- Logical operations.
- Address generation.
- Loop control.
- Index calculations.
- Descriptor references.
- Agent and runtime parameters.

The following details remain OPEN:

- Number of GPRs.
- Register width.
- Register encoding.
- Reserved register conventions.
- Zero-register behavior.
- Calling convention.
- Context-switch behavior.

The final GPR organization must be evaluated against compiler requirements and instruction encoding efficiency.

## 4.4 Vector Register File (VRF)

The proposed N300 vector register architecture contains:

- 32 architectural vector registers.
- Register identifiers V0 through V31.
- 512 bits per architectural vector register.
- Independent logical register state per execution context.

The proposed logical capacity is:

32 × 512 bits = 16,384 bits.

This corresponds to 2,048 bytes (2 KiB) of vector register state per context.

This is an architectural capacity proposal, not a commitment to a specific physical register-file implementation.

## 4.5 Vector Register Semantics

Vector registers support operations involving multiple data elements.

The interpretation of a vector register depends on the active instruction and its element format.

Supported candidate formats include:

- FP32.
- BF16.
- FP16.
- FP8 E4M3.
- FP8 E5M2.
- FP6.
- FP4.
- INT8.
- INT4.
- INT2.

Ternary representations are under evaluation as a specialized extension.

The number of logical elements available in a 512-bit register depends on the selected element width.

Instruction-specific rules must define:

- Element interpretation.
- Active lanes.
- Masking behavior.
- Lane ordering.
- Result placement.
- Inactive-lane behavior.

No universal lane interpretation is assumed for all instructions.

## 4.6 Vector Register Access

The initial VRF implementation target proposes:

- Two logical read ports.
- One logical write port.

This is a preliminary microarchitectural target.

It does not define a mandatory physical implementation.

Banking, replication, bypass networks, multi-cycle access, and arbitration may be used if architectural behavior remains compliant.

The design must evaluate register-file area, timing, power, and execution-unit demand.

## 4.7 Predicate Registers

Predicate state supports conditional execution and vector lane selection.

Predicate registers may be used for:

- Conditional scalar operations.
- Vector masking.
- Select operations.
- Conditional updates.
- Control-flow decisions.

The following remain OPEN:

- Number of predicate registers.
- Predicate width.
- Predicate encoding.
- Mask granularity.
- Inactive-lane semantics.
- Predicate update rules.

Every instruction using predicate state must define its exact behavior.

## 4.8 Architectural Status Registers

N300 may define status registers for architectural execution conditions.

Candidate status information includes:

- Arithmetic condition state.
- Comparison results.
- Execution mode.
- Exception state.
- Instruction completion state.
- Synchronization status.

The final status-register organization remains OPEN.

Status updates must be explicitly specified for every instruction that modifies architectural status.

## 4.9 Control and Configuration Registers

Control and configuration registers provide access to architectural execution settings.

Candidate categories include:

- ISA capability information.
- Enabled architectural extensions.
- Execution configuration.
- Memory configuration.
- Agent configuration.
- Performance monitoring controls.
- Exception configuration.
- Privilege and protection controls.

The exact register map, access permissions, reset values, and read/write behavior must be formally specified before implementation freeze.

## 4.10 Agent Context State

Each independently protected agent context must maintain the architectural state required for its execution.

The proposed context state includes:

- Agent identifier.
- Program Counter.
- General-Purpose Registers.
- Vector Registers.
- Predicate Registers.
- Architectural Status.
- Control State.
- Memory Permissions.
- Execution State.
- Exception State.
- Synchronization State.
- Work Ownership Information.

Context switching must preserve all architecturally required state.

An implementation may use physical registers, register renaming, memory-backed context storage, or other mechanisms.

The physical implementation must preserve architectural isolation and correctness.

## 4.11 Context Isolation

Architectural state belonging to one protected agent must not become directly accessible to another agent without explicit authorization.

Isolation requirements apply to:

- Register state.
- Memory permissions.
- Work descriptors.
- DMA operations.
- Synchronization resources.
- Exception information.

Context transitions must prevent unauthorized state exposure.

## 4.12 Register Reset and Initialization

The architecture must define reset and initialization behavior for all architectural state.

The following must be specified:

- Initial Program Counter.
- Initial register state.
- Predicate initialization.
- Status initialization.
- Agent context initialization.
- Exception initialization.
- Privileged configuration initialization.

No software-visible register value may be assumed to have a particular reset value unless explicitly defined by the ISA or platform specification.

## 4.13 Register State and Exceptions

Exceptions must preserve sufficient architectural information to support diagnosis and recovery.

The architecture must define:

- Faulting instruction address.
- Exception cause.
- Relevant operand or memory information.
- Context identity.
- Restartability.
- State preservation.
- Exception return behavior.

The exact exception register layout remains OPEN.

## 4.14 Register Model Validation

Before architectural freeze, the project must demonstrate:

1. Complete architectural register definitions.
2. Unambiguous register access semantics.
3. Correct context isolation.
4. Correct context save and restore.
5. Defined reset behavior.
6. Defined exception-state preservation.
7. Compiler register-allocation compatibility.
8. Golden Emulator register-state agreement.

## 4.15 Open Register Decisions

The following decisions remain OPEN:

- GPR count and width.
- Predicate register count and width.
- Status register definitions.
- Control register map.
- PC width and alignment.
- Vector lane ordering.
- Vector masking semantics.
- VRF physical organization.
- VRF banking and access scheduling.
- Context storage implementation.
- Maximum resident contexts.
- Reset values.
- Exception register organization.

The proposed 32 × 512-bit vector register architecture remains subject to implementation and verification.

---


# 5. SCALAR INSTRUCTION SET

## 5.1. Purpose

The SCALAR instruction family defines the fundamental integer computation and scalar control capabilities of the N300 architecture.

SCALAR instructions provide the computational foundation required by:

- General-purpose execution.
- Address calculation.
- Program control flow.
- Compiler-generated operations.
- Runtime services.
- Agent execution.
- Vector and tensor workload preparation.
- Memory management and indexing.

The SCALAR instruction family must provide deterministic mathematical behavior and explicit operand semantics.

No instruction encoding or binary opcode is assigned by this section.

## 5.2. Scalar Data Model

The proposed N300 scalar data model uses 64-bit General-Purpose Registers.

Each scalar register contains 64 bits.

Scalar integer operands may be interpreted as:

- Signed 64-bit integers.
- Unsigned 64-bit integers.
- 64-bit Boolean bit patterns.
- Unsigned address values.

Signed integers use two's complement representation.

The following mathematical domains are defined:

Unsigned:

0 to 2^64 - 1

Signed:

-2^63 to 2^63 - 1

Unless explicitly stated otherwise, scalar arithmetic operates on 64-bit values.

The proposed 64-bit scalar model must be reconciled with the final GPR and PC definitions in Section 4 before architectural freeze.

## 5.3. Operand Model

Scalar instructions may use:

- One source register.
- Two source registers.
- Three register operands.
- Immediate constants.
- Program Counter references.
- Predicate results, where explicitly defined.

The general operation model is:

DESTINATION = OPERATION(SOURCE_A, SOURCE_B)

Instructions must define:

1. Source operand interpretation.
2. Destination operand.
3. Result width.
4. Signedness.
5. Overflow behavior.
6. Exception conditions.
7. Architectural state modifications.

Unless otherwise specified, source operands are read before the destination register is updated.

An instruction must not introduce undocumented side effects.

## 5.4. Integer Arithmetic Instructions

The SCALAR arithmetic group provides basic integer computation.

### 5.4.1. Addition

ADD

Mathematical operation:

R[d] = (R[a] + R[b]) mod 2^64

ADD computes the sum of two 64-bit operands.

The result is the least significant 64 bits of the mathematical sum.

Unsigned and signed interpretations use the same underlying bitwise operation.

Arithmetic overflow does not generate an exception.

### 5.4.2. Subtraction

SUB

Mathematical operation:

R[d] = (R[a] - R[b]) mod 2^64

SUB subtracts the second operand from the first.

The result is represented using the least significant 64 bits.

Arithmetic underflow and overflow wrap modulo 2^64.

### 5.4.3. Multiplication

MUL

Mathematical operation:

P = R[a] × R[b]

R[d] = P mod 2^64

MUL performs a 64-bit integer multiplication and writes the least significant 64 bits of the mathematical product.

The architecture may also support the following multiplication variants:

MULH:
Returns the upper 64 bits of a signed × signed 128-bit product.

MULHU:
Returns the upper 64 bits of an unsigned × unsigned 128-bit product.

MULHSU:
Returns the upper 64 bits of a signed × unsigned 128-bit product.

All multiplication variants must define their signedness independently.

The high-product operations are included to support extended integer arithmetic, cryptographic software, address calculations, and numerical algorithms.

## 5.5. Integer Division Instructions

Integer division is part of the proposed SCALAR instruction set.

The architecture defines four operations.

### 5.5.1. Signed Division

DIV

R[d] = trunc_toward_zero(R[a] / R[b])

Both operands are interpreted as signed two's complement integers.

The quotient is rounded toward zero.

### 5.5.2. Unsigned Division

DIVU

R[d] = floor(U[a] / U[b])

Both operands are interpreted as unsigned integers.

### 5.5.3. Signed Remainder

REM

R[d] = R[a] - DIV(R[a], R[b]) × R[b]

The remainder has the sign of the dividend when nonzero.

### 5.5.4. Unsigned Remainder

REMU

R[d] = U[a] mod U[b]

The result is always an unsigned remainder.

### 5.5.5. Division Exceptions

The following conditions generate defined synchronous arithmetic exceptions:

- Division by zero.
- Signed division overflow.

Signed division overflow occurs when:

R[a] = -2^63

R[b] = -1

The mathematical quotient cannot be represented in signed 64-bit format.

When an arithmetic exception occurs:

- The destination register remains unchanged.
- The faulting instruction is identified.
- The exception cause is reported.
- Architectural execution follows the exception-handling rules.

The exception must be precise and restartable according to the architectural exception model.

### 5.5.6. Division Implementation

The ISA defines mathematical behavior, not execution latency.

Implementations may use:

- Iterative integer dividers.
- Pipelined division units.
- Dedicated arithmetic hardware.
- Other equivalent implementations.

The result must remain architecturally identical.

## 5.6. Logical Instructions

The logical instruction group operates independently on the 64 individual bits of its operands.

### 5.6.1. AND

AND

R[d] = R[a] AND R[b]

Each result bit is 1 only when both corresponding input bits are 1.

### 5.6.2. OR

OR

R[d] = R[a] OR R[b]

Each result bit is 1 when at least one corresponding input bit is 1.

### 5.6.3. Exclusive OR

XOR

R[d] = R[a] XOR R[b]

Each result bit is 1 when the corresponding input bits differ.

### 5.6.4. Bitwise Inversion

NOT

R[d] = NOT R[a]

Every bit is inverted independently.

### 5.6.5. Logical Immediate Operations

The architecture may support immediate variants:

ANDI
ORI
XORI

The immediate value must be extended to 64 bits according to its explicitly defined signedness and extension rule.

## 5.7. Shift Instructions

N300 defines three fundamental scalar shift operations.

### 5.7.1. Logical Left Shift

SLL

R[d] = R[a] << SHAMT

Bits shifted beyond bit 63 are discarded.

Vacated lower bits are filled with zeros.

### 5.7.2. Logical Right Shift

SRL

R[d] = unsigned(R[a]) >> SHAMT

Vacated upper bits are filled with zeros.

### 5.7.3. Arithmetic Right Shift

SRA

R[d] = signed(R[a]) >> SHAMT

Vacated upper bits are filled with copies of the original sign bit.

### 5.7.4. Shift Amount

For all 64-bit scalar shifts:

SHAMT = shift operand AND 0x3F

Therefore, the effective shift amount is between 0 and 63.

A shift by zero preserves the original operand.

The shift operation does not modify status flags.

## 5.8. Scalar Comparison Instructions

Scalar comparisons produce an explicit Boolean result.

The destination receives:

1 = TRUE

0 = FALSE

No implicit condition flags are required.

The architecture defines the following comparisons.

### 5.8.1. Equality

SEQ

R[d] = (R[a] == R[b]) ? 1 : 0

### 5.8.2. Inequality

SNE

R[d] = (R[a] != R[b]) ? 1 : 0

### 5.8.3. Signed Less Than

SLT

R[d] = (signed(R[a]) < signed(R[b])) ? 1 : 0

### 5.8.4. Signed Less Than or Equal

SLE

R[d] = (signed(R[a]) <= signed(R[b])) ? 1 : 0

### 5.8.5. Unsigned Less Than

SLTU

R[d] = (unsigned(R[a]) < unsigned(R[b])) ? 1 : 0

### 5.8.6. Unsigned Less Than or Equal

SLEU

R[d] = (unsigned(R[a]) <= unsigned(R[b])) ? 1 : 0

### 5.8.7. Greater Than Comparisons

Greater-than comparisons may be implemented through operand reversal of the corresponding less-than operations.

The compiler may use canonical comparisons to avoid unnecessary instruction duplication.

## 5.9. Scalar Immediate Operations

Scalar instructions may accept immediate constants.

The immediate operand is converted into a 64-bit value before the operation.

The conversion rule must be explicitly defined by the final instruction format.

Immediate operations may support:

- Addition.
- Subtraction.
- Logical AND.
- Logical OR.
- Logical XOR.
- Comparisons.
- Shifts.

The maximum immediate width remains dependent on the final encoding design.

No immediate field size is frozen by this section.

## 5.10. Address Calculation Instructions

The SCALAR domain supports address calculation independently of memory access.

### 5.10.1. Effective Address Calculation

LEA

EA = R[base] + sign_extend(offset)

R[d] = EA

LEA calculates an effective address without accessing memory.

The operation does not:

- Read memory.
- Write memory.
- Trigger memory-side effects.
- Submit DMA operations.
- Modify memory permissions.

### 5.10.2. Address Arithmetic

Address arithmetic uses unsigned 64-bit address values under the proposed baseline model.

The effective address calculation must detect arithmetic overflow.

An address calculation that exceeds the supported address representation must produce a defined address arithmetic exception rather than silently wrapping into an unrelated address.

### 5.10.3. Separation of Responsibilities

SCALAR defines address generation.

MEMORY defines:

- Loads.
- Stores.
- Memory protection.
- Address translation.
- Alignment validation.
- Memory ordering.
- DMA operations.

The effective address produced by SCALAR must be validated by the applicable memory subsystem before memory access.

## 5.11. Conditional Branch Instructions

The SCALAR control-flow group defines conditional branches.

Branch conditions are evaluated directly from source operands.

The following operations are defined:

BEQ:
Branch if operands are equal.

BNE:
Branch if operands are not equal.

BLT:
Branch if the first operand is signed less than the second.

BGE:
Branch if the first operand is signed greater than or equal to the second.

BLTU:
Branch if the first operand is unsigned less than the second.

BGEU:
Branch if the first operand is unsigned greater than or equal to the second.

### 5.11.1. Branch Target Calculation

The branch target is calculated as:

TARGET = PC_NEXT + sign_extend(displacement)

PC_NEXT identifies the address immediately following the complete branch instruction.

The displacement is interpreted as a signed byte displacement.

The target must satisfy the architectural instruction alignment requirements.

An invalid target must generate a defined instruction-address exception.

### 5.11.2. Branch Behavior

If the condition is TRUE:

PC = TARGET

Otherwise:

PC = PC_NEXT

Branches have no architectural delay slots.

The architecture does not require software-visible branch delay instructions.

## 5.12. Unconditional Control-Flow Instructions

The SCALAR instruction family supports direct and indirect control transfers.

### 5.12.1. Direct Jump

JMP

PC = PC_NEXT + sign_extend(displacement)

JMP transfers execution to a PC-relative destination.

### 5.12.2. Indirect Jump

JMPR

PC = R[base] + sign_extend(offset)

JMPR transfers execution to an address calculated from a source register and signed displacement.

### 5.12.3. Function Call

CALL

R[d] = PC_NEXT

PC = PC_NEXT + sign_extend(displacement)

CALL stores the return address in an explicitly selected destination register before transferring execution.

The destination register must not be implicitly selected by undocumented conventions.

### 5.12.4. Indirect Function Call

CALLR

R[d] = PC_NEXT

PC = R[base] + sign_extend(offset)

### 5.12.5. Return

RET

PC = R[base]

RET transfers execution to an address held in a general-purpose register.

The register containing the return address is explicitly specified.

### 5.12.6. Control-Flow Integrity

All control transfers must respect:

- Execution permissions.
- Instruction alignment.
- Address validity.
- Agent execution isolation.
- Applicable privilege restrictions.

Invalid control-flow targets must generate defined architectural exceptions.

## 5.13. Architectural State and Side Effects

SCALAR instructions must follow deterministic state-update rules.

Unless explicitly specified otherwise:

- Source registers are not modified.
- Destination registers receive the defined result.
- Unrelated registers remain unchanged.
- No implicit status flags are modified.
- No memory operation is initiated.
- No other agent's architectural state is modified.

Instructions that generate exceptions must follow precise exception semantics.

An instruction must never partially update architectural state before reporting an exception unless its semantics explicitly permit that behavior.

## 5.14. Scalar Execution and Concurrency

SCALAR instructions must support the N300 AI-Concurrent execution model.

Independent scalar instructions may execute concurrently when:

- Their dependencies permit execution.
- Their architectural state is independent.
- No ordering requirement is violated.
- Required hardware resources are available.

The ISA does not require a specific scalar pipeline implementation.

Implementations may use:

- In-order execution.
- Out-of-order execution.
- Multiple arithmetic units.
- Pipelined execution.
- Register renaming.
- Execution scheduling.

The architectural results must remain deterministic.

Each protected agent must observe its own architecturally defined scalar state.

SCALAR execution must not compromise agent isolation.

## 5.15. Scalar Instruction Families Summary

The proposed SCALAR instruction inventory is:

| Category | Instructions |
|---|---|
| Addition | ADD |
| Subtraction | SUB |
| Multiplication | MUL, MULH, MULHU, MULHSU |
| Division | DIV, DIVU |
| Remainder | REM, REMU |
| Logical | AND, OR, XOR, NOT |
| Logical immediate | ANDI, ORI, XORI |
| Shifts | SLL, SRL, SRA |
| Comparisons | SEQ, SNE, SLT, SLE, SLTU, SLEU |
| Address calculation | LEA |
| Conditional branches | BEQ, BNE, BLT, BGE, BLTU, BGEU |
| Unconditional jumps | JMP, JMPR |
| Function calls | CALL, CALLR |
| Function return | RET |

The listed names are architectural mnemonic proposals.

They are not binary opcode assignments.

## 5.16. Scalar Verification Requirements

The SCALAR instruction family must be validated through the N300 Golden Emulator.

Verification must include:

1. Addition boundary conditions.
2. Subtraction boundary conditions.
3. Signed and unsigned multiplication.
4. High-product multiplication.
5. Signed division.
6. Unsigned division.
7. Division by zero.
8. Signed division overflow.
9. Signed and unsigned remainder.
10. Logical operation correctness.
11. Shift boundary conditions.
12. Signed and unsigned comparisons.
13. Immediate operand extension.
14. Effective address calculation.
15. Address arithmetic overflow.
16. Conditional branch correctness.
17. Direct and indirect jumps.
18. Function call and return behavior.
19. Invalid control-flow target handling.
20. Precise exception behavior.
21. Concurrent scalar execution.
22. Agent state isolation.

All operations must have reproducible reference tests.

The emulator, compiler, and hardware implementations must produce identical architectural results.

## 5.17. Open Architectural Decisions

The following decisions remain OPEN pending formal architectural approval:

- Final GPR count.
- Confirmation of 64-bit GPR width.
- Zero-register behavior.
- Register naming conventions.
- Final PC width.
- Instruction alignment requirements.
- Immediate operand widths.
- Predicate integration.
- Address translation model.
- Privilege-level interaction.
- Exception cause identifiers.
- Division implementation requirements.
- Branch displacement limits.
- Calling convention.
- Optional scalar extensions.

These decisions must be reconciled with Sections 3 and 4 before the SCALAR instruction family is frozen.

## 5.18. Scalar Architectural Closure Criteria

SCALAR may be considered architecturally complete when:

1. Mathematical semantics are approved.
2. Operand widths are finalized.
3. Signed and unsigned behavior is unambiguous.
4. Arithmetic exceptions are defined.
5. Address calculations are deterministic.
6. Control-flow semantics are complete.
7. Golden Emulator tests pass.
8. Compiler integration is verified.
9. No unresolved semantic contradictions remain.

Binary encoding allocation is explicitly excluded from this closure stage.

The final instruction encoding map will be designed only after the architectural behavior of SCALAR, VECTOR, and TENSOR has been established.

---

END OF SECTION 5



