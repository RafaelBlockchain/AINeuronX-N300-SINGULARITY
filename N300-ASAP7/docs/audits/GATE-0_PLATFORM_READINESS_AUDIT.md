N300-ASAP7

GATE 0 — PLATFORM READINESS AUDIT

Document ID: N300-ASAP7-AUD-001
Version: 1.0
Status: INITIAL AUDIT — NOT VERIFIED
Project: AINeuronX N300 SINGULARITY
Platform: ASAP7 Predictive PDK
Target PDK Version: ASAP7 v1.7
Synthesis Candidate: Yosys
Physical Design Candidate: OpenROAD
Parent Methodology: N300-ASAP7-METH-001
Classification: Engineering Audit

---

1. AUDIT PURPOSE

This document establishes the first formal readiness audit for the N300-ASAP7 development platform.

Gate 0 determines whether the required technology files, standard-cell libraries, toolchain, and configuration are available and sufficiently validated to support reproducible N300 synthesis and physical design experiments.

The audit evaluates five principal areas:

1. ASAP7 PDK integrity and version.
2. Standard-cell libraries and technology files.
3. Process, voltage, and temperature configurations.
4. Yosys synthesis compatibility.
5. OpenROAD physical design compatibility.

This document is an audit record and verification checklist.

It does not declare the platform operational before the required evidence has been collected.

2. AUDIT STATUS DEFINITIONS

Every audit requirement must use one of the following statuses:

Status| Meaning
PASS| Requirement verified with documented evidence.
FAIL| Requirement tested and found non-compliant.
NOT VERIFIED| Evidence is insufficient or verification has not been performed.
NOT APPLICABLE| Requirement does not apply, with justification.

A requirement cannot receive PASS solely because a file, repository, or tool is mentioned in documentation.

3. INITIAL AUDIT SUMMARY

Audit Area| Initial Status
Official ASAP7 source identified| PASS — public reference
ASAP7 v1.7 reference identified| PASS — public reference
Local PDK installation| NOT VERIFIED
PDK file integrity| NOT VERIFIED
Standard-cell libraries| NOT VERIFIED locally
Liberty files| NOT VERIFIED locally
LEF files| NOT VERIFIED locally
Process corners| NOT VERIFIED locally
Yosys installation| NOT VERIFIED
Yosys synthesis compatibility| NOT VERIFIED
OpenROAD installation| NOT VERIFIED
OpenROAD platform compatibility| NOT VERIFIED
Reproducible baseline flow| NOT VERIFIED

Overall Gate 0 Status: NOT VERIFIED

The public reference information establishes the intended platform baseline. It does not establish local installation or operational compatibility.

4. OFFICIAL ASAP7 REFERENCE BASELINE

4.1 Primary PDK source

Official public repository:

https://github.com/The-OpenROAD-Project/asap7

The repository identifies:

- ASAP7 PDK version 1.7.
- PDK source directory: asap7_pdk_r1p7.
- Standard-cell library repositories.
- Installation instructions.
- Technology documentation.

Reference:

https://github.com/The-OpenROAD-Project/asap7/blob/main/README.md

Audit status: PASS — official public reference identified.

4.2 Standard-cell library references

The upstream repository identifies the following library families:

- asap7sc6t_26
- asap7sc7p5t_27
- asap7sc7p5t_28

The 7.5-track library reference identifies version 28.

The project must select and document a specific library configuration before its first official synthesis baseline.

The selection must consider:

- Library availability.
- Timing model compatibility.
- Physical abstracts.
- Cell functionality.
- Track architecture.
- Supported operating conditions.

Audit status: PASS — upstream references identified.

Local availability: NOT VERIFIED.

4.3 Predictive PDK limitations

ASAP7 is a predictive academic and research platform.

It must not be treated as:

- A commercial foundry process.
- A production-qualified manufacturing platform.
- Evidence of actual N300 silicon fabrication.
- A guarantee of achievable frequency, area, or power.

Official reference:

https://asap.asu.edu/

Audit status: PASS — platform classification established.

5. PDK INTEGRITY AUDIT

5.1 Required verification

The following items must be inspected in the actual local PDK installation:

ID| Requirement| Status
PDK-001| PDK source repository identified| NOT VERIFIED
PDK-002| PDK version confirmed as 1.7| NOT VERIFIED
PDK-003| Source commit or release identified| NOT VERIFIED
PDK-004| Installation instructions available| NOT VERIFIED
PDK-005| Required technology files present| NOT VERIFIED
PDK-006| Device model files present| NOT VERIFIED
PDK-007| File integrity checks recorded| NOT VERIFIED
PDK-008| License and usage conditions reviewed| NOT VERIFIED

5.2 Required evidence

The audit must preserve:

- Repository URL.
- Exact source commit.
- Local installation path.
- PDK version information.
- File inventory.
- File checksums.
- Installation log.
- Known missing components.

No PDK installation may be designated as verified without an auditable inventory.

6. STANDARD-CELL LIBRARY AUDIT

6.1 Required library components

The selected standard-cell library configuration must be inspected for:

- Liberty timing models.
- LEF physical abstracts.
- Technology LEF.
- Cell naming consistency.
- Cell function definitions.
- Sequential cell definitions.
- Combinational cell definitions.
- Buffer and inverter cells.
- Physical site definitions.

6.2 Liberty verification

The audit must identify:

- Library model format.
- Timing model type.
- Operating conditions.
- Voltage.
- Temperature.
- Cell coverage.
- Sequential timing definitions.
- Missing or unsupported cells.

Where supported by the selected flow, NLDM and CCS configurations may be evaluated independently.

They must not be treated as interchangeable without validation.

6.3 LEF verification

The audit must confirm:

- Technology LEF availability.
- Standard-cell LEF availability.
- Routing layer definitions.
- Placement site definitions.
- Cell dimensions.
- Pin definitions.
- Obstruction definitions.

6.4 Library acceptance

A library configuration may pass this section only when its Liberty and LEF views are identified, internally consistent, and successfully consumed by the selected tools.

Audit status: NOT VERIFIED.

7. PROCESS CORNER AUDIT

The project must verify process corners from the actual selected library distribution and flow configuration.

The audit must not assume that every PDK release, library family, or timing model exposes identical corner coverage.

Required information:

Field| Required Evidence
Corner identifier| Exact library corner
Liberty model| Exact file path
Voltage| Library operating condition
Temperature| Library operating condition
RC model| Corresponding configuration
Timing model| NLDM or CCS, as applicable
Tool compatibility| Successful library loading

The OpenROAD-flow-scripts ASAP7 platform configuration provides an implementation reference for corner-specific operating conditions and library selection.

Reference:

https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts/tree/master/flow/platforms/asap7

The N300 project must independently validate its selected configuration.

Audit status: NOT VERIFIED.

8. TOOLCHAIN INSTALLATION AUDIT

8.1 Yosys

Required checks:

- Yosys executable available.
- Version captured.
- Executable path recorded.
- Required synthesis commands available.
- Liberty loading supported.
- Technology mapping supported.
- Selected ASAP7 library successfully loaded.

Initial command:

yosys -V

Expected evidence:

- Tool version.
- Execution result.
- Environment information.

Audit status: NOT VERIFIED.

8.2 OpenROAD

Required checks:

- OpenROAD executable available.
- Version captured.
- Executable path recorded.
- Platform configuration available.
- Technology LEF loading supported.
- Liberty loading supported.
- Basic design database creation successful.

Initial command:

openroad -version

Expected evidence:

- Tool version.
- Execution result.
- Environment information.

Audit status: NOT VERIFIED.

8.3 Supporting tools

The audit must also identify the availability and versions of:

- Verilator.
- Python.
- Tcl.
- Make.
- Git.
- OpenSTA or the timing engine integrated into the selected OpenROAD flow.

Where a tool is not required for the initial baseline, its status must be documented rather than silently assumed.

Audit status: NOT VERIFIED.

9. SYNTHESIS COMPATIBILITY TEST

The first synthesis compatibility experiment must use a minimal, independently verifiable RTL module.

The experiment must not depend on the complete N300 processor.

9.1 Test module

The initial test design should contain:

- Clock input.
- Reset input.
- Small integer datapath.
- Registered output.
- Simple control logic.

9.2 Required checks

1. RTL parsing succeeds.
2. RTL elaboration succeeds.
3. Synthesis completes.
4. Standard cells are mapped.
5. No unexplained black boxes remain.
6. Synthesis warnings are reviewed.
7. Cell statistics are generated.
8. The resulting netlist is preserved.

9.3 Required artifacts

- Test RTL.
- Synthesis script.
- Tool log.
- Mapped netlist.
- Cell statistics.
- Library manifest.
- Git commit reference.

Audit status: NOT VERIFIED.

10. PHYSICAL DESIGN COMPATIBILITY TEST

The first physical design experiment must use the mapped test module from Section 9.

10.1 Required stages

The initial OpenROAD compatibility test must evaluate:

1. Technology and library loading.
2. Design import.
3. Floorplan initialization.
4. Standard-cell placement.
5. Basic timing analysis.
6. Physical database export.

Clock-tree synthesis and routing should be tested when the minimal design and platform configuration are ready.

10.2 Required evidence

- OpenROAD script.
- Tool log.
- Technology LEF.
- Cell LEF.
- Liberty files.
- Floorplan configuration.
- Placement report.
- Timing report.
- Physical database output.

A successful design import alone is not sufficient to declare physical design readiness.

Audit status: NOT VERIFIED.

11. REPRODUCIBILITY AND MANIFEST AUDIT

Each Gate 0 experiment must produce a reproducibility record.

Required fields:

EXPERIMENT_ID:
DATE:
REPOSITORY:
GIT_COMMIT:
OPERATING_SYSTEM:
PDK_VERSION:
PDK_SOURCE_COMMIT:
LIBRARY_CONFIGURATION:
LIBERTY_FILES:
LEF_FILES:
PROCESS_CORNER:
VOLTAGE:
TEMPERATURE:
YOSYS_VERSION:
OPENROAD_VERSION:
VERILATOR_VERSION:
SYNTHESIS_SCRIPT:
PHYSICAL_DESIGN_SCRIPT:
RESULT:
KNOWN_LIMITATIONS:

The project must preserve file hashes for the PDK artifacts and relevant scripts.

An experiment that cannot be reconstructed from its recorded configuration must not be accepted as an official baseline.

Audit status: NOT VERIFIED.

12. CALIBRE AND ADVANCED VERIFICATION COLLATERAL

ASAP7 documentation identifies additional Calibre collateral distributed separately from the main public repository.

The project must distinguish:

- Public PDK files.
- Separately distributed Calibre decks.
- Tool-specific licensing requirements.
- Optional advanced verification collateral.

The absence of separately distributed Calibre decks must not be misrepresented as a failure of basic Yosys/OpenROAD synthesis.

However, DRC, LVS, and extraction signoff capabilities must not be claimed unless the required decks and compatible tools are actually available and validated.

Reference:

https://asap.asu.edu/

Audit status: NOT VERIFIED.

13. GATE 0 ACCEPTANCE CRITERIA

Gate 0 may be approved only when the following mandatory conditions are satisfied:

Acceptance ID| Condition| Required Status
G0-001| ASAP7 v1.7 source verified| PASS
G0-002| PDK integrity inventory completed| PASS
G0-003| Standard-cell library configuration selected| PASS
G0-004| Liberty files validated| PASS
G0-005| LEF files validated| PASS
G0-006| Process corner configuration verified| PASS
G0-007| Yosys installation verified| PASS
G0-008| Yosys synthesis compatibility demonstrated| PASS
G0-009| OpenROAD installation verified| PASS
G0-010| OpenROAD platform compatibility demonstrated| PASS
G0-011| Reproducibility manifest generated| PASS
G0-012| Known limitations documented| PASS

A single unresolved mandatory requirement prevents Gate 0 approval.

14. FINAL AUDIT DECISION

Current Decision: NOT VERIFIED — GATE 0 OPEN

The official ASAP7 v1.7 public reference has been identified.

However, the actual N300 development environment has not yet been demonstrated to contain a complete, compatible, reproducible PDK and toolchain installation.

No synthesis or physical design readiness claim is authorized at this stage.

The next engineering action is to collect local installation evidence, validate the library configuration, and execute the first minimal synthesis and physical design compatibility experiments.

15. AUDIT CHANGE LOG

Version| Status| Description
1.0| INITIAL AUDIT| Established Gate 0 requirements and verification baseline.

---

END OF AUDIT DOCUMENT

N300-ASAP7 — Gate 0 Platform Readiness Audit
Document ID: N300-ASAP7-AUD-001
Version: 1.0
Status: NOT VERIFIED — GATE 0 OPEN
