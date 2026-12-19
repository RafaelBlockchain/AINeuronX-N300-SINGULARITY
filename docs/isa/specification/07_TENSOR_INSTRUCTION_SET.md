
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

Its completion must inc
