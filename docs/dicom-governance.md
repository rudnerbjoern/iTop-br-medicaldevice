# DICOM validation and governance in iTop 3.3

## Endpoint requirements by protocol and role

The [AE handler](../br-medicaldevice/src/Model/_MedicalDicomApplicationEntity.php) runs `OnMedicalDicomApplicationEntityCheckToWrite` at `EVENT_DB_CHECK_TO_WRITE`, rank 10. It reports blocking issues with `AddCheckIssue`. This table describes additional checks for `MedicalDicomApplicationEntity`. Optional cells permit either presence or absence, subject to normal field validation.

| `protocol` | `role` | `ipaddress_id` | `port` | `endpoint_url` | `modality` |
| --- | --- | --- | --- | --- | --- |
| `dicom` | SCU or BOTH | Required | Required | Optional | Required |
| `dicom` | SCP | Optional | Optional | Optional | Optional |
| `dicom_tls` | SCU or BOTH | Required | Required | Optional | Required |
| `dicom_tls` | SCP | Optional | Optional | Optional | Optional |
| `other` | SCU or BOTH | Required | Required | Optional | Required |
| `other` | SCP | Optional | Optional | Optional | Optional |
| `dicomweb` | SCU or BOTH | Optional | Optional | Required | Required |
| `dicomweb` | SCP | Optional | Optional | Required | Optional |

- The positive IP key must point to a TeemIP `IPAddress`. The listener tests `> 0` where required. The model supplies the external key target and [organization filter](DICOM.md#create-a-dicom-application-entity).
- Port defaults to `104`. The listener casts to an integer, treats zero as unset and rejects negative values or values over 65535 on **every** protocol. For example, `0` fails for an `other` SCU and passes the port check for a web SCP.
- For DICOMweb a nonempty trimmed `endpoint_url` is mandatory even with IP and port. The field is `AttributeURL`. The listener performs no HTTP request or additional scheme check.
- SCU (Service Class User) initiates requests, SCP (Service Class Provider) accepts them and BOTH supports both functions. SCU and BOTH reject null or empty modality even for web services. Allowed codes are `CT` (computed tomography), `MR` (magnetic resonance), `US` (ultrasound), `XA` (angiography), `NM` (nuclear medicine), `CR` (computed radiography), `DX` (digital radiography), `PT` (PET), `SC` (secondary capture) and `OT` (other).
- XML requires `org_id` and an `aetitle` matching `^[A-Z0-9_]{1,16}$`. Blocking rule `no_duplicate_aetitle` covers `org_id` and `aetitle`. Status, role and protocol default to `production`, `SCP` and `dicom`. See the [field matrix](data-model.md#medicaldicomapplicationentity-fields).

## Link decision matrix for distinct AEs

The [link handler](../br-medicaldevice/src/Model/_MedicalDicomCommunicationLink.php) runs `OnMedicalDicomCommunicationLinkCheckToWrite` at the same event and rank. Read each cell as the role check on `MedicalDicomCommunicationLink`. All other constraints still apply.

| Source role | Target role | PUSH | PULL | BIDIR |
| --- | --- | --- | --- | --- |
| SCU | SCU | Reject | Reject | Reject |
| SCU | SCP | Allow | Allow | Allow |
| SCU | BOTH | Allow | Allow | Allow |
| SCP | SCU | Reject | Reject | Reject |
| SCP | SCP | Reject | Reject | Reject |
| SCP | BOTH | Reject | Reject | Reject |
| BOTH | SCU | Reject | Reject | Reject |
| BOTH | SCP | Allow | Allow | Allow |
| BOTH | BOTH | Allow | Allow | Allow |

1. Both keys are mandatory in XML. If either ID is nonpositive the listener returns early. Missing objects are left to standard key checks.
2. Equal positive IDs cause `SourceEqualsTarget` and stop role evaluation. For distinct IDs the listener loads each AE using `MetaModel::GetObject`. It reports `InvalidSourceRole` for SCP and `InvalidTargetRole` for SCU. Both errors can occur together. BIDIR does not require two BOTH roles.
3. The blocking `unique_link_per_org` key is `org_id`, `source_ae_id`, `target_ae_id` and `direction`. Use all four for default import reconciliation. Status and description do not differentiate duplicates. A different direction is a separate identity. Reversing the ordered pair requires a fresh role check. When changing a direction by import, identify the existing record explicitly to avoid creating a parallel link.
4. Both pickers restrict AEs to the link organization. The PHP check does not compare organizations, host assignments, protocol compatibility, address completeness or AE status. Validate these in integrations as appropriate. A cross-organization mapping cannot produce managed flows. An obsolete AE can disappear from a picker through general visibility rules.
5. Saving a changed link checks the new pair. Editing only an AE's role, protocol or status does not rewrite or revalidate existing links. Review incoming and outgoing links after such edits. Even an incomplete legacy endpoint is not rechecked in full by the link handler.

## Lifecycle and status effects

| Link `status` | Suggested interpretation | Managed flow status for eligible endpoints | Link and assignments |
| --- | --- | --- | --- |
| `planned` (default) | Proposed path | `inactive` | Retained, editable |
| `approved` | Decision recorded | `inactive` | Retained, editable |
| `production` | Path recorded as in use | `active` | Retained, editable |
| `deprecated` | Retirement intended, still in use | `active` | Retained, editable |
| `obsolete` | Retired | `inactive` | Retained, editable if visible and authorized, marked obsolete |

```mermaid
flowchart LR
    planned --> inactive
    approved --> inactive
    production --> active
    deprecated --> active
    obsolete --> inactive
```

Arrows map recorded **link status to flow status**. There are no lifecycle transitions, stimuli, approval actions or state-specific write locks in this design. Authorized editors can set any allowed value from any other value subject to normal validation. A suggested review sequence is planned → approved → production → deprecated → obsolete. Record evidence of decisions under local policy. Changing status alone preserves matching flow identities and assignments. Deleting a link removes its managed flows.

AE status is a separate enum. Use `implementation` for setup, `production` (default) for in-use endpoints and `obsolete` for retirement. Each remains editable subject to permissions. AE, device and link designs mark `status = 'obsolete'` as obsolete. A change to AE status alone neither changes link status nor withdraws generated flows. The [bridge](dicom-data-flows.md) derives activity from the link.

## Creation defaults and write paths

The creation forms first call the parent `PrefillCreationForm` and retain a positive organization. An AE falls back to the current user's positive organization ID. A link first checks the context `source_obj` for a valid `org_id` attribute, then tries the user. When creating a link in the incoming list, the list owner is the target AE and can supply this context. The linked sets use source and target keys without filtering for approved status. Send explicit IDs in integrations.

| Channel | Standard iTop 3.3 path inspected | Integration check |
| --- | --- | --- |
| Web UI | Creation prefill and filtered selectors, normal insert/update | Verify organization after changing context |
| CSV import | BulkChange field checks and object writes | Supply reconciliation fields and validate selected IDs |
| REST API | Core create/update services use object insert/update | Resolve IDs first and inspect returned errors |
| Data Synchronization | Replica create/update and obsolescence writes | Review replica errors and configured reconciliation keys |

These paths were traced statically in iTop 3.3.0. Normal `DBInsert` and `DBUpdate` operations use `CheckToWrite` and the registered event when checks are enabled. Bypassed checks (including `skip_check_to_write`) and direct database changes do not provide this guarantee. Ordinary external key filters guide selection. Target existence and class checks alone cannot enforce the picker conditions. The standalone PHP tests exercise callbacks with substitutes. They do not execute the four channels in an installed instance.
