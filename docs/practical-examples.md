# Inventory a laboratory and an imaging system

## Build a fictional medical catalog

Use iTop 3.3 with the base module and a profile allowed to write typologies, such as **Medical Device Manager**. In **Medical Device Management → Medical Device Space → Options**, open **Medical Brand**. Create `Northlake Instruments` and `Juniper Lab Works`. Optionally add a logo to each. In **Medical Model**, enter each product name, select its brand and type, optionally attach a picture and save.

| Brand | Model name | Type code | Example units |
| --- | --- | --- | --- |
| Northlake Instruments | Atlas | `MedicalDeviceAnalyser` | ANALYSIS-01 and ANALYSIS-02 |
| Northlake Instruments | Orbit | `MedicalDeviceCentrifuge` | SPIN-01 |
| Juniper Lab Works | Atlas | `MedicalDevicePOCT` | POCT-01 |
| Juniper Lab Works | Vista | `MedicalDeviceMIE` | CT-02 |

Open Northlake Instruments and verify that its models list contains Atlas and Orbit. The two Atlas records have distinct brand IDs. Creating another Northlake Atlas with a different type would violate model uniqueness.

## Register individual devices and locate them

1. Use a fictional organization `Example Laboratory` and a location `Lab West` owned by it. Create these standard records first if authorized. Use **Medical Device Space → Medical Devices → Analyser** to create ANALYSIS-01.
2. Enter the name and organization. Choose Lab West in `location_id` and `implementation` in `status`. Select Northlake Instruments as the medical brand. The model selector should offer Atlas and exclude Orbit and the Juniper Atlas.
3. Choose Atlas, record `serialnumber` as `NL-0001` and `asset_number` as `LAB-001`. Add the purchase, warranty and production dates if known. Save and reopen the device.
4. Create ANALYSIS-02 as another unit with distinct identifiers. Repeat with **Centrifuge** for SPIN-01 and **POCT Device** for POCT-01, using the matching rows above. On the Northlake Atlas model check that its reverse set contains both analysers.
5. For CT-02 choose **Medical Imaging Equipment**, assign Example Laboratory, Lab West, Juniper Lab Works and Vista. This creates a `MedicalDeviceMIE` CI. Its DICOM AE list stays empty until an endpoint references it.

## Add contacts, contracts and network interfaces

Edit ANALYSIS-01. In the contacts tab link an existing fictional contact such as `Lab Support`. In the provider contracts tab choose a provider contract such as `Example Maintenance`. Use the services and documents tabs for related services and equipment documents. Save and reopen to verify the linked objects. These operations require rights on the corresponding records and links.

Verify write access to `PhysicalInterface` separately. The medical manager profile does not itself grant it. On the same device add a physical interface named `lab0` in `physicalinterface_list`. Supply known properties such as `macaddress` (`02:00:00:00:00:01`) and save. Check that the `PhysicalInterface` points back through `connectableci_id`. An interface describes the CI. Assign the TeemIP address on the AE separately.

## Document a classic CT-to-PACS path

1. In Example Laboratory, prepare an existing TeemIP `IPAddress` such as `192.0.2.21` owned by Example Laboratory or a descendant, and a `Server` named `Example Archive` owned by Example Laboratory. Use a documentation address only in this fictional environment.
2. Under **Medical Device Space → DICOM → DICOM AE** create `LAB_CT`, set the organization, role `SCU`, modality `CT`, protocol `dicom` and equipment CT-02. Select the existing address by reference and enter port `104`. Save and check the CT-02 AE list.
3. Create `LAB_PACS` in the same organization with role `SCP`, protocol `dicom` and functional CI Example Archive. Record its own address and port if known. The SCP check permits both to be absent.
4. Open **DICOM Communication Link**. Select Example Laboratory, source LAB_CT, target LAB_PACS, direction `PUSH` and status `planned`. Describe the intended path and save. Inspect the outgoing list on LAB_CT and incoming list on LAB_PACS.
5. Record a local review decision by changing the link to `approved`. When the inventory owner confirms operational use, set `production`. For retirement use `deprecated` while still in use, then `obsolete`. These steps are an example process. No transition or approval engine enforces them.
6. With the optional bridge, inspect **DICOM data flows** and [follow the payload on the native map](dicom-data-flows.md#view-the-native-flow-map). Expect a single active CT-02 → Example Archive flow in production and an inactive flow after obsolescence. Enable display of obsolete objects to inspect retired records.

For a separate DICOMweb example, use the [installed CT and PACS records](DICOM.md#installed-ct-and-pacs-example). Keep patient information and credentials out of descriptions and URLs.
