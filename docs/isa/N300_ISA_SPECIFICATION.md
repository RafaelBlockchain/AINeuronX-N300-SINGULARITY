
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


# 6. VECTOR INSTRUCTION SET

## 6.1. Purpose

The VECTOR instruction family defines native parallel computation across multiple data elements stored in the N300 architectural vector register file.

VECTOR instructions provide the computational foundation for:

- Data-parallel integer arithmetic.
- Floating-point vector computation.
- AI inference and numerical preprocessing.
- Parallel comparisons and predicate generation.
- Vector logical operations.
- Data conversion and format transformation.
- Vector reductions.
- Element selection and permutation.
- High-throughput execution across independent data elements.

The VECTOR instruction family must provide deterministic element-level semantics while supporting the N300 AI-Concurrent execution model.

VECTOR operations execute on architectural vector registers defined in Section 4.

No binary opcode assignments are introduced by this section.

## 6.2. Vector Architectural Data Model

The proposed N300 Vector Register File contains:

- 32 architectural vector registers.
- Register identifiers V0 through V31.
- 512 bits per architectural vector register.
- Independent logical register state per protected execution context.

Each vector register contains 512 bits of architectural data.

The number of logical elements depends on the selected element width.

For a vector register width of 512 bits:

| Element Width | Elements per Register |
|---|---:|
| 32 bits | 16 |
| 16 bits | 32 |
| 8 bits | 64 |
| 6 bits | 85 complete elements, with 2 bits remaining |
| 4 bits | 128 |
| 2 bits | 256 |

Formats whose width does not divide 512 require explicitly defined packing and lane rules.

The treatment of incomplete elements must be specified before such formats become mandatory architectural features.

## 6.3. Vector Element Formats

The proposed VECTOR architecture supports the following candidate element formats:

| Format | Element Width | Interpretation |
|---|---:|---|
| FP32 | 32 bits | 32-bit floating point |
| BF16 | 16 bits | Brain floating point |
| FP16 | 16 bits | 16-bit floating point |
| FP8 E4M3 | 8 bits | 8-bit floating point |
| FP8 E5M2 | 8 bits | 8-bit floating point |
| FP6 | 6 bits | 6-bit floating point |
| FP4 | 4 bits | 4-bit floating point |
| INT8 | 8 bits | Signed or unsigned integer |
| INT4 | 4 bits | Signed or unsigned integer |
| INT2 | 2 bits | Signed or unsigned integer |

Ternary representations remain under evaluation.

The selected element format determines:

- Element width.
- Signedness, where applicable.
- Numerical interpretation.
- Arithmetic behavior.
- Conversion rules.
- Rounding behavior.
- Exceptional-value behavior.

An instruction must explicitly identify or inherit an unambiguous element format.

No implementation may silently reinterpret a vector register using a different format.

## 6.4. Vector Lane Model

A vector register is logically divided into lanes.

Each lane contains one element of the selected format.

For element width W:

LANE_COUNT = floor(512 / W)

For formats that divide 512 exactly, all bits belong to complete lanes.

The canonical logical lane ordering is:

- Lane 0 occupies the least significant element position.
- Lane 1 occupies the next element position.
- Subsequent lanes increase toward the most significant bits.

For element width W:

LANE[i] = V[W × i + W - 1 : W × i]

This lane-ordering rule establishes a common interpretation for register reads, writes, arithmetic, comparisons, and conversions.

Formats with non-divisor widths require a separately approved packing specification.

Lane ordering must be identical in the Golden Emulator, compiler, and hardware implementations.

## 6.5. Vector Operand Model

VECTOR instructions may reference:

- One source vector register.
- Two source vector registers.
- Three source vector registers.
- One destination vector register.
- One or more predicate operands.
- Scalar operands.
- Immediate constants.
- Explicit element-format modifiers.

The general operation model is:

V[d][i] = OPERATION(V[a][i], V[b][i])

Where:

- V[d] is the destination vector register.
- V[a] is the first source vector register.
- V[b] is the second source vector register.
- i identifies the logical lane.

Each instruction must define:

1. Source register requirements.
2. Destination register.
3. Element format.
4. Signedness.
5. Lane count.
6. Predicate behavior.
7. Result format.
8. Rounding behavior, where applicable.
9. Exception behavior.
10. Architectural state modifications.

Unless explicitly specified otherwise, all source operands are read before destination updates.

## 6.6. Vector Arithmetic Instructions

The vector arithmetic group performs independent arithmetic operations across corresponding lanes.

### 6.6.1. Vector Addition

VADD

For each active lane:

V[d][i] = V[a][i] + V[b][i]

The operation applies the selected integer or floating-point element interpretation.

Integer addition follows the selected element width.

For non-saturating integer addition:

RESULT = (A + B) mod 2^W

Where W is the element width.

Signed and unsigned integer addition use the same underlying bitwise result.

### 6.6.2. Vector Subtraction

VSUB

For each active lane:

V[d][i] = V[a][i] - V[b][i]

Non-saturating integer subtraction follows:

RESULT = (A - B) mod 2^W

### 6.6.3. Vector Multiplication

VMUL

For each active lane:

V[d][i] = V[a][i] × V[b][i]

The result is represented using the destination element format.

Integer multiplication must define whether the operation retains the low W bits or uses a wider destination operation.

The baseline VMUL operation retains the low W bits for integer formats.

Wider multiplication results require separately defined instructions.

### 6.6.4. Vector Division

VDIV

For each active lane:

V[d][i] = V[a][i] / V[b][i]

Division is supported only for element formats with a defined division profile.

Integer division must distinguish signed and unsigned interpretations.

Floating-point division must follow the applicable floating-point numerical profile.

Division by zero must produce the defined element-level result or exception behavior for the selected format.

The exact floating-point exception and special-value rules remain subject to the numerical profile defined for each format.

### 6.6.5. Vector Minimum and Maximum

VMIN

V[d][i] = min(V[a][i], V[b][i])

VMAX

V[d][i] = max(V[a][i], V[b][i])

The comparison interpretation must follow the selected element format.

Floating-point NaN behavior must be defined by the applicable numerical profile.

### 6.6.6. Saturating Arithmetic

The architecture may provide explicit saturating operations:

VADDSAT

VSUBSAT

For signed integer elements, the result is clamped to the representable signed range.

For unsigned integer elements, the result is clamped to the representable unsigned range.

Saturation must never occur implicitly in ordinary VADD or VSUB operations.

The exact instruction inventory remains subject to architectural approval.

## 6.7. Vector Logical Instructions

The vector logical group performs bitwise operations independently on corresponding elements or register bits.

### 6.7.1. Vector AND

VAND

V[d] = V[a] AND V[b]

### 6.7.2. Vector OR

VOR

V[d] = V[a] OR V[b]

### 6.7.3. Vector XOR

VXOR

V[d] = V[a] XOR V[b]

### 6.7.4. Vector NOT

VNOT

V[d] = NOT V[a]

Logical operations operate on the full 512-bit register representation.

They do not interpret floating-point values numerically.

## 6.8. Vector Shift Instructions

The VECTOR architecture defines element-wise shift operations.

### 6.8.1. Logical Left Shift

VSLL

For each active lane:

RESULT[i] = A[i] << SHAMT[i]

Bits shifted beyond the element width are discarded.

Vacated lower bits are filled with zeros.

### 6.8.2. Logical Right Shift

VSRL

For each active lane:

RESULT[i] = unsigned(A[i]) >> SHAMT[i]

Vacated upper bits are filled with zeros.

### 6.8.3. Arithmetic Right Shift

VSRA

For each active lane:

RESULT[i] = signed(A[i]) >> SHAMT[i]

Vacated upper bits are filled with copies of the sign bit.

### 6.8.4. Shift Amount

The effective shift amount is limited to the selected element width.

For an element width W:

SHAMT[i] = INPUT_SHAMT[i] mod W

The exact immediate and register-based shift operand formats remain dependent on final instruction encoding.

## 6.9. Vector Comparison Instructions

Vector comparisons evaluate corresponding elements independently.

Comparison instructions produce predicate results rather than ordinary arithmetic vector values.

The proposed operations are:

### 6.9.1. Equality

VCMPEQ

P[d][i] = (V[a][i] == V[b][i])

### 6.9.2. Inequality

VCMPNE

P[d][i] = (V[a][i] != V[b][i])

### 6.9.3. Signed Less Than

VCMPLT

P[d][i] = (signed(V[a][i]) < signed(V[b][i]))

### 6.9.4. Signed Greater Than or Equal

VCMPGE

P[d][i] = (signed(V[a][i]) >= signed(V[b][i]))

### 6.9.5. Unsigned Less Than

VCMPLTU

P[d][i] = (unsigned(V[a][i]) < unsigned(V[b][i]))

### 6.9.6. Unsigned Greater Than or Equal

VCMPGEU

P[d][i] = (unsigned(V[a][i]) >= unsigned(V[b][i]))

Each comparison produces one logical Boolean result per lane.

The architectural representation and physical organization of predicate registers remain OPEN.

Floating-point comparison behavior, including NaN handling and ordered versus unordered comparisons, must be defined by the applicable numerical profile.

## 6.10. Predicate and Masking Model

Predicate state controls whether individual vector lanes participate in an operation.

A predicate contains one logical Boolean condition per lane.

For each lane:

P[i] = 1 means the lane is active.

P[i] = 0 means the lane is inactive.

Predicate registers must be independently maintained within each protected execution context.

### 6.10.1. Masked Vector Execution

A masked vector instruction evaluates only active lanes.

The baseline masked destination rule is merge behavior:

IF P[i] = 1:
    V[d][i] = RESULT[i]

IF P[i] = 0:
    V[d][i] = OLD_V[d][i]

Inactive lanes preserve their previous destination values.

This rule applies unless an instruction explicitly specifies a different inactive-lane policy.

### 6.10.2. Unmasked Execution

An unmasked vector instruction treats every logical lane as active.

### 6.10.3. Predicate Generation

Vector comparisons generate predicate results.

Predicate generation must not modify unrelated predicate registers.

### 6.10.4. Predicate Logical Operations

The architecture may support:

PAND
POR
PXOR
PNOT

These operations combine predicate conditions element by element.

The final predicate instruction inventory remains OPEN.

### 6.10.5. Predicate Initialization

Predicate state must have explicitly defined initialization and context-switch behavior.

No predicate value may be assumed to be initialized unless the architecture or execution environment explicitly guarantees it.

## 6.11. Vector Selection Instructions

Vector selection allows data-dependent selection between two vector sources.

### 6.11.1. Predicate Selection

VSEL

For each lane:

IF P[i] = 1:
    V[d][i] = V[a][i]

ELSE:
    V[d][i] = V[b][i]

The predicate must have a lane count compatible with the selected vector element format.

### 6.11.2. Scalar-Controlled Selection

The architecture may support scalar-controlled selection where a single scalar condition selects between vector sources.

The precise operand form remains OPEN.

Selection instructions must not access memory or modify predicate state unless explicitly specified.

## 6.12. Vector Conversion Instructions

Vector conversion instructions transform elements between supported numerical formats.

The proposed conversion operation is:

VCONV

For each active lane:

V[d][i] = CONVERT(V[a][i], SOURCE_FORMAT, DESTINATION_FORMAT)

Conversions may include:

- FP32 to FP16.
- FP32 to BF16.
- FP16 to FP32.
- BF16 to FP32.
- FP16 to BF16.
- BF16 to FP16.
- FP16 to FP8.
- BF16 to FP8.
- FP8 to FP16.
- FP8 to BF16.
- FP8 to FP32.
- Integer to floating point.
- Floating point to integer.
- Integer width conversion.
- Signed to unsigned conversion.
- Unsigned to signed conversion.

Every conversion must define:

1. Source format.
2. Destination format.
3. Rounding mode.
4. Overflow behavior.
5. Underflow behavior.
6. NaN handling, where applicable.
7. Infinity handling, where applicable.
8. Saturation behavior, where applicable.

The default rounding mode must be explicitly specified by the numerical profile.

Conversion behavior must not depend on implementation-specific defaults.

## 6.13. Vector Reduction Instructions

Vector reductions combine multiple lanes into one result.

The proposed reduction operations are:

### 6.13.1. Sum Reduction

VREDSUM

RESULT = SUM(V[a][i])

The operation combines all active lanes.

### 6.13.2. Minimum Reduction

VREDMIN

RESULT = MIN(V[a][i])

### 6.13.3. Maximum Reduction

VREDMAX

RESULT = MAX(V[a][i])

### 6.13.4. Product Reduction

VREDMUL

RESULT = PRODUCT(V[a][i])

### 6.13.5. Logical Reduction

VREDAND

RESULT = AND of all active predicate or logical elements.

VREDOR

RESULT = OR of all active predicate or logical elements.

Reduction operations must define:

- The selected lane set.
- The accumulation format.
- The result format.
- The reduction identity.
- The behavior when no lanes are active.
- The order or reproducibility requirements.
- Floating-point rounding behavior.

For floating-point reductions, implementations must follow the specified numerical reproducibility profile.

The architecture may permit different internal reduction trees only when the defined numerical profile allows the resulting differences.

The destination may be a scalar register or another explicitly defined architectural result resource.

The final destination convention remains OPEN.

## 6.14. Vector Permutation and Rearrangement

The VECTOR architecture may support lane rearrangement operations.

Candidate operations include:

VREV:
Reverse the order of logical elements.

VDUP:
Duplicate a selected element across destination lanes.

VSHUFFLE:
Rearrange elements according to an explicitly supplied selection pattern.

VZIP:
Interleave elements from two source vectors.

VUNZIP:
Separate interleaved elements into destination vectors.

These operations must define:

- Source lane selection.
- Destination lane mapping.
- Out-of-range index behavior.
- Predicate interaction.
- Element-format preservation.
- Register overlap behavior.

The exact instruction inventory and operand representation remain OPEN.

Permutation operations must remain independent of memory access semantics.

## 6.15. Vector Scalar Operations

The VECTOR family may accept a scalar operand for operations involving one scalar and one vector.

The proposed operation model is:

V[d][i] = OPERATION(V[a][i], R[s])

Candidate operations include:

VADDS
VSUBS
VMULS
VDIVS
VANDS
VORS
VXORS

The scalar operand must be converted or interpreted according to the instruction's explicitly defined element format.

The conversion must not silently lose information.

The exact scalar operand encoding and supported conversion rules remain OPEN.

## 6.16. Vector Immediate Operations

Vector instructions may accept immediate operands.

Immediate values may be used for:

- Arithmetic constants.
- Logical masks.
- Shift amounts.
- Comparison thresholds.
- Element selection.
- Permutation controls.
- Conversion modifiers.

Immediate values must be extended or interpreted according to explicitly defined instruction semantics.

The maximum immediate width and encoding representation remain OPEN.

## 6.17. Vector Execution Semantics

A vector instruction operates on the logical lanes selected by its element format and predicate.

For a vector operation with N lanes:

FOR EACH lane i IN [0, N):

    IF lane i is active:
        Evaluate the instruction for lane i.
        Produce the lane result.
        Commit the result according to instruction semantics.

    ELSE:
        Preserve the previous destination lane.

The implementation may execute lanes:

- Sequentially.
- In parallel.
- In multiple execution groups.
- Through pipelined vector units.
- Through distributed execution resources.

The physical execution strategy is implementation-defined.

The architectural result must be equivalent to the defined lane-level operation.

## 6.18. Vector Exceptions and Fault Behavior

Vector instructions must define their exception behavior.

Potential exception conditions include:

- Invalid element format.
- Unsupported operation.
- Invalid predicate operand.
- Invalid conversion.
- Integer division by zero.
- Floating-point exceptional conditions.
- Invalid architectural register reference.
- Unsupported lane configuration.

The architecture must distinguish between:

- Instruction-level exceptions.
- Lane-level numerical exceptions.
- Execution-resource failures.

The baseline rule for instruction-level validation failures is:

- The instruction must not partially commit destination results.
- The faulting instruction must be identified.
- The applicable exception cause must be reported.

Lane-level floating-point exceptions require a numerical exception model that defines whether results are committed, whether exceptions are accumulated, and how software observes them.

That model remains OPEN pending the numerical architecture specification.

Masked inactive lanes must not generate arithmetic exceptions from operations that are not evaluated.

## 6.19. Vector Register Overlap

Vector instructions may use the same architectural register as both a source and destination when the instruction semantics permit it.

For example:

VADD V0, V0, V1

The instruction must read the original source values before committing destination results.

Instructions involving multiple destinations must define their commit behavior explicitly.

No implementation may expose intermediate lane updates as architectural results.

## 6.20. Vector Execution and Concurrency

VECTOR execution is a native component of the N300 AI-Concurrent architecture.

Independent vector operations may execute concurrently when:

- Their register dependencies permit execution.
- Their predicate dependencies are satisfied.
- No synchronization requirement is violated.
- Required execution resources are available.
- Agent isolation is maintained.

The architecture does not require a specific number of physical vector execution units.

Implementations may use:

- SIMD pipelines.
- Multiple vector arithmetic units.
- Shared execution resources.
- Dedicated conversion units.
- Pipelined reductions.
- Scheduled vector execution groups.

The architectural result must remain compliant with the defined instruction semantics.

Independent protected agents must not observe or modify one another's vector register state without explicit authorization.

## 6.21. Vector Memory Separation

VECTOR instructions define computation on architectural vector operands.

They do not independently define memory access.

The MEMORY instruction family is responsible for:

- Vector loads.
- Vector stores.
- Gather operations involving memory.
- Scatter operations involving memory.
- Memory alignment.
- Address translation.
- Memory protection.
- Memory ordering.
- DMA operations.
- Cache and memory visibility rules.

A VECTOR operation must not perform undocumented memory accesses.

Any future vector instruction that interacts with memory must be specified jointly with the MEMORY architecture.

## 6.22. Vector Instruction Families Summary

The proposed VECTOR instruction inventory is:

| Category | Instructions |
|---|---|
| Arithmetic | VADD, VSUB, VMUL, VDIV |
| Minimum and maximum | VMIN, VMAX |
| Saturating arithmetic | VADDSAT, VSUBSAT |
| Logical | VAND, VOR, VXOR, VNOT |
| Shifts | VSLL, VSRL, VSRA |
| Comparisons | VCMPEQ, VCMPNE, VCMPLT, VCMPGE, VCMPLTU, VCMPGEU |
| Predicate logical | PAND, POR, PXOR, PNOT |
| Selection | VSEL |
| Conversion | VCONV |
| Reductions | VREDSUM, VREDMIN, VREDMAX,
VREDMUL, VREDAND, VREDOR |
| Rearrangement | VREV, VDUP, VSHUFFLE, VZIP, VUNZIP |
| Scalar-vector | VADDS, VSUBS, VMULS, VDIVS, VANDS, VORS, VXORS |

The listed mnemonics are architectural proposals.

They do not represent binary opcode assignments.

Optional operations must be identified through architectural capability discovery before software uses them.

## 6.23. Vector Verification Requirements

The VECTOR instruction family must be validated through the N300 Golden Emulator.

Verification must include:

1. Correct interpretation of 512-bit vector registers.
2. Correct lane ordering.
3. Correct element packing.
4. Integer arithmetic across supported widths.
5. Signed and unsigned arithmetic.
6. Multiplication boundary conditions.
7. Division and remainder behavior.
8. Logical operation correctness.
9. Shift boundary conditions.
10. Comparison correctness.
11. Predicate generation.
12. Masked execution.
13. Inactive-lane preservation.
14. Predicate logical operations.
15. Vector selection.
16. Floating-point format conversion.
17. Rounding behavior.
18. Overflow and underflow behavior.
19. Reduction correctness.
20. Empty-mask reduction behavior.
21. Permutation correctness.
22. Scalar-vector operations.
23. Register overlap behavior.
24. Vector exception handling.
25. Concurrent vector execution.
26. Agent vector-state isolation.
27. Golden Emulator and compiler agreement.
28. Hardware conformance against the architectural reference.

All tests must include boundary values and negative test cases.

Every supported numerical format must have a reproducible test suite.

## 6.24. Open Architectural Decisions

The following decisions remain OPEN:

- Final predicate register count.
- Predicate register width and representation.
- Predicate register encoding.
- Final lane ordering approval.
- Packing rules for FP6 and other non-divisor formats.
- Vector immediate widths.
- Vector instruction operand formats.
- Floating-point numerical profiles.
- Floating-point exception model.
- Reduction destination conventions.
- Reduction reproducibility requirements.
- Saturating instruction inventory.
- Permutation instruction inventory.
- Scalar-vector operand encoding.
- Vector execution capability discovery.
- Maximum supported vector execution groups.
- Physical vector register-file organization.
- Physical vector execution-unit organization.
- Vector context-switch implementation.

These decisions must be resolved before the VECTOR instruction family is frozen.

## 6.25. Vector Architectural Closure Criteria

VECTOR may be considered architecturally complete when:

1. Vector register semantics are finalized.
2. Lane ordering and packing are unambiguous.
3. Supported element formats are formally defined.
4. Integer arithmetic semantics are complete.
5. Floating-point numerical profiles are approved.
6. Predicate and masking behavior is finalized.
7. Conversion semantics are deterministic.
8. Reduction behavior is fully specified.
9. Exception behavior is complete.
10. Concurrent execution semantics are validated.
11. Golden Emulator tests pass.
12. Compiler integration is verified.
13. Hardware conformance requirements are established.
14. No unresolved semantic contradictions remain.

Binary encoding allocation is explicitly excluded from this closure stage.

The final instruction encoding map will be designed only after the architectural behavior of SCALAR, VECTOR, and TENSOR has been established.

---


# 7. TENSOR INSTRUCTION SET

## 7.1. Purpose

The TENSOR instruction family defines native architectural operations for matrix and tensor computation in the N300 architecture.

TENSOR provides the computational foundation for:

- Matrix multiplication.
- General Matrix Multiplication (GEMM).
- Tensor contractions.
- Multiply-accumulate operations.
- AI inference.
- Neural network computation.
- Multidimensional tensor transformations.
- Tensor reductions.
- Mixed-precision arithmetic.
- High-throughput numerical workloads.

The TENSOR instruction family is designed to exploit the N300 AI-Native and AI-Concurrent execution model.

Tensor operations may use specialized hardware execution resources while preserving deterministic architectural behavior.

This section defines the architectural behavior of tensor operations.

It does not prescribe a mandatory physical tensor engine, systolic array dimensions, pipeline organization, or execution-unit count.

No binary opcode assignments are introduced by this section.

## 7.2. Tensor Data Model

A tensor is an ordered multidimensional collection of numerical elements.

A tensor is characterized by:

- Element format.
- Rank.
- Dimensions.
- Element layout.
- Memory representation.
- Access permissions.
- Optional quantization metadata.
- Optional execution metadata.

The tensor rank identifies the number of dimensions.

Examples:

Scalar:
Rank 0.

Vector:
Rank 1.

Matrix:
Rank 2.

Three-dimensional tensor:
Rank 3.

Higher-dimensional tensor:
Rank greater than 3.

A tensor's logical dimensions define its mathematical shape independently of its physical memory layout.

The architecture must distinguish logical tensor shape from physical storage organization.

## 7.3. Tensor Operand Model

Tensor instructions operate on tensor operands identified through architecturally valid tensor references.

The initial operand model supports:

- Source tensor references.
- Destination tensor references.
- Accumulation tensor references.
- Scalar parameters.
- Tensor dimensions.
- Operation modifiers.
- Numerical format identifiers.
- Validated work descriptors.

A tensor reference identifies a tensor resource according to the applicable memory and execution model.

The exact binary representation of tensor references remains OPEN.

Tensor references must be validated before execution.

An implementation must not assume that a tensor reference is valid merely because it was supplied by software.

## 7.4. Tensor Work Descriptors

Complex tensor operations may use memory-resident work descriptors as defined by the general execution model.

A tensor work descriptor may identify:

- Operation type.
- Source tensor references.
- Destination tensor reference.
- Accumulation tensor reference.
- Tensor rank.
- Tensor dimensions.
- Tensor strides.
- Element formats.
- Accumulation format.
- Output format.
- Transposition modifiers.
- Broadcasting modifiers.
- Tile dimensions.
- Predicate or masking information.
- Agent ownership.
- Dependency information.
- Completion destination.
- Exception reporting information.

The descriptor must be validated before execution.

Descriptor validation must include:

1. Valid operation identifier.
2. Valid tensor references.
3. Valid dimensions.
4. Valid element formats.
5. Valid memory permissions.
6. Valid address ranges.
7. Valid stride definitions.
8. Valid destination capacity.
9. Valid execution parameters.
10. Valid agent ownership.

The exact descriptor layout, alignment, field widths, and submission mechanism remain OPEN pending the MEMORY and CONCURRENT architecture specifications.

## 7.5. Tensor Dimensions and Shape Semantics

Every tensor operation must define the required relationship between source and destination dimensions.

Tensor dimensions must be non-negative integer values.

A dimension of zero represents an empty dimension only when the applicable operation explicitly supports empty tensors.

Otherwise, a zero dimension must generate a defined invalid-dimension exception.

The architecture must detect:

- Invalid rank.
- Unsupported dimensions.
- Dimension mismatch.
- Invalid broadcasting.
- Invalid tensor indexing.
- Address-range overflow.
- Destination capacity overflow.

Dimension calculations must not silently wrap around.

All dimension and element-count calculations must use a sufficiently wide mathematical representation to detect overflow before memory access or execution begins.

The exact maximum supported rank and dimension limits remain implementation-defined and must be discoverable through architectural capability mechanisms.

## 7.6. Tensor Element Formats

The TENSOR architecture uses the numerical formats proposed in Section 4.

Candidate formats include:

| Format | Element Width | Intended Use |
|---|---:|---|
| FP32 | 32 bits | High-precision computation |
| BF16 | 16 bits | AI training and inference |
| FP16 | 16 bits | AI and numerical computation |
| FP8 E4M3 | 8 bits | Compact AI computation |
| FP8 E5M2 | 8 bits | Compact AI computation |
| FP6 | 6 bits | Low-precision AI computation |
| FP4 | 4 bits | High-density AI inference |
| INT8 | 8 bits | Quantized integer computation |
| INT4 | 4 bits | Quantized integer computation |
| INT2 | 2 bits | Compact quantized computation |

Ternary representations remain under evaluation.

Every tensor operation must define:

- Input element formats.
- Accumulation format.
- Output element format.
- Signedness.
- Quantization interpretation.
- Rounding behavior.
- Overflow behavior.
- Underflow behavior.
- Exceptional-value behavior.

The numerical meaning of a tensor operation must never depend on undocumented implementation-specific format conversions.

## 7.7. Tensor Layout and Strides

A tensor's logical elements may be stored using different physical layouts.

The architecture must distinguish:

- Logical element order.
- Physical memory order.
- Dimension strides.
- Alignment requirements.
- Tile organization.

A stride defines the physical distance between consecutive elements along a logical dimension.

For a tensor with dimensions D[0...n-1], an element is addressed using its logical coordinates and the corresponding stride values.

The effective address calculation must detect arithmetic overflow.

The physical layout may be:

- Contiguous.
- Strided.
- Tiled.
- Blocked.
- Implementation-supported specialized layout.

The layout must be explicitly identified or unambiguously inherited from a validated descriptor.

An implementation must not silently reinterpret one layout as another.

The exact layout identifiers and memory-format definitions remain OPEN for the MEMORY architecture specification.

## 7.8. Tensor Tile Model

Large tensor operations may be divided into smaller computational tiles.

A tile represents a logically defined subregion of a tensor.

Tile execution may be used for:

- Matrix multiplication.
- Tensor contractions.
- Tensor reductions.
- Element-wise tensor operations.
- Data transformations.

A tile must identify:

- Logical starting coordinates.
- Tile dimensions.
- Source regions.
- Destination region.
- Applicable masks.
- Numerical format.
- Accumulation behavior.

The physical dimensions of tensor execution units are implementation-defined.

An implementation may divide an operation into multiple internal tiles without changing the architectural result.

Tile boundaries must not introduce undocumented numerical behavior.

The supported tile sizes and execution capabilities must be discoverable through architectural capability mechanisms.

## 7.9. Tensor Matrix Multiplication

The TENSOR family provides native matrix multiplication.

For matrices A and B:

A has dimensions M × K.

B has dimensions K × N.

The result matrix C has dimensions M × N.

The mathematical operation is:

C[i,j] = SUM over k of A[i,k] × B[k,j]

Where:

0 <= i < M

0 <= j < N

0 <= k < K

The operation is valid only when the inner dimensions match.

A dimension mismatch must generate a defined tensor dimension exception.

### 7.9.1. Matrix Multiplication Semantics

Each output element is calculated from the corresponding row of A and column of B.

The result must follow the specified accumulation and output-format rules.

The architecture must define the numerical behavior independently of the physical matrix execution strategy.

### 7.9.2. Matrix Transposition

The architecture may support transposed matrix operands.

A transpose modifier changes the logical interpretation of the corresponding source matrix.

The transpose operation must not modify the source tensor.

The resulting logical dimensions must be validated before execution.

### 7.9.3. Matrix Multiplication Output

The destination tensor must have sufficient capacity for the resulting M × N elements.

The destination format must be valid for the selected operation.

The destination must not overlap source storage in a way that violates the operation's defined read-before-write requirements.

The exact rules for permitted in-place matrix operations remain OPEN.

## 7.10. General Matrix Multiplication (GEMM)

The TENSOR architecture defines a general matrix multiplication operation.

The mathematical operation is:

C = alpha × (A × B) + beta × C

Where:

- A is an M × K matrix.
- B is a K × N matrix.
- C is an M × N matrix.
- alpha is a scalar multiplier.
- beta is a scalar multiplier.

The operation must define:

- Input element formats.
- Accumulation format.
- Output element format.
- Scalar multiplier formats.
- Rounding mode.
- Accumulation precision.
- Destination initialization requirements.

### 7.10.1. GEMM Accumulation

The multiplication and accumulation stages must follow the specified numerical profile.

The architecture must distinguish:

- Input precision.
- Product precision.
- Accumulation precision.
- Output precision.

The accumulation format must be explicitly defined.

A hardware implementation may use wider internal arithmetic, provided that its externally visible result conforms to the specified numerical profile.

### 7.10.2. GEMM Initialization

When beta equals zero, the previous contents of C do not contribute to the mathematical result.

When beta is nonzero, the initial C values are part of the operation.

The implementation must not use undefined or uninitialized destination contents as implicit accumulation input.

### 7.10.3. GEMM Determinism

GEMM results must follow the applicable numerical reproducibility profile.

The permitted reduction order, intermediate precision, and rounding behavior must be defined by that profile.

Implementations must not claim bitwise equivalence when their numerical profile permits different rounding outcomes.

## 7.11. Tensor Multiply-Accumulate

The TENSOR architecture supports tensor multiply-accumulate operations.

The general operation is:

ACCUMULATOR = ACCUMULATOR + A × B

The operation may be applied across:

- Matrix elements.
- Tensor elements.
- Tensor tiles.
- Multiple reduction dimensions.

The accumulator format must be explicitly specified.

The architecture may support accumulation formats wider than the input formats.

The accumulator must not silently overflow or change format without a defined rule.

### 7.11.1. Accumulation Precision

The accumulation format must be selected according to the operation's numerical profile.

Examples include:

- FP16 inputs with FP32 accumulation.
- BF16 inputs with FP32 accumulation.
- FP8 inputs with FP16 or FP32 accumulation.
- INT8 inputs with wider integer accumulation.
- INT4 inputs with wider integer accumulation.
- INT2 inputs with wider integer accumulation.

These combinations are candidate execution profiles, not a declaration that every combination is mandatory.

### 7.11.2. Accumulator Lifetime

An accumulation operation must define:

- Initial accumulator value.
- Accumulator format.
- Update behavior.
- Finalization behavior.
- Destination conversion.
- Completion semantics.

The physical implementation may use dedicated accumulator storage, internal buffers, registers, or other execution resources.

The architecture does not prescribe a physical tensor accumulator register file.

### 7.11.3. Accumulator Visibility

Intermediate accumulator values are not architecturally visible unless an instruction or execution interface explicitly exposes them.

A completed operation must make its final result available according to the applicable memory visibility and completion rules.

## 7.12. Mixed-Precision Tensor Operations

N300 supports mixed-precision tensor computation.

Mixed-precision operations may use different formats for:

- Source A.
- Source B.
- Intermediate products.
- Accumulation.
- Destination results.

Every mixed-precision operation must define the complete numerical conversion path.

For example:

INPUT_A: BF16

INPUT_B: BF16

ACCUMULATION: FP32

OUTPUT: BF16

The operation must define the conversion and rounding behavior at the output stage.

The architecture must not allow an implementation to silently reduce accumulation precision below the specified requirement.

Mixed-precision support must be discoverable through architectural capability information.

## 7.13. Tensor Element-Wise Operations

The TENSOR family may define element-wise operations over multidimensional tensors.

The proposed operations include:

TADD:
Element-wise addition.

TSUB:
Element-wise subtraction.

TMUL:
Element-wise multiplication.

TDIV:
Element-wise division.

TMIN:
Element-wise minimum.

TMAX:
Element-wise maximum.

For compatible source shapes:

D[i] = OPERATION(A[i], B[i])

The operation must validate source and destination dimensions.

Broadcasting is permitted only when explicitly enabled and when the broadcasting rules are defined.

No implicit broadcasting may occur without an explicit architectural rule.

Integer and floating-point behavior must follow the selected numerical profile.

## 7.14. Tensor Broadcasting

Tensor broadcasting allows a lower-rank or smaller-dimensional tensor to participate in an operation with a larger tensor.

Broadcasting must follow explicit dimension compatibility rules.

For each aligned dimension, the dimensions are compatible when:

- Both dimensions are equal.
- One dimension is equal to one.

A dimension of one may be logically repeated to match the corresponding output dimension.

Broadcasting must not physically modify the source tensor.

The resulting output shape must be determined before execution.

Invalid broadcasting must generate a defined dimension exception.

The architecture must specify how rank alignment and missing dimensions are interpreted.

The final broadcasting descriptor representation remains OPEN.

## 7.15. Tensor Reduction Operations

Tensor reductions combine elements across one or more selected dimensions.

The proposed operations include:

TREDUCE_SUM:
Sum reduction.

TREDUCE_MIN:
Minimum reduction.

TREDUCE_MAX:
Maximum reduction.

TREDUCE_MUL:
Product reduction.

TREDUCE_MEAN:
Arithmetic mean.

TREDUCE_AND:
Logical AND reduction.

TREDUCE_OR:
Logical OR reduction.

A reduction operation must define:

- Source tensor.
- Reduced dimensions.
- Destination shape.
- Accumulation format.
- Reduction identity.
- Empty reduction behavior.
- Rounding behavior.
- Result format.

For a sum reduction:

RESULT = SUM(selected tensor elements)

For a mean reduction:

RESULT = SUM(selected tensor elements) / ELEMENT_COUNT

The behavior of a mean reduction over an empty element set must be explicitly defined by the numerical profile or produce a defined exception.

The architecture must distinguish integer and floating-point reductions.

Floating-point reductions must follow the specified numerical reproducibility profile.

## 7.16. Tensor Contraction Operations

Tensor contraction combines two or more tensors by multiplying corresponding elements and reducing over selected dimensions.

A contraction must define:

- Source tensors.
- Contracted dimensions.
- Non-contracted dimensions.
- Output dimensions.
- Accumulation format.
- Result format.

The operation must validate that contracted dimensions have compatible sizes.

The mathematical result must be deterministic according to the applicable numerical profile.

Tensor contraction may be implemented through matrix multiplication or specialized tensor execution resources.

The physical implementation strategy is not architecturally prescribed.

## 7.17. Tensor Activation and Element Transformations

The TENSOR architecture may support specialized element-wise transformations used by AI workloads.

Candidate operations include:

TEXP:
Exponential transformation.

TLOG:
Natural logarithm transformation.

TSQRT:
Square root transformation.

TRSQRT:
Reciprocal square root transformation.

TABS:
Absolute value.

TNEG:
Negation.

TCLAMP:
Clamp values to a defined numerical interval.

These operations must define:

- Supported input formats.
- Output format.
- Numerical approximation requirements.
- Rounding behavior.
- Exceptional-value behavior.
- Error bounds, where approximation is permitted.

The architecture must distinguish exact mathematical operations from approximate numerical operations.

Approximate operations must expose their numerical accuracy requirements through the applicable numerical profile.

The final instruction inventory remains OPEN.

## 7.18. Tensor Quantization Operations

N300 may support quantization and dequantization operations as native tensor capabilities.

Quantization converts numerical values into a lower-precision representation.

Dequantization converts quantized values into a higher-precision representation.

A quantization operation may use:

- Scale.
- Zero point.
- Signedness.
- Quantization range.
- Rounding mode.
- Saturation mode.
- Per-tensor parameters.
- Per-channel parameters.

The mathematical quantization model must be explicitly defined.

A general affine quantization model is:

Q = ROUND(X / SCALE) + ZERO_POINT

The result must be clamped to the representable range when saturation is enabled.

Dequantization follows:

X = (Q - ZERO_POINT) × SCALE

Scale values must be valid and nonzero.

Invalid quantization parameters must generate a defined exception.

The architecture must define the precision used for scale and zero-point calculations.

Quantization metadata must be associated with the applicable tensor operation or validated tensor descriptor.

## 7.19. Tensor Masking and Partial Tiles

Tensor operations may process incomplete tiles or selected tensor regions.

The architecture must support explicit masking of elements that do not belong to the valid logical tensor region.

For each logical element:

ACTIVE = 1:
The element participates in the operation.

ACTIVE = 0:
The element does not participate in the operation.

Inactive elements must not cause arithmetic exceptions from operations that are not evaluated.

For destination operations, inactive elements must follow the explicitly defined destination policy.

The baseline destination policy is preservation of existing destination values unless the operation explicitly defines another behavior.

Partial tile execution must not read or write beyond validated tensor boundaries.

Masking behavior must be identical across the Golden Emulator and hardware implementations.

## 7.20. Tensor Memory and Data Movement Separation

The TENSOR instruction family defines tensor computation and its architectural operand requirements.

The MEMORY instruction family remains responsible for:

- Tensor memory access.
- Memory address translation.
- Memory protection.
- Alignment.
- Tensor data loading.
- Tensor data storage.
- DMA transfers.
- Cache coherence.
- Memory ordering.
- Memory visibility.

Tensor execution may request data movement through validated architectural mechanisms.

The tensor engine must not bypass memory protection or agent ownership rules.

A tensor operation must not be considered complete merely because its computation has finished internally.

Its completion must include the required architectural result visibility and completion reporting.

## 7.21. Tensor Execution and Concurrency

Tensor execution is a native component of the N300 AI-Concurrent architecture.

Independent tensor operations may execute concurrently when:

- Their source dependencies permit execution.
- Their destination regions do not conflict.
- Their memory dependencies are satisfied.
- Their execution resources are available.
- Their agent ownership is valid.
- Required synchronization conditions are satisfied.

Concurrency may occur between:

- Independent matrix operations.
- Independent tensor contractions.
- Tensor and vector operations.
- Tensor and scalar operations.
- Tensor execution and permitted data transfers.
- Independent agent workloads.

The architecture does not require all tensor operations to execute simultaneously.

Actual parallelism depends on available hardware resources and scheduling.

Implementations may use:

- Systolic arrays.
- Matrix multiplication units.
- Tensor processing units.
- Dedicated accumulation resources.
- Pipelined execution.
- Tiled execution.
- Multiple independent tensor engines.

The physical implementation is not prescribed by this section.

All implementations must preserve the defined architectural results and agent isolation.

## 7.22. Tensor Submission and Completion

Long-running tensor operations may execute asynchronously.

An asynchronous tensor operation must have a defined submission and completion mechanism.

The architecture must distinguish:

1. Descriptor creation.
2. Descriptor validation.
3. Operation submission.
4. Execution acceptance.
5. Operation execution.
6. Result completion.
7. Result visibility.
8. Completion notification.

Submission does not imply completion.

Software must be able to determine whether an operation:

- Was accepted.
- Is pending.
- Completed successfully.
- Failed.
- Was cancelled, if cancellation is supported.

The exact submission instructions, completion objects, event mechanisms, and synchronization semantics belong to the CONCURRENT architecture specification.

## 7.23. Tensor Exceptions and Fault Behavior

Tensor execution must define exception behavior for invalid operations and execution failures.

Potential exception conditions include:

- Invalid tensor reference.
- Invalid descriptor.
- Invalid tensor rank.
- Invalid dimensions.
- Dimension mismatch.
- Invalid stride.
- Address arithmetic overflow.
- Insufficient destination capacity.
- Invalid numerical format.
- Unsupported format combination.
- Invalid quantization parameters.
- Invalid memory permissions.
- Invalid agent ownership.
- Unsupported tensor operation.
- Execution-resource failure.

The architecture must distinguish between:

- Submission-time validation failures.
- Execution-time failures.
- Numerical exceptions.
- Memory access exceptions.
- Resource-management failures.

An operation rejected during descriptor validation must not begin execution.

For failures after execution begins, the architecture must define whether the operation is restartable, partially completed, or terminated.

The baseline rule is that an operation must not report successful completion until all required architectural results have been committed and made visible.

Partial destination updates must never be treated as a successful completed operation.

The exact recovery and rollback model remains OPEN pending the MEMORY and CONCURRENT specifications.

## 7.24. Tensor Numerical Reproducibility

Tensor numerical results must follow explicit numerical profiles.

Each profile must define:

- Input precision.
- Product precision.
- Accumulation precision.
- Output precision.
- Rounding mode.
- Overflow behavior.
- Underflow behavior.
- NaN behavior.
- Infinity behavior.
- Subnormal handling.
- Reduction ordering requirements.
- Permitted approximation error.

The Golden Emulator must implement the architectural reference behavior.

Hardware implementations must conform to the selected profile.

Where an operation permits approximation, the profile must specify measurable accuracy limits.

An implementation must not claim strict bitwise reproducibility when the selected profile permits numerical variation.

## 7.25. Tensor Register and Resource Model

The current architectural register model defines scalar and vector register classes.

This section does not introduce a dedicated architectural tensor register file.

Tensor operands are identified through validated tensor references and work descriptors.

Implementations may use internal resources such as:

- Tensor accumulators.
- Tile buffers.
- Operand staging buffers.
- Local tensor storage.
- Execution queues.
- Internal register banks.

These physical resources are implementation-defined unless a future architectural extension explicitly exposes them.

The implementation must preserve:

- Agent isolation.
- Resource ownership.
- Correct operation ordering.
- Result integrity.
- Completion semantics.

The architectural capacity and availability of tensor resources must be discoverable through capability mechanisms.

## 7.26. Tensor Instruction Families Summary

The proposed TENSOR instruction inventory is:

| Category | Instructions |
|---|---|
| Matrix multiplication | TMATMUL |
| General matrix multiplication | TGEMM |
| Multiply-accumulate | TMAC |
| Element-wise arithmetic | TADD, TSUB, TMUL, TDIV |
| Element-wise minimum and maximum | TMIN, TMAX |
| Reductions | TREDUCE_SUM, TREDUCE_MIN, TREDUCE_MAX, TREDUCE_MUL, TREDUCE_MEAN |
| Logical reductions | TREDUCE_AND, TREDUCE_OR |
| Tensor contraction | TCONTRACT |
| Activation and transformations | TEXP, TLOG, TSQRT, TRSQRT, TABS, TNEG, TCLAMP |
| Quantization | TQUANT |
| Dequantization | TDEQUANT |

The listed mnemonics are architectural proposals.

They are not binary opcode assignments.

The final instruction inventory must be evaluated against implementation complexity, numerical requirements, compiler needs, and hardware capabilities.

## 7.27. Tensor Verification Requirements

The TENSOR instruction family must be validated through the N300 Golden Emulator.

Verification must include:

1. Tensor reference validation.
2. Descriptor validation.
3. Tensor rank validation.
4. Dimension compatibility.
5. Address calculation and overflow detection.
6. Stride interpretation.
7. Tensor layout validation.
8. Matrix multiplication correctness.
9. GEMM correctness.
10. Alpha and beta behavior.
11. Multiply-accumulate correctness.
12. Mixed-precision execution.
13. Accumulation precision.
14. Element-wise arithmetic.
15. Broadcasting.
16. Reduction correctness.
17. Empty reduction behavior.
18. Tensor contraction.
19. Activation operation accuracy.
20. Quantization and dequantization.
21. Partial tile execution.
22. Masked element behavior.
23. Destination boundary protection.
24. Tensor exception behavior.
25. Asynchronous submission and completion.
26. Concurrent tensor execution.
27. Agent ownership and isolation.
28. Numerical reproducibility.
29. Golden Emulator and compiler agreement.
30. Hardware conformance against the architectural reference.

Tests must include:

- Minimum dimensions.
- Maximum supported dimensions.
- Non-square matrices.
- Non-contiguous layouts.
- Partial tiles.
- Boundary numerical values.
- Mixed-precision combinations.
- Invalid descriptors.
- Invalid memory references.
- Resource exhaustion.
- Concurrent workloads.

Every supported numerical profile must have a reproducible reference test suite.

## 7.28. Open Architectural Decisions

The following decisions remain OPEN:

- Maximum supported tensor rank.
- Maximum tensor dimensions.
- Tensor reference representation.
- Tensor descriptor layout.
- Descriptor alignment.
- Tensor stride representation.
- Supported tensor layouts.
- Supported tile dimensions.
- Tensor operation submission mechanism.
- Tensor completion mechanism.
- Supported GEMM profiles.
- Supported mixed-precision combinations.
- Accumulation precision requirements.
- Reduction ordering guarantees.
- Floating-point numerical profiles.
- Tensor quantization profiles.
- Tensor activation accuracy requirements.
- Tensor masking representation.
- In-place operation rules.
- Tensor exception recovery model.
- Tensor resource capability discovery.
- Physical tensor execution-unit organization.
- Physical accumulator organization.
- Maximum concurrent tensor workloads.

These decisions must be resolved before the TENSOR instruction family is frozen.

## 7.29. Tensor Architectural Closure Criteria

TENSOR may be considered architecturally complete when:

1. Tensor operand semantics are finalized.
2. Descriptor validation requirements are complete.
3. Tensor dimensions and layouts are unambiguous.
4. Matrix multiplication semantics are finalized.
5. GEMM behavior is fully specified.
6. Accumulation precision is defined.
7. Mixed-precision profiles are approved.
8. Tensor element-wise operations are defined.
9. Broadcasting behavior is complete.
10. Reduction behavior is deterministic.
11. Tensor contraction semantics are finalized.
12. Quantization behavior is defined.
13. Partial tile and masking semantics are complete.
14. Memory and concurrency interfaces are consistent.
15. Exception and recovery behavior is specified.
16. Golden Emulator tests pass.
17. Compiler integration is verified.
18. Hardware conformance requirements are established.
19. No unresolved semantic contradictions remain.

Binary encoding allocation is explicitly excluded from this closure stage.


The final instruction encoding map will be designed only after the architectural behavior of SCALAR, VECTOR, TENSOR, and the remaining instruction families has been established.

---


# 8. MEMORY INSTRUCTION SET

## 8.1. Purpose

The MEMORY instruction family defines the architectural operations and rules governing memory access and data movement in the N300 SINGULARITY processor.

Its responsibilities include:

- Scalar memory access.
- Vector memory access.
- Tensor memory access.
- Memory address generation.
- Address translation.
- Memory protection.
- Alignment validation.
- Data movement.
- DMA operations.
- Cache management interfaces.
- Memory-mapped I/O access.
- Memory access exception reporting.
- Memory visibility interfaces.

The MEMORY family provides the architectural foundation for SCALAR, VECTOR, TENSOR, AGENT, and CONCURRENT execution.

This section defines memory access behavior.

It does not independently define the complete memory consistency or synchronization model.

Those responsibilities belong to the CONCURRENT instruction family.

## 8.2. Architectural Principles

The N300 memory architecture follows these principles:

1. Every memory access must be architecturally defined.
2. Memory protection must apply to all execution domains.
3. Agent ownership must be respected.
4. Address translation must be deterministic.
5. Invalid accesses must produce defined exceptions.
6. Data movement must preserve architectural data integrity.
7. Memory operations must support scalar, vector, and tensor workloads.
8. DMA operations must follow explicit ownership and completion rules.
9. Memory access must not bypass protection mechanisms.
10. Memory ordering must be consistent with the CONCURRENT specification.
11. Hardware implementations must expose equivalent architectural behavior.
12. The architecture must support future memory-system extensions.

No memory operation may silently violate an architectural permission or access boundary.

## 8.3. Memory Address Spaces

N300 defines logical memory address spaces.

The proposed address-space categories are:

### A. Virtual Address Space

The address space visible to software and execution contexts.

Virtual addresses may be translated into physical memory addresses through an architectural translation mechanism.

### B. Physical Address Space

The address space identifying physical memory resources.

Physical address width and implementation limits remain OPEN.

### C. Agent Address Space

The memory-access domain associated with an individual agent or protected execution context.

An agent may access only the memory regions permitted by its architectural permissions.

### D. Shared Memory Space

Memory regions explicitly accessible by multiple authorized agents or execution contexts.

Shared access must follow the applicable memory-ordering and synchronization rules.

### E. Device and I/O Address Space

Addressable device resources, including memory-mapped I/O regions.

Device access must follow device-specific access restrictions and ordering requirements.

The final relationship between these address spaces remains subject to the address translation and protection architecture.

## 8.4. Address Representation

Memory instructions operate on architectural addresses.

The address representation must define:

- Address width.
- Address space.
- Address translation mode.
- Access permissions.
- Address arithmetic behavior.
- Canonical address requirements, where applicable.
- Address alignment requirements.

The architectural address width is currently OPEN.

The implementation must not silently truncate an address that exceeds the supported address range.

Address arithmetic overflow must be detected according to the applicable architectural rules.

The exact address representation must be finalized before MEMORY encoding freeze.

## 8.5. Address Translation

N300 may support virtual-to-physical address translation.

The translation mechanism must provide:

- Address mapping.
- Permission checking.
- Address-space identification.
- Protection-domain isolation.
- Translation fault reporting.
- Translation invalidation interfaces.

Translation may be implemented using:

- Hardware page tables.
- Translation Lookaside Buffers (TLBs).
- Hardware-managed translation structures.
- Other architecturally compliant mechanisms.

The physical translation implementation is not prescribed.

A translation failure must produce a defined architectural exception.

The architecture must distinguish translation failures from permission violations and physical access failures.

The final page-table format, page sizes, TLB organization, and invalidation instructions remain OPEN.

## 8.6. Memory Access Permissions

Every memory access must be validated against the permissions associated with the requesting execution context.

The proposed permission classes are:

| Permission | Description |
|---|---|
| READ | Allows reading memory contents |
| WRITE | Allows modifying memory contents |
| EXECUTE | Allows instruction fetch, where applicable |
| DMA_READ | Allows an authorized DMA engine to read the region |
| DMA_WRITE | Allows an authorized DMA engine to write the region |
| DEVICE | Allows access under device-memory rules |

Permissions may be combined according to the protection architecture.

An access must be rejected when the requesting agent or execution context lacks the required permission.

The architecture must prevent unauthorized access through:

- Scalar loads and stores.
- Vector loads and stores.
- Tensor operations.
- DMA transfers.
- Descriptor-based operations.
- Device access operations.

DMA engines must not bypass memory protection.

## 8.7. Memory Access Widths

The MEMORY instruction family may support the following access widths:

- 8 bits.
- 16 bits.
- 32 bits.
- 64 bits.
- 128 bits.
- 256 bits.
- 512 bits.
- Implementation-defined extended transfer widths.

The availability of each width must be discoverable through architectural capability information.

An instruction must define:

- Access width.
- Data interpretation.
- Destination representation.
- Sign-extension behavior, where applicable.
- Zero-extension behavior, where applicable.
- Alignment requirements.
- Exception behavior.

A transfer width does not imply that the underlying physical memory system must perform one indivisible transaction of the same width.

The architectural atomicity of an operation must be explicitly defined.

## 8.8. Scalar Load Operations

N300 defines scalar load operations for transferring memory data into general-purpose registers.

The proposed instruction family includes:

### LOAD8

Loads an 8-bit value.

### LOAD16

Loads a 16-bit value.

### LOAD32

Loads a 32-bit value.

### LOAD64

Loads a 64-bit value.

### LOAD128

Loads a 128-bit value, subject to register-model support.

The architecture may provide signed and unsigned variants.

Signed loads extend the source value according to its signed representation.

Unsigned loads extend the source value with zeros.

The exact destination representation must be specified for every supported load width.

A scalar load must:

1. Calculate the effective address.
2. Validate address arithmetic.
3. Perform address translation, where applicable.
4. Check memory permissions.
5. Validate alignment.
6. Read the requested data.
7. Apply the specified extension or conversion.
8. Update the destination register.
9. Report any architectural exception.

A failed load must not partially update its architectural destination.

## 8.9. Scalar Store Operations

N300 defines scalar store operations for transferring general-purpose register data into memory.

The proposed instruction family includes:

### STORE8

Stores an 8-bit value.

### STORE16

Stores a 16-bit value.

### STORE32

Stores a 32-bit value.

### STORE64

Stores a 64-bit value.

### STORE128

Stores a 128-bit value, subject to implementation capability and operand support.

A scalar store must:

1. Calculate the effective address.
2. Validate address arithmetic.
3. Perform address translation, where applicable.
4. Check WRITE permission.
5. Validate alignment.
6. Extract the specified source bits.
7. Perform the memory write.
8. Report any architectural exception.

A store must not modify memory when its access validation fails.

The architecture must define whether a supported store width is architecturally atomic or may be observed as multiple implementation-level transactions.

This decision remains OPEN for each applicable width.

## 8.10. Load and Store Addressing Modes

The MEMORY family may support the following addressing modes:

### A. Register Indirect

The effective address is obtained from a general-purpose register.

### B. Immediate Offset

The effective address is calculated using a base register and an immediate displacement.

### C. Indexed Addressing

The effective address is calculated using a base register and an index register.

### D. Scaled Indexed Addressing

The index may be scaled by a defined element-size or scale factor.

### E. Descriptor-Based Addressing

The memory operation references a validated descriptor containing address and transfer information.

Every addressing mode must define:

- Operand interpretation.
- Signedness of offsets.
- Scale calculation.
- Address overflow behavior.
- Address-space interpretation.
- Permission checking.

The final addressing-mode inventory and binary representation remain OPEN.

## 8.11. Vector Load Operations

The MEMORY family must support vector data transfers.

Vector loads transfer memory elements into architectural vector registers V0–V31.

The proposed operation categories are:

- VLOAD.
- VLOAD_STRIDED.
- VLOAD_INDEXED.
- VLOAD_MASKED.
- VLOAD_BROADCAST.

Vector loads must define:

- Base address.
- Element width.
- Element count.
- Element format.
- Stride, where applicable.
- Index representation, where applicable.
- Active-lane mask.
- Destination register.
- Alignment requirements.

Inactive lanes must follow the architectural destination-preservation policy defined by the VECTOR instruction family.

A masked vector load must not access memory for inactive elements.

Invalid addresses in active lanes must produce a defined exception.

The exact exception aggregation and partial-completion behavior remain OPEN.

## 8.12. Vector Store Operations

Vector stores transfer elements from architectural vector registers into memory.

The proposed operation categories are:

- VSTORE.
- VSTORE_STRIDED.
- VSTORE_INDEXED.
- VSTORE_MASKED.

Vector stores must define:

- Source vector register.
- Base address.
- Element width.
- Element count.
- Element format.
- Stride.
- Index representation.
- Active-lane mask.
- Address calculation rules.
- Memory permission requirements.

Inactive lanes must not cause memory writes.

The architecture must define the behavior when multiple active lanes address the same memory location.

Potential policies include:

- Defined lane ordering.
- Rejection of conflicting addresses.
- Implementation-defined conflict behavior under an explicit profile.

No conflicting-lane behavior may remain silently undefined in a finalized instruction profile.

## 8.13. Tensor Memory Operations

The MEMORY family provides the data access mechanisms required by TENSOR operations.

Tensor memory access must support:

- Multidimensional data regions.
- Tensor base addresses.
- Element widths.
- Dimensions.
- Strides.
- Layout metadata.
- Tile regions.
- Partial tensor boundaries.
- Masked elements.

Tensor memory operations must validate all address calculations before accessing memory.

The validation must include:

- Dimension validity.
- Stride validity.
- Address arithmetic overflow.
- Region boundaries.
- Memory permissions.
- Agent ownership.
- Destination capacity.

Tensor operations must not access memory outside the validated logical tensor region.

The TENSOR family defines computation semantics.

The MEMORY family defines memory access and data movement semantics.

## 8.14. Strided Memory Access

N300 may support strided memory operations.

A strided operation accesses elements separated by a specified byte or element displacement.

The effective address for element i may be calculated as:

ADDRESS(i) = BASE_ADDRESS + (i × STRIDE)

The architecture must define:

- Whether stride is measured in bytes or elements.
- Signed or unsigned stride interpretation.
- Address arithmetic width.
- Overflow detection.
- Negative-stride support.
- Bounds validation.

A negative stride must not be accepted unless explicitly supported by the applicable instruction profile.

Strided operations must preserve memory protection and agent isolation.

## 8.15. Indexed and Gather Operations

N300 may support indexed memory operations.

Indexed operations calculate memory addresses from a base address and an index vector or index list.

The proposed operation categories include:

- GATHER.
- SCATTER.
- INDEX_LOAD.
- INDEX_STORE.

Every indexed operation must define:

- Index element width.
- Index signedness.
- Scale factor.
- Base address.
- Valid index range.
- Address overflow behavior.
- Duplicate-address behavior.
- Permission validation.
- Masking semantics.

An invalid active index must produce a defined exception.

Inactive indices must not cause memory accesses.

Gather and scatter operations must not bypass memory protection.

The final instruction inventory remains OPEN.

## 8.16. Unaligned Memory Access

N300 must define the behavior of memory operations whose addresses do not satisfy the natural alignment of the requested access width.

The architecture must explicitly distinguish:

- Naturally aligned access.
- Supported unaligned access.
- Unsupported unaligned access.

Possible implementation policies include:

1. Hardware-supported unaligned access.
2. Alignment exception.
3. Explicit instruction variants for unaligned access.

An implementation must not silently change the architectural result of an unaligned access.

The final unaligned-access policy and its supported widths remain OPEN.

## 8.17. Endianness

The N300 architecture must define the byte ordering used to interpret multibyte memory values.

The endianness model must specify:

- Scalar load interpretation.
- Scalar store representation.
- Vector element ordering.
- Tensor element ordering.
- Descriptor field representation.
- Device-memory access representation.

The architecture must not permit incompatible interpretations of the same memory representation without an explicit conversion mechanism.

The default architectural endianness remains OPEN.

## 8.18. Memory Initialization and Zeroing

N300 may provide explicit memory initialization operations.

Proposed operation categories include:

- MEM_ZERO.
- MEM_FILL.
- MEM_COPY.

These operations must define:

- Source region.
- Destination region.
- Transfer length.
- Fill value, where applicable.
- Alignment.
- Permission validation.
- Overlap behavior.
- Completion semantics.

MEM_ZERO initializes a validated destination region to zero.

MEM_FILL writes a specified repeated value to a validated destination region.

MEM_COPY transfers data between validated source and destination regions.

Overlapping source and destination regions must follow an explicitly defined rule.

No implementation may assume that memory is initialized unless software or an architectural initialization mechanism has established its contents.

## 8.19. DMA Operations

N300 supports an architectural DMA capability for data movement independent of ordinary scalar instruction execution.

DMA operations may transfer data between:

- Main memory regions.
- Shared memory regions.
- Authorized device regions.
- Tensor storage regions.
- Implementation-defined memory resources.

DMA operations may be submitted through validated work descriptors.

A DMA descriptor may contain:

- Source address.
- Destination address.
- Transfer length.
- Transfer dimensions.
- Source stride.
- Destination stride.
- Transfer format.
- Agent ownership.
- Permission information.
- Completion reference.
- Error-reporting destination.

The final descriptor format remains OPEN.

DMA must respect all applicable address translation, permission, and ownership rules.

## 8.20. DMA Transfer Semantics

Every DMA transfer must define:

1. Source validation.
2. Destination validation.
3. Transfer-size validation.
4. Address overflow detection.
5. Permission verification.
6. Agent ownership verification.
7. Transfer acceptance.
8. Transfer execution.
9. Completion reporting.
10. Error reporting.

An accepted DMA request is not necessarily a completed transfer.

The architecture must distinguish:

- Descriptor submitted.
- Descriptor accepted.
- Transfer pending.
- Transfer completed.
- Transfer failed.
- Transfer cancelled, if cancellation is supported.

The completion mechanism and synchronization guarantees belong to the CONCURRENT specification.

## 8.21. DMA Failure and Partial Transfer Behavior

DMA operations may fail because of:

- Invalid source address.
- Invalid destination address.
- Translation failure.
- Permission violation.
- Invalid descriptor.
- Invalid transfer length.
- Address overflow.
- Device failure.
- Resource exhaustion.
- Unsupported transfer format.

The architecture must define whether a failed DMA operation:

- Transfers no data.
- May have transferred a partial region.
- Can be resumed.
- Can be restarted.
- Requires destination recovery.

A partially completed DMA transfer must never be reported as a successful complete transfer.

The exact atomicity and recovery model remains OPEN.

## 8.22. Cache Architecture Interface

N300 may implement one or more cache levels.

The ISA must define the architectural behavior required for memory operations independently of the physical cache hierarchy.

Potential cache-related capabilities include:

- Cacheable memory regions.
- Non-cacheable memory regions.
- Cache line identification.
- Cache maintenance.
- Cache invalidation.
- Cache clean or writeback.
- Prefetch operations.
- Cacheability attributes.

The following proposed instruction categories may be considered:

- CACHE_CLEAN.
- CACHE_INVALIDATE.
- CACHE_FLUSH.
- CACHE_PREFETCH.

The exact instruction inventory, cache-line size, cache hierarchy, and maintenance semantics remain OPEN.

Software-visible cache operations must not violate memory protection or agent isolation.

## 8.23. Prefetch Operations

N300 may support explicit prefetch operations for scalar, vector, and tensor workloads.

A prefetch operation provides a hint that specified memory data may be required by future execution.

Prefetch operations must define:

- Address calculation.
- Access type.
- Prefetch locality, where applicable.
- Target memory level, where applicable.
- Permission behavior.
- Fault behavior.

A prefetch hint must not modify the architectural contents of the target memory region.

The architecture must define whether invalid prefetch addresses generate exceptions or are treated as non-faulting hints.

The final prefetch behavior remains OPEN.

## 8.24. Memory Ordering Interface

The MEMORY instruction family defines memory access operations.

The CONCURRENT instruction family defines the architectural ordering and synchronization requirements governing those operations.

The interface between the two families must cover:

- Load ordering.
- Store ordering.
- Read-after-write dependencies.
- Write-after-read dependencies.
- Write-after-write dependencies.
- DMA visibility.
- Shared-memory visibility.
- Descriptor publication.
- Completion visibility.
- Device-memory ordering.

MEMORY instructions must expose the access events required by the CONCURRENT model.

The MEMORY family does not independently establish a complete memory consistency model.

No implementation may assume stronger or weaker ordering than the finalized CONCURRENT specification permits.

## 8.25. Atomic Memory Operations

N300 may support atomic memory operations for concurrent workloads.

Candidate operations include:

- ATOMIC_LOAD.
- ATOMIC_STORE.
- ATOMIC_EXCHANGE.
- ATOMIC_COMPARE_EXCHANGE.
- ATOMIC_ADD.
- ATOMIC_SUB.
- ATOMIC_AND.
- ATOMIC_OR.
- ATOMIC_XOR.
- ATOMIC_MIN.
- ATOMIC_MAX.

Atomic operations must define:

- Supported access widths.
- Alignment requirements.
- Memory-region restrictions.
- Atomicity guarantees.
- Operand interpretation.
- Return-value behavior.
- Failure behavior.
- Memory-ordering parameters.

Atomicity and ordering are separate architectural properties.

The CONCURRENT specification must define the permitted memory-ordering modes and synchronization semantics.

The final atomic instruction inventory remains OPEN.

## 8.26. Memory-Mapped I/O

N300 may support memory-mapped device access.

Device memory must be distinguishable from ordinary cacheable memory through architectural memory attributes or equivalent mechanisms.

Device accesses may require:

- Restricted access widths.
- Specific alignment.
- Non-cacheable behavior.
- Defined ordering.
- Device-specific permission checks.
- Explicit completion semantics.

The architecture must prevent inappropriate speculative or reordered accesses to device regions when such behavior could violate device requirements.

The exact device-memory model remains OPEN pending the CONCURRENT and system-control specifications.

## 8.27. Memory Protection and Agent Isolation

All memory operations must enforce the protection boundaries of the executing agent.

An agent must not gain access to another agent's private memory merely by constructing an address.

Memory protection must apply to:

- Scalar loads and stores.
- Vector loads and stores.
- Tensor accesses.
- Gather and scatter operations.
- DMA operations.
- Atomic operations.
- Device-memory accesses.
- Descriptor-based transfers.

The protection architecture must define:

- Private memory regions.
- Shared memory regions.
- Read-only regions.
- Executable regions.
- Device regions.
- DMA-authorized regions.
- Permission inheritance, where applicable.

Unauthorized accesses must generate defined exceptions.

The physical protection implementation remains implementation-defined.

## 8.28. Memory Descriptors

Complex memory operations may use memory-resident descriptors.

A memory descriptor may contain:

- Operation type.
- Source address.
- Destination address.
- Transfer length.
- Element width.
- Dimensions.
- Strides.
- Layout.
- Access attributes.
- Agent identifier.
- Permission metadata.
- Completion reference.

Descriptors must be validated before execution.

Descriptor validation must include:

- Descriptor address validity.
- Descriptor size.
- Descriptor alignment.
- Field validity.
- Address-range validity.
- Permission verification.
- Ownership verification.
- Reserved-field validation.

The descriptor layout and binary representation remain OPEN.

Descriptor submission and completion mechanisms are defined by the CONCURRENT architecture.

## 8.29. Memory Faults and Exceptions

The MEMORY instruction family must define architectural exceptions for invalid memory operations.

Potential exception categories include:

- Address arithmetic overflow.
- Invalid virtual address.
- Address translation failure.
- Read permission violation.
- Write permission violation.
- Execute permission violation.
- Alignment violation.
- Invalid access width.
- Out-of-bounds access.
- Invalid memory descriptor.
- Invalid agent ownership.
- DMA access violation.
- Device access failure.
- Unsupported memory operation.
- Resource exhaustion.

The architecture must distinguish:

1. Address-generation failures.
2. Translation failures.
3. Protection failures.
4. Alignment failures.
5. Physical access failures.
6. Asynchronous transfer failures.

For synchronous scalar operations, a failed load must not update its destination register.

A failed store must not modify memory when validation rejects the access before the write is committed.

For vector, tensor, and DMA operations, the architecture must define the partial-completion and recovery model.

All exceptions must provide sufficient information for software diagnosis and recovery.

## 8.30. Memory Atomicity and Transaction Boundaries

The architecture must distinguish between:

- Individual memory accesses.
- Multi-element vector accesses.
- Tensor tile transfers.
- Multi-dimensional transfers.
- DMA transactions.
- Atomic memory operations.

A multi-element operation must not be assumed to be globally atomic unless the applicable instruction profile explicitly guarantees it.

The architecture must define the observable behavior of partial completion.

The final transaction boundaries and atomicity guarantees remain OPEN.

## 8.31. Memory Capability Discovery

N300 implementations must expose their supported memory capabilities through an architectural capability mechanism.

Discoverable properties should include:

- Supported address width.
- Supported access widths.
- Supported address spaces.
- Translation capabilities.
- Page-size support.
- Alignment capabilities.
- Vector memory capabilities.
- Tensor memory capabilities.
- DMA availability.
- DMA transfer limits.
- Atomic operation support.
- Cache-management capabilities.
- Device-memory support.
- Maximum supported transfer dimensions.
- Memory protection capabilities.

Software must not assume that every implementation supports every optional memory feature.

The exact capability register or discovery mechanism remains OPEN.

## 8.32. Memory Concurrency

N300 supports concurrent memory activity across independent execution domains.

Memory operations may overlap with:

- Scalar execution.
- Vector execution.
- Tensor execution.
- DMA transfers.
- Independent agents.
- Other memory operations.

Concurrent operations must preserve:

- Memory protection.
- Agent ownership.
- Address-space isolation.
- Defined memory dependencies.
- Architectural ordering.
- Result integrity.
- Completion semantics.

The architecture does not require all memory operations to execute simultaneously.

Actual concurrency depends on available memory bandwidth, execution resources, and implementation capabilities.

## 8.33. Golden Emulator Requirements

The N300 Golden Emulator must implement the architectural memory behavior defined by this section.

Verification must include:

1. Scalar load correctness.
2. Scalar store correctness.
3. Signed and unsigned load behavior.
4. Effective-address calculation.
5. Address overflow detection.
6. Address translation behavior.
7. Memory permission checking.
8. Agent memory isolation.
9. Alignment behavior.
10. Endianness behavior.
11. Vector load correctness.
12. Vector store correctness.
13. Masked memory access.
14. Strided memory operations.
15. Indexed memory operations.
16. Gather behavior.
17. Scatter behavior.
18. Tensor memory access.
19. Tensor boundary protection.
20. Memory initialization.
21. Memory copy.
22. DMA descriptor validation.
23. DMA transfer correctness.
24. DMA failure behavior.
25. Cache-management semantics, where supported.
26. Prefetch behavior, where supported.
27. Atomic memory operations, where supported.
28. Device-memory access rules.
29. Memory exception reporting.
30. Partial-transfer behavior.
31. Memory ordering interface compatibility.
32. Concurrent memory access.
33. Completion visibility.
34. Golden Emulator and compiler agreement.

Tests must include:

- Minimum and maximum supported access widths.
- Aligned and unaligned addresses.
- Valid and invalid memory regions.
- Boundary addresses.
- Permission violations.
- Address overflow.
- Multiple agents.
- Shared and private memory.
- Masked vector accesses.
- Partial tensor tiles.
- Invalid DMA descriptors.
- Overlapping transfers.
- Resource exhaustion.
- Concurrent memory workloads.

Every supported memory feature must have reproducible reference tests.

## 8.34. Open Architectural Decisions

The following decisions remain OPEN:

- Architectural address width.
- Virtual and physical address representation.
- Address-space organization.
- Page-table architecture.
- Supported page sizes.
- TLB architecture.
- Translation invalidation mechanism.
- Memory protection model.
- Permission encoding.
- Scalar access-width inventory.
- Vector memory instruction inventory.
- Tensor memory interface.
- Maximum supported transfer width.
- Addressing-mode inventory.
- Unaligned-access policy.
- Default endianness.
- Stride representation.
- Negative-stride support.
- Gather and scatter conflict behavior.
- DMA descriptor layout.
- DMA maximum transfer size.
- DMA partial-completion behavior.
- Cache hierarchy.
- Cache-line size.
- Cache maintenance semantics.
- Prefetch fault behavior.
- Atomic operation inventory.
- Atomic access widths.
- Memory consistency model.
- Device-memory ordering.
- Memory transaction boundaries.
- Capability discovery mechanism.
- Memory fault recovery model.

These decisions must be resolved before the MEMORY instruction family is frozen.

## 8.35. Memory Architectural Closure Criteria

The MEMORY instruction family may be considered architecturally complete when:

1. Address representation is finalized.
2. Address-space organization is defined.
3. Translation behavior is specified.
4. Memory protection rules are complete.
5. Scalar load and store semantics are finalized.
6. Vector memory semantics are finalized.
7. Tensor memory interfaces are consistent with TENSOR.
8. Addressing modes are fully specified.
9. Alignment behavior is unambiguous.
10. Endianness is approved.
11. Strided and indexed access semantics are complete.
12. DMA descriptors and transfer behavior are defined.
13. DMA failure and recovery semantics are complete.
14. Cache interfaces are specified.
15. Atomic operations are defined, if included.
16. Device-memory behavior is specified.
17. Memory ordering is consistent with CONCURRENT.
18. Agent isolation is verified.
19. Exception behavior is complete.
20. Partial-completion semantics are defined.
21. Golden Emulator tests pass.
22. Compiler integration is verified.
23. Hardware conformance requirements are established.
24. No unresolved semantic contradictions remain.

Binary opcode allocation is explicitly excluded from this closure stage.

---

END OF SECTION 8




