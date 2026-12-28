# Choose a medical device class and model

## Manufacturer, product and asset

In `br-medicaldevice` 3.3.0, create one `MedicalBrand` per catalog brand or manufacturer, one `MedicalModel` per product under that brand and a separate `MedicalDevice` or subclass instance for every inventoried unit. The typologies have no organization key. The asset carries its own organization, location, identifiers, dates and status.

```mermaid
classDiagram
    MedicalBrand "1" <-- "0..*" MedicalModel : medicalbrand_id
    MedicalBrand "0..1" <-- "0..*" MedicalDevice : medicalbrand_id
    MedicalModel "0..1" <-- "0..*" MedicalDevice : medicalmodel_id
```

A model must reference a brand. Both medical keys on the device are optional and independent. A brand's device list follows the device's direct brand key. It does not infer a brand through the model. The model's device list follows `medicalmodel_id`.

## Device class and model type matrix

Each technical name below is **also the exact value of `MedicalModel.type`** offered for that class. All classes are concrete. The first inherits from `ConnectableCI`. Every other row inherits directly from `MedicalDevice`. A typical relation is an inventory example, never a prerequisite for the class.

| Device class and matching type | Logical table | Choose for | Example unit and typical relation |
| --- | --- | --- | --- |
| `MedicalDevice` | `medicaldevice` | General equipment outside the specializations | SCALE-01 → laboratory location |
| `MedicalDeviceAnalyser` | `medicaldeviceanalyser` | An analytical instrument | ANALYSIS-01 → application solution |
| `MedicalDeviceCentrifuge` | `medicaldevicecentrifuge` | A dedicated centrifuge | SPIN-01 → provider contract |
| `MedicalDeviceIncubator` | `medicaldeviceincubator` | An incubation unit | INC-01 → room location |
| `MedicalDeviceLiquidHandlingSystem` | `medicaldeviceliquidhandlingsystem` | A liquid dispensing or pipetting platform | PIP-01 → physical interface |
| `MedicalDeviceMicroscope` | `medicaldevicemicroscope` | A microscopy workstation inventoried as a microscope | MICRO-01 → equipment document |
| `MedicalDeviceMIE` | `medicaldevicemie` | Medical imaging equipment such as a CT scanner | Demo CT Scanner → `dicomae_list` |
| `MedicalDevicePOCT` | `medicaldevicepoct` | An instrument classified for point-of-care testing | POCT-01 → responsible contact |
| `MedicalDeviceRefrigerator` | `medicaldevicerefrigerator` | Refrigerated storage equipment | COLD-01 → location |
| `MedicalDeviceSafetyCabinet` | `medicaldevicesafetycabinet` | A safety cabinet | CAB-01 → service |
| `MedicalDeviceSamplePreparation` | `medicaldevicesamplepreparation` | General preparation equipment such as a mixer | MIX-01 → maintenance document |
| `MedicalDeviceTubeSorter` | `medicaldevicetubesorter` | A tube sorting unit | SORT-01 → physical interface |

Only `MedicalDeviceMIE` adds a local field, `dicomae_list`. Each other specialization contributes its classification, storage mapping, icon and presentation with zero additional fields. They all inherit the same [asset fields and relationships](data-model.md#medicaldevice-inherited-cmdb-attributes). For multifunction equipment choose the inventory category that describes the whole unit. Model separately tracked components as separate assets. A logical DICOM endpoint belongs in `MedicalDicomApplicationEntity`.

## Model selection by brand and device class

Select a device class and then a medical brand. The `medicalmodel_id` selector declares `medicalbrand_id` as a dependency and uses this OQL expression in the device form context.

```oql
SELECT MedicalModel WHERE medicalbrand_id = :this->medicalbrand_id AND type = :this->finalclass
```

The result contains models for the selected brand whose type equals the device's concrete class. An unset brand normally leaves no candidates because every model requires a brand. A generic `MedicalDevice` model is never a wildcard for subclasses. Check the selection again after a brand change.

Normal external key checks validate target class and existence. The extension has no additional device write handler enforcing this pair of filter conditions. Integrations should compare both values before saving IDs and audit existing assignments after catalog edits. Do not expect a changed model brand or type to reclassify assets or rewrite device keys.

## Uniqueness, images and deletion

- `MedicalBrand.name` is unique. An optional `logo` identifies the brand.
- `MedicalModel` blocks a repeated `name` for the same `medicalbrand_id`, even with a different `type`. A second brand can use that name. `picture` is an optional model image. See [field sizes and reverse sets](data-model.md#catalog-and-device-fields).
- The model's reconciliation attributes include type. An import that changes type can miss the intended match and hit the blocking name-and-brand rule. Locate the existing record before changing it.
- Reassign or remove dependent models before deleting a brand. Review devices pointing at a brand or model. Their optional keys can be cleared by a deletion plan. No medical key declares cascade deletion of devices.

Follow the [worked catalog example](practical-examples.md) to verify the selectors with two brands.
