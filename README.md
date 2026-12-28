# iTop BR Medical Devices

Copyright (c) 2024-2026 Björn Rudner · [License](LICENSE)

Use this iTop CMDB extension to inventory medical and laboratory equipment, maintain a manufacturer and model catalog, and document DICOM communication between logical endpoints. The optional flow bridge shows the intended payload paths between configuration items (CIs). The extension does not send, inspect or authorize network traffic.

## Start with an inventory or a DICOM link

1. [Install the bundle and check dependencies](docs/installation.md). The base module requires TeemIP IP Management even when every endpoint uses DICOMweb.
2. [Choose a device class and model](docs/medical-devices.md). Create a `MedicalBrand` and a `MedicalModel`, then register individual assets as `MedicalDevice` instances or one of eleven subclasses.
3. [Work through a complete inventory example](docs/practical-examples.md) with organizations, locations, contacts, contracts and interfaces.
4. [Document DICOM endpoints and communication](docs/DICOM.md). For a ready-made example, select demo data during setup and inspect the [Demo Radiology CT-to-PACS link](docs/DICOM.md#installed-ct-and-pacs-example).

## Technical guides for iTop 3.3

| Task | Guide |
| --- | --- |
| Identify a class, inherited field, reverse relation or deletion rule | [Architecture and data model](docs/data-model.md) |
| Check AE input, role combinations and status changes | [DICOM validation and governance](docs/dicom-governance.md) |
| Inspect native flow arrows or recover missing records | [Optional DICOM data flows](docs/dicom-data-flows.md) |
| Search the CMDB by device, endpoint, direction or status | [OQL cookbook](docs/oql-examples.md) |
| Add a class, selector or relation in a separate module | [Extension development](docs/extension-development.md) |
| Diagnose missing menu entries, models, addresses or flows | [Troubleshooting](docs/troubleshooting.md) |

## Compatibility

This documentation describes `br-medicaldevice` 3.3.0 and the optional `br-medicaldevice-bridge-for-dataflows` 1.0.0 on [main](https://github.com/rudnerbjoern/iTop-br-medicaldevice/tree/main), with iTop 3.3.0 as the minimum and reference platform. Check the registrations on the corresponding branch for other platforms.

| iTop series | Separate source and documentation |
| --- | --- |
| 3.2 | [itop/3.2](https://github.com/rudnerbjoern/iTop-br-medicaldevice/tree/itop/3.2) |
| 2.7 or 3.1 | [itop/2.7](https://github.com/rudnerbjoern/iTop-br-medicaldevice/tree/itop/2.7) |

For maintainers, see [local tests and XML schema validation](tests/README.md) and [release packaging](scripts/README.md).
