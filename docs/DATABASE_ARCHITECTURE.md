# Database Architecture — Logical Model

Purpose

This document describes the logical database model for Otocem-os. It defines the main entities, their primary keys, foreign key relationships, cardinality and high-level data ownership decisions. This is a logical model only — no SQL, no physical tables, and no implementation details are included.

Modeling principles

- Keep knowledge entities normalized and source-of-truth oriented (one canonical record per real-world object).
- Separate "reference" (canonical knowledge) from "instance" data produced by runtime operations.
- Support versioning and provenance metadata so knowledge contributions are auditable and revertable.
- Use UUIDs for globally-unique primary identifiers at the logical layer.

Main entities (overview)

1. Manufacturer
   - Purpose: Canonical vendor / brand record (e.g., Volkswagen, Toyota).
   - Primary key: manufacturer_id (UUID)
   - Notable attributes: name, canonical_code, country, website, notes
   - Ownership: Knowledge team or organization that contributes manufacturer metadata

2. Platform
   - Purpose: Vehicle platform or architecture (shared underpinnings across multiple models)
   - Primary key: platform_id (UUID)
   - Notable attributes: name, platform_code, description, manufacturer_id (FK)
   - Ownership: Platform engineering / knowledge authors

3. Vehicle (Model)
   - Purpose: Commercial vehicle model grouping (model name, variant and year ranges)
   - Primary key: vehicle_id (UUID)
   - Notable attributes: model_name, market, start_year, end_year, platform_id (FK), manufacturer_id (FK), variant_tags
   - Ownership: Product owners / knowledge contributors for vehicle data

4. EngineFamily
   - Purpose: Logical grouping of related engine variants
   - Primary key: engine_family_id (UUID)
   - Notable attributes: family_name, displacement_range, fuel_type, notes
   - Ownership: Powertrain knowledge team

5. TransmissionFamily
   - Purpose: Logical grouping for transmission variants
   - Primary key: transmission_family_id (UUID)
   - Notable attributes: family_name, gearbox_type, notes
   - Ownership: Powertrain knowledge team

6. ModuleType
   - Purpose: Canonical module type (ECU, BCM, TCU, ABS, Airbag, InstrumentCluster, HVAC, EPS)
   - Primary key: module_type_id (UUID)
   - Notable attributes: type_name, description, typical_interfaces
   - Ownership: Platform/module knowledge maintainers

7. Module (Module Family)
   - Purpose: Family-level grouping of specific module hardware/firmware families
   - Primary key: module_id (UUID)
   - Notable attributes: module_type_id (FK), family_name, hardware_notes, supported_protocols
   - Ownership: Module maintainers

8. ModuleInstance (Vehicle-specific module mapping)
   - Purpose: Instance of a module as fitted to a particular vehicle variant/year
   - Primary key: module_instance_id (UUID)
   - Notable attributes: module_id (FK), vehicle_id (FK), position, connector_reference, software_baseline
   - Ownership: Vehicle/configuration owners

9. DTC (Diagnostic Trouble Code)
   - Purpose: Canonical diagnostic trouble code record
   - Primary key: dtc_id (UUID)
   - Notable attributes: code (string), short_description, severity, category, is_standard (bool), manufacturer_id (FK optional)
   - Ownership: Diagnostics knowledge team

10. LiveDataSignal
    - Purpose: Canonical definition for a live data signal (PID, CAN signal, OBD parameter)
    - Primary key: signal_id (UUID)
    - Notable attributes: name, signal_identifier, units, min_value, max_value, typical_sampling_rate
    - Ownership: Diagnostics and testing teams

11. Pinout
    - Purpose: Connector pinout template or canonical pin mapping
    - Primary key: pinout_id (UUID)
    - Notable attributes: connector_id, pin_number, signal_id (FK optional), description
    - Ownership: Wiring/installation knowledge owners

12. Connector
    - Purpose: Physical connector definition
    - Primary key: connector_id (UUID)
    - Notable attributes: name, part_number, manufacturer_id (FK optional), mechanical_notes
    - Ownership: Parts and wiring maintainers

13. WiringDiagram
    - Purpose: Logical reference to a wiring diagram artifact (metadata only)
    - Primary key: wiring_diagram_id (UUID)
    - Notable attributes: title, diagram_reference, vehicle_id (FK optional), notes
    - Ownership: Service documentation team

14. RepairProcedure
    - Purpose: Canonical repair / troubleshooting procedure template
    - Primary key: repair_procedure_id (UUID)
    - Notable attributes: title, summary, estimated_time, required_tools, severity, applicable_vehicle_ids (relationship)
    - Ownership: Service & repair knowledge team

15. RetrofitProject
    - Purpose: Retrofit guidance template and compatibility metadata
    - Primary key: retrofit_id (UUID)
    - Notable attributes: title, description, compatibility_matrix_reference, risk_level
    - Ownership: Engineering/retrofit maintainers

16. TrainingMaterial
    - Purpose: Training artifact metadata
    - Primary key: training_id (UUID)
    - Notable attributes: title, objectives, duration, level, related_repair_ids
    - Ownership: Training organization

17. MediaAsset
    - Purpose: Reference to images, videos, CAN logs, oscilloscope captures (metadata only)
    - Primary key: media_id (UUID)
    - Notable attributes: asset_type (image/video/can_log/oscilloscope), storage_uri, checksum, associated_entity (polymorphic reference)
    - Ownership: Knowledge/media owners

18. User
    - Purpose: Contributor / maintainer identity
    - Primary key: user_id (UUID)
    - Notable attributes: username, display_name, email, roles
    - Ownership: Identity system (owned by platform operations)

Relationships (summary with cardinality and FK notes)

- Manufacturer 1 —* Platform
  - A manufacturer can have zero or many platforms.
  - FK: platform.manufacturer_id -> manufacturer.manufacturer_id
  - Cardinality: Manufacturer (1) to Platform (0..n)

- Platform 1 —* Vehicle
  - A platform can underpin many vehicles. Vehicles reference platform_id.
  - FK: vehicle.platform_id -> platform.platform_id
  - Cardinality: Platform (1) to Vehicle (0..n)

- Manufacturer 1 —* Vehicle
  - A vehicle has a manufacturer.
  - FK: vehicle.manufacturer_id -> manufacturer.manufacturer_id
  - Cardinality: Manufacturer (1) to Vehicle (0..n)

- Vehicle 1 —* ModuleInstance
  - A vehicle can have many fitted modules.
  - FK: module_instance.vehicle_id -> vehicle.vehicle_id
  - Cardinality: Vehicle (1) to ModuleInstance (0..n)

- ModuleType 1 —* Module
  - Each module family is of a single module type.
  - FK: module.module_type_id -> module_type.module_type_id
  - Cardinality: ModuleType (1) to Module (0..n)

- Module 1 —* ModuleInstance
  - One module family can be instantiated on many vehicles.
  - FK: module_instance.module_id -> module.module_id
  - Cardinality: Module (1) to ModuleInstance (0..n)

- Vehicle *—* EngineFamily (many-to-many)
  - Vehicles may be available with multiple engine families and engines can be used across vehicles.
  - Implemented via associative relationship VehicleEngineMapping with its own PK and FKs to vehicle_id and engine_family_id
  - Cardinality: Vehicle (0..n) to EngineFamily (0..n)

- Vehicle *—* TransmissionFamily (many-to-many)
  - Similar associative mapping for transmissions

- ModuleInstance *—* LiveDataSignal (many-to-many)
  - A module instance may expose many live signals and a signal may appear on multiple modules; associative mapping ModuleSignalMapping

- ModuleInstance 1 —* Pinout
  - A module instance may have multiple pinouts (different connectors/variants)
  - FK: pinout.module_instance_id -> module_instance.module_instance_id

- Connector 1 —* Pinout
  - A connector has many pin definitions
  - FK: pinout.connector_id -> connector.connector_id

- DTC 1 —* RepairProcedure (or many-to-many)
  - A DTC can map to many repair procedures and a procedure can address many DTCs; use associative mapping DTCRepairMapping

- RepairProcedure *—* Vehicle
  - Repair procedures can be applicable to many vehicles; use associative mapping RepairProcedureVehicle

- MediaAsset polymorphic association
  - media.associated_entity_type and media.associated_entity_id points to other entities (vehicle/module/repair/etc.)

Keys (primary & foreign key summary)

- Primary keys: All primary keys are UUIDs (e.g., manufacturer_id, platform_id, vehicle_id, engine_family_id, module_id, module_instance_id, dtc_id, signal_id, pinout_id, connector_id, wiring_diagram_id, repair_procedure_id, retrofit_id, training_id, media_id, user_id)

- Example foreign keys (logical only):
  - platform.manufacturer_id -> manufacturer.manufacturer_id
  - vehicle.platform_id -> platform.platform_id
  - vehicle.manufacturer_id -> manufacturer.manufacturer_id
  - module.module_type_id -> module_type.module_type_id
  - module_instance.module_id -> module.module_id
  - module_instance.vehicle_id -> vehicle.vehicle_id
  - pinout.module_instance_id -> module_instance.module_instance_id
  - pinout.connector_id -> connector.connector_id
  - media.associated_entity_id -> <polymorphic target id>

Cardinality matrix (representative)

- Manufacturer : Platform = 1 : 0..n
- Platform : Vehicle = 1 : 0..n
- Vehicle : ModuleInstance = 1 : 0..n
- Module : ModuleInstance = 1 : 0..n
- Vehicle : EngineFamily = 0..n : 0..n (via mapping)
- Vehicle : TransmissionFamily = 0..n : 0..n (via mapping)
- ModuleInstance : LiveDataSignal = 0..n : 0..n (via mapping)
- DTC : RepairProcedure = 0..n : 0..n (via mapping)

Data ownership and stewardship

- Manufacturer, Platform, Vehicle: Owned by Product/Vehicle knowledge team. Manufacturer-level metadata typically managed by vendor specialists.
- EngineFamily, TransmissionFamily: Owned by Powertrain knowledge team.
- ModuleType, Module, ModuleInstance: Module maintainers and vehicle configuration owners own these records. ModuleInstance records representing fitted hardware are owned by vehicle configuration authors.
- Diagnostics (DTC, LiveDataSignal, TestProcedures): Owned by Diagnostics team. They are the authoritative source for DTC definitions, signal naming and expected ranges.
- Wiring (Pinout, Connector, WiringDiagram): Owned by Wiring/Installation team. Sensitive or proprietary diagrams are referenced only via metadata and stored in controlled storage.
- RepairProcedure, TechnicalBulletin, ServiceManual reference: Owned by Service/Repair team. Procedures should include references to media and required parts.
- MediaAsset: Owned by media/knowledge contributors but subject to review by content owners referenced by associated_entity.
- Users: Identity and role assignment owned by Platform/Operations; content ownership is separate and tracked via provenance fields (created_by, last_modified_by, approved_by).

Versioning and provenance

- Each knowledge entity should include: version_id, effective_date, deprecated_flag, created_by, created_at, updated_by, updated_at, source_reference.
- Historical versions must be retained (append-only or an audit trail) to allow rollback and audit.

Polymorphism and extensibility

- MediaAsset and other reference entities use polymorphic associations to avoid duplicating media tables per entity type.
- Mapping/associative entities (e.g., VehicleEngineMapping, ModuleSignalMapping) allow many-to-many relationships and can store relationship-specific metadata (e.g., fitment_notes, applicability_range).

Entity-Relationship overview (textual/ASCII)

Manufacturer
  | 1..n
  v
Platform
  | 1..n
  v
Vehicle <----- VehicleEngineMapping ----> EngineFamily
   | 0..n                       0..n
   v
ModuleInstance <--- Module --- ModuleType
   | 0..n               | 0..n
   v
Pinout <-- Connector

DTC <---- DTCRepairMapping ----> RepairProcedure
  ^                                 ^
  |                                 |
  |                                 v
ModuleInstance <-- ModuleSignalMapping --> LiveDataSignal

MediaAsset (polymorphic) -> associated with Vehicle / ModuleInstance / RepairProcedure / TrainingMaterial

Notes and constraints

- Avoid storing large binary/proprietary assets in the repository. MediaAsset should point to external storage (S3, artifact store) with access controls.
- Sensitive or licensed content may be stored as metadata references only, with controlled storage for the payload.
- Keep reference data (codes, templates) stable and versioned so downstream consumers can rely on deterministic IDs.

Next steps

- Review entity list for omissions required by domain experts (e.g., Parts/PartNumber entity, Calibration/ROM artifacts, Security/AccessControl objects).
- Iterate on attribute lists for each entity and define JSON/YAML shape guidance (this is a candidate for Milestone 4).

