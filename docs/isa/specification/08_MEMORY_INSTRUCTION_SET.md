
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

Load ordering.
Store ordering.
Read-after-write dependencies.
Write-after-read dependencies.
Write-after-write dependencies.
DMA visibility.
Shared-memory visibility.
Descriptor publication.
Completion visibility.
Device-memory ordering.
MEMORY instructions must expose the access events required by the CONCURRENT model.

The MEMORY family does not independently establish a complete memory consistency model.

No implementation may assume stronger or weaker ordering than the finalized CONCURRENT specification permits.

8.25. Atomic Memory Operations
N300 may support atomic memory operations for concurrent workloads.

Candidate operations include:

ATOMIC_LOAD.
ATOMIC_STORE.
ATOMIC_EXCHANGE.
ATOMIC_COMPARE_EXCHANGE.
ATOMIC_ADD.
ATOMIC_SUB.
ATOMIC_AND.
ATOMIC_OR.
ATOMIC_XOR.
ATOMIC_MIN.
ATOMIC_MAX.
Atomic operations must define:

Supported access widths.
Alignment requirements.
Memory-region restrictions.
Atomicity guarantees.
Operand interpretation.
Return-value behavior.
Failure behavior.
Memory-ordering parameters.
Atomicity and ordering are separate architectural properties.

The CONCURRENT specification must define the permitted memory-ordering modes and synchronization semantics.

The final atomic instruction inventory remains OPEN.

8.26. Memory-Mapped I/O
N300 may support memory-mapped device access.

Device memory must be distinguishable from ordinary cacheable memory through architectural memory attributes or equivalent mechanisms.

Device accesses may require:

Restricted access widths.
Specific alignment.
Non-cacheable behavior.
Defined ordering.
Device-specific permission checks.
Explicit completion semantics.
The architecture must prevent inappropriate speculative or reordered accesses to device regions when such behavior could violate device requirements.

The exact device-memory model remains OPEN pending the CONCURRENT and system-control specifications.

8.27. Memory Protection and Agent Isolation
All memory operations must enforce the protection boundaries of the executing agent.

An agent must not gain access to another agent's private memory merely by constructing an address.

Memory protection must apply to:

Scalar loads and stores.
Vector loads and stores.
Tensor accesses.
Gather and scatter operations.
DMA operations.
Atomic operations.
Device-memory accesses.
Descriptor-based transfers.
The protection architecture must define:

Private memory regions.
Shared memory regions.
Read-only regions.
Executable regions.
Device regions.
DMA-authorized regions.
Permission inheritance, where applicable.
Unauthorized accesses must generate defined exceptions.

The physical protection implementation remains implementation-defined.

8.28. Memory Descriptors
Complex memory operations may use memory-resident descriptors.

A memory descriptor may contain:

Operation type.
Source address.
Destination address.
Transfer length.
Element width.
Dimensions.
Strides.
Layout.
Access attributes.
Agent identifier.
Permission metadata.
Completion reference.
Descriptors must be validated before execution.

Descriptor validation must include:

Descriptor address validity.
Descriptor size.
Descriptor alignment.
Field validity.
Address-range validity.
Permission verification.
Ownership verification.
Reserved-field validation.
The descriptor layout and binary representation remain OPEN.

Descriptor submission and completion mechanisms are defined by the CONCURRENT architecture.

8.29. Memory Faults and Exceptions
The MEMORY instruction family must define architectural exceptions for invalid memory operations.

Potential exception categories include:

Address arithmetic overflow.
Invalid virtual address.
Address translation failure.
Read permission violation.
Write permission violation.
Execute permission violation.
Alignment violation.
Invalid access width.
Out-of-bounds access.
Invalid memory descriptor.
Invalid agent ownership.
DMA access violation.
Device access failure.
Unsupported memory operation.
Resource exhaustion.
The architecture must distinguish:

Address-generation failures.
Translation failures.
Protection failures.
Alignment failures.
Physical access failures.
Asynchronous transfer failures.
For synchronous scalar operations, a failed load must not update its destination register.

A failed store must not modify memory when validation rejects the access before the write is committed.

For vector, tensor, and DMA operations, the architecture must define the partial-completion and recovery model.

All exceptions must provide sufficient information for software diagnosis and recovery.

8.30. Memory Atomicity and Transaction Boundaries
The architecture must distinguish between:

Individual memory accesses.
Multi-element vector accesses.
Tensor tile transfers.
Multi-dimensional transfers.
DMA transactions.
Atomic memory operations.
A multi-element operation must not be assumed to be globally atomic unless the applicable instruction profile explicitly guarantees it.

The architecture must define the observable behavior of partial completion.

The final transaction boundaries and atomicity guarantees remain OPEN.

8.31. Memory Capability Discovery
N300 implementations must expose their supported memory capabilities through an architectural capability mechanism.

Discoverable properties should include:

Supported address width.
Supported access widths.
Supported address spaces.
Translation capabilities.
Page-size support.
Alignment capabilities.
Vector memory capabilities.
Tensor memory capabilities.
DMA availability.
DMA transfer limits.
Atomic operation support.
Cache-management capabilities.
Device-memory support.
Maximum supported transfer dimensions.
Memory protection capabilities.
Software must not assume that every implementation supports every optional memory feature.

The exact capability register or discovery mechanism remains OPEN.

8.32. Memory Concurrency
N300 supports concurrent memory activity across independent execution domains.

Memory operations may overlap with:

Scalar execution.
Vector execution.
Tensor execution.
DMA transfers.
Independent agents.
Other memory operations.
Concurrent operations must preserve:

Memory protection.
Agent ownership.
Address-space isolation.
Defined memory dependencies.
Architectural ordering.
Result integrity.
Completion semantics.
The architecture does not require all memory operations to execute simultaneously.

Actual concurrency depends on available memory bandwidth, execution resources, and implementation capabilities.

8.33. Golden Emulator Requirements
The N300 Golden Emulator must implement the architectural memory behavior defined by this section.

Verification must include:

Scalar load correctness.
Scalar store correctness.
Signed and unsigned load behavior.
Effective-address calculation.
Address overflow detection.
Address translation behavior.
Memory permission checking.
Agent memory isolation.
Alignment behavior.
Endianness behavior.
Vector load correctness.
Vector store correctness.
Masked memory access.
Strided memory operations.
Indexed memory operations.
Gather behavior.
Scatter behavior.
Tensor memory access.
Tensor boundary protection.
Memory initialization.
Memory copy.
DMA descriptor validation.
DMA transfer correctness.
DMA failure behavior.
Cache-management semantics, where supported.
Prefetch behavior, where supported.
Atomic memory operations, where supported.
Device-memory access rules.
Memory exception reporting.
Partial-transfer behavior.
Memory ordering interface compatibility.
Concurrent memory access.
Completion visibility.
Golden Emulator and compiler agreement.
Tests must include:

Minimum and maximum supported access widths.
Aligned and unaligned addresses.
Valid and invalid memory regions.
Boundary addresses.
Permission violations.
Address overflow.
Multiple agents.
Shared and private memory.
Masked vector accesses.
Partial tensor tiles.
Invalid DMA descriptors.
Overlapping transfers.
Resource exhaustion.
Concurrent memory workloads.
Every supported memory feature must have reproducible reference tests.

8.34. Open Architectural Decisions
The following decisions remain OPEN:

Architectural address width.
Virtual and physical address representation.
Address-space organization.
Page-table architecture.
Supported page sizes.
TLB architecture.
Translation invalidation mechanism.
Memory protection model.
Permission encoding.
Scalar access-width inventory.
Vector memory instruction inventory.
Tensor memory interface.
Maximum supported transfer width.
Addressing-mode inventory.
Unaligned-access policy.
Default endianness.
Stride representation.
Negative-stride support.
Gather and scatter conflict behavior.
DMA descriptor layout.
DMA maximum transfer size.
DMA partial-completion behavior.
Cache hierarchy.
Cache-line size.
Cache maintenance semantics.
Prefetch fault behavior.
Atomic operation inventory.
Atomic access widths.
Memory consistency model.
Device-memory ordering.
Memory transaction boundaries.
Capability discovery mechanism.
Memory fault recovery model.
These decisions must be resolved before the MEMORY instruction family is frozen.

8.35. Memory Architectural Closure Criteria
The MEMORY instruction family may be considered architecturally complete when:

Address representation is finalized.
Address-space organization is defined.
Translation behavior is specified.
Memory protection rules are complete.
Scalar load and store semantics are finalized.
Vector memory semantics are finalized.
Tensor memory interfaces are consistent with TENSOR.
Addressing modes are fully specified.
Alignment behavior is unambiguous.
Endianness is approved.
Strided and indexed access semantics are complete.
DMA descriptors and transfer behavior are defined.
DMA failure and recovery semantics are complete.
Cache interfaces are specified.
Atomic operations are defined, if included.
Device-memory behavior is specified.
Memory ordering is consistent with CONCURRENT.
Agent isolation is verified.
Exception behavior is complete.
Partial-completion semantics are defined.
Golden Emulator tests pass.
Compiler integration is verified.
Hardware conformance requirements are established.
No unresolved semantic contradictions remain.
Binary opcode allocation is explicitly excluded from this closure stage.
