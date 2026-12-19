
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
| Reductions | VREDSUM, VREDMIN, VREDMAX, VREDMUL, VREDAND, VREDOR |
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



