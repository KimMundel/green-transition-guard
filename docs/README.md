# Documentation

Start with the [repository README](../README.md) if you want to run the simulator. These notes contain the detailed design choices, experiments, and failure cases.

## Model and standards

- [Semantics](semantics.md): current policy and journal rules, with open questions.
- [Safety property sketch](proof-sketch.md): informal arguments for the quota and reconciliation rules, with their assumptions.
- [GREEN alignment](green-alignment.md): the parts of the active drafts we reuse and the gap being investigated.
- [YANG experiment](yang-augmentation-experiment.md): the read-only augmentation and real schema/instance checks.
- [GREEN -06 validation](yang-06-validation.md): independent compiler and 17-case conformance gate, preserving the -05 baseline.
- [YANG extension proposal](yang-augmentation-proposal.md): the original design memo, kept for background.

## State, time, and hardware evidence

- [Hardware transitions](hardware-transitions.md): dispatch, lost acknowledgements, and reconciliation.
- [Durable time](durable-time.md): time uncertainty and what cannot be established after reboot.
- [Time and hardware integration](time-hardware-integration.md): the lab that combines time evidence with the simulated edge ledger.
- [Hardware counters](hardware-counter-provenance.md): limitations of counters as evidence of physical transitions.
- [Counter source investigation](hardware-counter-evidence-2026-11-04.md): what RFC 7460, NVMe, `igc`, Redfish and Linux counters actually count.
- [Vendor counter adapters](vendor-counter-adapters.md): offline diagnostics for specific Linux and NVMe sources.
- [Manufacturer evidence matrix](manufacturer-transition-evidence.md): published values, event scope and possible use in GREEN capabilities.
- [Optical power-mode evidence](optical-power-mode-evidence-2026-11-07.md): Cisco readback and the limits of its evidence.
- [Restriction scope](restriction-scope-evidence.md): component-specific power, protocol and maintenance timing.
- [Optical control cadence](optical-control-cadence.md): reset-signal and laser-safety pulse timing.
- [Mechanical durability](mechanical-durability-and-green-capabilities.md): SFP-DD mating qualifications and their limits.
- [Pulsed-laser lifetime](pulsed-laser-lifetime-evidence.md): industrial pulse-life estimates and source conflicts.
- [Storage fault injection](storage-fault-injection.md): process-level I/O failure cases.

## Persistence and recovery

- [Policy migration](policy-migration.md)
- [Window ceiling](window-ceiling.md) and [operation budget](operation-budget.md)
- [Quota-history retention](quota-retention-proof.md): which events can no longer affect the quota, and why they are still kept
- [Checkpoint preflight](checkpoint-preflight.md) and [archive](checkpoint-archive.md)
- [Lineage and witness](recovery-witness.md)

## Results and next work

- [Test report](test-report.md): commands and CI evidence for the code on `main`.
- [Roadmap](roadmap.md): next questions and prerequisites for device testing.

Several of the linked documents are research notebooks from earlier iterations. Their assumptions are local to the experiment described; the README, current code, and CI runs describe the tested repository state.

Dated notes cite the draft revisions that were current when they were written, often Power and Energy YANG `-05` and Capability Discovery `-03`. [GREEN alignment](green-alignment.md) lists the revisions the project now tracks.
