# Specification of a CAFM-Connect file

This specification is based on this file: [reference file CAFM-Connect.ifcxml](https://github.com/CAFM-Connect/CAFM-Connect/blob/master/Reference/Reference%20file%20CAFM-Connect.ifcxml).
 
## Deklaration
`<?xml version="1.0" encoding="utf-8"?>`  

Die Datei beginnt immer der Deklaration und der Angabe des Zeichensatzes UTF-8.
 
## Namespace
`<ifcXML xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ifc="http://www.buildingsmart-tech.org/ifcXML/IFC4/final" id="ifcXML4" xsi:schemaLocation="http://www.buildingsmart-tech.org/ifcXML/IFC4/final http://www.buildingsmart-tech.org/ifcXML/IFC4/final/ifcXML4.xsd" xmlns="http://www.buildingsmart-tech.org/ifcXML/IFC4/final">`  

Mit dem Tag "ifcXML" wird die XML-Datei geöffnet. Zuerst erfolgt die Angabe der enthaltenen Namespaces und deren Spezifikation.
 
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

Der Header enthält Metadaten die für die Interpretation der Datei notwendig sind. Fax alle Angaben sind Pflichtangaben in jeder IFC-Datei.
 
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
|id                  | Die "id"-Werte innerhalb einer IfcXML-Datei bilden das datentechnische Gerüst der Datei. Über die "id"-Werte werden die Referenzen innerhalb der Datei gebildet. Die Elemente werden so miteinander verbunden und bilden damit die Grundlage um Dateninhalten mit Beziehungen auszutauschen. Die "id"-Werte sind Felder vom Typ CHARACTER. Auch bei der Verwendung von Zahlen werden die "id"-Werte als CHARACTER betrachtet. WICHTIG: Die "id"-Werte sind nur innerhalb der IfcXML-Datei eindeutig. Die Werte können sind bei jeder Erzeugung der Datei ändern und können neue Werte annahmen. Die "id"-Werte sind sind für die eineindeutige Identifikation des Elemente einer Datei nutzlos und sollen daher nie in externen Systemen gespeichert werden.||yes|
|GlobalId            | Die "GlobalId" des Projekts kennzeichnet die Projektdatei eindeutig. Das Feld enthält eine IfcGuid. Die Verwendung eines UniqueIdentifiers in einem anderen Format als Ifc ist nicht zulässig. Die Dokumentation von IFC enhält eine Reihe von Muster-Codes die zeigen wie eine IfcGuid in andere Formate verlustfrei umgewandelt werden kann.||yes|
|Name                | Kurzbezeichnung des Projekts |50 |yes|
|LongName            | Name des Projekts |50|yes|
|Description         | Beschreibung des Projekts|1000|yes|
 
 
##Units / Einheiten
Das Element UnitsInContext definiert die Maßeinheiten. Für jedes Feld dass eine Maßeinheit nutzt muss diese Maßeinheit einmal vorab in dem Element UnitsInContext deklariert werden. Das vg. Element beinhaltet die Deklaration aller Maßeinheiten die im CAFM-Connect-Katalog vorkommen. Dies ermöglicht den sicheren und interpretationsfreien Austausch von Zahlenwerten mit Einheiten. Es ist so beispielsweise sichergestellt, dass der Wert für die Leistungsangabe einer Pumpe korrekt übertragen wird und nicht aus Unwissenheit über die Einheit eine Leistung von 1000 W auf der Empfängerseite als 1000 kW interpretiert werden. 
 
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
 
##Katalog Raumnutzungsarten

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

Der Katalog der Raumnutzungsarten deklariert die verfügbaren Nutzungsarten eines Raums angelehnt an die DIN 277-2 vor. Ein Raum darf ausschließlich zu einer in diesem Katalog deklarierten Nutzungsart zugeordnet werden. Die Definition eigenen Nutzungsarten verletzt die Kompatibilität der CAFM-Connect Datei. Der Katalog der Raumnutzungsarten wird vom Katalog-Ausschuss geführt.
 
| Element/attribute  | content                                                       | max. length|required?|
| ------------------ | ------------------------------------------------------------- | -----------| --------|
|IfcClassification   | Mit dem Element IfcClassification wird der Katalog im Format IFC definiert.||yes|
|id                  | Interne XML-id||yes|
|Name                | Name des Katalogs||yes|
|Source              | Autoren des Katalogs (immer:" CAFM-Connect-Katalog-Ausschuss")||yes|
|Description         | Beschreibung des Kataloginhalts||yes|
|Edition             | Version des Katalogs||yes|
|EditionDate         | Versionsdatum des Katalogs im Format ISO 8601||yes|
|IfcRelAssociatesClassification|Verbindung des Katalogs mit dem IfcProject über die beiden Subelemente RelatedObjects und RelatingClassification||yes|
|IfcClassificationReference (1)|Über das Element IfcClassificationReference wird der oberste Knoten des hierarchischen Katalogs festgelegt und beschrieben||yes|
|id                  |Interne XML-id||yes|
|Identification      |Systemname des Knotens. Alle Rechte zur Verwendung des Begriffs "DIN 277" verbleiben beim DIN e.V., Berlin||yes|
|Name|Name des Knotens||yes|
|Description|Beschreibung des Knotens||yes|
|Sort|Feld zu Angabe der Reihenfolge der Knoten für Sortierungen||yes|
|ReferencedSource|Verbindung des Knotens mit der IfcClassificationReference des obersten Knotens über das Subelement ReferencedSource||yes|
|IfcClassificationReference (2)|Über das Element IfcClassificationReference werden dann Unterelemente des Katalogs zu dem jeweils übergeordneten Knoten verbunden. Die zweite Ebene des Katalogs enthält die Zwischengruppierung des Raumnutzungsarten in Nutzfläche (NF1-NF7), Technische Fläche (TF8) und Verkehrsfläche (VF9)||yes|
|id|Interne XML-id||yes|
|Identification|Systemname des Knotens. Alle Rechte zur Verwendung des Begriffs "DIN 277" verbleiben beim DIN e.V., Berlin||yes|
|Name|Name des Knotens (Zwischengruppen der Raumnutzungsarten||yes|
|Description|Beschreibung des Knotens (Zwischengruppen der Raumnutzungsarten||yes|
|Sort|Feld zu Angabe der Reihenfolge der Knoten für Sortierungen||yes|
|ReferencedSource|Verbindung des Knotens der zweiten Ebene mit der IfcClassificationReference der ersten Ebene über das Subelement ReferencedSource||yes|
|IfcClassificationReference (3)|Über das Element IfcClassificationReference der dritten Ebene werden dann die konkrekten Raumnutzungsarten deklariert die am Raum zugeordnet werden können.||yes|
|id|Interne XML-id||yes|
|Identification|Systemname des Knotens. Alle Rechte zur Verwendung des Begriffs "DIN 277" verbleiben beim DIN e.V., Berlin||yes|
|Name|Name des Knotens (Raumnutzungsarten)||yes|
|Description|Beschreibung des Knotens (Raumnutzungsarten)||yes|
|Sort|Feld zu Angabe der Reihenfolge der Knoten für Sortierungen||yes|
|ReferencedSource|Verbindung des Knotens der dritten Ebene mit der IfcClassificationReference der zweiten Ebene über das Subelement ReferencedSource||yes|