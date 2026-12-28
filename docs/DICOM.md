# Using DICOM elements in iTop

## Purpose and scope

Use `br-medicaldevice` 3.3.0 to record logical DICOM Application Entities (AEs), their technical assignments and the intended communication relationships between them. The CMDB stores governance decisions. It does not discover endpoints, exchange images, check DICOM conformance, test availability, monitor traffic or enforce access on the network. Keep credentials, tokens and patient information out of records.

| Inventory question | Record |
| --- | --- |
| Which scanner is installed? | `MedicalDeviceMIE`, a physical configuration item |
| Which logical endpoint initiates or accepts a request? | `MedicalDicomApplicationEntity` |
| Which pair, direction and lifecycle status have we documented? | `MedicalDicomCommunicationLink` |
| Which CIs carry the modeled payload? | Optional `MedicalDicomDataFlow` |

## Create a DICOM Application Entity

Open **Medical Device Management → Medical Device Space → DICOM → DICOM AE**. Pick the owning organization first. Enter a title of 1–16 uppercase letters, digits or underscores, unique in that organization. Choose a role, protocol and the [required endpoint details](dicom-governance.md#endpoint-requirements-by-protocol-and-role). Save and check the assigned CI and any outgoing or incoming links.

```mermaid
flowchart LR
    AE[MedicalDicomApplicationEntity] -->|org_id| O[Organization]
    AE -->|medicaldevicemie_id| M[MedicalDeviceMIE]
    AE -->|functionalci_id| H["Server or VirtualMachine in picker"]
    AE -->|ipaddress_id| I["TeemIP IPAddress"]
    I -->|org_id| Owner["Same organization or descendant"]
```

An AE may reference equipment, a technical host, both or neither. Both CI selectors use the AE's own organization. The host key targets `FunctionalCI` and the picker restricts `finalclass` to exactly `Server` or `VirtualMachine`. The base handler has no exclusive-or check. For a flow map, assign one unambiguous CI per endpoint. Several AEs can refer to the same equipment.

The `ipaddress_id` selector uses TeemIP `IPAddress` objects owned by the AE organization or any descendant. Select an existing record. `ipaddress_name` reads its `fqdn`, so a blank display field alone does not establish that the key is empty. Different titles such as `PACS_ARCHIVE` and `PACS_RESEARCH` can share `192.0.2.10:104` and the same protocol. The uniqueness key excludes IP and port. See [DICOM PS3.8, C.2](https://dicom.nema.org/medical/dicom/current/output/chtml/part08/sect_C.2.html).

## Document classic DICOM, TLS or DICOMweb

Choose `dicom` for classic DIMSE, `dicom_tls` for TLS-secured DIMSE, `dicomweb` for web-based services such as QIDO-RS, WADO-RS and STOW-RS, or `other` for a project-specific protocol. Protocol describes the documented configuration. It does not initiate a connection.

For a web archive, create an AE with role `SCP`, protocol `dicomweb` and an HTTP(S) base URL such as `https://pacs.example.org/dicomweb`. Other example paths include `https://orthanc.example.org/dicom-web` and `https://server.example.org/api/dicom`. No IP or port is required for DICOMweb. A web client with role `SCU` or `BOTH` also needs its own URL and modality. Use `BOTH` only when the endpoint performs both roles. See the [classic CT example](practical-examples.md#document-a-classic-ct-to-pacs-path).

## Create a communication link

Open **Medical Device Space → DICOM → DICOM Communication Link** and select the organization. Choose the initiating AE as source and the responding AE as target. Choose direction, status and optional notes. Save and inspect both endpoints' link lists.

```mermaid
flowchart LR
    S["Source AE · SCU or BOTH"] -->|outgoing_links_list| L[MedicalDicomCommunicationLink]
    L -->|target_ae_id| T["Target AE · SCP or BOTH"]
    L -->|source_ae_id| S
    T -->|incoming_links_list| L
```

The arrows show how to navigate records. For `PUSH` the payload goes from source to target. For `PULL` the source requests data from the target and the payload travels back. `BIDIR` models both payload directions. These three links can coexist for the same pair. See [role combinations, import matching and lifecycle](dicom-governance.md).

## DICOM data flows

With **Applications data flows** and the optional bridge installed, open **DICOM data flows** on a link or AE. Follow **DICOM communication link** on a flow back to the governing record. Review the [synchronization matrix, edit rules and repair procedure](dicom-data-flows.md) before changing endpoint assignments. An unresolved link can remain in the CMDB without any flow.

## Installed CT and PACS example

Select demo data on a fresh installation. The [sample XML](../br-medicaldevice/data/data.sample.ct-pacs.xml) creates **Demo Radiology** (`DEMO-RAD`), two production CIs, two production AEs and a production `PUSH` link. Its XML IDs are import keys. Look up actual object IDs before querying by ID.

| AE Title | Role and modality | Assignment | DICOMweb base URL |
| --- | --- | --- | --- |
| `DEMO_CT` | `SCU`, `CT` | `medicaldevicemie_id` → Demo CT Scanner | `https://ct.example.org/dicom-web` |
| `DEMO_PACS` | `SCP`, no modality supplied | `functionalci_id` → Demo PACS Server | `https://pacs.example.org/dicom-web` |

Open the link under **DICOM**. Its description documents STOW-RS. With the bridge, expect one active forward flow from Demo CT Scanner to Demo PACS Server. Without sample data, reproduce the example by creating the organization and CIs first, adding both AEs from the table, then saving the link with `direction = PUSH` and `status = production`. Leaving the default `planned` would give an inactive flow. No IP inventory records are needed for these two web endpoints.
