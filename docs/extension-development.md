# Extend br-medicaldevice in a separate iTop 3.3 module

## Add a medical device subclass and matching model type

This example adds a fictional inventory class `ExampleMedicalScale` with an optional label, a reference to another device and a DICOM AE reference. These fields and the additional write rule belong only to the example. The example uses iTop 3.3 module registration, XML deltas and a PHP parent like the base module. XML schema and PHP syntax checks do not replace compiling the combined model in setup.

Create `extensions/example-medical-scale/` in a development installation with the [base requirements](installation.md). Put the following files under that directory. Use distinct technical IDs in your own namespace.

### Register the dependent module

Save as `module.example-medical-scale.php`. The registration makes the base classes available before the example's deltas are applied.

```php
<?php

SetupWebPage::AddModule(
    __FILE__,
    'example-medical-scale/1.0.0',
    [
        'label' => 'Example medical scale',
        'category' => 'business',
        'dependencies' => ['br-medicaldevice/3.3.0'],
        'mandatory' => false,
        'visible' => true,
        'datamodel' => [],
        'webservice' => [],
        'data.struct' => [],
        'data.sample' => [],
        'doc.manual_setup' => '',
        'doc.more_information' => '',
        'settings' => [],
    ]
);
```

### Define the class, keys and reverse relationship

Save as `datamodel.example-medical-scale.xml`. The `must_exist` deltas extend the model enum and add a reverse tab to the existing device presentation. The new class inherits the medical keys. Its own fieldset entries add scale details, a companion device, its derived name and an optional AE. The existing model selector matches `type` to `finalclass`, so adding the exact enum value is essential.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<itop_design xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="3.3">
    <classes>
        <class id="MedicalModel" _delta="must_exist">
            <fields>
                <field id="type">
                    <values>
                        <value id="ExampleMedicalScale" _delta="define">
                            <code>ExampleMedicalScale</code>
                        </value>
                    </values>
                </field>
            </fields>
        </class>
        <class id="MedicalDevice" _delta="must_exist">
            <fields>
                <field id="example_scales_list" xsi:type="AttributeLinkedSet" _delta="define">
                    <linked_class>ExampleMedicalScale</linked_class>
                    <ext_key_to_me>companion_id</ext_key_to_me>
                    <edit_mode>add_remove</edit_mode>
                    <count_min>0</count_min>
                    <count_max>0</count_max>
                </field>
            </fields>
            <presentation>
                <details>
                    <items>
                        <item id="example_scales_list" _delta="define">
                            <rank>500</rank>
                        </item>
                    </items>
                </details>
            </presentation>
        </class>
        <class id="ExampleMedicalScale" _delta="define">
            <parent>MedicalDevice</parent>
            <php_parent>
                <name>Example\Scale\_ExampleMedicalScale</name>
                <file>src/Model/_ExampleMedicalScale.php</file>
            </php_parent>
            <properties>
                <category>bizmodel,searchable,configmgmt</category>
                <abstract>false</abstract>
                <key_type>autoincrement</key_type>
                <db_table>examplemedicalscale</db_table>
                <db_key_field>id</db_key_field>
                <db_final_class_field/>
                <naming>
                    <attributes><attribute id="name"/></attributes>
                </naming>
                <style><icon>images/scale.svg</icon></style>
                <reconciliation>
                    <attributes>
                        <attribute id="name"/>
                        <attribute id="org_id"/>
                        <attribute id="organization_name"/>
                    </attributes>
                </reconciliation>
            </properties>
            <fields>
                <field id="scale_label" xsi:type="AttributeString">
                    <sql>scale_label</sql>
                    <is_null_allowed>true</is_null_allowed>
                </field>
                <field id="companion_id" xsi:type="AttributeExternalKey">
                    <sql>companion_id</sql>
                    <target_class>MedicalDevice</target_class>
                    <dependencies><attribute id="org_id"/></dependencies>
                    <filter><![CDATA[SELECT MedicalDevice WHERE org_id = :this->org_id]]></filter>
                    <is_null_allowed>true</is_null_allowed>
                    <on_target_delete>DEL_MANUAL</on_target_delete>
                </field>
                <field id="companion_name" xsi:type="AttributeExternalField">
                    <extkey_attcode>companion_id</extkey_attcode>
                    <target_attcode>name</target_attcode>
                </field>
                <field id="example_ae_id" xsi:type="AttributeExternalKey">
                    <sql>example_ae_id</sql>
                    <target_class>MedicalDicomApplicationEntity</target_class>
                    <dependencies><attribute id="org_id"/></dependencies>
                    <filter><![CDATA[SELECT MedicalDicomApplicationEntity WHERE org_id = :this->org_id]]></filter>
                    <is_null_allowed>true</is_null_allowed>
                    <on_target_delete>DEL_MANUAL</on_target_delete>
                </field>
            </fields>
            <event_listeners>
                <event_listener id="CheckScaleCompanion" _delta="define">
                    <event>EVENT_DB_CHECK_TO_WRITE</event>
                    <callback>CheckScaleCompanion</callback>
                    <rank>10</rank>
                </event_listener>
            </event_listeners>
            <methods/>
            <presentation>
                <details>
                    <items>
                        <item id="col:col1">
                            <rank>10</rank>
                            <items>
                                <item id="fieldset:ConfigMgmt:baseinfo">
                                    <rank>10</rank>
                                    <items>
                                        <item id="name"><rank>10</rank></item>
                                        <item id="org_id"><rank>20</rank></item>
                                        <item id="status"><rank>30</rank></item>
                                        <item id="location_id"><rank>40</rank></item>
                                    </items>
                                </item>
                                <item id="fieldset:ConfigMgmt:moreinfo">
                                    <rank>20</rank>
                                    <items>
                                        <item id="medicalbrand_id"><rank>10</rank></item>
                                        <item id="medicalmodel_id"><rank>20</rank></item>
                                        <item id="scale_label" _delta="define"><rank>100</rank></item>
                                        <item id="companion_id" _delta="define"><rank>110</rank></item>
                                        <item id="companion_name" _delta="define"><rank>115</rank></item>
                                        <item id="example_ae_id" _delta="define"><rank>120</rank></item>
                                    </items>
                                </item>
                            </items>
                        </item>
                        <item id="example_scales_list"><rank>500</rank></item>
                    </items>
                </details>
            </presentation>
        </class>
    </classes>
</itop_design>
```

The reverse set uses the owning key `ExampleMedicalScale.companion_id`. Write that key and read `companion_name`. A class with its own details layout needs explicit entries for the fields to display. The example includes the inherited identity and catalog inputs. To show the reverse tab on any of the eleven existing subclasses, apply the same presentation delta to its own details. For the check below, choose a generic `MedicalDevice` as the companion. A new AE reference does not change how the DICOM bridge resolves host CIs.

### Enforce a write rule in the PHP parent

Save as `src/Model/_ExampleMedicalScale.php`. This check prevents an existing scale from becoming its own companion. The organization filters above limit the pickers. To enforce organization equality in all normal writes as well, compare each referenced object's `org_id` with the scale's in this handler and add a blocking issue on mismatch.

```php
<?php

namespace Example\Scale;

use Combodo\iTop\Service\Events\EventData;
use Dict;
use MedicalDevice;

class _ExampleMedicalScale extends MedicalDevice
{
    public function CheckScaleCompanion(EventData $event): void
    {
        $id = (int) $this->GetKey();
        if ($id > 0 && (int) $this->Get('companion_id') === $id) {
            $this->AddCheckIssue(Dict::S('Class:ExampleMedicalScale/Error:Self'));
        }
    }
}
```

### Supply labels and a module-local icon

Save as `dictionaries/en.dict.example-medical-scale.php`. Provide the same keys in other supported locales. A translated label must leave the technical enum code unchanged.

```php
<?php

Dict::Add('EN US', 'English', 'English', [
    'Class:ExampleMedicalScale' => 'Medical scale',
    'Class:ExampleMedicalScale/Attribute:scale_label' => 'Scale label',
    'Class:ExampleMedicalScale/Attribute:companion_id' => 'Companion device',
    'Class:ExampleMedicalScale/Attribute:companion_name' => 'Companion name',
    'Class:ExampleMedicalScale/Attribute:example_ae_id' => 'Related DICOM AE',
    'Class:ExampleMedicalScale/Error:Self' => 'Choose a different companion device.',
    'Class:MedicalDevice/Attribute:example_scales_list' => 'Related scales',
    'Class:MedicalModel/Attribute:type/Value:ExampleMedicalScale' => 'Medical scale',
]);
```

Save the following icon as `images/scale.svg`. The design resolves the path relative to the example module.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
    <rect x="3" y="3" width="26" height="26" rx="5" fill="#28536b"/>
    <path d="M8 13 Q16 5 24 13 L21 17 H11 Z" fill="white"/>
    <path d="M16 16 L19 10" stroke="#28536b" stroke-width="2"/>
</svg>
```

### Verify the merged model

Run setup in the development installation with the example selected. Check class visibility, permissions, icon and inherited fields using the class search. The base dashboard contains a fixed set of badges. A new class requires its own badge delta if dashboard access is desired. Create a model with type `ExampleMedicalScale`, then a scale with the matching brand. Verify that only matching models appear, the companion's reverse set includes the scale, the external field follows its name and a self-reference fails on update.

## Implement a model selector in another extension

A `MedicalDevice` subclass already inherits the filter. For an independent class defining the same medical brand key and a compatible model type, the following field fragment belongs inside `fields`. The form provides `:this->medicalbrand_id` and `:this->finalclass`. Reuse an existing field only through a deliberate delta.

```xml
<field xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       id="medicalmodel_id" xsi:type="AttributeExternalKey">
    <sql>medicalmodel_id</sql>
    <target_class>MedicalModel</target_class>
    <dependencies><attribute id="medicalbrand_id"/></dependencies>
    <filter><![CDATA[SELECT MedicalModel WHERE medicalbrand_id = :this->medicalbrand_id AND type = :this->finalclass]]></filter>
    <is_null_allowed>true</is_null_allowed>
    <on_target_delete>DEL_MANUAL</on_target_delete>
</field>
```

## Keep optional dependencies in a bridge

When a feature needs Flow Management, put the dependent XML and PHP in a second module. Its registration can follow this minimal pattern. It declares selection and dependencies only. Add the integration's own design file and register any listener or installer classes it needs. Keep references to optional classes out of the base module.

```php
<?php

SetupWebPage::AddModule(
    __FILE__,
    'example-scale-flow-bridge/1.0.0',
    [
        'label' => 'Example scale flow integration',
        'category' => 'business',
        'dependencies' => ['example-medical-scale/1.0.0', 'itop-flow-map/3.3.0'],
        'mandatory' => false,
        'visible' => true,
        'auto_select' => 'SetupInfo::ModuleIsSelected("example-medical-scale") && SetupInfo::ModuleIsSelected("itop-flow-map")',
        'datamodel' => [],
        'webservice' => [],
        'data.struct' => [],
        'data.sample' => [],
        'doc.manual_setup' => '',
        'doc.more_information' => '',
        'settings' => [],
    ]
);
```

If the integration uses `MedicalDicomDataFlow`, require `br-medicaldevice-bridge-for-dataflows/1.0.0` as well and include that selection in the condition. The native flow module alone does not define the managed subclass. See the [actual bridge registration](../br-medicaldevice-bridge-for-dataflows/module.br-medicaldevice-bridge-for-dataflows.php) and [ownership rules](dicom-data-flows.md).
