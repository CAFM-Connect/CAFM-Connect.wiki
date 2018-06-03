# Container format to transport files contained in an ifczip-file

An IFC file can be saved in a compressd format according to the specification. The file extension is then *.ifczip. The following file symbol was defined from buildingSMART for an ifczip file:  

![](https://raw.githubusercontent.com/wiki/CAFM-Connect/CAFM-Connect/images/ifczip.png)

The specifications for ifczip can be found here:  
http://www.buildingsmart-tech.org/specifications/ifc-overview/ifc-overview-summary  
http://www.buildingsmart-tech.org/implementation/ifc-implementation/ifc-impl-agreements/cv-2x3-154

It is explicitly allowed to embed an IFC file in Step format (.ifc) or in XML format Format (.ifcxml) in an ifczip file.

The specification contains the following principles:

* The ifczip file contains exactly one model file (.ifc or .ifcxml)
* The file extension is *.ifczip

According to this rule, it is allowed to embed additional other files in an ifczip file. Therefore, an ifczip file can be a container, which can transport many additional files in itself.

Such a container could offer a number of advantages, such as

1. transport of photo documentations
2. transport of plant documentation
3. transport of permits and notifications
4. transport of operating documents, e.g. test and maintenance reports

In the BIM context, such a transport is particularly useful if the documents have a reference to the structure.

In order to be able to exchange data without consultation, each transported document should be registered in a structured, electronic table of contents. The recipient of the container can first read the table of contents and then select and remove the files.

For this purpose, two things must be specified for the sender and receiver of such a container file:

1. syntax of the table of contents
2. specifications for the semantic identification of documents

Since the current specification of the ifczip format provides exactly one model file in the root folder of the ifczip file, it makes sense to save the table of contents and the catalogue of document types in this model file.

For this purpose, the IFC data model (based on IFC4) provides the entity IfcDocumentInformation. For each file transported in the container, an element of type IfcDocumentInformation is written. 

The documentation of this data element can be viewed here:  
http://www.buildingsmart-tech.org/ifc/IFC4/Add1/html/link/ifcdocumentinformation.htm

The attributes of each document are filled as follows:

## Attribute of Ifc Documentinformation
|attribut name     |Desciption                              | sample value                |
|-----------------------|------------------------------------------|---------------------------|
|id	                | Continuous IFC-id, only unique within an IFC file | i91652|
|Identification         | document number                         |4711                       |
|Name                   | Short description of the file content        |Baugenehmigung LMS         |
|Description            | Long description of the file content        |Baugenehmigung Lise-Meitner-Str. 99, 10589 Berlin vom 15.12.1992|
|Location               | File name with full path, relatively seen from the location of this ifcXML file|	documents\051123_56_xx_GH_4711_Baugenehmigung_Mustergebäude.pdf|
|Purpose	        | Free designation for the purpose of the file, e.g. a short description for the data exchange process and the reference to ExchangeRequiremtn in the planning, construction or operating phase; if necessary also the GEFMA indicator for the life cycle phase.	||
|Scope                  | Free name for the scope of the file, if the file was not directly assigned to a model element	||
|ElectronicFormat       | Mime type of file|	application/pdf|
|ValidFrom              | Date on which the content of the file becomes valid	|1992-12-15|
|ValidUntil             | Datum an dem der Inhalt der Datei ungültig wird	|2049-12-31|
|Confidentiality        | Classification of the confidentiality of the content of the file|public: The document is publicly freely available; restricted: The document is only protected; confidential: The content of the document is confidential, disclosure to a third party persion is only permitted with the consent of the file owner; userdefined; notdefined: The confidentiality of the document is indefinite.|
|Status                 | Bearbeitungsstatus der Datei|Processing status of the file|  

Each document can also contain information about the owner and processor, if this information is available and is to be transported to the recipient.

Each document can be assigned to the document type catalog according to GEFMA 198 (CAFMConnectCatalogueOfDocumentTypes) in the model file. 

Each document can be assigned to a model element in the model file. This can be a building, a room or a technical object (such as an elevator).

## Samples

### Example of an entry in the table of contents of the ifczip container:

`<IfcDocumentInformation id="i91651" Identification="4711" Name="Baugenehmigung LMS" Description="Baugenehmigung Lise-Meitner-Str.877, 10589 Berlin vom 15.12.1992" Location="documents\051123_56_xx_GH_4711_Baugenehmigung_Mustergebäude.pdf" Purpose="" Scope="" ElectronicFormat="application/pdf" ValidFrom="1992-12-15" ValidUntil="2049-12-31" Confidentiality="restricted" Status="final">`  
	`<DocumentOwner>`  
		`<IfcOrganization Name="eTASK Immobilien Software GmbH"/>`  
	`</DocumentOwner>`  
	`<Editors>`  
		`<IfcPersonAndOrganization>`  
			`<ThePerson GivenName="Klaus" FamilyName="Aengenvoort"/>`  
			`<TheOrganization Name="eTASK Immobilien Software GmbH"/>`  
		`</IfcPersonAndOrganization>`  
	`</Editors>`  
`</IfcDocumentInformation>`  

 
### Assignment of the document to the document type catalog (GEFMA 198)


`<IfcExternalReferenceRelationship>`  
	`<RelatingReference xsi:type="IfcClassificationReference" ref="i91175"/>`  
	`<RelatedResourceObjects>`  
		`<IfcDocumentInformation ref="i91651"/>`  
	`</RelatedResourceObjects>`  
`</IfcExternalReferenceRelationship>`  


### Assignment of the document to the model element


`<IfcRelAssociatesDocument>`  
	`<RelatedObjects>`  
		`<IfcBuilding ref="i168"/>`  
	`</RelatedObjects>`  
	`<RelatingDocument>`  
		`<IfcDocumentInformation ref="i91651"/>`  
	`</RelatingDocument>`  
`</IfcRelAssociatesDocument>`  

Find here a sample file:  
https://github.com/CAFM-Connect/CAFM-Connect/tree/master/DocumentContainer