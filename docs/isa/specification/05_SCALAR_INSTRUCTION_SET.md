5. SCALAR INSTRUCTION SET
5.1. Purpose
The SCALAR instruction family defines the fundamental integer computation and scalar control capabilities of the N300 architecture.

SCALAR instructions provide the computational foundation required by:

General-purpose execution.
Address calculation.
Program control flow.
Compiler-generated operations.
Runtime services.
Agent execution.
Vector and tensor workload preparation.
Memory management and indexing.
The SCALAR instruction family must provide deterministic mathematical behavior and explicit operand semantics.

No instruction encoding or binary opcode is assigned by this section.

5.2. Scalar Data Model
The proposed N300 scalar data model uses 64-bit General-Purpose Registers.

Each scalar register contains 64 bits.

Scalar integer operands may be interpreted as:

Signed 64-bit integers.
Unsigned 64-bit integers.
64-bit Boolean bit patterns.
Unsigned address values.
Signed integers use two's complement representation.

The following mathematical domains are defined:

Unsigned:

0 to 2^64 - 1

Signed:

-2^63 to 2^63 - 1

Unless explicitly stated otherwise, scalar arithmetic operates on 64-bit values.

The proposed 64-bit scalar model must be reconciled with the final GPR and PC definitions in Section 4 before architectural freeze.

5.3. Operand Model
Scalar instructions may use:

One source register.
Two source registers.
Three register operands.
Immediate constants.
Program Counter references.
Predicate results, where explicitly defined.
The general operation model is:

DESTINATION = OPERATION(SOURCE_A, SOURCE_B)

Instructions must define:

Source operand interpretation.
Destination operand.
Result width.
Signedness.
Overflow behavior.
Exception conditions.
Architectural state modifications.
Unless otherwise specified, source operands are read before the destination register is updated.

An instruction must not introduce undocumented side effects.

5.4. Integer Arithmetic Instructions
The SCALAR arithmetic group provides basic integer computation.

5.4.1. Addition
ADD

Mathematical operation:

R[d] = (R[a] + R[b]) mod 2^64

ADD computes the sum of two 64-bit operands.

The result is the least significant 64 bits of the mathematical sum.

Unsigned and signed interpretations use the same underlying bitwise operation.

Arithmetic overflow does not generate an exception.

5.4.2. Subtraction
SUB

Mathematical operation:

R[d] = (R[a] - R[b]) mod 2^64

SUB subtracts the second operand from the first.

The result is represented using the least significant 64 bits.

Arithmetic underflow and overflow wrap modulo 2^64.

5.4.3. Multiplication
MUL

Mathematical operation:

P = R[a] × R[b]

R[d] = P mod 2^64

MUL performs a 64-bit integer multiplication and writes the least significant 64 bits of the mathematical product.

The architecture may also support the following multiplication variants:

MULH: Returns the upper 64 bits of a signed × signed 128-bit product.

MULHU: Returns the upper 64 bits of an unsigned × unsigned 128-bit product.

MULHSU: Returns the upper 64 bits of a signed × unsigned 128-bit product.

All multiplication variants must define their signedness independently.

The high-product operations are included to support extended integer arithmetic, cryptographic software, address calculations, and numerical algorithms.

5.5. Integer Division Instructions
Integer division is part of the proposed SCALAR instruction set.

The architecture defines four operations.

5.5.1. Signed Division
DIV

R[d] = trunc_toward_zero(R[a] / R[b])

Both operands are interpreted as signed two's complement integers.

The quotient is rounded toward zero.

5.5.2. Unsigned Division
DIVU

R[d] = floor(U[a] / U[b])

Both operands are interpreted as unsigned integers.

5.5.3. Signed Remainder
REM

R[d] = R[a] - DIV(R[a], R[b]) × R[b]

The remainder has the sign of the dividend when nonzero.

5.5.4. Unsigned Remainder
REMU

R[d] = U[a] mod U[b]

The result is always an unsigned remainder.

5.5.5. Division Exceptions
The following conditions generate defined synchronous arithmetic exceptions:

Division by zero.
Signed division overflow.
Signed division overflow occurs when:

R[a] = -2^63

R[b] = -1

The mathematical quotient cannot be represented in signed 64-bit format.

When an arithmetic exception occurs:

The destination register remains unchanged.
The faulting instruction is identified.
The exception cause is reported.
Architectural execution follows the exception-handling rules.
The exception must be precise and restartable according to the architectural exception model.

5.5.6. Division Implementation
The ISA defines mathematical behavior, not execution latency.

Implementations may use:

Iterative integer dividers.
Pipelined division units.
Dedicated arithmetic hardware.
Other equivalent implementations.
The result must remain architecturally identical.

5.6. Logical Instructions
The logical instruction group operates independently on the 64 individual bits of its operands.

5.6.1. AND
AND

R[d] = R[a] AND R[b]

Each result bit is 1 only when both corresponding input bits are 1.

5.6.2. OR
OR

R[d] = R[a] OR R[b]

Each result bit is 1 when at least one corresponding input bit is 1.

5.6.3. Exclusive OR
XOR

R[d] = R[a] XOR R[b]

Each result bit is 1 when the corresponding input bits differ.

5.6.4. Bitwise Inversion
NOT

R[d] = NOT R[a]

Every bit is inverted independently.

5.6.5. Logical Immediate Operations
The architecture may support immediate variants:

ANDI ORI XORI

The immediate value must be extended to 64 bits according to its explicitly defined signedness and extension rule.

5.7. Shift Instructions
N300 defines three fundamental scalar shift operations.

5.7.1. Logical Left Shift
SLL

R[d] = R[a] << SHAMT

Bits shifted beyond bit 63 are discarded.

Vacated lower bits are filled with zeros.

5.7.2. Logical Right Shift
SRL

R[d] = unsigned(R[a]) >> SHAMT

Vacated upper bits are filled with zeros.

5.7.3. Arithmetic Right Shift
SRA

R[d] = signed(R[a]) >> SHAMT

Vacated upper bits are filled with copies of the original sign bit.

5.7.4. Shift Amount
For all 64-bit scalar shifts:

SHAMT = shift operand AND 0x3F

Therefore, the effective shift amount is between 0 and 63.

A shift by zero preserves the original operand.

The shift operation does not modify status flags.

5.8. Scalar Comparison Instructions
Scalar comparisons produce an explicit Boolean result.

The destination receives:

1 = TRUE

0 = FALSE

No implicit condition flags are required.

The architecture defines the following comparisons.

5.8.1. Equality
SEQ

R[d] = (R[a] == R[b]) ? 1 : 0

5.8.2. Inequality
SNE

R[d] = (R[a] != R[b]) ? 1 : 0

5.8.3. Signed Less Than
SLT

R[d] = (signed(R[a]) < signed(R[b])) ? 1 : 0

5.8.4. Signed Less Than or Equal
SLE

R[d] = (signed(R[a]) <= signed(R[b])) ? 1 : 0

5.8.5. Unsigned Less Than
SLTU

R[d] = (unsigned(R[a]) < unsigned(R[b])) ? 1 : 0

5.8.6. Unsigned Less Than or Equal
SLEU

R[d] = (unsigned(R[a]) <= unsigned(R[b])) ? 1 : 0

5.8.7. Greater Than Comparisons
Greater-than comparisons may be implemented through operand reversal of the corresponding less-than operations.

The compiler may use canonical comparisons to avoid unnecessary instruction duplication.

5.9. Scalar Immediate Operations
Scalar instructions may accept immediate constants.

The immediate operand is converted into a 64-bit value before the operation.

The conversion rule must be explicitly defined by the final instruction format.

Immediate operations may support:

Addition.
Subtraction.
Logical AND.
Logical OR.
Logical XOR.
Comparisons.
Shifts.
The maximum immediate width remains dependent on the final encoding design.

No immediate field size is frozen by this section.

5.10. Address Calculation Instructions
The SCALAR domain supports address calculation independently of memory access.

5.10.1. Effective Address Calculation
LEA

EA = R[base] + sign_extend(offset)

R[d] = EA

LEA calculates an effective address without accessing memory.

The operation does not:

Read memory.
Write memory.
Trigger memory-side effects.
Submit DMA operations.
Modify memory permissions.
5.10.2. Address Arithmetic
Address arithmetic uses unsigned 64-bit address values under the proposed baseline model.

The effective address calculation must detect arithmetic overflow.

An address calculation that exceeds the supported address representation must produce a defined address arithmetic exception rather than silently wrapping into an unrelated address.

5.10.3. Separation of Responsibilities
SCALAR defines address generation.

MEMORY defines:

Loads.
Stores.
Memory protection.
Address translation.
Alignment validation.
Memory ordering.
DMA operations.
The effective address produced by SCALAR must be validated by the applicable memory subsystem before memory access.

5.11. Conditional Branch Instructions

The SCALAR control-flow group defines conditional branches.

Branch conditions are evaluated directly from source operands.

The following operations are defined:

BEQ: Branch if operands are equal.

BNE: Branch if operands are not equal.

BLT: Branch if the first operand is signed less than the second.

BGE: Branch if the first operand is signed greater than or equal to the second.

BLTU: Branch if the first operand is unsigned less than the second.

BGEU: Branch if the first operand is unsigned greater than or equal to the second.

5.11.1. Branch Target Calculation
The branch target is calculated as:

TARGET = PC_NEXT + sign_extend(displacement)

PC_NEXT identifies the address immediately following the complete branch instruction.

The displacement is interpreted as a signed byte displacement.

The target must satisfy the architectural instruction alignment requirements.

An invalid target must generate a defined instruction-address exception.

5.11.2. Branch Behavior
If the condition is TRUE:

PC = TARGET

Otherwise:

PC = PC_NEXT

Branches have no architectural delay slots.

The architecture does not require software-visible branch delay instructions.

5.12. Unconditional Control-Flow Instructions
The SCALAR instruction family supports direct and indirect control transfers.

5.12.1. Direct Jump
JMP

PC = PC_NEXT + sign_extend(displacement)

JMP transfers execution to a PC-relative destination.

5.12.2. Indirect Jump
JMPR

PC = R[base] + sign_extend(offset)

JMPR transfers execution to an address calculated from a source register and signed displacement.

5.12.3. Function Call
CALL

R[d] = PC_NEXT

PC = PC_NEXT + sign_extend(displacement)

CALL stores the return address in an explicitly selected destination register before transferring execution.

The destination register must not be implicitly selected by undocumented conventions.

5.12.4. Indirect Function Call
CALLR

R[d] = PC_NEXT

PC = R[base] + sign_extend(offset)

5.12.5. Return
RET

PC = R[base]

RET transfers execution to an address held in a general-purpose register.

The register containing the return address is explicitly specified.

5.12.6. Control-Flow Integrity
All control transfers must respect:

Execution permissions.
Instruction alignment.
Address validity.
Agent execution isolation.
Applicable privilege restrictions.
Invalid control-flow targets must generate defined architectural exceptions.

5.13. Architectural State and Side Effects
SCALAR instructions must follow deterministic state-update rules.

Unless explicitly specified otherwise:

Source registers are not modified.
Destination registers receive the defined result.
Unrelated registers remain unchanged.
No implicit status flags are modified.
No memory operation is initiated.
No other agent's architectural state is modified.
Instructions that generate exceptions must follow precise exception semantics.

An instruction must never partially update architectural state before reporting an exception unless its semantics explicitly permit that behavior.

5.14. Scalar Execution and Concurrency
SCALAR instructions must support the N300 AI-Concurrent execution model.

Independent scalar instructions may execute concurrently when:

Their dependencies permit execution.
Their architectural state is independent.
No ordering requirement is violated.
Required hardware resources are available.
The ISA does not require a specific scalar pipeline implementation.

Implementations may use:

In-order execution.
Out-of-order execution.
Multiple arithmetic units.
Pipelined execution.
Register renaming.
Execution scheduling.
The architectural results must remain deterministic.

Each protected agent must observe its own architecturally defined scalar state.

SCALAR execution must not compromise agent isolation.

5.15. Scalar Instruction Families Summary
The proposed SCALAR instruction inventory is:

Category	Instructions
Addition	ADD
Subtraction	SUB
Multiplication	MUL, MULH, MULHU, MULHSU
Division	DIV, DIVU
Remainder	REM, REMU
Logical	AND, OR, XOR, NOT
Logical immediate	ANDI, ORI, XORI
Shifts	SLL, SRL, SRA
Comparisons	SEQ, SNE, SLT, SLE, SLTU, SLEU
Address calculation	LEA
Conditional branches	BEQ, BNE, BLT, BGE, BLTU, BGEU
Unconditional jumps	JMP, JMPR
Function calls	CALL, CALLR
Function return	RET
The listed names are architectural mnemonic proposals.

They are not binary opcode assignments.

5.16. Scalar Verification Requirements
The SCALAR instruction family must be validated through the N300 Golden Emulator.

Verification must include:

Addition boundary conditions.
Subtraction boundary conditions.
Signed and unsigned multiplication.
High-product multiplication.
Signed division.
Unsigned division.
Division by zero.
Signed division overflow.
Signed and unsigned remainder.
Logical operation correctness.
Shift boundary conditions.
Signed and unsigned comparisons.
Immediate operand extension.
Effective address calculation.
Address arithmetic overflow.
Conditional branch correctness.
Direct and indirect jumps.
Function call and return behavior.
Invalid control-flow target handling.
Precise exception behavior.
Concurrent scalar execution.
Agent state isolation.
All operations must have reproducible reference tests.

The emulator, compiler, and hardware implementations must produce identical architectural results.

5.17. Open Architectural Decisions
The following decisions remain OPEN pending formal architectural approval:

Final GPR count.
Confirmation of 64-bit GPR width.
Zero-register behavior.
Register naming conventions.
Final PC width.
Instruction alignment requirements.
Immediate operand widths.
Predicate integration.
Address translation model.
Privilege-level interaction.
Exception cause identifiers.
Division implementation requirements.
Branch displacement limits.
Calling convention.
Optional scalar extensions.
These decisions must be reconciled with Sections 3 and 4 before the SCALAR instruction family is frozen.

5.18. Scalar Architectural Closure Criteria
SCALAR may be considered architecturally complete when:

Mathematical semantics are approved.
Operand widths are finalized.
Signed and unsigned behavior is unambiguous.
Arithmetic exceptions are defined.
Address calculations are deterministic.
Control-flow semantics are complete.
Golden Emulator tests pass.
Compiler integration is verified.
No unresolved semantic contradictions remain.
Binary encoding allocation is explicitly excluded from this closure stage.

The final instruction encoding map will be designed only after the architectural behavior of SCALAR, VECTOR, and TENSOR has been established


