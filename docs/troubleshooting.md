# Troubleshoot iTop BR Medical Devices 3.3

## Installation and inventory

| Symptom | Check | Corrective action |
| --- | --- | --- |
| Setup cannot resolve `IPAddress` | Verify `teemip-ip-mgmt` 3.3.1 or later | Deploy TeemIP Core IP Management and select IP Management even for a web-only site |
| Missing provider contract or service tabs | Check `itop-bridge-cmdb-services` and related object rights | Select Configuration Management and Service Management and verify the [required versions](installation.md) |
| Medical Device Management is missing | Check `MedicalDevice` modify access and the active organization scope | Ask the administrator to review effective profiles |
| Cannot create a model | Medical Device User has read-only typology grants | Use an authorized catalog manager. Check brand and name uniqueness |
| Model picker is empty | Compare `medicalbrand_id` and `MedicalModel.type` against the actual `finalclass` | Choose the medical brand first. Use [the exact class code](medical-devices.md#device-class-and-model-type-matrix) |
| Imported device has an unexpected model | The key can exist while violating the picker filter | Review brand and type on both records and correct the IDs in the source integration |

## Endpoint and link failures

| Symptom | Check and action |
| --- | --- |
| Title rejected | Use uppercase letters, digits and underscore only, length 1–16. Check existing titles in this organization |
| Host absent | Look for a `Server` or `VirtualMachine` with the same organization. Use the separate imaging equipment key for a scanner |
| Address absent or displayed name blank | Check the IP's organization subtree and visibility. Inspect `ipaddress_id` separately from the derived `fqdn` |
| Missing IP, port, URL or modality | Apply the [protocol matrix](dicom-governance.md#endpoint-requirements-by-protocol-and-role). Include `other` in non-web checks and supply modality for web SCUs |
| Link save fails | Check required distinct AE IDs and the [initiator and responder roles](dicom-governance.md#link-decision-matrix-for-distinct-aes). Keep the initiator as source even for PULL |
| Duplicate link on import | Match organization, ordered AE IDs and direction. Edit the existing status instead of inserting another copy |
| Cannot delete an AE | Inspect both incoming and outgoing lists. Reassign or remove dependent links first |

## Native map and repair

If the DICOM dashboard is absent, verify both optional module selections and effective rights. For an empty dashboard show obsolete records first. Approved links produce inactive records. For a missing production flow verify that the two AEs resolve to distinct CIs in the link organization. Compare the [synchronization matrix](dicom-data-flows.md#direction-and-synchronization-matrix) with setup and cron logs. Edit the authoritative link or AE, then [preview reconciliation](dicom-data-flows.md#repair-and-preview). A retired AE alone does not deactivate a production link.
