# iTop 3.3 medical device architecture and attribute matrix

## Class hierarchy and storage

The [base design](../br-medicaldevice/datamodel.br-medicaldevice.xml) defines sixteen concrete classes. The [flow bridge](../br-medicaldevice-bridge-for-dataflows/datamodel.br-medicaldevice-bridge-for-dataflows.xml) defines one concrete subclass and extends three existing classes. This reference covers their declared fields and the relevant inherited iTop 3.3 fields. Site-specific extensions can contribute additional fields. Use technical class names in APIs and OQL.

```mermaid
classDiagram
    cmdbAbstractObject <|-- Typology
    Typology <|-- MedicalBrand
    Typology <|-- MedicalModel
    cmdbAbstractObject <|-- FunctionalCI
    FunctionalCI <|-- PhysicalDevice
    PhysicalDevice <|-- ConnectableCI
    ConnectableCI <|-- MedicalDevice
    MedicalDevice <|-- MedicalDeviceMIE
    cmdbAbstractObject <|-- MedicalDicomApplicationEntity
    cmdbAbstractObject <|-- MedicalDicomCommunicationLink
    FunctionalCI <|-- DataFlow
    DataFlow <|-- MedicalDicomDataFlow
```

`Typology`, `FunctionalCI`, `PhysicalDevice` and `ConnectableCI` are abstract iTop classes. `MedicalDevice` is concrete. The diagram shows one representative specialization. The [device decision matrix](medical-devices.md#device-class-and-model-type-matrix) lists all eleven. Both DICOM business objects derive directly from `cmdbAbstractObject`. Their XML `php_parent` classes provide behavior without adding CMDB inheritance levels. The optional managed flow is a CI through `DataFlow`.

| New concrete class | Parent | Logical table | Naming attributes | Default reconciliation attributes |
| --- | --- | --- | --- | --- |
| `MedicalBrand` | `Typology` | `medicalbrand` | `name` | `name` |
| `MedicalModel` | `Typology` | `medicalmodel` | `medicalbrand_name`, `name` | `name`, `medicalbrand_id`, `medicalbrand_name`, `type` |
| `MedicalDevice` | `ConnectableCI` | `medicaldevice` | `name` | `name`, `org_id`, `organization_name`, `finalclass` |
| All eleven device subclasses | `MedicalDevice` | See [class matrix](medical-devices.md#device-class-and-model-type-matrix) | `name` | `name`, `org_id`, `organization_name` |
| `MedicalDicomApplicationEntity` | `cmdbAbstractObject` | `medicaldicomapplicationentity` | `aetitle` | `aetitle`, `org_id`, `org_name` |
| `MedicalDicomCommunicationLink` | `cmdbAbstractObject` | `medicaldicomcommunicationlink` | `source_ae_name`, `target_ae_name` | `org_id`, `source_ae_id`, `target_ae_id`, `direction` |
| `MedicalDicomDataFlow` | `DataFlow` | `medicaldicomdataflow` | Bridge sets inherited `name`, no local `naming` element | `dicom_link_id`, `dicom_leg` |

The base classes declare autoincrement `id`. Table names exclude installation prefixes. Complementary naming fields are brand name and type for models, organization name for AEs, and direction and status for links. Native `DataFlow` names include complementary source and destination attributes. For `MedicalDicomDataFlow` the iTop 3.3 name specification falls back to the class name. Read the inherited `name` field in the list for the generated DICOM label. Reconciliation identifies import candidates. Only explicit uniqueness rules block duplicates. The module defines no additional uniqueness rule on device names or serial numbers.

## Reading the field matrices

`AttributeExternalKey` stores a reference to an object ID. `AttributeExternalField` reads through that key and has no independent input or default. `AttributeLinkedSet` is the inverse of a key on a child. `AttributeLinkedSetIndirect` uses a link class. The sets here allow zero to many records. Required means non-null in XML. Conditional rules apply in addition. Unspecified optional inputs can be left empty. `finalclass` identifies the actual class, including when a parent is queried.

All external keys declared by the base module use `DEL_MANUAL`. Resolve mandatory references before deleting the target. For nullable references the iTop deletion plan can clear the key if the resulting write is valid. For example, removing the only required IP from an SCU can fail validation. Inspect the deletion plan for other modules' dependencies. The flow ownership key uses `DEL_AUTO`.

## Catalog and device fields

| Declaring class | Attribute code | Type | Requirement and meaning |
| --- | --- | --- | --- |
| `Typology` | `name` | `AttributeString` | Required on each brand and model |
| `MedicalBrand` | `logo` | `AttributeImage` | Optional semantic image, 96 × 96 display and 128 × 128 storage maxima |
| `MedicalBrand` | `medicalmodels_list` | `AttributeLinkedSet` | `MedicalModel.medicalbrand_id`, `add_only` |
| `MedicalBrand` | `medicaldevices_list` | `AttributeLinkedSet` | `MedicalDevice.medicalbrand_id`, `add_only` |
| `MedicalModel` | `medicalbrand_id` | `AttributeExternalKey` | Required `MedicalBrand` |
| `MedicalModel` | `medicalbrand_name` | `AttributeExternalField` | `medicalbrand_id → name` |
| `MedicalModel` | `picture` | `AttributeImage` | Optional semantic image, 256 × 256 display and 512 × 512 storage maxima |
| `MedicalModel` | `type` | `AttributeEnum` | Required, no usable default. [Twelve exact codes](medical-devices.md#device-class-and-model-type-matrix) |
| `MedicalModel` | `medicaldevices_list` | `AttributeLinkedSet` | `MedicalDevice.medicalmodel_id`, `add_only` |
| `MedicalDevice` | `medicalbrand_id` | `AttributeExternalKey` | Optional `MedicalBrand` |
| `MedicalDevice` | `medicalbrand_name` | `AttributeExternalField` | `medicalbrand_id → name` |
| `MedicalDevice` | `medicalmodel_id` | `AttributeExternalKey` | Optional `MedicalModel`, depends on `medicalbrand_id` and filters by `finalclass` |
| `MedicalDevice` | `medicalmodel_name` | `AttributeExternalField` | `medicalmodel_id → name` |
| `MedicalDeviceMIE` | `dicomae_list` | `AttributeLinkedSet` | `MedicalDicomApplicationEntity.medicaldevicemie_id`, `add_remove`, depends on `org_id` |

## MedicalDevice inherited CMDB attributes

The following iTop 3.3 attributes also apply to every medical subclass. `FunctionalCI` fields also apply to native and managed flows. The service bridge contributes the two contract and service sets. The extension selects a subset for presentation.

| Owner | Codes | Type | Value or relationship |
| --- | --- | --- | --- |
| `FunctionalCI` | `name` | `AttributeString` | Required |
| `FunctionalCI` | `org_id` | `AttributeExternalKey` | Required `Organization`, `DEL_MANUAL` |
| `FunctionalCI` | `organization_name` | `AttributeExternalField` | `org_id → name` |
| `FunctionalCI` | `description` | `AttributeText` | Optional |
| `FunctionalCI` | `business_criticity` | `AttributeEnum` | Optional, `high`, `medium` or default `low` |
| `FunctionalCI` | `move2production` | `AttributeDate` | Optional |
| `FunctionalCI` | `contacts_list` | `AttributeLinkedSetIndirect` | `lnkContactToFunctionalCI` |
| `FunctionalCI` | `documents_list` | `AttributeLinkedSetIndirect` | `lnkDocumentToFunctionalCI` |
| `FunctionalCI` | `applicationsolution_list` | `AttributeLinkedSetIndirect` | `lnkApplicationSolutionToFunctionalCI` |
| `FunctionalCI` | `softwares_list` | `AttributeLinkedSet` | `SoftwareInstance.system_id` |
| `FunctionalCI` | `groups_list` | `AttributeLinkedSetIndirect` | `lnkGroupToCI` |
| `FunctionalCI` | `providercontracts_list`, `services_list` | `AttributeLinkedSetIndirect` | `lnkFunctionalCIToProviderContract`, `lnkFunctionalCIToService` respectively |
| `PhysicalDevice` | `serialnumber`, `asset_number` | `AttributeString` | Optional |
| `PhysicalDevice` | `location_id` | `AttributeExternalKey` | Optional `Location`, `DEL_MANUAL`. Picker uses device organization and ancestors |
| `PhysicalDevice` | `location_name` | `AttributeExternalField` | `location_id → name` |
| `PhysicalDevice` | `status` | `AttributeEnum` | Optional, `stock`, `implementation`, `production` (default), `obsolete` |
| `PhysicalDevice` | `brand_id`, `model_id` | `AttributeExternalKey` | Optional standard `Brand` and `Model`, `DEL_MANUAL`. Independent of medical keys |
| `PhysicalDevice` | `brand_name`, `model_name`, `model_end_of_support` | `AttributeExternalField` | Standard brand name, model name and model `end_of_support` |
| `PhysicalDevice` | `purchase_date`, `end_of_warranty` | `AttributeDate` | Optional |
| `ConnectableCI` | `networkdevice_list` | `AttributeLinkedSetIndirect` | `lnkConnectableCIToNetworkDevice` |
| `ConnectableCI` | `physicalinterface_list` | `AttributeLinkedSet` | `PhysicalInterface.connectableci_id`, `in_place` |

```mermaid
flowchart LR
    Device[MedicalDevice] -->|org_id| Org[Organization]
    Device -->|location_id| Location
    PhysicalInterface -->|connectableci_id| Device
    Device ---|contacts_list| Contact
    Device ---|providercontracts_list| ProviderContract
    Device ---|documents_list| Document
    Device ---|services_list| Service
```

Arrows represent external keys and plain lines summarize indirect relationships. The mandatory `PhysicalInterface.connectableci_id` uses `DEL_AUTO`, so deleting a device can delete its physical interfaces. Assigning a location does not create an interface or a DICOM AE.

## MedicalDicomApplicationEntity fields

| Code | Type | Input, default or source |
| --- | --- | --- |
| `aetitle` | `AttributeString` | Required, `^[A-Z0-9_]{1,16}$`, unique per organization |
| `org_id` | `AttributeExternalKey` | Required `Organization` |
| `org_name` | `AttributeExternalField` | `org_id → name` |
| `status` | `AttributeEnum` | Required, `implementation`, `production` (default), `obsolete` |
| `medicaldevicemie_id` | `AttributeExternalKey` | Optional `MedicalDeviceMIE` |
| `medicaldevicemie_name` | `AttributeExternalField` | `medicaldevicemie_id → name` |
| `functionalci_id` | `AttributeExternalKey` | Optional `FunctionalCI`, picker limits exact classes to `Server` and `VirtualMachine` |
| `functionalci_name` | `AttributeExternalField` | `functionalci_id → name` |
| `ipaddress_id` | `AttributeExternalKey` | Conditional TeemIP `IPAddress` |
| `ipaddress_name` | `AttributeExternalField` | `ipaddress_id → fqdn` |
| `port` | `AttributeInteger` | Conditional, default `104` |
| `protocol` | `AttributeEnum` | Required, `dicom` (default), `dicom_tls`, `dicomweb`, `other` |
| `endpoint_url` | `AttributeURL` | Required for `dicomweb` |
| `modality` | `AttributeEnum` | Required for SCU and BOTH. `CT`, `MR`, `US`, `XA`, `NM`, `CR`, `DX`, `PT`, `SC`, `OT` |
| `role` | `AttributeEnum` | Required, `SCU`, `SCP` (default), `BOTH` |
| `description` | `AttributeText` | Optional notes |
| `outgoing_links_list` | `AttributeLinkedSet` | Links via `source_ae_id`, `in_place` |
| `incoming_links_list` | `AttributeLinkedSet` | Links via `target_ae_id`, `in_place` |

Both linked sets and all three CI/IP pickers depend on `org_id`. See the [endpoint combination matrix](dicom-governance.md#endpoint-requirements-by-protocol-and-role) before importing.

## MedicalDicomCommunicationLink fields

| Code | Type | Input, default or source |
| --- | --- | --- |
| `org_id` | `AttributeExternalKey` | Required `Organization` |
| `org_name` | `AttributeExternalField` | `org_id → name` |
| `source_ae_id` | `AttributeExternalKey` | Required initiating `MedicalDicomApplicationEntity` |
| `source_ae_name` | `AttributeExternalField` | `source_ae_id → aetitle` |
| `target_ae_id` | `AttributeExternalKey` | Required receiving `MedicalDicomApplicationEntity` |
| `target_ae_name` | `AttributeExternalField` | `target_ae_id → aetitle` |
| `direction` | `AttributeEnum` | Required, `PUSH` (default), `PULL`, `BIDIR` |
| `status` | `AttributeEnum` | Required, `planned` (default), `approved`, `production`, `deprecated`, `obsolete` |
| `description` | `AttributeText` | Optional notes, copied to managed flows |

Both endpoint pickers depend on `org_id`. Links must be removed or reassigned before their AEs can be deleted. See [link validation](dicom-governance.md) for role, status and event behavior.

## Optional flow attributes

| Class | Change | Type and contract |
| --- | --- | --- |
| `DataFlow` | Extend `execution_frequency` | Add `unspecified` to the existing `AttributeEnum` |
| `MedicalDicomDataFlow` | Define `dicom_link_id` | Required `AttributeExternalKey` to `MedicalDicomCommunicationLink` with `DEL_AUTO` |
| `MedicalDicomDataFlow` | Define `dicom_leg` | Required `AttributeEnum`, `forward` or `reverse` |
| `MedicalDicomApplicationEntity` | Add `dicom_dataflows` | Non-editable `AttributeDashboard` showing flows of links touching this AE |
| `MedicalDicomCommunicationLink` | Add `dicom_dataflows` | Non-editable `AttributeDashboard` over flows owned by this link |

The combination of owner and leg is unique and blocking. See [inherited DataFlow fields and synchronization](dicom-data-flows.md) for creation defaults and edit rights.

## Search and presentation

| Class | Search fields | List and details |
| --- | --- | --- |
| `MedicalBrand` | `name` | List by name. Details include logo and both reverse sets |
| `MedicalModel` | `name`, `type` | List includes name, brand and type. Details add picture and devices. Summary shows brand, type and picture |
| `MedicalDevice` and subclasses | `name`, `org_id`, `status`, `business_criticity`, `location_id`, `medicalbrand_id`, `medicalmodel_id`, `serialnumber`, `asset_number`, `move2production`, `purchase_date`, `end_of_warranty` | List shows organization through serial number in this order. Base list also shows `finalclass` |
| `MedicalDicomApplicationEntity` | Default `aetitle`, `status`, `org_id`. Search adds `protocol`, `endpoint_url`, `modality`, `role`, `medicaldevicemie_id`, `functionalci_id`, `description` | List shows organization, status, IP, port, protocol, modality and role. Summary shows organization, IP and port |
| `MedicalDicomCommunicationLink` | Default and search use `org_id`, `source_ae_id`, `target_ae_id`, `status`, `direction` | List places direction before status. Details include description |

Device details group identity, organization, status, criticality and location in `ConfigMgmt:baseinfo`, medical keys and asset identifiers in `ConfigMgmt:moreinfo`, dates in `ConfigMgmt:dates` and description in `ConfigMgmt:otherinfo`. Tabs expose contacts, documents, application solutions, physical interfaces, provider contracts and services. MIE adds AEs. The summary shows name, status, medical brand and model, organization, location and asset number. Only the base details and summary also show `finalclass`.

Both DICOM detail views expose the input fields above and the AE includes its link sets. The optional dashboard follows in both. The `impacts` relation traverses both ways between a link and its AEs and between an AE and its associated equipment, host and IP. Impact navigation is independent of payload direction. See [dashboard and permissions](installation.md#access-and-navigation).
