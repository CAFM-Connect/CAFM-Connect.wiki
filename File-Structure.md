# Specification of a CAFM-Connect file

This specification is based on this file: [reference file CAFM-Connect.ifcxml](https://github.com/CAFM-Connect/CAFM-Connect/blob/master/Reference/Reference%20file%20CAFM-Connect.ifcxml).
 
## Deklaration
`<?xml version="1.0" encoding="utf-8"?>`  

The file always starts with the declaration and the specification of the character set UTF-8.
 
## Namespace
`<ifcXML xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ifc="http://www.buildingsmart-tech.org/ifcXML/IFC4/final" id="ifcXML4" xsi:schemaLocation="http://www.buildingsmart-tech.org/ifcXML/IFC4/final http://www.buildingsmart-tech.org/ifcXML/IFC4/final/ifcXML4.xsd" xmlns="http://www.buildingsmart-tech.org/ifcXML/IFC4/final">`  

The XML file is opened with the tag "ifcXML". First, the namespaces and their specifications are specified.

 
##Header
`<header>`  
  `<name>Musterdatei</name>`  
  `<time_stamp>2015-08-20T13:00:07.0120798+02:00</time_stamp>`  
  `<organization>CAFM Ring BRANCHENVERBAND e.V.</organization>`  
  `<author>Max Mustermann</author>`  
  `<authorization>file created with .NET API etask.ifc</authorization>`  
  `<originating_system>.NET API etask.ifc</originating_system>`  
  `<preprocessor_version>.NET API etask.ifc</preprocessor_version>`  
  `<documentation>http://www.cafm-connect.org</documentation>`  
`</header>`  

The header contains metadata necessary for the interpretation of the file. Fax all details are mandatory in every IFC file.
 
| Element/attribute  | content                                                       | max. length|required?|
| ------------------ | ------------------------------------------------------------- | -----------| --------|
|name                |filename without file extension                                | 255        | yes     |
|time_stamp          |timestamp creation/save in the format ISO 8601                 | 25         | yes     |
|organization        |name of organisation, that has created the file                | 255        | yes     |
|author              |name of person, that has created the file                      | 255        | yes     |
|authorization       |name of person, that has validated and release the file        | 255        | yes     |
|originating_system  |name of application , inlcudion version	                     | 255        | yes     |
|preprocessor_version|name of IFC-Toolkits, including version                        | 255        | no      |
|documentation       |URI to http://www.cafm-connect.org                             | 255        | yes     |

##IfcProject

`<IfcProject id="i100" GlobalId="3W_wCy4R58hgkAO0WsiUkm" Name="TST-G01 Test-Gebäude 1" LongName="CAFM-Connect-Daten für Test-Gebäude 1" Description="CAFM-Connect-Daten für Test-Gebäude 1" >`  
Das Element IfcProject bildet die Basis der IFC - Datei. Das Element kommt genau einmal vor.
 
| Element/attribute  | content                                                       | max. length|required?|
| ------------------ | ------------------------------------------------------------- | -----------| --------|
|id                  | The "id" values within an IfcXML file form the data framework of the file. The "id" values are used to form the references within the file. The elements are connected to each other and thus form the basis for exchanging data content with relationships. The "id" values are fields of type CHARACTER. The "id" values are also considered CHARACTERs when numbers are used. IMPORTANT: The "id" values are only unique within the IfcXML file. The values can change each time the file is created and can assume new values. The "id" values are useless for the unique identification of the elements of a file and should therefore never be stored in external systems.||yes|
|GlobalId            | The "GlobalId" of the project uniquely identifies the project file. The field contains an IfcGuid. The use of a unique identifier in a format other than Ifc is not permitted. The documentation of IFC contains a series of sample codes showing how an IfcGuid can be converted into other formats without loss.||yes|
|Name                | Short name of the project |50 |yes|
|LongName            | Name of the project |50|yes|
|Description         | Description of the project|1000|yes|
 
 
## Units
The UnitsInContext element defines the units of measurement. For each field that uses a unit of measurement, this unit of measurement must be declared once in the UnitsInContext element. The vg. element contains the declaration of all units of measurement which occur in the CAFM Connect catalogue. This enables the safe and interpretation-free exchange of numerical values with units. This ensures, for example, that the value for the power rating of a pump is transmitted correctly and that a power of 1000 W on the receiver side is not interpreted as 1000 kW out of ignorance of the unit. 
 
| Systemname of ifc unit     | Description (de)       | Measure unit(de)                          |
| -------------------------- | ---------------------- | ------------------------------------------|
|lengthunit                  | Länge	              | Meter (m),Zentimeter(cm), Millimeter (mm) |
|areaunit	                 | Fläche	              | Quadratmeter(m²)                          |
|volumeunit	                 | Volumen	              | Kubikmeter (m³)                           |
|electricvoltageunit         | Spannung               | Volt (V)                                  |
|thermodynamictemperatureunit| Temperatur             |	Grad Celsius (°C)                         |
|electriccurrentunit         | Stromstärke            | Ampere (A)                                |
|heatfluxdensityunit         | Elektrische Ladung     | Amperstunde (Ah)                          |
|frequencyunit	             | Frequenz               | Herz (Hz)                                 |
|massunit                    | Masse	              | Kilogramm (kg)                            |
|volumetricflowrateunit      | Volumenstrom           |	Kubikmeter pro Stunde (m³/h)              |
|massdensityunit             | Massendichte           |	Kilogramm pro Kubikmeter (kg/m³)          |
|powerunit                   | Leistung               | Watt (W), Kilowatt (kW)                   |
|pressureunit                | Druck                  | Pascal (Pa)                               |
|soundpowerlevelunit         | Schalldruckpegel       | Dezibel (dB)                              |
 
## Catalogue of space usage types

`<IfcClassification id="cc1_2" Name="Katalog Raumnutzungsarten" Source="CAFM-Connect-Katalog-Ausschuss" Description="CAFMConnectCatalogueOfSpaceTypes" Edition="1.06" EditionDate="2014-12-09T06:23:37"/>`  
`<IfcRelAssociatesClassification id="cc1_3" GlobalId="0n3u9_QbH6sOh2u3lcO2Xo">`  
`    <RelatedObjects>`  
`        <IfcProject xsi:nil="true" ref="i100"/>`  
`    </RelatedObjects>`  
`    <RelatingClassification>`  
`        <IfcClassification xsi:nil="true" ref="cc1_2"/>`  
`    </RelatingClassification>`  
`</IfcRelAssociatesClassification>`  
`<IfcClassificationReference id="cc1_DIN277" Identification="DIN277" Name="IfcDIN277" Description="DIN 277-2 (2005-02) Flächensystematik nach DIN 277-2 (Ausgabe Februar 2005) Grundflächen und Rauminhalte von Bauwerken im Hochbau - Gliederung der Netto-Grundfläche" Sort="0">`  
`   <ReferencedSource>`  
`      <IfcClassification xsi:nil="true" ref="cc1_2"/>`  
`   </ReferencedSource>`  
`</IfcClassificationReference>`  
`<IfcClassificationReference id="cc1_DIN277_NF1" Identification="DIN277_NF1" Name="NF 1 Wohnen und Aufenthalt" Description="Wohnräume" Sort="1">`  
`   <ReferencedSource>`  
`      <IfcClassification xsi:nil="true" ref="cc1_DIN277"/>`  
`   </ReferencedSource>`  
`</IfcClassificationReference>`  
`<IfcClassificationReference id="cc1_11" Identification="DIN277_1.1" Name="1.1 Wohnräume" Description="Wohnräume" Sort="11">`  
`   <ReferencedSource>`  
`      <IfcClassification xsi:nil="true" ref="cc1_DIN277_NF1"/>`  
`   </ReferencedSource>`  
`</IfcClassificationReference>`   

The catalogue of room usage types declares the available usage types of a room based on DIN 277-2. A room may only be assigned to a usage type declared in this catalog. The definition of own usage types violates the compatibility of the CAFM-Connect file. The catalogue of types of room use is kept by the catalogue committee. 
 
| Element/attribute  | content                                                       | max. length|required?|
| ------------------ | ------------------------------------------------------------- | -----------| --------|
|IfcClassification   | The IfcClassification element defines the classification in IFC format.||yes|
|id                  | Internal XML-id||yes|
|Name                | Name of the classification ||yes|
|Source              | Authors of the classification ||yes|
|Description         | Description of the classification content||yes|
|Edition             | Revistion number of the classification ||yes|
|EditionDate         | Version date of the classification in ISO 8601 format||yes|
|IfcRelAssociatesClassification|Relation of the catalog with the IfcProject via the two sub-elements RelatedObjects and RelatingClassification||yes|
|IfcClassificationReference (1)|The IfcClassificationReference element is used to define and describe the top node of the hierarchical catalog||yes|
|id                  |Internal XML-id||yes|
|Identification      |System name of the node. All rights to use the term "DIN 277" remain with DIN e.V., Berlin.||yes|
|Name|Name des Knotens||yes|
|Description|Description of the node||yes|
|Sort|Field for specifying the sequence of nodes for sorts||yes|
|ReferencedSource|Connection of the node with the IfcClassificationReference of the topmost node using the sub-element ReferencedSource||yes|
|IfcClassificationReference (2)|Sub-elements of the catalog are then linked to the higher-level node using the IfcClassificationReference element. The second level of the catalog contains the intermediate grouping of the room usage types in usable space (NF1-NF7), technical space (TF8) and traffic space (VF9).||yes|
|id|Internal XML-id||yes|
|Identification|System name of the node||yes|
|Name|Name of the node (sub groups of room usage types)||yes|
|Description|Description of the node (sub groups of room usage types)||yes|
|Sort|Field for specifying the sequence of nodes for sorts||yes|
|ReferencedSource|Connection of the second level node with the IfcClassificationReference of the first level using the sub-element ReferencedSource||yes|
|IfcClassificationReference (3)|The concrete room usage types that can be assigned to the room are then declared using the IfcClassificationReference element on the third level.||yes|
|id|Internal XML-id||yes|
|Identification|System name of the node||yes|
|Name|Name of the node||yes|
|Description|Description of the node||yes|
|Sort|Field for specifying the sequence of nodes for sorts||yes|
|ReferencedSource|Connection of the thierd level node with the IfcClassificationReference of the first level using the sub-element ReferencedSource||yes|