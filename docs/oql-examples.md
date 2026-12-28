# iTop 3.3 OQL cookbook for medical inventory and DICOM

In the iTop console use **Admin Tools → Queries → Run queries** if authorized. That menu requires modify permission on `ResourceRunQueriesMenu`. In any OQL interface you also need read access to the selected classes, related records and organizations. All examples require `br-medicaldevice` 3.3.0 and its [base dependencies](installation.md). No optional module is required except in the final section. These prerequisites apply to each query. Replace numeric examples with existing object IDs in the indicated classes. The sample title requires demo data or an AE of that name. Visibility, rights and obsolete-object settings can reduce the results.

Queries use technical class names and attribute codes. OQL returns objects of the selected class. Each example describes the expected result, not a measured row count. The statements were syntax-checked with the iTop parser and checked against field definitions without running them against a populated iTop instance.

## Inventory and catalog

### Which medical devices are visible?

```oql
SELECT MedicalDevice
```

The base class query includes all device subclasses.

### Which devices belong to organization 12?

```oql
SELECT MedicalDevice WHERE org_id = 12
```

The inherited organization key returns only assets owned directly by organization 12.

### Which devices are at location 34?

```oql
SELECT MedicalDevice WHERE location_id = 34
```

The physical location key selects assets assigned to that location.

### Which devices reference brand 56?

```oql
SELECT MedicalDevice WHERE medicalbrand_id = 56
```

The direct medical brand key returns devices even if the model is missing.

### Which devices use model 78?

```oql
SELECT MedicalDevice WHERE medicalmodel_id = 78
```

The medical model key selects instances of this catalog product.

### Which manufacturers are in the medical catalog?

```oql
SELECT MedicalBrand
```

Returns visible medical brand records including brands without models.

### Which models belong to manufacturer 56?

```oql
SELECT MedicalModel WHERE medicalbrand_id = 56
```

The mandatory brand key returns the products listed for this manufacturer.

### Which devices have no medical model?

```oql
SELECT MedicalDevice WHERE medicalmodel_id = 0
```

Zero denotes an unset external key. The inherited standard model key is irrelevant.

### Which laboratory analyzers are inventoried?

```oql
SELECT MedicalDeviceAnalyser
```

Selects the analyser class directly. The technical spelling is Analyser.

### Which centrifuges are inventoried?

```oql
SELECT MedicalDeviceCentrifuge
```

Returns equipment classified as centrifuges, independent of model name.

### Which units are point-of-care devices?

```oql
SELECT MedicalDevicePOCT
```

Returns POCT asset records.

### Which CIs represent medical imaging equipment?

```oql
SELECT MedicalDeviceMIE
```

Returns imaging assets including those without an AE.

### Which models can I select for an analyser of brand 56?

```oql
SELECT MedicalModel WHERE medicalbrand_id = 56 AND type = 'MedicalDeviceAnalyser'
```

Reproduces the two device selector conditions with fixed values.

### Which devices refer to a model for another type or brand?

```oql
SELECT MedicalDevice AS d JOIN MedicalModel AS m ON d.medicalmodel_id = m.id
WHERE m.type != d.finalclass OR m.medicalbrand_id != d.medicalbrand_id
```

The join follows the assigned model. Results are devices with a conflicting class or brand. Devices without a model are excluded.

### Which devices have a contact with ID 90?

```oql
SELECT MedicalDevice AS d JOIN lnkContactToFunctionalCI AS c ON c.functionalci_id = d.id
WHERE c.contact_id = 90
```

The indirect contact relationship selects assets linked to the specified contact.

## DICOM Application Entities

### Which logical DICOM endpoints are visible?

```oql
SELECT MedicalDicomApplicationEntity
```

Returns AE records, including unassigned endpoints.

### Which AE has title DEMO_CT?

```oql
SELECT MedicalDicomApplicationEntity WHERE aetitle = 'DEMO_CT'
```

Returns all visible matches. Add an organization condition to isolate one title across tenants.

### Which AEs belong to organization 12?

```oql
SELECT MedicalDicomApplicationEntity WHERE org_id = 12
```

Selects the direct AE owner, independently of CI assignment.

### Which endpoints have CT modality?

```oql
SELECT MedicalDicomApplicationEntity WHERE modality = 'CT'
```

Returns AEs with the CT enum value, independent of host class.

### Which endpoints have exactly the SCU role?

```oql
SELECT MedicalDicomApplicationEntity WHERE role = 'SCU'
```

The exact enum comparison excludes BOTH.

### Which endpoints can be link sources by role?

```oql
SELECT MedicalDicomApplicationEntity WHERE role IN ('SCU', 'BOTH')
```

Returns initiator-capable AEs. Check status and organization separately.

### Which AEs reference CI 101 in either assignment field?

```oql
SELECT MedicalDicomApplicationEntity WHERE functionalci_id = 101 OR medicaldevicemie_id = 101
```

Matches the technical host or the equipment key in the FunctionalCI hierarchy.

### Which endpoints have no CI assignment?

```oql
SELECT MedicalDicomApplicationEntity WHERE medicaldevicemie_id = 0 AND functionalci_id = 0
```

Both keys are unset. Their links cannot currently project onto CIs.

### Which AEs reference TeemIP address 105?

```oql
SELECT MedicalDicomApplicationEntity WHERE ipaddress_id = 105
```

Returns AEs sharing this IPAddress record, regardless of port.

### Which web endpoints are recorded?

```oql
SELECT MedicalDicomApplicationEntity WHERE protocol = 'dicomweb'
```

Returns DICOMweb AEs for URL review.

## DICOM communication links

### Which governed DICOM relationships exist?

```oql
SELECT MedicalDicomCommunicationLink
```

Returns all visible link records regardless of flow eligibility.

### Which links are incoming for AE 41?

```oql
SELECT MedicalDicomCommunicationLink WHERE target_ae_id = 41
```

Matches the incoming set even if payload direction is reversed.

### Which links are outgoing for AE 42?

```oql
SELECT MedicalDicomCommunicationLink WHERE source_ae_id = 42
```

Matches the initiator's outgoing set including PULL.

### Which links have status approved?

```oql
SELECT MedicalDicomCommunicationLink WHERE status = 'approved'
```

Returns approvals awaiting recorded production use.

### Which links have status production?

```oql
SELECT MedicalDicomCommunicationLink WHERE status = 'production'
```

Returns links recorded as in use, including those without a resolved host pair.

### Which links have status deprecated?

```oql
SELECT MedicalDicomCommunicationLink WHERE status = 'deprecated'
```

Returns retirement candidates that still map to active flows if eligible.

### Which links have status planned?

```oql
SELECT MedicalDicomCommunicationLink WHERE status = 'planned'
```

Returns proposed paths including records using the default status.

### Which links have status obsolete?

```oql
SELECT MedicalDicomCommunicationLink WHERE status = 'obsolete'
```

Enable obsolete-object display to retrieve retired paths.

### Which links connect AE 42 to AE 41 in that order?

```oql
SELECT MedicalDicomCommunicationLink WHERE source_ae_id = 42 AND target_ae_id = 41
```

Returns every direction for this ordered pair. Include organization and direction to match a single reconciliation key.

### Which links connect AEs 41 and 42 in either order?

```oql
SELECT MedicalDicomCommunicationLink WHERE (source_ae_id = 42 AND target_ae_id = 41)
OR (source_ae_id = 41 AND target_ae_id = 42)
```

Matches either ordering without assuming a symmetric uniqueness rule.

### Which links need role review after an AE edit?

```oql
SELECT MedicalDicomCommunicationLink AS l
JOIN MedicalDicomApplicationEntity AS s ON l.source_ae_id = s.id
JOIN MedicalDicomApplicationEntity AS t ON l.target_ae_id = t.id
WHERE s.role = 'SCP' OR t.role = 'SCU'
```

Both joins follow the current roles. Matches violate the role check on the next validated link write.

### Which links model a reverse payload?

```oql
SELECT MedicalDicomCommunicationLink WHERE direction IN ('PULL', 'BIDIR')
```

Both directions include payload travel from the target CI to the source CI when eligible for the optional bridge. This query returns the governing links and works with the base module alone.

### How do I find the Demo Radiology production PUSH link without import IDs?

Use a demo installation with both original titles and the organization name intact.

```oql
SELECT MedicalDicomCommunicationLink AS l
JOIN MedicalDicomApplicationEntity AS s ON l.source_ae_id = s.id
JOIN MedicalDicomApplicationEntity AS t ON l.target_ae_id = t.id
WHERE l.org_name = 'Demo Radiology' AND s.aetitle = 'DEMO_CT'
AND t.aetitle = 'DEMO_PACS' AND l.direction = 'PUSH' AND l.status = 'production'
```

The two joins resolve the ordered endpoints. The link's external organization name and the enum conditions identify the production sample path. Expect one matching link in an unchanged demo.

## Optional native flows

Each query below also requires `itop-flow-map` 3.3.0 and `br-medicaldevice-bridge-for-dataflows` 1.0.0. See [flow ownership](dicom-data-flows.md).

### Which flows does link 70 own?

```oql
SELECT MedicalDicomDataFlow WHERE dicom_link_id = 70
```

Returns managed legs for this link only. Enable display of obsolete objects to include inactive records.

### Which managed payloads leave CI 101?

```oql
SELECT MedicalDicomDataFlow WHERE source_id = 101
```

Returns flows starting at the CI, including reverse legs of PULL links where the CI hosts the target AE.

### Which managed flows involve AE 42?

```oql
SELECT MedicalDicomDataFlow AS f JOIN MedicalDicomCommunicationLink AS l ON f.dicom_link_id = l.id
WHERE l.source_ae_id = 42 OR l.target_ae_id = 42
```

The owner join reproduces the AE dashboard with a fixed AE ID.
