![](https://github.com/CAFM-Connect/CAFM-Connect/wiki/images/Logo_cafm-connect.png)
<br>
<br>


1. [What Is CAFM-Connect?](#1-what-is-cafm-connect)
2. [What Is CAFM-Connect For?](#2-what-is-cafm-connect-for)
3. [Which Problem Does CAFM-Connect Solve?](#3-which-problem-does-cafm-connect-solve)
4. [How Is A CAFM-Connect File Structured?](#4-how-is-a-cafm-connect-file-structured)
<br>
<br>


# 1. What Is CAFM-Connect?

CAFM-Connect is an initiative of [associations and institutions](https://www.cafm-connect.org/ueber-uns/) that are committed to the standardization of digital data management in the planning, construction and operation of buildings. CAFM-Connect is a standard to exchange data of facilities based on IFC4. It is available to all stakeholders as an open interface for BIM in facilities management. With CAFM-Connect it is possible to securely exchange data of buildings between compatible software systems without any individual agreement. 

# 2. What Is CAFM-Connect For?

Today, the planning and construction phase for real estate is dominated by the ever shorter time available for planning and erection. At the same time, there is an increasing number of people involved in the planning and construction process who have to be coordinated. 

This is where BIM can help. Everyone involved works together on a common 3D building data model. Changes that occur during the process are synchronised automatically. In addition, BIM is regarded as a process support system with which the companies involved in a building project can electronically concatenate their processes.

In Germany, a number of building projects are already being realised with the help of the BIM process. Initiatives such as buildingSMART e.V. provide valuable assistance here.

## BIM in the operation of properties
After a building has been built, it often changes owner once or several times. At the same time, the question arises as to the advantages offered by BIM in the management of existing properties. 

The break in the "ownership chain" and the fields of work and responsibilities of the various individuals involved such as asset manager, property manager, tenant, building manager as well as specialist/crafts enterprises that are difficult to transfer effectively means that (despite every effort) the data collected during the construction phase of a property can only be used inadequately and with considerable effort during operation of the building. What's more, newly built buildings are frequently incorporated in a larger portfolio of existing properties. The data for these properties is generally not on a par with that of the new buildings so that updating the high quality of data for the new buildings usually poses problems and is often dropped.

The question of the benefit of updating the data plays a major role here and has to be considered as a key point in the development and use of BIM methods during the operational phase of real estate. In order to recognize the benefits of BIM for those persons active during operation, the processes, roles and their business models first have to be identified. 
There are a variety of roles during the operational phase, e.g. property owner and user, property manager, facility manager or technical service. An "Operator BIM" is then a system in which these roles are linked to each other in an electronically-integrated process. 

However, it is difficult to identify processes that can serve as globally superior guidelines. It is therefore important to define document types such as sales and rental agreements, object lists, orders, service tickets, etc. that are exchanged between the parties in the exercise of the key processes. The wide variety of different types of data and documents makes it clear that an "Operator BIM" can be more than a technical reproduction of the building and/or the updating of CAD plans. One only has to consider an existing object list as a starting point for approvals and defects management as well as for the tendering and contracting of services.

The BIM approach extends today's purely document-based exchange of information by the exchange of structured information based on the building data model. The structured data of the property and corresponding documents are linked together.

## Transition from construction to operation
The companies involved in both the construction and operational phase of properties can decide to use BIM processes. Appropriate standard and IT systems already exist to get started with BIM in both phases of the property life cycle. The concatenation of the construction and operational phase can also be decisively improved by the use of BIM. The BIM model for the property in the construction phase is hereby established by the parties involved. During the construction phase, the building processes are handled via the BIM model. During the transition to the operational phase, the data relevant for operation is extracted from the BIM model and transferred to the operational phase. It can be updated here and also used during the subsequent transfers of ownership. The extraction of the data relevant for operations reduces the volume to those elements that are relevant for operation, thus simplifying the updating of the data over the complete life cycle of the property.

# 3. Which Problem Does CAFM-Connect Solve?

With CAFM-Connect the data of buildings can be easily exchanged in an open and worldwide standardized data format.

##Use of BIM in the operational phase
The introduction of BIM processes in property management naturally leads to an initial expenditure by all involved that has to be recouped quickly for this model to establish itself. The benefit comes from saving working time for recurrent processes such as:
* Simple tendering of facility services through an automated calculation of quantities from the BIM model
* Legally sound description of the rented property by avoiding differences in areas
* Reliable assessment of the property's condition by updating the property data record

## Standards and IT systems
There are a number of standards and IT systems available on the market today to implement BIM processes and these have already been put to successful use in numerous projects. These include CAFM-Connect, a free interface from the CAFM Ring that has been developed to forward data from the construction phase into operation as well as the later interoperability of CAFM systems during operation. It supports the safe and agreement-free exchange of room lists. Rooms can be exchanged between software systems without losses for complete building portfolios. As of 2014 there is also the possibility of exchanging data on the technical facilities (objects). The exchange of the facility data is based on a basic catalogue of facility types and attributes that is being developed jointly by TÜV-Süd, REG-IS and the Technology Study Group of the CAFM-Ring.

## Conclusion
The high level of automation for key processes made possible by BIM will have a great influence on the consistent process efficiency. The ROI not only flows back to the parties concerned but is split more or less equally across all roles. The job of the active (negotiating) partners is to identify this boost in efficiency and exploit the resulting benefits directly for themselves or to profit from any purchasing advantages if forwarded to their business partners. 


# 4. How Is A CAFM-Connect File Structured?

Every file which is based on the "CAFM-Connect" specification is a native IFC file. In IFC there are two different file formats: STEP and IfcXML. A CAFM-Connect file is a file in the format IfcXML.
 
* Filename extension: *.ifcxml
* IFC version: IFC4 (final)
* IFC specification: http://www.buildingsmart-tech.org/ifc/IFC4/final/html]
* IFC scheme file (xsd): http://www.buildingsmart-tech.org/ifcXML/IFC4/Add1/IFC4_ADD1.xsd

In case of conflicts between the specification explained on this page and  the officical IFC specification the IFC specification wins.
 
In CAFM-Connect there are two type of files:

* Catalogue file: This file contains the units, classifications and property sets of CAFM-Connect
* Data file: This file contains the content of the catalogue file (embedded catalogue) and the data itself

The following figure explaines the structure of a CAFM-Connect file. It shows the code blocks contained in the files. A CAFM-Connect file can be created easily by inserting the data in the template of the catalogue file. Please see the detailed explanation of the [File Structure](../File Structure).


![](https://github.com/CAFM-Connect/CAFM-Connect/wiki/images/file_structure.png)

We have setup a viewer for the content of the catalogue file here:  
https://www.cafm-connect.org/bim-profile/

The valid catalogue file can be downloaded here: 
http://katalog.cafm-connect.org/CC-Katalog/CAFM-ConnectFacilitiesViewTemplate.ifcxml

The history of the catalogue is saved here:  
https://github.com/CAFM-Connect/CAFM-Connect-Catalogue

Samples of the data file can be viewed here:  
https://github.com/CAFM-Connect/CAFM-Connect/tree/master/Samples

A free editor to read and write files can be found here:  
https://www.cafm-connect.org/editor  
(Please put in your name and eMail and click "Download Editor" to get access to the CAFM-Connect-Editor)