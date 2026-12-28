# Project DICOM links onto the native iTop flow map

## Installation and ownership

The optional `br-medicaldevice-bridge-for-dataflows` 1.0.0 requires `br-medicaldevice` 3.3.0 and `itop-flow-map` 3.3.0 or later. [Setup](installation.md) auto-selects it when both are selected. The native module supplies `DataFlow`, `DataFlowType`, `DataFlowProtocol` and the CI map. The medical bridge adds `MedicalDicomDataFlow`, a concrete `DataFlow` subclass. A link documents an intended relationship. A generated flow describes its CI payload path. Neither object confirms live traffic or configures network controls.

```mermaid
flowchart TD
    Link[MedicalDicomCommunicationLink] -->|source_ae_id| A[Source AE]
    Link -->|target_ae_id| B[Target AE]
    A --> C[Source CI]
    B --> D[Target CI]
    Link --> Sync[MedicalDicomFlowSync]
    C --> Sync
    D --> Sync
    Sync -->|one record per leg| F[MedicalDicomDataFlow]
    F -->|dicom_link_id| Link
    F --> Map[Native CI flow map]
```

The [synchronizer](../br-medicaldevice-bridge-for-dataflows/src/Service/MedicalDicomFlowSync.php) resolves the CI from each AE. It removes zero IDs from `functionalci_id` and `medicaldevicemie_id`, then deduplicates. Two identical nonzero IDs count as one. Two different IDs are ambiguous. Each AE and its single existing non-flow `FunctionalCI` must belong to the link organization. A `DataFlow` or subclass cannot serve as an endpoint. The two resolved CIs must differ. The resolver does not retest AE role, protocol or status.

## Direction and synchronization matrix

The blocking uniqueness and reconciliation key is (`dicom_link_id`, `dicom_leg`). A leg is one direction of payload travel. A and B below are the CIs of the initiating and responding AEs respectively.

| Link direction | `forward` | `reverse` | Eligible flow count |
| --- | --- | --- | --- |
| `PUSH` | A → B | Absent | 1 |
| `PULL` | Absent | B → A | 1 |
| `BIDIR` | A → B | B → A | 2 |

| Trigger or condition | Synchronization behavior | Result to verify |
| --- | --- | --- |
| Initial or later installation | `MedicalDicomFlowInstaller::AfterDatabaseCreation` runs `reconcileAll()` and logs totals | Existing eligible links are backfilled |
| Link insert or update | `MedicalDicomFlowListener` handles `EVENT_DB_AFTER_WRITE` at priority 30 | Create missing legs, update changed fields, retain matching IDs and delete surplus legs |
| Source or target AE replaced | Resolve both CIs again on link write | Surviving legs change CI references in place |
| Existing AE changes `medicaldevicemie_id`, `functionalci_id` or `org_id` | Reconcile every link with this source or target | Corrected assignments restore missing flows |
| New AE, role-only or status-only AE change, direct CI edit | No immediate reconciliation by this listener | Inspect affected links. Scheduled repair reevaluates CI eligibility |
| Missing AE or CI, ambiguous assignment, shared host, flow as host or organization mismatch | No desired legs. Log warning with link ID, increment `review` and withdraw existing managed legs | Link stays. A later valid mapping creates fresh records |
| `BIDIR` → `PULL` | Keep reverse leg, delete forward | Reverse ID and manual fields survive |
| `PUSH` → `PULL` | Remove forward, create reverse | Manual values on the removed record do not transfer |
| Description, organization or status change | Copy description and organization, recheck eligibility and derive status | `production` and `deprecated` → `active`. `planned`, `approved` and `obsolete` → `inactive` |
| Owner deleted | `dicom_link_id` uses `DEL_AUTO` in the deletion plan | Remove its legs only. Parallel links and independent flows survive |
| Managed fields drift or a leg disappears | Reconcile by link ID and leg, including inactive records | Restore expected fields and missing records, preserve unrelated values |
| Duplicate stored leg, unsupported status or unknown direction for resolved CIs | Exception interrupts reconciliation | Inspect and correct the cause. Duplicate rows are never merged automatically |

## Which flow fields can I edit?

The [managed flow PHP parent](../br-medicaldevice-bridge-for-dataflows/src/Model/_MedicalDicomDataFlow.php) marks the eight managed fields read-only via `EVENT_DB_SET_ATTRIBUTES_FLAGS`. `CheckDicomFlowOwner` blocks direct creation and changes to those fields at `EVENT_DB_CHECK_TO_WRITE` unless the synchronizer is writing for that owner. `CheckDicomFlowDelete` blocks direct deletion at `EVENT_DB_CHECK_TO_DELETE` except during reconciliation or when the owner is in the deletion plan. All three listeners have rank 30. Other native validation and reference constraints still apply.

| Field group | Authority and values |
| --- | --- |
| `dicom_link_id`, `dicom_leg` | Bridge ownership and leg identity. Both required |
| `source_id`, `destination_id` | Required native `AttributeExternalKey` references to `FunctionalCI`, `DEL_MANUAL`, ordered by direction |
| `org_id`, `description` | Link organization and description |
| `name` | Generated as `DICOM #42 (forward)` for link 42's forward leg |
| `status` | Required native `AttributeEnum`, `active` by native default, `inactive` marks the flow obsolete. Bridge sets it from link status |
| `source_impact`, `destination_impact` | Editable required `AttributeEnum` values `yes` or `no`. Native defaults yes/no. Bridge creates both as `no` |
| `execution_frequency` | Editable required `AttributeEnum`. Native options `realtime`, `ondemand`, `hourly`, `daily` (default), `weekly`, `monthly`, `yearly`. Bridge adds `unspecified` to the native field and uses it on creation |
| `dataflowtype_id`, `dataflowprotocol_id` | Optional editable `AttributeExternalKey` references to `DataFlowType` and `DataFlowProtocol`, `DEL_MANUAL`. AE protocol is not copied |
| `documentation_url`, `last_change_date` | Optional native `AttributeURL` and `AttributeDate`, outside bridge ownership |

The other [inherited FunctionalCI fields](data-model.md#medicaldevice-inherited-cmdb-attributes) remain subject to normal permissions. Native search covers `org_id`, `source_id`, `destination_id` and `status`. Default search includes `dataflowtype_id` as well. The native list shows name, endpoints, type and business criticality. The managed subclass defines its own details layout with only `dicom_link_id` and `dicom_leg`. In iTop 3.3 a class-specific details list replaces the parent list. Use the inherited list to inspect endpoints. Editable here describes what the bridge permits on write. Additional fields need a suitable presentation or an authorized integration to edit them.

## View the native flow map

1. Open a communication link or an AE and select **DICOM data flows**. These read-only dashboards use `dicom_dataflows`. A link shows its own flows. An AE shows visible flows for links in which it participates.
2. Inspect `source_id` and `destination_id` in the flow list. Open a flow and follow **DICOM communication link** to verify its owner. For [Demo Radiology](DICOM.md#installed-ct-and-pacs-example) the production PUSH link has one forward record.
3. On Demo CT Scanner use **Outbound flows...** in the CI actions. On Demo PACS Server use **Inbound flows...**. The native `dataflows` relation follows the payload even with both impact flags set to no. Native `impacts` navigation depends on those flags. The native `FunctionalCI.dataflows` dashboard appears only on selected CI presentations. Use the actions or the medical dashboards if no native tab appears.
4. Enable display of obsolete objects to inspect inactive records. For missing arrows, check both CI assignments and the organization before changing the status.

## Repair and preview

In an initialized administrative iTop PHP context with the bridge installed, preview the counts before applying any repair.

```php
use BR\Extension\Medicaldevice\DataFlows\Service\MedicalDicomFlowSync;

$counts = MedicalDicomFlowSync::reconcileAll(true);
print_r($counts);
```

`create`, `update` and `delete` count flow changes. `review` counts unresolved links. Preview still takes locks and may log warnings. It does not write or delete flow records. To apply after review, call `MedicalDicomFlowSync::reconcileAll()` or target one existing link with `MedicalDicomFlowSync::reconcile(42)` using its actual ID.

Each reconciliation locks one link for update and runs in a transaction or a savepoint inside an existing transaction. Failures roll back the flow work for that link and propagate. A full pass has no catch-and-continue loop. It can stop before later links. Check iTop and setup logs for warnings and blocking references. A failed full pass can end without totals. Unknown direction and status exceptions omit the link ID. The cron job logs the ID for each caught failure. Correct the cause before retrying. Repeating a successful pass leaves matching rows unchanged.

With iTop cron running, [MedicalDicomFlowRepair](../br-medicaldevice-bridge-for-dataflows/src/BackgroundProcess/MedicalDicomFlowRepair.php) is scheduled every 900 seconds. It checks up to 100 links in ascending ID order, includes obsolete data, logs individual failures and advances `br-medicaldevice-flow-repair-cursor`. The time limit is checked before each link. A reconciliation already in progress can finish later. The cursor resets when the process finds no next record. After a full final batch of 100, that check happens on the next run. A failed link can wait until the next sweep. Repair scans existing owners and cannot recover manual values from deleted legs or recreate a deleted communication link.
