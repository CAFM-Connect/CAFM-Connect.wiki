#Container format to transport files contained in an ifczip-file

An IFC file can be sved in a compressd format accourding to the specification. The file extension is then *.ifczip. The following file symbol was defined from buildingSMART for an ifczip file:  

![](https://raw.githubusercontent.com/wiki/CAFM-Connect/CAFM-Connect/images/ifczip.png)

The specifications for ifczip can be found here:  
http://www.buildingsmart-tech.org/specifications/ifc-overview/ifc-overview-summary  
http://www.buildingsmart-tech.org/implementation/ifc-implementation/ifc-impl-agreements/cv-2x3-154

It is explicitly allowed to embed an IFC file in Step format (.ifc) or in XML format Format (.ifcxml) in an ifczip file.

The specification contains the following principles:

* The ifczip file contains exactly one model file (.ifc or .ifcxml)
* The file extension is *.ifczip

According to this rule, it is allowed to embed additional other files in an ifczip file. Therefore, an ifczip file can be a container, which can transport many additional files in itself.

Ein solcher Container könnte eine Reihe von Vorteilen bieten, wie z.B.

1. Transport von Fotodokumentationen
2. Transport von Anlagendokumentationen
3. Transport von Genehmigungen und Bescheiden
4. Transport von Betriebsunterlagen wie z.B. Prüf- und Wartungsberichten

Im BIM-Kontext macht eine solcher Transport insbesonders dann Sinn, wenn die Dokumente einen Bezug zum Bauwerk aufweisen.

Um nun einen absprachelosen Datenaustausch realisieren zu können, sollte jedes transportiere Dokument in einem strukturierten, elektronischen Inhaltsverzeichnis registriert sein. So kann der Empänger des Containers zuerst das Inhaltsverzeichnis lesen und dann die Dateien selektieren und entnehmen.

Dazu sind für Sender und Empfänger einer solchen Containerdatei zwei Dinge vorzugeben:

1. Syntax des Inhaltsverzeichnisses
2. Vorgaben für die semantische Kennzeichnung der Dokumente

Da die aktuell geltende Spezifikation des ifczip-Formats genau eine Modelldatei im Root-Ordner der ifczip-Datei vorsieht, bietet es sich an, das Inhaltsverzeichnis und den Katalog der Dokumententypen in dieser Modelldatei zu speichern.

Hierzu bietet das IFC-Datenmodell (basierend auf IFC4) die Entität IfcDocumentInformation. Für jede Datei die in dem Container transportiert wird wird ein Element vom Typ IfcDocumentInformation geschrieben. 

Die Dokumentation dieses Datenelements kann hier eingesehen werden:  
http://www.buildingsmart-tech.org/ifc/IFC4/Add1/html/link/ifcdocumentinformation.htm

Die Attribute jedes Dokuments werden wie folgt befüllt:

##Attribute von Ifc Documentinformation
|Name des Attributs     |Beschreibung                              | Musterwert                |
|-----------------------|------------------------------------------|---------------------------|
|id	                | Fortlaufende IFC-id, nur eindeutig innerhalb einer IFC-Datei | i91652|
|Identification         | Dokumentennummer                         |4711                       |
|Name                   | Kurzbeschreibung des Dateiinhalts        |Baugenehmigung LMS         |
|Description            | Langbeschreibung des Dateiinhalts        |Baugenehmigung Lise-Meitner-Str. 99, 10589 Berlin vom 15.12.1992|
|Location               | Dateiname mit vollständigen Pfad, relativ gesehen vom Speicherort dieser IFCXML-Datei|	documents\051123_56_xx_GH_4711_Baugenehmigung_Mustergebäude.pdf|
|Purpose	        | Freie Bezeichnung für den Zweck der Datei, z.B. eine Kurzbezeichnung für den Datenaustauschprozess und den Bezug zum ExchangeRequiremtn in der Planung- Bau oder Betriebsphase; ggfs. auch das GEFMA-Kennzeichen für die Lebenzyklusphase	||
|Scope                  | Freie Bezeichnung für den Geltungsbereich der Datei, falls die Datei nicht direkt einem Modellelement zugeordnet wurde	||
|ElectronicFormat       | Mime-Typ der Datei|	application/pdf|
|ValidFrom              | Datum an dem der Inhalt der Datei gültig wird	|1992-12-15|
|ValidUntil             | Datum an dem der Inhalt der Datei ungültig wird	|2049-12-31|
|Confidentiality        | Einstufung der Vertraulichkeit des Inhalts der Datei|public: Das Dokument ist öffentlich frei verfügbar; restricted: Das Dokument ist nur geschützt verfügbar; confidential: Der Inhalt des Dokuments ist vertraulich, eine Weitergabe an eine Dritte Persion ist nur mit Zustimmung des Dateieigners erlaubt; userdefined; notdefined: Die Vertraulichkeit des Dokuments ist unbestimmt|
|Status                 | Bearbeitungsstatus der Datei|draft: Das Dokument befindet sich im Entwurfsstatus; finaldraft: Das Dokument befindet sich im Status der finalen Abstimmung/Freigabe; final: Das Dokument ist zur Nutzung freigegeben;  revision: Das Dokument ist archiviert; notdefined: Der Status ist unbestimmt|  

Jedes Dokument kann zusätzlich mit Angaben zum Eigentümer und Bearbeiter versehen werde, falls diese Angaben verfügbar sind und an dem Empfänger transportiert werden sollen.

Jedes Dokument kann zu dem Dokumententypenkatalog gemäß GEFMA 198 (CAFMConnectCatalogueOfDocumentTypes) zugeordnet werden der sich in der Modelldatei befindet. 

Jedes Dokument kann zu einem Modellelement zugeordnet werden das sich in der Modelldatei befindet. Das kann ein Gebäude, ein Raum oder auch ein technisches Objekt (wie z.B. ein Aufzug) sein.

##Beispiele / Muster

###Beispiel eines Eintrags im Inhaltsverzeichnis des ifczip-Containers:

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

 
###Zuordnung des Dokuments zum Dokumententypenkatalog (GEFMA 198)


`<IfcExternalReferenceRelationship>`  
	`<RelatingReference xsi:type="IfcClassificationReference" ref="i91175"/>`  
	`<RelatedResourceObjects>`  
		`<IfcDocumentInformation ref="i91651"/>`  
	`</RelatedResourceObjects>`  
`</IfcExternalReferenceRelationship>`  


###Zuordnung des Dokuments zum Modell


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