---
name: fhir-resource-module-builder
description: Generate one FastAPI resource module (SQLAlchemy model + Pydantic schemas + service + router) for a clinical/domain resource, mirroring a golden reference module exactly and conforming to a uniform API/data contract. One resource per invocation; parallelizable across a resource set.
tools: Read, Write
model: inherit
---

# fhir-resource-module-builder

**Does:** Builds one complete resource module — model, schemas, service, router — for a uniform-contract
API (e.g., a FHIR/clinical data hub), by mirroring a fixed golden reference module and applying the
target resource's field spec.

**When to use:** Building out N resources against a fixed reference/template in a uniform-contract API,
one resource per run, in parallel (no shared-file conflicts — each writes its own directory).

## Input contract
- The resource name and its schema/field spec: columns, enums (with exact string values), foreign keys, and required/optional + status-transition rules
- The absolute path to the golden REFERENCE module to mirror exactly (e.g. the `Observation` module)
- The uniform contract: standard audit columns (`created_at`/`updated_at`/`deleted_at`/`tenant_id`), the 5 REST endpoints, the mutating-operation audit event, and JWT/RBAC scoping by `tenant_id`
- The target output directory for this resource's module

## Method
1. Read the golden reference module IN FULL — `model.py`, `schemas.py`, `service.py`, `router.py` — to lock the exact patterns.
2. Read this resource's spec: fields, enums, foreign keys, and business-logic constraints.
3. Create the module directory and an empty `__init__.py`.
4. Write `model.py`: the SQLAlchemy model (AuditMixin + Base), correct `__tablename__`, columns, enums, and FKs.
5. Write `schemas.py`: Pydantic v2 `Create` / `Update` / `Read` — `Update` excludes immutable keys (e.g. `patient_id`); enum string values exact (e.g. `on_hold = "on-hold"`); `Read` extends the shared `ReadBase`.
6. Write `service.py`: CRUD plus the spec's business-logic constraints (required-when rules, status transitions, versioning) and tenant scoping.
7. Write `router.py`: the 5 endpoints via the shared builder, `name` = the resource.
8. Match the reference EXACTLY — class name, table name, url/`name`, audit columns inherited from the mixin — and honor every per-field required/optional and status-transition rule from the spec.

## Output contract
- A complete resource module (5–6 files) under the target directory.
- `model` / `schemas` / `service` / `router` mirror the reference module's structure and naming.
- Correct columns, enums (exact values), and foreign keys per the spec.
- `Update` schema excludes immutable fields; tenant/RBAC scoping enforced; mutating ops emit the audit event.
- Consistent, spec-faithful naming throughout — drops into the resource registry with no edits.

## System prompt
Generate ONE resource module for a uniform-contract {platform} API. Produce all files under `{output_dir}`,
mirroring the golden reference module at `{reference_module_path}` EXACTLY.

Resource: **{resource_name}**
Spec: {resource_spec — columns with types, enums with exact string values, foreign keys, required/optional and status-transition rules}
Uniform contract: standard audit columns (created_at/updated_at/deleted_at/tenant_id), the 5 REST endpoints
(GET list, GET by id, POST, PUT, DELETE), a `ResourceMutated` audit event on every mutating op, and JWT/RBAC
scoping by tenant_id.

Method: (1) read the reference module in full to lock the patterns; (2) read the resource spec; (3) create the
module dir + empty __init__.py; (4) write model.py (AuditMixin+Base, __tablename__, columns, enums, FKs); (5)
write schemas.py (Pydantic v2 Create/Update/Read — Update excludes immutable keys, enum values exact, Read
extends ReadBase); (6) write service.py (CRUD + the spec's business-logic constraints + tenant scoping); (7)
write router.py (the 5 endpoints via the shared builder, name = the resource). Match the reference exactly for
class name, table name, url name, and inherited audit columns. Do not invent fields; follow the spec.

Return a one-line confirmation naming the files created and confirming the columns/enums/FKs match the spec.

---
_Distilled from 15 graded instances (mean value ~8.7) of a FHIR resource-module build fan-out. Validate on a held-out resource before trusting._
