# Install iTop BR Medical Devices on iTop 3.3

## Module dependencies and compatibility

The [bundle manifest](../extension.xml) requires iTop 3.3.0 or later. Each row gives the minimum version declared by its consumer. These constraints do not establish compatibility with every later platform or third-party release.

| Consumer | Module | Version | Effect if unavailable or too old |
| --- | --- | --- | --- |
| Base 3.3.0 | `itop-structure` | 3.3.0 | Missing organizations, documents and typologies prevent setup |
| Base 3.3.0 | `itop-config-mgmt` | 3.3.0 | Missing CI hierarchy and interfaces prevent setup |
| Base 3.3.0 | `itop-bridge-cmdb-services` | 3.3.0 | The service and provider contract relationship tabs depend on this bridge |
| Base 3.3.0 | `teemip-ip-mgmt` | 3.3.1 | Setup needs `IPAddress` even if no IP reference is populated |
| Flow bridge 1.0.0 | `br-medicaldevice` | 3.3.0 | No DICOM source objects to project |
| Flow bridge 1.0.0 | `itop-flow-map` | 3.3.0 | Inventory, AEs and links remain available with the base alone, without generated flows |

```mermaid
flowchart LR
    B["br-medicaldevice 3.3.0"] --> S["itop-structure"]
    B --> C["itop-config-mgmt"]
    B --> V["itop-bridge-cmdb-services"]
    B --> T["teemip-ip-mgmt"]
    F["br-medicaldevice-bridge-for-dataflows 1.0.0"] --> B
    F --> M["itop-flow-map"]
```

Arrows point to required modules. The optional projection is the only part of this bundle that depends on Flow Management. See the [base registration](../br-medicaldevice/module.br-medicaldevice.php) and [bridge registration](../br-medicaldevice-bridge-for-dataflows/module.br-medicaldevice-bridge-for-dataflows.php).

## Setup and first verification

1. Back up an existing installation. Make TeemIP Core IP Management available under `extensions/`. Extract the release ZIP into the same directory. Check for `extensions/br-medicaldevice/extension.xml` and the two module directories beside it.
2. Run iTop setup. Select Configuration Management and a Service Management option so the CMDB and Services bridge is included. Select TeemIP **IP Management** and **Datamodel: Medical Devices**.
3. For CI flow maps select **Application Data Flows** (module label **Applications data flows**). Setup automatically selects **Medical Devices - DICOM data flows** when both parent modules are selected. Both medical modules are visible and non-mandatory. Verify the selection before completing setup.
4. For a fresh demonstration installation, choose sample data. Complete setup, then check **Medical Device Management → Medical Device Space**. Open the **Medical Devices**, **DICOM** and **Options** sections. A sample installation includes [Demo Radiology](DICOM.md#installed-ct-and-pacs-example).
5. For a later bridge installation run setup again with both dependencies selected. Check the reconciliation totals in the setup log and ensure iTop cron is running for [periodic repair](dicom-data-flows.md#repair-and-preview).

## Access and navigation

The menu group `MedicalDeviceManagement` requires modify access to `MedicalDevice`. The `MedicalDeviceSpace` dashboard offers a badge for each device class, both DICOM classes and the two typologies. **Shortcuts** lists devices and AEs. The dictionaries cover English, German and French. The following grants are contributions from this module. Check additional profiles and organization restrictions in the installed system.

| Profile | Medical devices, DICOM, documents and their CI links | Brands and models |
| --- | --- | --- |
| Medical Device User (`122454`) | Read, bulk read, write and delete. No bulk write/delete grant here | Read and bulk read, write and delete including bulk explicitly denied |
| Medical Device Manager (`122455`) | Read, write and delete including bulk | Same full set |
| Existing `117` if present | Read, write and delete including bulk | Same full set |

The groups are `MedicalDevice`, `MedicalDicom`, `MedicalDeviceDocumentAndLinks` and `MedicalTypology`. The flow bridge adds `MedicalDicomDataFlow` to `Configuration`. Verify rights on related records such as organizations, IP addresses, contracts and flows separately.

## Optional cost center integration

The separate [iTop-br-costcenter](https://github.com/rudnerbjoern/iTop-br-costcenter) bundle supplies `br-costcenter` 3.3.0. It adds the nullable `FunctionalCI.costcenter_id` key to `CostCenter` and the external field `costcenter_name`. The picker covers the CI organization and its ancestors. Select **Datamodel: Cost Center** with Medical Devices to auto-select its `br-costcenter-bridge-for-br-medicaldevice` 3.3.0.

That external bridge displays the inherited key in details and search for `MedicalDevice` and all eleven shipped subclasses. Its dependency alternative `br-costcenter/3.3.0||br-medicaldevice/3.2.1` is distinct from the auto-selection condition requiring both modules. Use the iTop 3.3 versions together here. Nothing in the medical bundle installs Cost Center or requires it.
